day - 1

## Live Migration (Pre-Copy)

### Definition:

**Live migration** moves a running virtual machine from one physical host
to another host. The guest keeps running. Clients stay connected. No
reboot happens. No TCP connection drops. The hypervisor copies memory
and device state in the background. Then the hypervisor switches
execution to the destination host in one short pause.

The naive method is **stop-and-copy**. The hypervisor pauses the guest.
The hypervisor copies all memory. The hypervisor resumes the guest on
the destination. Downtime equals memory size divided by link bandwidth:
`M / B`. A 128 GiB VM on a 10 Gbit/s link needs about 105 seconds.
Clients time out during those 105 seconds. Pre-copy exists to remove
that pause.

Pre-copy uses one observation. Most memory pages do not change during a
short interval. So the hypervisor copies all memory once, while the
guest runs. The hypervisor tracks every later write. The hypervisor
copies only the changed pages in the next round. The hypervisor repeats
the round until the changed set is small enough. Then the hypervisor
pauses the guest, copies the last changed pages, and resumes the guest
on the destination. That last pause is the **stop-and-copy phase**.
Its length is the downtime.

```text
STOP-AND-COPY                   PRE-COPY
pause first, then copy          copy while guest runs
┌────────────────────────────┐  ┌────────────────────────────┐
│ pause guest vCPUs          │  │ copy all memory, round 0   │
│ copy all 128 GiB           │  │ track dirty pages          │
│ send CPU + device state    │  │ re-copy dirty pages        │
│ resume on H-42             │  │ dirty set -> tiny          │
│ clients wait ~105 s        │  │ pause, copy tail, resume   │
└────────────────────────────┘  └────────────────────────────┘
downtime = M / B ~ 105 s        downtime = tail / B ~ 0.12 s
```

**Convergence decides everything.** Let `R` be the rate at which the
guest writes memory, in bytes per second. Let `B` be the transfer
bandwidth. A round that sends `D` bytes takes `D / B` seconds. During
that time the guest dirties about `R * D / B` bytes. So the next round
sends `D_next = (R / B) * D`. The dirty set shrinks only when `R < B`.
The set grows when `R > B`. Total traffic in the shrinking case is
`M * B / (B - R)`. At `R = 0.9 * B` the migration sends ten times the
memory size, even though it still converges. A guest with `R > B`
never converges. The same pages move again and again.

```text
round 0     128.00 GiB  ██████████████████████████████
round 1      81.92 GiB  ███████████████████
round 2      52.43 GiB  ████████████
round 3      33.55 GiB  ████████
round 4      21.47 GiB  █████
round 5      13.74 GiB  ███
round 6       8.79 GiB  ██
round 7       5.63 GiB  █
...         ratio 0.64 per round (R = 0.80 GB/s, B = 1.25 GB/s)
round 19      0.027 GiB  final pause: tail + state = 0.12 s
```

**What must move.** CPU state is a few kilobytes per vCPU. CPU state
never decides the migration time. Memory decides the time. Device
state also moves: virtio queue addresses, NIC registers, interrupt
routing. Network identity moves too. The destination announces the
guest MAC address, usually with a gratuitous ARP. Switches relearn
the forwarding path from that announcement. Time state moves as well.
The guest timestamp counter must not run backward on the destination.
A clock that runs backward can freeze guest timers. Storage usually
does not move. Both hosts attach the same shared volume.

**How the hypervisor finds changed pages.** Three mechanisms exist.
First, the hypervisor write-protects pages. A guest write causes a
fault. The hypervisor marks the page dirty and allows the write. This
method is slow. It can add large CPU overhead to the guest. Second,
hardware records writes. Intel EPT and AMD NPT set dirty bits in the
nested page tables. Intel Page Modification Logging writes dirty
records to a buffer without a VM exit per write. ARM stage-2 tables
carry dirty bits as well. Third, device DMA needs separate tracking.
A passthrough NIC writes guest memory without a CPU fault. IOMMU
dirty tracking covers that path. A hypervisor that tracks only CPU
writes misses device writes. The destination then holds stale pages.

**Failure modes.** Divergence is the main failure. The write rate
exceeds the bandwidth, so rounds do not shrink. A write burst causes
the same result. Average convergence does not protect against a burst
at round 15. Some passthrough devices cannot serialize their state.
The hypervisor must refuse those migrations. The source host can die
during pre-copy, and the guest survives. The source still runs the
authoritative copy until the commit point. The network can also fail
the migration. A switch learns the new MAC address slowly. Packets
blackhole for seconds, even with a perfect memory copy.

**Mitigations.** Operators reserve migration bandwidth. Operators cap
the guest write rate. Xen and KVM implement **auto-converge**: when
rounds shrink too slowly, the hypervisor throttles guest vCPUs until
the write rate falls below the bandwidth. Compression lowers the
bytes on the link and raises CPU use. Zero-page detection helps
sparse guests. A policy sets a maximum round count and a maximum
downtime budget. The hypervisor aborts early when the policy breaks.
An abort during pre-copy is safe. The guest never stopped.

**Post-copy** is the opposite strategy. The hypervisor stops the guest
first. The hypervisor resumes the guest on the destination at once.
The destination pulls memory pages on demand after the resume. Page
faults on the destination fetch pages from the source, for example
with `userfaultfd`. Downtime stays near constant. Total time stays
small. The price is strong: source failure during the pull destroys
the guest. Write-heavy guests trigger fault storms. Hybrid migration
runs pre-copy first and switches to post-copy for the hot remainder.

```text
STRATEGY        DOWNTIME              TOTAL TIME    SOURCE DIES
stop-and-copy   M / B (~105 s)        M / B         guest safe
pre-copy        tail / B (~0.12 s)    M*B/(B-R)     guest safe*
post-copy       near constant         ~M, on fault   guest lost
* pre-copy survives source loss only before the commit point.
```

The working rule is simple. Measure `R` before the migration starts.
At `R < 0.5 * B`, pre-copy converges fast and sends little extra
traffic. Between `0.5 * B` and `B`, pre-copy converges and sends two
to ten times the memory size. At `R > B`, fix the bandwidth or
throttle the guest first. Live migration fails at the dirty rate,
not at the copy code.

### Example:

Host H-41 reaches capacity. The team must move VM `slab-0` to host
H-42 before maintenance at 18:00. The VM holds 128 GiB of memory.
The VM serves a key-value store. Clients hold persistent connections.
A dedicated 10 Gbit/s migration link connects the hosts. Effective
bandwidth is 1.25 GB/s.

**Attempt 1 fails.** A slab compaction job runs inside the guest. The
guest dirties memory at 3.5 GB/s. The link carries 1.25 GB/s. So
`R > B` and rounds do not shrink. After round 5 the dirty set still
holds about 126 GiB. Policy says abort when the set stays above half
the memory size. The hypervisor aborts the migration. The guest
never paused. Clients see zero errors. The attempt wastes about
750 GiB of link traffic over about 10 minutes.

**Attempt 2 succeeds.** The team moves the compaction job to the
night window. The normal dirty rate is 0.08 GB/s. Compaction peaks
still push the rate to 0.8 GB/s during the migration window.
Auto-converge holds the effective rate at 0.80 GB/s. Ratio `R / B`
equals 0.64. The dirty set shrinks by that factor each round:
128.00, 81.92, 52.43, 33.55, 21.47, 13.74 GiB, and so on. Round 19
leaves 0.027 GiB, about 27 MiB. The final pause copies that tail and
the CPU and device state. The pause lasts 0.12 s in total. The
destination sends a gratuitous ARP. Switches relearn the MAC path
in about 40 ms. Clients record 3 TCP retransmits, 0 disconnects,
and 0 application errors.

```text
┌────────────────────────────┐
│ VM slab-0 runs here        │
│ clients stay connected     │
│ dirty tracking ON          │
│ pre-copy rounds 0..18      │
└────────────────────────────┘
               │
               ▼
┌────────────────────────────┐
│ destination VM created     │
│ receives 355 GiB of rounds │
│ guest state held frozen    │
└────────────────────────────┘
               │
               ▼
┌────────────────────────────┐
│ pause guest on H-41        │
│ copy tail 27 MiB + state   │
│ resume guest on H-42       │
│ send gratuitous ARP        │
│ release H-41               │
└────────────────────────────┘
```

```text
MIGRATION LEDGER - slab-0, H-41 to H-42
========================================
VM memory              128 GiB
migration link         10 Gbit/s (1.25 GB/s)
dirty rate, normal     0.08 GB/s
dirty rate, attempt 1  3.50 GB/s  -> R > B, diverges, abort
dirty rate, attempt 2  0.80 GB/s  -> ratio R/B = 0.64
rounds                 19
total traffic          355 GiB  (2.8 x memory size)
wall time              284 s  (4 min 44 s)
final pause            0.12 s  (tail 0.02 s + state 0.10 s)
failed attempts        1 (aborted, guest unaffected)
client impact          3 retransmits, 0 disconnects
stop-and-copy check    128 GiB / 1.25 GB/s = 105 s downtime
```

Two lessons come from this case. First, check the dirty rate before
the copy starts. Attempt 1 wasted about 750 GiB because nobody
measured `R` first. Second, the tail is not the whole pause. The
27 MiB tail copies in 0.02 s. CPU and device state take 0.10 s.
State transfer sets a floor under every live migration pause.

The punchline: live migration is a race between one writer and one
link. Pre-copy wins the race when `R < B`. The operator job is to
keep `R < B` true: reserve bandwidth, throttle the guest, abort
early. When those controls hold, a 128 GiB VM moves in 0.12 s of
downtime instead of 105 s.

---