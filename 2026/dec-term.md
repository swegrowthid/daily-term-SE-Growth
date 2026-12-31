day - 1

## Context Rot

### Definition:

**Context rot** is the loss of answer quality as the input context grows. The
model gets it wrong more often when the prompt holds old turns, dead tool
output, and stale rules. This happens far below the context window limit. A
full window is not the cause. The mix of content is the cause.

Three forces do the work:

1. **Diluted attention.** The model spreads attention over every token. Each
   old sentence competes with the goal sentence. The goal wins less often.
2. **Stale facts.** Old messages contradict new ones. The model cannot know
   which message is still true. It picks the wrong one.
3. **Lost in the middle.** Models read the start and the end of the input
   best. Facts in the middle fade.

A bigger window delays rot. It does not fix it. More space lets you keep more
dead content. The fix is context management. Keep the rules, the goal, and the
facts for the current step. Drop the rest.

The signals are easy to spot:

- The agent repeats a fix you already rejected.
- It forgets a rule from the start of the session.
- It edits the wrong file or cites deleted code.
- It answers well for 10 minutes, then loses the goal.

```text
WITHOUT CONTEXT MANAGEMENT       WITH CONTEXT MANAGEMENT
═════════════════════════════    ═════════════════════════════
┌───────────────────────────┐    ┌───────────────────────────┐
│ turn 1 ... turn 40 (old)  │    │ rules (stable)            │
│ 47 tool outputs (stale)   │    │ goal for this task        │
│ 3 rejected approaches     │    │ facts for the next step   │
│ current question          │    │ current question          │
└───────────────────────────┘    └───────────────────────────┘
              │                               │
              ▼                               ▼
       60k tokens, 80% noise           4k tokens, all relevant
              │                               │
              ▼                               ▼
   repeats a rejected fix,             follows the goal,
   edits the wrong file                answers on the first try
```

The curve has no safe zone. Quality drops from the first extra thousand
tokens. There is no cliff at the window limit, because the damage starts long
before it.

```text
answer quality
100%│───────────╲
    │            ╲
    │             ╲____________  slow decline, no clear cliff
 50%│
    │
    └──────────────────────────────── context size
        2k     16k      64k     128k tokens
```

Tools that help: session compaction, sub-agents that carry their own context,
and a state file on disk. All three follow one rule: the model reads only
what the current step needs. This is the core idea of **Context
Engineering**, the entry for day - 12 of November.

### Example:

A coding agent fixes a login bug. You work in one long session.

Day 1: the agent proposes approach A. You reject it. It proposes approach B.
You accept it. The session log now holds both.

Day 2: you reopen the session. The log has 40 old turns. The agent reads
approach A first. It repeats approach A. It fails on step 3, same as before.
You correct it. The session grows again.

Day 3: the same loop. The window sits at 60% full. The model did not forget
your correction. The old log hides it.

The fix costs two minutes. At the start of each day, write `state.txt` with
four lines: the goal, the chosen approach, the open question, and the file
paths in play. Start a fresh session. Read `state.txt`. Delete the old log.

```text
WITHOUT                            WITH
═════                              ═════
┌────────────────────────────┐     ┌────────────────────────────┐
│ session start              │     │ session start              │
│   │                        │     │   │                        │
│   ▼                        │     │   ▼                        │
│ load 40 old turns          │     │ read state.txt             │
│   │                        │     │   │                        │
│   ▼                        │     │   ▼                        │
│ sees approach A again      │     │ fresh session, no old log  │
│   │                        │     │   │                        │
│   ▼                        │     │   ▼                        │
│ repeats approach A         │     │ continues with approach B  │
│   │                        │     │   │                        │
│   ▼                        │     │   ▼                        │
│ you reject it again        │     │ task closes                │
└────────────────────────────┘     └────────────────────────────┘
```

The rule is simple. Keep in context only what the current job needs. Store
the rest in a file. Read the file when the job needs it.

---

day - 2

## Schema-on-Read vs Schema-on-Write

### Definition:

**Schema-on-write** fixes the structure of data before the data enters
storage. The store validates every record against that structure. A
record that breaks the structure gets rejected before storage.

**Schema-on-read** stores data as it arrives, with no fixed structure. A
reader defines the structure at query time. The query engine maps raw
bytes to columns only when the query runs.

The difference is the moment when structure appears. Structure at write
time gives safety and fast reads. Structure at read time gives
flexibility and fast ingest. No single option wins at every stage.

```text
SCHEMA-ON-WRITE                     SCHEMA-ON-READ
structure at the door               structure at the query
══════════════════════              ════════════════════════
┌──────────────┐                    ┌──────────────┐
│ source rows  │                    │ source rows  │
└──────┬───────┘                    └──────┬───────┘
       ▼                                   ▼
┌──────────────┐                    ┌──────────────┐
│ validate row │──fail──▶ reject    │ store as-is  │   no check
└──────┬───────┘                    └──────┬───────┘
       │ pass                              │
       ▼                                   ▼
┌──────────────┐                    ┌──────────────┐
│ typed table  │                    │ raw files    │
└──────┬───────┘                    └──────┬───────┘
       ▼                                   ▼
fast indexed query                  query builds structure
known data quality                  quality fails show here
```

What each side gives you:

- **Write side.** Bad rows never enter the store. Queries run fast,
  because the data is typed and indexed. The cost: every schema change
  needs a migration, and a source that changes format breaks the
  pipeline.
- **Read side.** Ingest never blocks. New fields arrive with no
  migration. The cost: you discover bad data at query time, and each
  query pays to parse raw bytes again.

Typical tools split the same way. PostgreSQL, MySQL, Snowflake, and
Redshift enforce structure at write time. S3, ADLS, and HDFS hold raw
files. Parquet and JSON carry their own structure for the reader. CSV
does not: every value looks like text, so types depend on the reader.

The common pattern is a mix. Teams apply structure in layers, and each
layer moves the check to a cheaper moment:

```text
┌─────────────────┐   ┌─────────────────┐   ┌─────────────────┐
│ BRONZE          │   │ SILVER          │   │ GOLD            │
│ schema-on-read  │──▶│ light checks    │──▶│ schema-on-write │
├─────────────────┤   ├─────────────────┤   ├─────────────────┤
│ raw files       │   │ dedupe, fix     │   │ business tables │
│ keep all rows   │   │ types           │   │ enforced        │
├─────────────────┤   ├─────────────────┤   ├─────────────────┤
│ any source lands│   │ one shape/table │   │ fast reads      │
│ no breakage     │   │ problems seen   │   │ dashboards safe │
└─────────────────┘   └─────────────────┘   └─────────────────┘
         │                     │                     │
         └────────────── ingest moves right ─────────┘
              structure appears one layer at a time
```

A pure read side hides data problems until someone queries. A pure
write side stalls the team on every change. The layered path keeps
raw data cheap to store and business data safe to read.

### Example:

A shop logs checkout events. On Monday the team adds one field,
`device_type`, to the event. The two paths diverge at once.

```text
WITH SCHEMA-ON-WRITE              WITH SCHEMA-ON-READ
══════════════════════            ═════════════════════
Mon   source sends device_type    Mon   source sends device_type
      store rejects the row             store accepts the row
      pipeline reports errors           raw file holds the field
      team writes migration             nothing breaks
            │                                 │
Tue   migration reviewed          Tue   query reads the field
      deployed at 14:00                 from raw files, works
            │                                 │
Wed   data flows again            Fri   dashboard finds 8%
      dashboards resume                 empty device_type values
```

The read side looks faster. It hides a cost. `device_type` arrives empty
in 8% of rows. The raw file accepts them with no error. The problem
surfaces on Friday, when the dashboard groups revenue by device and
finds empty keys. The fix takes a day.

The layered path takes one line of work per layer:

```text
LAYERED PATH (SAME CHANGE)       WHAT EACH LAYER PAID
══════════════════════════       ═════════════════════
Mon   bronze keeps raw event     bronze  flexible ingest
      ingest does not block              no migration cost
            │                                │
Tue   silver adds one line:      silver  one check, one line
      drop empty device_type             cost lands here
      log the dropped count              problems surface here
            │                                │
Fri   gold shows clean rows      gold    trusted reads
      bad rows never reach it            no surprise on Friday
```

Monday's change costs one line in silver. Friday's bad rows never reach
gold. The rule: define structure as early as safety needs it, and as
late as flexibility needs it.

---

day - 3

## Connection Pool

### Definition:

**A connection pool** holds a fixed set of open connections to a database
or another service. The practice is called pooling. A client takes a
connection from the pool. It runs the query. It returns the connection.
The pool reuses the same connections for every request.

Without a pool, every request repeats the full setup:

1. **TCP connect.** One network round trip.
2. **TLS handshake.** One or two more round trips.
3. **Authentication.** One more round trip.

A fresh connection waits 3 to 5 ms before the first query starts. The
query itself may run in under 1 ms. The setup then costs more than the
work.

```text
WITHOUT A POOL                        WITH A POOL
(open, use, close — repeat)           (connections stay open)
════════════════════                  ════════════════════════════════
┌──────────────────┐                  ┌──────────────────────────────┐
│ new request      │                  │ pool holds 8 connections     │
└────────┬─────────┘                  └──────────────┬───────────────┘
         ▼                                           ▼
┌──────────────────┐                  ┌──────────────────────────────┐
│ TCP connect      │                  │ request 1 takes a connection │
│ TLS handshake    │                  │ request 2 takes a connection │
│ authenticate     │                  │ request 3 takes one          │
└────────┬─────────┘                  └──────────────┬───────────────┘
         ▼                                           ▼
┌──────────────────┐                  ┌──────────────────────────────┐
│ run query        │                  │ query runs on the connection │
└────────┬─────────┘                  └──────────────┬───────────────┘
         ▼                                           ▼
┌──────────────────┐                  ┌──────────────────────────────┐
│ close connection │                  │ connection returns to pool   │
└──────────────────┘                  └──────────────────────────────┘
```

The pool also caps the load. PostgreSQL accepts `max_connections = 100`
by default. Each connection holds memory and a process or a thread. The
database slows down long before it reaches that limit.

The number that matters covers the whole fleet:

```text
fleet connections = pool size × number of instances
```

Ten instances with a pool of 20 each open 200 connections. The database
accepts 100 and rejects the rest. Plan the total before you plan the
pool.

Pool size is a trade-off. A pool that is too small makes requests wait
for a free connection. Latency rises when the load rises. A pool that is
too big adds memory, threads, and context switches on the database. Start
at 2 × CPU cores per pool and measure the wait time.

Two failures come from the pool itself:

- **Leak.** A request takes a connection and never returns it. The pool
  shrinks over hours. The service fails hours later. Log the number
  of free connections and alarm when it falls.
- **Stale connection.** The network or the database closes an idle
  connection. The pool still holds it. The next query on it fails. Test
  the connection when you take it from the pool.

The same shape appears outside databases. Thread pools reuse workers the
same way. HTTP clients hold connections open with keep-alive. The rule is
the same: create the expensive resource once, reuse it, cap the total.

### Example:

**An order API meets a connection limit.** The API runs on 10 cloud
instances in one region. Each instance runs 50 queries per second against
one PostgreSQL database. The database sets `max_connections = 100`.

```text
WITHOUT A POOL                          WITH A POOL (8 per instance)
══════════════════════════════          ══════════════════════════════
┌────────────────────────────┐          ┌────────────────────────────┐
│ second 0: limit is 100     │          │ second 0: 80 connections   │
│ connections, all in use    │          │ open, 20 stay free         │
├────────────────────────────┤          ├────────────────────────────┤
│ second 1: 500 connections  │          │ second 1: same 80, each    │
│ per second arrive          │          │ runs about 6 queries/s     │
├────────────────────────────┤          ├────────────────────────────┤
│ second 2: FATAL: too many  │          │ second 2: same 80, all     │
│ connections for role app   │          │ requests pass              │
└─────────────┬──────────────┘          └─────────────┬──────────────┘
              ▼                                       ▼
              service outage                          all 500 queries pass
```

The pool makes the math fit:

- Fleet total: 10 × 8 = 80 connections, below the limit of 100.
- Load: 500 queries per second spread over 80 connections. Each
  connection serves about 6 queries per second.
- Headroom: 20 connections stay free for administrators and batch jobs.
- Alarm: the service sends an alert when fewer than 3 connections stay
  free for 5 minutes.

The pool adds no capacity. The database still runs 100 connections at
most. The pool adds reuse and a limit on the load.

---

day - 7

## Prompt Caching

### Definition:

**Prompt caching** stores the prefill result of a prompt prefix on the
provider side. The next request that starts with the same prefix reads
that result. The model skips the work it already did.

Every LLM request runs two phases:

1. **Prefill.** The model reads all input tokens and builds its internal
   state. Prefill takes most of the time and most of the cost.
2. **Decode.** The model writes the answer, one token at a time.

Prompt caching saves the prefill result of the prefix. The match must
start at the very first token. The cached part costs less and arrives
faster. Prefill runs only on the new tail of the request.

```text
WITHOUT PROMPT CACHING              WITH PROMPT CACHING
(prefill every request)             (prefix read from cache)
══════════════════════════          ═══════════════════════════
┌────────────────────────┐          ┌────────────────────────┐
│ request:               │          │ cache holds:           │
│ [system][tools][q]     │          │ [system][tools]        │
└───────────┬────────────┘          └───────────┬────────────┘
            ▼                                   ▼
┌────────────────────────┐          ┌────────────────────────┐
│ full prefill           │          │ prefix match, 28k tok  │
│ 28k tokens at 1.0×     │          │ read at 0.1× price     │
└───────────┬────────────┘          └───────────┬────────────┘
            ▼                                   ▼
┌────────────────────────┐          ┌────────────────────────┐
│ decode answer          │          │ prefill only 2k new    │
│ next request repeats   │          │ decode answer          │
│ the same prefill       │          │ next request: cache    │
└────────────────────────┘          └────────────────────────┘
```

The rules of the mechanism:

- **Prefix match.** The provider compares tokens from position 1. One
  changed byte near the top invalidates everything after it.
- **Stable first, variable last.** Put the system prompt, tool
  definitions, and shared documents at the start. Put the user input and
  timestamps at the end.
- **Minimum size.** The prefix must be long enough. OpenAI needs 1,024
  tokens, Anthropic 512 on current models, Gemini 4,096. A shorter
  request runs without caching and without an error.
- **Write premium, read discount.** A write costs more than normal
  input. A hit costs a fraction of it. Anthropic: 1.25× for a 5-minute
  lifetime, 2× for 1 hour, hits at 0.1× or lower. OpenAI: 1.25× for
  30 minutes, 2.5× for 12 hours, hits at 0.05× to 0.1×. Gemini caches
  implicitly and adds no write fee, but charges storage for explicit
  caches.
- **Lifetime (TTL).** A cache entry dies after a gap with no hits.
  Anthropic refreshes the TTL for free on every hit. Traffic that stops
  for 5 minutes pays the write again.

The break-even point is early. A 5-minute cache pays for itself after
one hit. A 1-hour cache pays after two hits. Every hit after that is a
direct discount.

The classic failure looks like this:

```text
STABLE PREFIX                      UNSTABLE PREFIX
(cache hits)                       (always misses)
═══════════════                    ═══════════════════
┌───────────────────────┐          ┌───────────────────────┐
│ [system prompt]       │          │ [timestamp, 19:00:01] │
│ [tool definitions]    │          │ [system prompt]       │
│ [shared docs]         │          │ [tool definitions]    │
│ [user question]  ←var │          │ [user question]       │
└───────────┬───────────┘          └───────────┬───────────┘
            ▼                                  ▼
   first 28k tokens stable            first token changes
   cache hit on every call            cache miss on every call
            ▼                                  ▼
      up to 95% off input             caching buys nothing
```

One timestamp at position 1 destroys the whole mechanism. The fix is
to move it below the stable block, or drop it.

Prompt caching is not a response cache. It never skips the model call.
The model still runs and still writes a new answer. It only reuses the
read phase of the input. To skip the call itself, you need a different
tool: a response cache with an explicit invalidation rule.

### Example:

A support team runs a chat assistant. The system prompt, tool
definitions, and product documentation add up to 24k tokens. The app
sends 60 requests per minute during business hours. The model is priced
at $2.00 per million input tokens, $2.50 per million for a 5-minute
cache write, and $0.10 per million for a cache hit.

```text
WITHOUT CACHING (ONE HOUR)           WITH CACHING (ONE HOUR)
═══════════════════════════          ═════════════════════════
60 requests/min × 24k tokens         first request: write 24k
= 86.4M tokens per hour              every later request: hit
            │                                    │
            ▼                                    ▼
86.4M × $2.00/MTok                   86.4M × $0.10/MTok
= $172.80 per hour                   = $8.70 per hour
            │                                    │
            ▼                                    ▼
8h workday: $1,382                   8h workday: $70
```

The numbers line up:

- Without caching: 86.4M tokens × $2.00 = $172.80 per hour.
- With caching: one write of 24k tokens at $2.50 = $0.06. The remaining
  ~86.4M tokens at $0.10 = $8.64. Total ≈ $8.70 per hour.
- Saving: about 95%, or roughly 20× cheaper.

The flow of one request:

```text
┌──────────────────────┐
│ app builds request   │
│ stable block first   │
└──────────┬───────────┘
           ▼
┌──────────────────────┐     miss (first call or
│ provider checks      │────▶ TTL expired): full
│ prefix against cache │     prefill, pay write
└──────────┬───────────┘
           │ hit
           ▼
┌──────────────────────┐
│ read prefix at 0.1×  │
│ refresh TTL free     │
│ prefill the tail     │
└──────────┬───────────┘
           ▼
┌──────────────────────┐
│ decode answer        │
└──────────────────────┘
```

Two habits keep the hit rate high:

1. Measure it. Log the cached-token count on every response. A hit rate
   near zero means the prefix changes between calls. Find the change.
2. Order the prompt by stability. System prompt, then tools, then
   shared documents, then conversation history, then the user's words.
   Anything that changes on every call goes last.

The team in this example first saw a hit rate of 4%. The cause was a
`generated_at` field inside the system prompt. They moved it to the end
of the request. The hit rate went to 96% in one deploy, and the hourly
bill fell from $172.80 to $8.70.

---

day - 8

## Toil

### Definition:

**Toil** is manual work that keeps a production service running. It comes
back on a schedule. It leaves no lasting value behind. Google SRE names
six traits. A task counts as toil when all six fit:

1. **Manual.** A person starts the task and finishes it.
2. **Repeated.** The same task returns again and again.
3. **Automatable.** A script or a machine can run it.
4. **Tactical.** The task clears today's symptom. It does not fix the
   cause.
5. **No enduring value.** The task ends and the system looks the same as
   before.
6. **Linear in growth.** The service grows and the task grows with it.
   The team adds no investment.

Trait 5 separates toil from useful manual work. Code review is manual
and repeated, but it improves the code forever. It is not toil. Disk
cleanup is manual and repeated, and the disk fills again next week. It
is toil.

Toil follows the service. Growth adds load without adding headcount:

```text
┌──────────────┐      ┌──────────────────────┐      ┌─────────────────────┐
│ service 2×   │─────▶│ disk fills 2× sooner │─────▶│ cleanup 2× per week │
└──────────────┘      └──────────────────────┘      └─────────────────────┘
                                                               ▼
                                                 same team, same hours,
                                                 twice the manual work
```

Google SRE caps toil at 50% of an engineer's working week. Above that
limit, no time is left for engineering work: fixes, design, automation.
The cap is a measurable limit, not a slogan.

```text
NO LIMIT: TOIL AT 70%                CAPPED AT 50%
═════════════════════                                     ═════════════
┌───────────────────────────┐        ┌───────────────────────────┐
│ toil        ▓▓▓▓▓▓░░░ 70% │        │ toil        ▓▓▓▓░░░░░ ≤50%│
│ engineering ▓▓▓░░░░░░ 30% │        │ engineering ▓▓▓▓▓░░░░ ≥50%│
├───────────────────────────┤        ├───────────────────────────┤
│ the alert queue grows     │        │ one task removed a sprint │
│ new bugs land every month │        │ the toil block shrinks    │
└───────────────────────────┘        └───────────────────────────┘
              │                                    │
              ▼                                    ▼
      no time left to fix            each sprint removes
      the root cause                 one more manual task
```

How teams measure it:

- Log every operational task for two weeks. Note the minutes.
- Group the minutes by task. Rank the groups from largest to smallest.
- Take the top group. That is the first target.

The removal loop runs on one line:

```text
measure ──▶ pick the top task ──▶ automate it or fix its cause ──▶ toil drops ──▶ repeat
```

Automation is engineering work. It costs hours once and saves minutes
every time after. Two cautions:

- Automate only what repeats. A task that runs once a month for 5
  minutes costs more to automate than it saves.
- Monitor the automation. A cron job with no alert fails in silence, and
  the failure arrives as a new incident.

Not every manual task is toil. Incident review, design work, mentoring,
and writing docs are manual and often repeated. They leave value behind:
a fix, a decision, a skill. Do not label them toil.

### Example:

An on-call engineer works at a small online shop. The logging cluster
fills the disk every Monday at 09:00. The alarm rings. The engineer
opens a terminal and deletes old indexes by hand.

```text
BEFORE: EVERY MONDAY 09:00           AFTER: THE SAME MONDAY
══════════════════════════           ══════════════════════
┌───────────────────────────┐        ┌───────────────────────────┐
│ 09:00 alarm: disk at 98%  │        │ 04:00 retention job runs  │
│     │                     │        │ deletes indexes > 30 days │
│     ▼                     │        │     │                     │
│ 09:05 open terminal       │        │     ▼                     │
│     │                     │        │ 09:00 no alarm, no person │
│     ▼                     │        │     │                     │
│ 10:30 disk at 60%         │        │     ▼                     │
│     │                     │        │ Fri: dashboard stays flat │
│     ▼                     │        │ disk curve, no page       │
│ next Monday: same alarm   │        │ next month: same, no call │
└───────────────────────────┘        └───────────────────────────┘
```

The Monday task passes all six tests:

- Manual: the engineer runs every step.
- Repeated: it returns every Monday.
- Automatable: a retention policy and a cron job can do it.
- Tactical: deletion clears the disk. It changes no setting.
- No enduring value: nothing new exists after the cleanup.
- Linear: the shop doubles traffic, the disk fills twice as fast.

The math for one month:

```text
THE MATH, ONE MONTH
════════════════════
before   90 min × 4 runs        = 6 h manual work
fix      4 h build + 30 min/mo  = 4.5 h in month 1
payback  month 1: 6 h − 4.5 h   = 1.5 h saved
         month 2 and later      = 5.5 h saved each month
```

The team does two things in one sprint:

1. They add a cron job that deletes indexes older than 30 days. It runs
   at 04:00. It posts a message to the team channel when it fails.
2. They fix the cause. The app shipped with debug logging, and the log
   volume doubled. The team sets the level to `info` and adds a check to
   the deploy pipeline.

The engineer spends the next Monday on a new feature. The toil budget
stays under 50%, and the top task from the next measurement round
becomes the next target.

---

day - 9

## Tracer Bullet Development

### Definition:

**Tracer bullet development** builds one thin slice of a feature first. The
slice crosses every layer of the system: screen, API, service, database. It
runs on day one. The team then fills the gaps around the slice.

The name comes from tracer ammunition. A tracer bullet leaves a visible
trail. The shooter sees the flight path and corrects the aim. The software
slice does the same job. It shows the real path of the data.

The opposite approach is horizontal layering. The team finishes one layer
before it starts the next. The first end-to-end run happens at the end.
Integration risk waits there too.

```text
WITHOUT (HORIZONTAL LAYERS)          WITH (TRACER BULLET)
one layer at a time                  one thin slice first
═════════════════════════            ═════════════════════════
┌───────────────────────┐            ┌───────────────────────┐
│ week 1-2  UI layer    │            │ week 1: button on the │
├───────────────────────┤            │ screen sends a real   │
│ week 3   API layer    │            │ request to the API    │
├───────────────────────┤            ├───────────────────────┤
│ week 4   data layer   │            │ week 2: API writes    │
├───────────────────────┤            │ one row, UI shows it  │
│ week 5   integrate    │            ├───────────────────────┤
└───────────┬───────────┘            │ week 3: fill the gaps │
            ▼                        │ around the path       │
  first end-to-end run               └───────────┬───────────┘
  happens in week 5                              ▼
  every surprise lands late          first end-to-end run in week 1
```

What the slice does for the team:

- Proves the risky links first: authentication, service calls, schema
  shapes, and the deployment path.
- Gives reviewers a real thing to click in week one.
- Marks the placeholder parts. Fake data, hard-coded IDs, and a plain
  screen are fine at this stage.
- Forces decisions early. Names, formats, and error shapes appear in
  week one instead of week four.

Two limits keep the pattern clear:

- **Not a spike.** A spike answers one question and then gets deleted. A
  tracer bullet stays and becomes part of the product.
- **Not the whole feature.** The bullet covers one happy path. Error
  states, empty states, and permission checks still need work. A team
  that stops at the bullet builds a feature that works only on the
  happy path.

```text
AFTER THE BULLET                  AFTER THE FILL-IN
(one path works)                  (the feature works)
════════════════                  ════════════════
┌─────────────────────┐           ┌─────────────────────┐
│ happy path    ✓     │           │ happy path    ✓     │
│ error states   —    │           │ error states   ✓    │
│ empty states   —    │    ──▶    │ empty states   ✓    │
│ permissions    —    │           │ permissions    ✓    │
│ retries        —    │           │ retries        ✓    │
└─────────────────────┘           └─────────────────────┘
     bullet alone                      bullet + fill-in
```

### Example:

A team of three builds "usage report export" for a billing app. The
deadline is four weeks. The two paths split on day one.

```text
WITHOUT (LAYERS)                WITH (TRACER BULLET)
═══════════════════════════     ═══════════════════════════
week 1  CSV engine              day 2   button exports 1 row
week 2  date filters            day 3   Excel shows one column
week 3  report page                     fix: semicolon, 1 hour
week 4  integrate               week 2  add date range
        │                       week 3  add grouping
        ▼                       week 4  background job
day 22  Excel opens the file
        with one column
        fix costs 3 days
        buffer is gone
```

The hidden bug is the separator. The engine writes `a,b,c`. Indonesian
Excel expects `a;b;c`. The layered team finds this in week 4, when the
first person opens a real file. The fix costs three days, because the
engine, the tests, and the docs all change together.

The tracer team finds the same bug on day 3, with one row of data. The
fix is one hour. The rest of the schedule absorbs it. The deadline holds.

The flow of the first week on the tracer path:

```text
┌──────────────────┐
│ button on screen │
└────────┬─────────┘
         ▼  real request
┌──────────────────┐
│ API handler      │
└────────┬─────────┘
         ▼  one row
┌──────────────────┐
│ database query   │
└────────┬─────────┘
         ▼
┌──────────────────┐
│ screen shows it  │
└────────┬─────────┘
         ▼
            open the file → Excel, one column
            one fix, one hour
```

The rule: build the roughest path that works end to end. Then improve
that same path.
---

day - 10

## The Fallacies of Distributed Computing

### Definition:

**The fallacies of distributed computing** are eight wrong
assumptions about networks. L. Peter Deutsch wrote them in 1994
at Sun Microsystems. The list names what programmers believe
when code moves from one machine to many machines. Every
assumption in the list fails at some point. A system built on a
failed assumption fails with it.

The eight assumptions:

1. **The network is reliable.**
2. **Latency is zero.**
3. **Bandwidth is infinite.**
4. **The network is secure.**
5. **Topology doesn't change.**
6. **There is one administrator.**
7. **Transport cost is zero.**
8. **The network is homogeneous.**

On one machine, these assumptions mostly hold. Loopback is fast.
It drops no packets. A local call costs one function jump. Code
keeps these habits when it crosses the network. The network then
breaks each habit at a different moment.

```text
WITHOUT FAILURE HANDLING           WITH FAILURE HANDLING
════════════════════════           ═════════════════════
┌─────────────┐                    ┌─────────────┐
│ client call │                    │ client call │
└──────┬──────┘                    └──────┬──────┘
       │                                  │
       ▼                                  ▼
┌─────────────┐                    ┌─────────────┐
│ send packet │                    │ send packet │
└──────┬──────┘                    └──────┬──────┘
       │                                  │
       ▼                                  ▼
┌─────────────┐                    ┌─────────────┐
│ packet lost │                    │ packet lost │
└──────┬──────┘                    └──────┬──────┘
       │                                  │
       ▼                                  ▼
┌─────────────┐                    ┌─────────────┐
│ wait forever│                    │ timeout 2s  │
└──────┬──────┘                    └──────┬──────┘
       │                                  │
       ▼                                  ▼
┌─────────────┐                    ┌─────────────┐
│ thread hangs│                    │ retry once  │
└──────┬──────┘                    └──────┬──────┘
       │                                  │
       ▼                                  ▼
┌─────────────┐                    ┌─────────────┐
│ all threads │                    │ give up,    │
│ hang, app   │                    │ send error  │
│ stops       │                    │ to client   │
└──────┬──────┘                    └──────┬──────┘
```

Each assumption has a failure and a standard answer:

- **Reliable network.** Packets drop and connections reset.
  Answer: timeouts, retries with backoff, and idempotency keys.
- **Zero latency.** Every hop adds delay. The average hides the
  slow calls. Answer: measure p95 and p99, not the mean.
- **Infinite bandwidth.** A large payload slows every other call
  on the same path. Answer: compress, paginate, cap the size.
- **Secure network.** A device on the path can read or change
  data. Answer: TLS, authentication on every call, least
  privilege.
- **Fixed topology.** Instances start, stop, and move. Answer:
  service discovery and health checks. Never hard-code an
  address.
- **One administrator.** Many teams own parts of the path.
  Answer: contracts between services and clear ownership.
- **Zero transport cost.** Serialization, memory copies, and
  context switches cost CPU. Answer: measure the wire, not
  only the logic.
- **Homogeneous network.** Proxies, NAT boxes, and mobile
  networks behave differently. Answer: test through real
  paths.

The list has no final fix. The fix is a habit. Treat every
network call as a request that can fail, arrive late, arrive
twice, or arrive changed. Design for those four cases first.
Then add the standard defenses: timeouts, Exponential Backoff,
Idempotency Keys, the Circuit Breaker Pattern, and Correlation
IDs across services.

### Example:

**A checkout flow meets a silent network.** A shop runs a
checkout API. The API calls a payment service in another
availability zone. One morning a device between the two zones
starts dropping packets for 60 seconds. The device sends no
error. The packets just vanish. Neither service logs anything
unusual.

The naive checkout code calls the payment service without a
timeout. The path dies at t=1s. Both versions face the same
network. Only one survives it.

```text
WITHOUT A TIMEOUT                       WITH TIMEOUT + BREAKER
═════════════════                       ══════════════════════
t=0s  call payment, no timeout          t=0s  call payment, timeout 3s
      │                                       │
      ▼                                       ▼
t=1s  packets drop, no reply            t=1s  packets drop, no reply
      │                                       │
      ▼                                       ▼
t=2s  64 threads all wait               t=3s  timeout, retry once
      │                                       │
      ▼                                       ▼
t=3s  worker pool empty                 t=4s  retry fails, breaker blocks
      │                                       │
      ▼                                       ▼
t=10s clients retry, queue grows        t=4s  user sees 503 in 200ms
      │                                       │
      ▼                                       ▼
t=60s path heals, replies flood in      t=19s probe fails, calls blocked
      │                                       │
      ▼                                       ▼
t=61s payment limits the burst          t=60s path heals
      │                                       │
      ▼                                       ▼
t=90s queue drains, still slow          t=75s probe passes, calls flow
```

The left path fails in four steps:

1. At t=2s all 64 checkout threads wait on the payment call.
2. At t=3s the worker pool is empty. New requests queue up.
3. Clients time out and retry. The queue grows.
4. At t=60s the path heals. A burst of old replies hits the
   payment service at once. The payment service limits the
   burst. Checkout stays slow for minutes after the network
   recovered.

The right path adds four defenses: a 3s timeout, one retry
after 500ms, an idempotency key on every charge, and a breaker
that blocks calls after repeated failures.

```text
checkout request
├── call payment (timeout 3s, idempotency key K-1)
│   ├── reply OK ──────▶ save charge, respond 200
│   ├── timeout ───────▶ retry once after 500ms
│   │   ├── reply OK ──▶ save charge, respond 200
│   │   └── timeout ───▶ breaker blocks calls,
│   │                    respond 503, try again later
│   └── refused ───────▶ same path as timeout
└── cart and stock calls keep their own workers
```

The retry carries one risk. The first request may have reached
the payment service. Only the reply was lost. The retry would
charge twice. The idempotency key stops that. The payment
service remembers key K-1 and returns the first result.

At t=4s the user sees "try again later" after 200ms. Cart and
stock still answer. The breaker probes every 15s. At t=75s the
probe passes and full traffic resumes. No operator acts.

The network failed for 60 seconds. The naive checkout failed
for minutes more and needed a restart to clear the queue. The
hardened checkout failed for 4 seconds per request and
recovered alone.

The numbers in this example are a scenario. Real values come
from measurement. Start with a timeout above p99 latency and
below the patience of the client.

---

day - 11

## Infrastructure as Code (IaC)

### Definition:

**Infrastructure as Code (IaC)** means you describe infrastructure in files.
Servers, networks, and databases become lines of code. A tool reads the
files. The tool creates the real resources to match the files.

Manual setup leaves no record. You click in the cloud console. The resource
exists. Only the person who clicked knows the settings. The next environment
becomes a copy, and some settings are missing.

```text
MANUAL SETUP                         INFRASTRUCTURE AS CODE
(click the console)                  (files in git, tool applies)
═══════════════════                  ══════════════════════════════
┌────────────────────┐               ┌────────────────────┐
│ person clicks      │               │ main.tf defines    │
│ the console        │               │ the resources      │
└─────────┬──────────┘               └─────────┬──────────┘
          ▼                                    ▼
┌────────────────────┐               ┌────────────────────┐
│ resource exists    │               │ plan prints the    │
│ no record of the   │               │ diff for review    │
│ settings           │               └─────────┬──────────┘
└─────────┬──────────┘                         ▼
          ▼                                    ┌────────────────────┐
┌────────────────────┐                         │ apply creates the  │
│ next environment = │                         │ real resources     │
│ a copy with gaps   │                         └────────────────────┘
└────────────────────┘
```

The team stores the files in git. The team reviews them like any other code
change. Two styles describe the work:

- **Imperative.** The file lists steps in order: create A, then attach B.
  Ansible playbooks and shell scripts work this way. The tool runs the steps
  in order. If a step fails halfway, the machine stays in a half-made state.
- **Declarative.** The file lists the end state: this server exists, this
  rule is open. Terraform, AWS CloudFormation, and Kubernetes manifests work
  this way. The tool compares the file with reality. It plans the changes.
  It runs only what is missing.

The core loop uses two commands, plan and apply:

```text
┌───────────┐
│  main.tf  │   files in git
└─────┬─────┘
      ▼
┌───────────┐ diff      ┌────────────────┐
│ plan      │──────────▶│ reviewer or CI │
└─────┬─────┘           │ approves       │
      │                 └───────┬────────┘
      │ no change               │ approved
      ▼                         ▼
┌───────────┐           ┌────────────────┐
│ do nothing│           │ apply          │
└─────┬─────┘           └───────┬────────┘
                                ▼
                       ┌───────────────────┐
                       │ real resources    │
                       │ match the files   │
                       └───────────────────┘
```

`plan` changes nothing. It prints the diff. Read the diff before every
`apply`.

**The state file.** The tool keeps a state file. The file maps each resource
in the config to a real ID in the cloud: `aws_instance.web → i-0a4f2c91`.
Without state, the tool cannot know what it created before. It would create
duplicates.

State carries four risks:

- **Secrets.** Passwords in config appear in state as plain text. Keep state
  remote, encrypted, and access-controlled. Read real secrets from a secret
  manager at apply time.
- **Concurrency.** Two applies that write the same state at once lose
  changes. State locking prevents this. Terraform 1.11+ locks S3 state
  natively with `use_lockfile = true`. The old DynamoDB lock table is
  deprecated.
- **Size.** One large state file locks every resource and slows every plan.
  Some teams alert when a state file passes 10 MB. They split state by
  environment and component.
- **Scope.** Keep one state per environment. A dev apply must never touch
  prod.

**Drift.** Drift is the gap between the file and the real resource. A person
opens port 22 in the console. The file still says 443 only. The next
`terraform plan -refresh-only` shows the gap. The team then re-applies the
file, or imports the change into the file.

```text
DRIFT: THE FILE AND THE REAL RESOURCE DISAGREE
═══════════════════════════════════════════════
day 1   file says: port 443 only           real: port 443 open
day 2   someone opens port 22 in console   real: 443 and 22
        │
        ▼
        terraform plan -refresh-only
        │
        ├─▶ prints: + port 22 (not in the file)
        ▼
        terraform apply
        │
        ▼
        file and reality match again
```

**Cost and guardrails.** IaC adds work. Someone must write and maintain the
files. The files also destroy resources fast. One wrong `destroy` on prod
state removes the whole environment. Teams add guardrails:

- Run `plan` in CI on every pull request. Review the diff like code.
- Apply to prod only from CI, with short-lived credentials.
- Keep prod state read-only for most people.
- Turn on state versioning. A bad apply can then restore an older state.

**GitOps** extends the same idea. Git holds the files. A controller watches
git and applies changes continuously. The repository stays the single source
of truth.

### Example:

An online shop has one staging environment. On Monday the product manager
asks for a copy of staging. The team needs it for a campaign test.

**Without IaC:**

```text
WITHOUT IaC                                 WITH IaC
═══════════════════                         ══════════════════════════
Mon 09:00  open the console                 Tue 09:00  copy staging to campaign
           create 12 servers by hand                   change 3 values
                  │                                           │
                  ▼                                           ▼
Mon 13:00  copy settings from notes         Tue 09:10  open a pull request
Mon 15:00  miss the log retention rule      Tue 09:15  CI runs plan
                  │                         Tue 09:20  reviewer approves
                  ▼                         Tue 09:25  CI runs apply
Mon 17:00  environment works                                  │
           settings differ from staging                       ▼
                  │                         Tue 09:40  environment ready
                  ▼                                    identical to staging
Wed        campaign test fails
           one service is blocked
```

The manual path fills a full workday. The copy misses the log rule and one
security group rule. The campaign test fails on Wednesday. The engineer
spends half a day on the wrong problem.

**With IaC:** the team keeps two directories in one repository:

```text
repo/
├── modules/
│   ├── server/        # shared server definition
│   └── database/      # shared database definition
└── envs/
    ├── staging/       # staging values
    └── campaign/      # new environment values
```

The engineer copies `envs/staging` to `envs/campaign` and changes three
values. CI runs plan. The reviewer approves the diff. CI runs apply. The
environment is ready in 40 minutes, and it matches staging by default.

The copy works because both environments call the same module. A fix to
`modules/server` reaches every environment on the next apply.

The second case is drift. At 23:00 on Friday, an engineer opens port 22 on
the production security group. The engineer plans to close it Monday.

```text
WITH IaC                                WITHOUT IaC
════════                                ═══════════
Mon 09:00  plan shows + port 22         Mon 09:00  nobody checks
                  │                                       │
                  ▼                                       ▼
           team closes it in 5 min                 port 22 stays open
                  │                                       │
                  ▼                                       ▼
           audit shows a clean week                scan finds an open
                                                   port in week 3
```

The rule: the file is the source of truth. If reality and the file
disagree, fix one of them on the same day.

---

day - 14

## Canary Release

### Definition:

**A canary release** puts a new version in front of a small part of the
traffic first. The team watches health signals on that part. The team
raises the share step by step. The team stops or rolls back at any step.

The name comes from coal mines. Workers carried a small bird into the
mine. The bird reacted to bad air first. The bird warned the workers
early. A canary release does the same job for software. A small cohort
finds the fault first.

Four parts make the release work:

1. **Traffic split.** A router sends a fixed share of requests to the
   new version. The share can be a percent, a region, a device type, or
   a user group.
2. **Health signals.** The team watches error rate, latency percentiles
   (p50, p95, p99), saturation, and crash reports. The team compares
   the new cohort against the old cohort.
3. **Stop rule.** The team defines the stop threshold before the deploy.
   One common rule: error rate above twice the baseline for five
   minutes means rollback starts automatically.
4. **Rollback path.** One action returns all traffic to the old version.
   The team tests this path before the release. An untested rollback
   often fails when the team needs it most.

```text
WITHOUT CANARY                 WITH CANARY RELEASE
all traffic at once            small share first
══════════════════════════     ══════════════════════════
┌────────────────────────┐     ┌────────────────────────┐
│ all users -> v2        │     │ 95% of users -> v1     │
│ v2 has a bug           │     │ 5% of users  -> v2     │
│ error rate hits 20%    │     │ watch error rate       │
│ for every user         │     │ watch latency p99      │
└───────────┬────────────┘     └───────────┬────────────┘
            ▼                                ▼
  users find the bug first       metrics find the bug first
  rollback after damage          rollback before damage
```

The traffic share grows in stages:

```text
v1 100%
   │
   ▼
v1 99% / v2 1% ──▶ v1 90% / v2 10% ──▶ v1 50% / v2 50% ──▶ v2 100%
        │                  │                    │
        └──── any stage fails ───────────────────┘
                              ▼
                    rollback to v1, stop here
```

A canary release differs from two neighbouring practices:

- **Blue-green deployment** flips all traffic to the new environment in
  one switch. Rollback is instant. But the new version meets full
  production load with no warning stage. A canary release gives the
  warning. It runs two versions side by side during the rollout.
- **A/B test** measures user behaviour for a product hypothesis. A
  canary release measures technical health. Both practices split
  traffic. The goal and the decision rule differ: an A/B test keeps the
  variant users prefer, a canary release stops when the error rate
  rises.

Three limits matter:

- **A small cohort hides rare faults.** A bug that strikes one request
  in ten thousand may never appear in a 1% cohort. Each stage must run
  long enough to collect real samples.
- **Code rolls back. Data does not.** A database migration runs
  forward. A code rollback cannot undo a changed schema. The safe
  pattern is expand and contract: add the new column, backfill it,
  switch reads, then drop the old column in a later release.
- **The cohort must resemble real traffic.** One region or one device
  type can miss the fault. A representative split finds faults a
  corner-case split misses.

### Example:

A payments team ships v2 of a checkout service. The change rewrites the
currency conversion. In a previous release, a currency bug reached all
users. Support handled failed checkouts for six hours.

This time the team uses a canary release. The router sends traffic by
percent. The stop rule is automatic: error rate above twice the
baseline for five minutes triggers rollback with no human approval.

```text
┌──────────────────────────────┐
│ deploy v2 to the fleet       │
│ route 1% traffic to v2       │
└──────────────┬───────────────┘
               ▼
┌──────────────────────────────┐
│ watch 30 minutes             │
│ error rate, p99 latency,     │
│ crash reports on 1% cohort   │
└──────────────┬───────────────┘
               ▼
┌──────────────────────────────┐
│ healthy?                     │
│ yes -> 10%, then 50%, 100%   │
│ no  -> stop and roll back    │
└──────────────────────────────┘
```

The stages run as planned:

- **Stage 1, 1% for 30 minutes.** Error rate matches v1. Latency p99
  sits 40 ms above baseline. The team continues.
- **Stage 2, 10% for one hour.** At minute 12, the v2 error rate
  climbs to three times the baseline. The automatic rollback fires.
  All traffic returns to v1 in under a minute.
- **Result.** Users in the 10% cohort saw failures for roughly twelve
  minutes. The other 90% saw nothing. Support received two reports
  instead of a six-hour incident.

The postmortem found the cause. The new conversion code returned a
null currency field for one payment method. The 10% stage caught it.
The team fixed the null case, retested with the same canary plan the
next week, and completed all four stages.

The rule is short: release small, watch real traffic, decide with
numbers, roll back fast.

---

day - 15

## Log Compaction

### Definition:

**Log compaction** is a Kafka retention rule. The rule groups records by
key. The rule keeps only the newest value for each key. The rule drops
older values with the same key. Time does not decide the drop. The key
decides the drop.

Standard retention works by age. Kafka deletes every record older than
the retention time. The log shrinks. The newest state also leaves. A new
consumer starts from an empty log.

Compaction works by key. Kafka keeps the last record for every key.
Kafka drops earlier records with the same key. A new consumer replays
the last record per key only. The consumer rebuilds the current state.
The log keeps current state. The log does not keep history.

```text
RETENTION BY AGE (DELETE POLICY)
════════════════════════════════
topic holds offsets 1000 to 1999
7 days pass
   │
   ▼
Kafka deletes all 1000 records
newest state leaves with them
new consumer starts from empty

RETENTION BY KEY (LOG COMPACTION)
═════════════════════════════════
topic holds offsets 1000 to 1999
key "user-42" appears at offset 1000 and 1800
   │
   ▼
Kafka drops offset 1000, keeps offset 1800
newest state stays in the log
new consumer replays 1 record per key
```

Three parts make compaction work:

1. **Key.** The producer sets a key on each record. Compaction groups
   records by that key. Records with a null key get no grouping. Kafka
   keeps records with null keys. The key must name the entity. Examples:
   user ID, order ID, device ID.
2. **Cleaner.** A background thread does the work. Kafka calls the thread
   the log cleaner. One cleaner thread runs per broker by default. The
   cleaner scans closed segments only. The cleaner never touches the
   active segment. The active segment still receives appends.
3. **Tombstone.** The producer sends a key with a null value. The record
   means "delete this key". Kafka keeps the tombstone for a short time.
   The cleaner then drops the tombstone. Consumers must read the
   tombstone before the drop. A slow consumer can miss the delete. The
   slow consumer then keeps stale state.

```text
producer appends record
       │
       ▼
┌────────────────────┐
│ active segment     │  cleaner never touches this
└─────────┬──────────┘
          │ segment rolls by size or by time
          ▼
┌────────────────────┐
│ closed segments    │  cleaner scans these segments
└─────────┬──────────┘
          ▼
cleaner builds a map: key -> newest offset
          │
          ▼
cleaner rewrites segments, drops old values
          │
          ▼
┌────────────────────┐
│ cleaned segments   │  last value per key stays
└────────────────────┘
```

The cleaner starts only after three gates open:

- **Segment closed.** Records enter a closed segment only after a roll.
  A roll happens at `segment.bytes` or at `segment.ms`. Defaults: 1 GiB
  (1073741824 bytes) or 7 days (604800000 ms). A quiet topic may keep the
  active segment open for days. Old values then stay for days.
- **Enough dirty data.** Kafka calls new records dirty records. The dirty
  ratio compares dirty bytes to all compactable bytes. Cleaning starts
  when the ratio passes `min.cleanable.dirty.ratio`. The default is 0.5.
  The cleaner picks the partition with the highest dirty ratio first.
- **Old enough.** `min.compaction.lag.ms` sets a minimum age. The cleaner
  ignores records younger than this age. The default is 0. Teams set this
  value when consumers need time to read every record first.

One setting adds a deadline. `max.compaction.lag.ms` bounds the wait for
cleaning. The partition becomes a cleaning candidate after this time. The
dirty ratio no longer matters. The default sets no deadline. Compacted
topics also roll the active segment earlier. The roll time is the smaller
value of `segment.ms` and `max.compaction.lag.ms`.

Four guarantees and limits define the rule:

- A consumer at the head of the log sees every record in order.
  Compaction drops only old records. Fast consumers lose nothing.
- Offsets keep gaps after cleaning. Consumers must accept missing offsets.
  Never assume consecutive offsets.
- A tombstone lives only for `delete.retention.ms`. The default is 1 day
  (86400000 ms). A consumer must finish a full replay inside this window.
  The replay starts at offset 0 after a long offline period. The delete
  can vanish before the replay reaches the end.
- Compaction removes history. Audit logs and event replay need history.
  Use age retention for history topics. Use compaction for state topics.
  Split one stream across two topics when you need both state and
  history.

The topic needs one setting to start:

```properties
cleanup.policy=compact
min.cleanable.dirty.ratio=0.5
delete.retention.ms=86400000
min.compaction.lag.ms=3600000
```

### Example:

A profile service stores user profiles in one Kafka topic. The key is
the user ID. The value is the profile record. User 42 changes the name
three times on Monday. User 99 deletes the account on Monday.

```text
offset 1042  key=user-42  value=name "Sari"
offset 1187  key=user-42  value=name "Sari Putri"
offset 1301  key=user-42  value=name "S. Maharani"
offset 1302  key=user-99  value=null  (tombstone)
```

The service restarts on Tuesday. A new consumer instance must rebuild
profile state. The two retention rules give two very different replays.

```text
WITH AGE RETENTION (7 DAYS)
═══════════════════════════
replay reads offset 1042, 1187, 1301, 1302
consumer applies version 1, then 2, then 3
final state correct, replay reads everything
topic keeps every update for 7 days

WITH LOG COMPACTION
═══════════════════
cleaner drops offsets 1042 and 1187
replay reads offset 1301 and 1302 only
consumer applies the last value per key
final state correct, replay reads 2 records
```

The size gap grows with updates. The service holds 2 million users.
Each user updates the profile four times per month. Age retention keeps
about 8 million records per month. Compaction keeps about 2 million
records, one per user. The numbers come from the scenario. Real values
come from measurement.

```text
records kept for 2 million users, 4 updates each

age retention       8,000,000 records
compaction          2,000,000 records
                          │
                          ▼
        compaction size follows key count, not update count
```

The tombstone sets the deadline for slow consumers. The cleaner marks
the tombstone for deletion at cleaning time plus 1 day. A consumer with
an old snapshot must read the tombstone before that moment. A fresh
consumer needs no action. The absent key already means deleted.

```text
Mon 10:00  user 99 deletes account, tombstone at offset 1302
Mon 12:00  cleaner keeps tombstone, marks delete time +24h
Tue 09:00  fresh consumer replays, state has no user 99
Tue 12:00  cleaner drops the tombstone
Wed 09:00  stale consumer replays from Monday snapshot
           tombstone is gone, user 99 stays in state
                      │
                      ▼
           wrong state, delete lost without a warning
```

The team keeps two topics for the profile stream. The `profiles-state`
topic uses compaction. Consumers rebuild current profiles from it. The
`profiles-events` topic uses age retention for 90 days. Audits replay
the full history from it. State stays small. History stays complete.

The rule is short. Compact by key when consumers need current state.
Retain by time when consumers need full history. Split the topics when
you need both.

---

day - 16

## Feature Store

### Definition:

**Feature Store** is a central system for machine learning features.
A feature is one input value that a model reads for one entity.
Examples: `days_since_last_purchase` for one user.
`transactions_last_hour` for one card.
`account_age_days` for one customer.

Teams without a store write each feature twice.
One training job computes the feature for training.
One serving service computes the same feature for serving.
The two jobs use different code.
The two jobs read data at different times.
The values drift apart over weeks.
The model trains on value A.
The model serves on value B.
Offline quality looks good.
Live quality drops.
Engineers call the gap **training-serving skew**.

```text
WITHOUT A FEATURE STORE
═══════════════════════
training job (batch SQL, UTC calendar days)
  computes sessions_7d
        │
serving code (stream, user time zone, drops late events)
  computes sessions_7d
        │
        ▼
same feature name, two different values
model trains on A, model serves on B
        │
        ▼
training-serving skew, live quality drops

WITH A FEATURE STORE
════════════════════
one definition: sessions_7d = events in last 7 days
        │
        ├── offline store: full history, for training
        └── online store: latest value, for serving
        │
        ▼
training and serving read the same definition
```

The store fixes the split with one definition.
One FeatureView declares each feature.
The definition names the source data.
The definition names the aggregation logic.
The definition names the entity key.
The store computes training values from history.
The store computes serving values from live events.
Both paths read the same definition.
One code path produces both values.

Three parts carry the work:

1. **Offline store.** The store keeps full history per entity.
   A warehouse or a lakehouse holds the history.
   Training jobs read history in large scans.
   Batch scoring reads history too.
   Throughput matters here.
   Response time matters less.
2. **Online store.** The store keeps the latest value per entity key.
   A key-value store holds the latest values.
   A live request reads one key at a time.
   The read must finish inside the request budget.
   Latency matters here.
   Full history matters less.
3. **Registry.** The registry catalogs names, owners, and versions.
   The registry records lineage per feature.
   Teams find existing features in the registry.
   Teams reuse a feature instead of rebuilding one.

History creates one more trap.
A training row joins a label with feature values.
Each label has a timestamp.
Example: a purchase label carries the basket-open time.
The correct row uses feature values from that moment.
A naive join uses the newest values in the table.
The newest values include events after the label time.
The model learns from future data.
Engineers call this trap **label leakage**.

The store solves the trap with a **point-in-time join**.
Teams also call the join an as-of join.
The store gives the join the entity keys and the label times.
The join picks, per label, the latest feature value
at or before the label time.

```text
POINT-IN-TIME (AS-OF) JOIN
══════════════════════════
events: 09:00 ── 10:00 ── 11:00 ── 12:00 ── 13:00
                                     ▲        ▲
                                label time   later event
                                     │
as-of join: latest event at/before label = 11:00 value
                                     │
naive join: newest event overall     = 13:00 value
                                     │
                                     ▼
                          naive row carries future data
```

The online store needs no join.
The online store serves only the present moment.
The latest value is the correct value at serving time.

Four causes repeat in most skew incidents:

- **Two code paths.** Training uses SQL.
  Serving uses streaming code.
  Small choices differ: time zones, late events, null handling.
- **Different defaults.** Training fills a missing value with 365.
  Serving fills the same gap with -1.
  The model reads numbers it never trained on.
- **Freshness gap.** The offline job runs once per week.
  The online pipeline updates per event.
  Training values and serving values have different ages.
- **Time travel.** Training reads values from after the label time.
  Offline scores rise.
  Live scores fall.

The store has costs.
Streaming computation for the online store costs more
than a weekly batch job.
The online store is only as fresh as the pipeline that writes to it.
A stale pipeline serves stale values with full confidence.
Teams set a TTL per feature.
The store drops values older than the TTL.
The model then reads a missing value.
Teams must define missing-value handling for that case.

The store also has a hard limit.
The store keeps training and serving consistent.
The store does not stop the world from changing.
Data drift still degrades a trained model over time.
Bad features still hurt quality.
A store fixes consistency.
A store does not fix modeling.

Teams build stores with frameworks such as Feast.
Vendors sell managed stores inside cloud ML platforms.
The architecture stays the same.
Product names change.

### Example:

An online shop predicts purchases.
The model runs at basket-open time.
The question: will this visitor buy today?
The label records the answer later. Buy, or no buy.
One feature feeds the model: `pages_this_session`.
The feature counts page views in the current session.

```text
SESSION TIMELINE (ONE VISITOR)
══════════════════════════════
09:00  home page          pages = 1
09:04  search results     pages = 2
09:07  product page       pages = 3
09:11  reviews page       pages = 4
09:14  BASKET OPENS       pages = 4   <-- label time
09:16  checkout starts    pages = 5
09:18  payment page       pages = 6
09:19  confirmation page  pages = 7   buyers only
```

Without point-in-time correctness, training lies.
The training job reads the finished session.
The job pairs label "buy" with `pages_this_session = 7`.
Every buyer reaches payment and confirmation pages.
No non-buyer reaches those pages.
The feature alone almost reveals the label.
The offline score reads 0.97 in this scenario.
The number looks excellent.
The number means nothing live.

Live serving tells the truth.
The model runs at basket open.
At that moment `pages_this_session` equals 4.
Buyers and non-buyers both show about 4 pages.
The fake signal disappears.
The live score reads 0.71 in this scenario.
The feature still helps the model.
The feature no longer leaks the answer.

With a feature store, both rows read 4.
The offline store keeps every count snapshot
with its event timestamp.
The as-of join reads the snapshot at 09:14.
The training row pairs label "buy" with value 4.
The online store holds the latest count per session.
The serving read at 09:14 returns value 4.
Training and serving agree.

```text
┌──────────────────────────────────┐
│ FeatureView definition (once)    │
│ pages_this_session = page count  │
└────────────────┬─────────────────┘
                 │
         ┌───────┴────────┐
         ▼                ▼
┌──────────────┐   ┌──────────────┐
│   OFFLINE    │   │    ONLINE    │
│   history    │   │    latest    │
└──────┬───────┘   └──────┬───────┘
       │                  │
       ▼                  ▼
as-of join at 09:14    read at 09:14
       │                  │
       ▼                  ▼
training row: pages = 4  live row: pages = 4
```

The team also gains reuse.
The churn model reuses `pages_this_session`
from the same definition.
The fraud model reuses `account_age_days`.
One computation feeds three models.
One fix to the definition fixes all three models.

Freshness stays honest.
The online pipeline updates the count per page view.
Lag stays at seconds, not days.
The offline history keeps the same snapshots.
Each snapshot carries its event timestamp.
The as-of join stays possible for every past label.

The rule is short.
Define the feature once.
Compute training history and serving values
from that one definition.
Join training rows as of the label time.

---

day - 17

## Branch by Abstraction

### Definition:
**Branch by Abstraction** replaces a large code branch with a small abstraction layer. You add the abstraction. You move callers to use it. You swap implementations behind it. You remove the old code. The trunk stays mergeable the whole time.

It solves the long-lived branch problem. A feature branch that lives for weeks diverges from main. Merge conflicts grow. Tests rot. Release blocks. Branch by abstraction keeps all work on main. The switch happens at runtime, not at merge time.

The steps are strict and small:

1. **Create the abstraction.** Wrap the old code with an interface. The interface name covers both old and new behavior. All current callers go through it.
2. **Add the new implementation.** Write the new code as a second implementation of the same interface. Keep the old one as default. Both implementations live in main.
3. **Migrate callers.** Move one caller at a time to the new path. Each move is a small merge. A feature flag can control the choice. Tests cover both paths.
4. **Remove the old path.** Delete the old implementation and the flag. The abstraction may stay or go. Main never held a long branch.

```text
WITH LONG-LIVED BRANCH             WITH BRANCH BY ABSTRACTION
a weeks-long merge risk            small safe steps on main
═══════════════════════            ════════════════════════════════
┌───────────────────┐              ┌──────────────────────────────┐
│ main    ──────────│─ ─ ─ ─ ─     │ main                         │
│        ╱          │              │  ┌─────────────┐             │
│ branch ╲ payment  │ old+new mix  │  │ abstraction │──▶ old impl  │
│         ╲  v2     │ = conflict   │  └─────────────┘──▶ new impl  │
│          ────────▶│ merge late   │         │      (flag selects) │
└───────────────────┘              │         ▼                     │
       │                           │   migrate caller 1            │
       ▼                           │   migrate caller 2            │
 big merge, many conflicts         │   delete old impl             │
 tests break together              └──────────────────────────────┘
```

Why it works: the abstraction decouples the caller from the change. The flag decouples deploy from release. Complexity moves from git history into code, where tests can catch it. The cost is one extra interface and temporary duplication. The gain is continuous integration. Teams can ship other work while the migration runs.

Three rules keep it safe:

- Keep the abstraction thin. One method, not a framework.
- Keep both implementations passing the same contract tests. If the contract lacks tests, write them first.
- Remove the old path quickly. A flag left for months becomes Feature Flag Debt (see day entry for Feature Flag Debt).

Relation to other patterns: Strangler Fig Pattern replaces a whole system at the edge. Branch by Abstraction replaces a component inside one codebase. Both use routing behind an interface.

### Example:
A monolith processes payments through class `OldPaymentProcessor`. You need to replace it with `NewPaymentProcessor` that supports 3D Secure 2. The team has 12 services that call the processor. A branch for 3 weeks would block all payment fixes.

You apply the pattern in one week:

Day 1: create `PaymentProcessor` interface with method `charge()`. Make `OldPaymentProcessor` implement it. Change all 12 call sites to depend on the interface. Merge. No behavior changes.

```text
Day 1 — Introduce abstraction
┌──────────────┐      ┌────────────────────┐
│ checkout API │─────▶│ PaymentProcessor   │  interface
└──────────────┘      └─────────┬──────────┘
                                │
                                ▼
                      ┌────────────────────┐
                      │ OldPaymentProcessor│  only impl
                      └────────────────────┘
```

Day 2-3: add `NewPaymentProcessor` that implements the same interface. Add flag `use_new_payment`. Wire the factory: if flag is on, return new. Else return old. Deploy. Flag off in prod. Contract tests run both impls.

Day 4: migrate callers with flag on in staging. Test one flow at a time. Checkout → new. Refund → old, then new. Each step is a 20-line PR.

Day 5: flag on for 5% of prod traffic. Metrics compare success rate. No diff in error rate. Increase to 100%. Delete `OldPaymentProcessor` and the flag. Remove the interface if only one impl remains, or keep it for future payment methods.

```text
Day 2-5 — Parallel impls with flag
┌──────────────┐      ┌────────────────────┐      ┌──────────────────┐
│ checkout API │─────▶│ factory            │──┬──▶│ Old impl         │
└──────────────┘      │ if flag on → new   │  │   └──────────────────┘
                      │ else → old         │  └──▶│ New impl         │
                      └────────────────────┘      └──────────────────┘
                               │
                      contract tests assert same output
                      for same input on both impls

Day 5 — Cleanup
┌──────────────┐      ┌────────────────────┐
│ checkout API │─────▶│ NewPaymentProcessor│  single path
└──────────────┘      └────────────────────┘
         flag removed, old code deleted, trunk always green
```

Result: main stayed deployable every day. No merge conflict with other teams. Rollback was a flag flip, not a code revert.

---

day - 18

## Tail-Based Sampling

### Definition:
**Tail-based sampling** decides whether to keep a trace *after* the request finishes. The collector sees the full trace. It reads latency, error code, and span tags. It then keeps or drops the trace. The decision uses the tail of the request. The tail holds the truth.

This differs from head-based sampling. Head sampling decides at the start of the request. The head has no error data yet. The head drops most traces to save cost. A rare error may never enter storage.

Tail sampling flips the choice. Keep a small percent of normal traces. Keep all traces that show error, high latency, or rare paths. You pay to store fewer traces. You still catch the faults that matter.

Three parts carry the work:

1. **Collector.** The collector buffers spans for one trace. A trace ID groups spans from many services. The buffer waits for all spans to arrive. The wait window is short. A common value is 5 to 30 seconds.
2. **Policy chain.** Each policy reads one signal. Latency over p99. HTTP status >= 500. A span tag `checkout.failed = true`. The chain keeps the trace when any policy matches. The chain drops the trace when no policy matches. Order matters. A status policy runs before a probabilistic one.
3. **Release.** The collector writes kept traces to storage. Dropped traces leave memory. No extra copy exists. Buffer memory grows with traffic and wait time. A collector that waits too long uses too much RAM.

```text
HEAD vs. TAIL DECISION POINT
═══════════════════════════════

HEAD-BASED (decision at start, no error yet)
┌──────────┐    ┌──────────┐    ┌──────────┐
│ request  │───▶│ sample?  │───▶│ run      │
│ starts   │    │ roll 5%  │    │          │
└──────────┘    └────┬─────┘    └────┬─────┘
                     │               │
                95% dropped   trace may hold error
                here          but storage never sees it

TAIL-BASED (decision at end, full trace known)
┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│ request  │───▶│ run      │───▶│ buffer   │───▶│ policy:  │
│ starts   │    │ all spans│    │ trace ID │    │ error?   │
└──────────┘    └──────────┘    └──────────┘    │ slow?    │
                                                └────┬─────┘
                                                     │
                                              error ──▶ keep 100%
                                              p99  ──▶ keep 100%
                                              normal──▶ keep 1%
```

Why it works: errors are rare. Normal traces are many. A fixed 1% head sample keeps 1 error in 100. A tail rule keeps 100 errors in 100. The storage cost stays similar. The signal density for debugging rises by two orders of magnitude.

The trade-off is cost in the collection tier:

- **Memory.** The collector holds all spans for every trace until the wait timer fires. Burst traffic fills memory fast. Size the pool for peak, not average.
- **Network.** Every service sends every span to the collector. Head sampling sends only 5%. Tail sampling sends 100%. The bill moves from storage to network and compute in the collector tier.
- **Wait for late spans.** A span that arrives after the decision leaves no trace. Set `decision_wait` long enough for the slowest service. Set it short enough to keep memory low. A common start is 10s for web, 30s for async jobs.
- **Single decision point.** The tail collector must see all spans for one trace. A collector behind a simple round-robin load balancer may split one trace across two nodes. Both nodes drop it. Use consistent hashing on trace ID, or a two-tier collector: gateway fans in, processor decides per trace ID.

```text
COLLECTOR TIERS WITH HASHED ROUTING

  svc A ─┬─▶┌──────────┐
         │  │ gateway  │  receives all spans
  svc B ─┼─▶│ (stateless)  hashes by trace ID
         │  └────┬─────┘
  svc C ─┘       │
                 ▼
         ┌───────────────┐
         │ processor     │  buffer 10s, one trace ID lives here
         │ policy chain  │  error → keep, slow → keep, else 1%
         └───────┬───────┘
                 │
            keep ▼
         ┌───────────────┐
         │ storage       │  Jaeger / Tempo / vendor
         └───────────────┘
```

Relation to other patterns: Trace Sampling covers head and tail together. Tail sampling complements Structured Logging and Correlation ID. A kept trace shows every service in the path. A dropped trace falls back to logs and metrics.

### Example:
A checkout API receives 10,000 requests per minute. Error rate is 0.5%. p99 latency is 800 ms. Normal latency is 120 ms. The team stores traces in Tempo. A full day of all traces costs $1,000. Budget allows $100 per day.

Without tail sampling, the team uses 10% head sampling. Storage costs $100. But the kept set holds only 5 errors per minute. An error that hits one payment method once per hour appears once, or never. Debugging needs ten deploys to catch it.

The team switches to tail sampling. Two policies run in the collector:

- Policy 1: status = ERROR or span tag `payment.failed`. Keep 100%.
- Policy 2: duration > 700 ms. Keep 100%.
- Policy 3: probabilistic 1% for the rest.

```text
10,000 req/min

  ├── 50 errors/min      ──▶ policy 1 → keep 50
  ├── 100 slow/min       ──▶ policy 2 → keep 100
  └── 9,850 normal/min   ──▶ policy 3 → keep 98 (1%)

kept = 248 traces/min  (2.48% of traffic)
cost ≈ $100/day, same as 10% head
errors kept = 100%, vs. 10% before
```

One incident proves the value. At 14:03 a new fraud check adds 600 ms. Latency crosses policy 2. Every slow trace enters storage. The team opens a trace for order `ord-9f3a`. The trace shows `fraud.check` span at 612 ms. The fix is a cache. Before tail sampling, the trace would have been dropped at the head 90% of the time.

The collector config is small:

```yaml
policies:
  - name: errors
    type: status_code
    status_code: ERROR
  - name: slow
    type: latency
    threshold_ms: 700
  - name: baseline
    type: probabilistic
    sampling_rate: 0.01
decision_wait: 10s
```

The rule is short. Send all spans to the tail collector. Keep every trace that shows pain. Keep a small share of the rest. Debug from signal, not from noise.

---

day - 21

## Work Stealing

### Definition:
**Work stealing** is a scheduling method for parallel work.
Each worker owns one deque.
A deque accepts and removes items at both ends.
The owner removes items from the head end.
An idle worker removes items from the tail end.
The idle worker acts as a thief.
The thief takes tasks from a busy worker.

```text
ONE WORKER DEQUE
+------------------------------------------------------------+
| tail (steal end)                head (owner pop end)       |
| C1 -- C2 -- C3 -- ... -- C15 -- C16                        |
+------------------------------------------------------------+
      ^                                      ^
      | thief takes oldest tasks             | owner takes newest task
      +-- steal about half of the tasks -----+
```

A fixed partition creates idle workers.
Each worker owns a fixed range of tasks.
One range can contain heavy tasks.
Other ranges can contain light tasks.
Light workers finish early.
Heavy workers run alone at the end.
The machine wastes capacity during the tail.

```text
NAIVE: FIXED PARTITION
worker   assigned tasks      busy time    result
W1       C1 - C4             4 s          done, then idle ..................
W2       C5 - C8             4 s          done, then idle ..................
W3       C9 - C12            16 s         done, then idle ..........
W4       C13 - C16           48 s         still runs ======================>
makespan = 48 s, and no task can move to an idle worker

WITH WORK STEALING
worker   work over time
W1       C16, then C15 is stolen away at 12 s, then idle
W2       C1 - C8, then steals C13, runs until 20 s
W3       C9 - C12, then idle from 16 s
W4       C14, then steals C15, runs until 24 s
makespan = 24 s, and idle workers take queued tasks
```

Three rules make the deque work:

1. **The owner pops from the head.**
   The head holds the newest task.
   The newest task sits in cache.
   The newest task often relates to the work the owner just ran.
   The owner continues with good cache locality.
2. **The thief steals from the tail.**
   The tail holds the oldest tasks.
   The oldest tasks are usually large and independent.
   The owner has not touched the tail tasks for a long time.
   The thief causes little cache damage to the owner.
3. **The thief takes about half of the tasks.**
   One stolen task makes many trips for little gain.
   Half a deque amortizes the lock and the cache cost.
   Half also leaves work for the owner.
   The owner and the thief start useful work at once.

The idle worker loop is short:

1. The worker runs tasks from its own deque.
2. The worker finds an empty deque.
3. The worker picks a victim deque at random.
4. The worker locks the victim deque.
5. The worker steals about half of the tasks from the tail.
6. The worker unlocks the deque and runs the stolen tasks.
7. The worker repeats the loop when the deque empties again.

Random victim choice matters.
All idle workers can wake at the same moment.
Choice without randomness sends every thief to worker one.
Random choice spreads the thieves across workers.
Contention falls and balance improves.

One race needs care.
The owner can pop the last task at the head.
A thief can steal the same task at the tail.
The deque lock allows only one winner.
The loser sees an empty deque and retries.
Each task runs exactly once.

The method has two costs:

- **Task migration.** A stolen task runs on a new core.
  Input data may sit in the other core cache.
  The thief pays a cold-cache cost.
  Steal about half, not one task, to limit the loss.
- **Grain size.** A chunk runs for a short time.
  Very large chunks block stealing.
  An idle worker steals nothing and waits.
  Very small chunks make overhead dominate.
  Lock time and cache loss exceed the useful work.
  Split work into chunks that run much longer than a steal.
  Keep chunks much shorter than the total job.

Work stealing differs from fork-join.
Fork-join creates and splits tasks.
Work stealing moves tasks between workers.
Many runtimes combine both ideas.
Java `ForkJoinPool` workers pop from the own deque.
Idle Java workers steal from the tail of other deques.
The Go scheduler gives each logical processor a local run queue.
An idle logical processor steals runnable goroutines from another queue.
Rust `rayon` also uses work stealing for parallel iterators.

### Example:
A video service builds one preview from 16 thumbnail chunks.
Chunk labels run from C1 to C16.
Chunks C1 to C8 are light.
Each light chunk takes 1 second.
Chunks C9 to C12 take 4 seconds each.
Chunks C13 to C16 are heavy.
Each heavy chunk takes 12 seconds.
Total work equals 72 worker-seconds.
Four workers run the job.

A fixed partition assigns four chunks to each worker.
Worker one takes C1 to C4 and finishes in 4 seconds.
Worker two takes C5 to C8 and finishes in 4 seconds.
Worker three takes C9 to C12 and finishes in 16 seconds.
Worker four takes C13 to C16 and finishes in 48 seconds.
Three workers idle while worker four runs alone.

The stealing scheduler starts from one deque.
Worker one creates all 16 chunks.
Worker one deque holds C1 at the tail and C16 at the head.
Workers two, three, and four start with empty deques.
Idle workers steal at the start of the job.
The order of the first steals can vary.
One possible order follows:

1. Worker two steals the oldest half, C1 to C8.
2. Worker three steals the oldest half of the rest, C9 to C12.
3. Worker four steals the oldest half of the rest, C13 and C14.
4. Worker one keeps C15 and C16.
5. Worker one pops C16 from the head and runs it.
6. Worker four pops C14 from the head and runs it.

```text
START (t = 0 s), QUEUE SNAPSHOT AFTER THE FIRST STEALS
W1 deque:  C15 (kept)          C16 running (popped from head)
W2 deque:  C1 - C8 light       (runs 0 - 8 s)
W3 deque:  C9 - C12 medium     (runs 0 - 16 s)
W4 deque:  C13 (queued tail)   C14 running (popped from head)
           ^ steal end                   ^ pop end
```

Worker two finishes the light chunks at 8 seconds.
Worker four still runs C14.
Worker four deque holds only C13.
Worker two steals C13 from the tail.
Worker two runs C13 from 8 seconds to 20 seconds.

Worker one finishes C16 at 12 seconds.
Worker four finishes C14 at 12 seconds.
Worker one deque holds only C15.
Worker four becomes idle at the same moment.
Worker four steals C15 in this trace.
Worker four runs C15 from 12 seconds to 24 seconds.
The deque lock lets only one side take C15.
Worker one finds an empty deque and waits.

Worker three finishes at 16 seconds.
No queued task remains.
Chunks C13 and C15 are already running.
Worker three waits until the job ends.
The last chunk ends at 24 seconds.

```text
SCHEDULE (one character = 0.5 seconds, # = busy, . = idle)
     0                8                16               24 s
W1 |########################........................|
W2 |########################################........|
W3 |################################................|
W4 |################################################|
```

Work stealing does not reduce total work.
Total work stays at 72 worker-seconds.
Stealing moves queued work to idle workers.
Makespan falls from 48 seconds to 24 seconds.
The gain comes from the end of the job.
Idle workers remove the long tail.

---

day - 22

## Sliding Window

### Definition:

**Sliding Window** keeps one contiguous segment of an array or a string
alive at a time. Two pointers mark the segment. `left` marks the start.
`right` marks the end. The code adds an element at the right edge. The
code removes an element at the left edge. The code keeps one running
state for the whole segment. The state is usually a sum or a frequency
table.

The naive method checks every segment. A segment is a subarray or a
substring. It recomputes the state for each segment from zero. One
segment of length `k` costs `O(k)`. All segments cost `O(n * k)`.
Many variants cost `O(n^2)`.

Sliding Window does each step once. The first window covers `k`
elements. Each next window drops one element and adds one element.
The update costs `O(1)`. All windows cost `O(n)`. Each element enters
once. Each element leaves once. The two pointers never move backward.

```text
NAIVE — recompute every window        SLIDING WINDOW — update one edge
n = 6, k = 3                          n = 6, k = 3 (fixed size)
═══════════════════                   ════════════════════════════════
┌─────────────────────────┐           ┌─────────────────────────────┐
│ [2][4][5] sum = 11      │           │ [2][4][5] sum = 11          │
│  [4][5][1] sum = 10     │           │  drop 2, add 1: 11-2+1 = 10 │
│   [5][1][6] sum = 12    │           │  drop 4, add 6: 10-4+6 = 12 │
│    [1][6][3] sum = 10   │           │  drop 5, add 3: 12-5+3 = 10 │
│ recompute: 4 x 3 read   │           │ 4 windows, 6 reads total    │
└─────────────────────────┘           └─────────────────────────────┘
      O(n * k)                              O(n)
```

The pattern has two shapes.

**Fixed-size window.** The length `k` stays constant. Build the first
window. Slide it one step at a time. Use this shape for questions like
"maximum sum of any subarray of length k".

**Variable-size window.** The length changes. Grow the window with
`right`. Shrink the window with `left` while the window breaks a rule.
Use this shape for questions like "longest substring with at most k
distinct characters" or "smallest subarray with sum at least S".

```text
FIXED WINDOW (k = 3)                  VARIABLE WINDOW (at most 2 distinct)
════════════════════                  ════════════════════════════════
array: 2 4 5 1 6 3                    text:  a b a c a b
       [2 4 5] sum 11                       [a b a]   ok, 2 distinct
        [4 5 1] sum 10                     [a b a c] invalid, 3 distinct
         [5 1 6] sum 12                    shrink left: [b a c] ok
          [1 6 3] sum 10                   grow right again...
answer: max = 12                        answer: longest valid length
length never changes                    length grows and shrinks
```

```text
NAIVE (nested loop)                   SLIDING WINDOW (one pass)
═══════════════════                   ═══════════════════════════
for left in range(n):                 right = 0
  for right in range(left, n):        for right in range(n):
    check segment                 -->   add a[right] to the state
    O(n^2) total                          while state breaks rule:
                                            remove a[left]; left += 1
                                          O(n) total: each index moves
                                          forward at most n times
```

The method works only under one condition. Enlarging the window must
not make a valid segment invalid in the wrong direction. The formal
name is monotonicity. If the condition grows with `right`, the code
can shrink from `left` until the condition holds again. `left` never
needs to move backward, so the total cost stays linear.

Two cases break the method:

- **Negative numbers.** A sum can fall when the window grows. The
  shrink loop then misses the answer. Use prefix sums with a data
  structure such as a deque or a sorted set instead.
- **Non-contiguous answers.** The method only sees contiguous segments.
  A scattered set of elements needs a different tool.

The neighbor patterns look similar but differ in one point:

- **Two pointers (opposite ends).** `left` and `right` move toward
  each other or away from each other. The window is not a segment
  that slides.
- **Prefix sum.** The code answers any segment sum in `O(1)` from a
  precomputed table. Sliding Window needs only `O(1)` extra space
  and works on a stream.

### Example:

A shop tracks revenue per day for 30 days. The team asks one question.
Which 7-day span earned the most money? Each value is one day revenue
in thousands of rupiah.

```text
day:     1   2   3   4   5   6   7   8   9  10  11  12  13  14
value: 120  85 150  90 240 110 130  95 160 140  75 180 105 125
```

**Naive path.** The team checks all 24 spans of length 7. Each check
sums 7 values. Total reads: 168. The best span is days 15 to 21, sum
1180, only after all checks finish.

**Sliding Window path.** The code builds the first window, days 1 to 7.
Sum = 120+85+150+90+240+110+130 = 925. Then the code slides:

```text
window        drop day out   add day in   new sum   best so far
days 1-7      -              -            925       925
days 2-8      120 (day 1)    95 (day 8)   900
...
days 9-15     110 (day 8)   150 (day 15)  1090
days 10-16    95  (day 9)   175 (day 16)  1170
days 11-17    160 (day 10)  200 (day 17)  1210  <-- new best
days 15-21    ...            ...          1180
```

Each slide reads only two values to update. Total reads: 30, not 168.
The answer is days 11 to 17 with sum 1210.

```text
NAIVE (all 24 windows)               SLIDING WINDOW (one pass)
═══════════════════════              ════════════════════════════
┌─────────────────────────┐          ┌──────────────────────────────┐
│ for each start (24):    │          │ build days 1-7: sum = 925    │
│   sum 7 values each     │          │ drop day 1, add day 8        │
│ total reads = 168       │          │ ... one update per slide     │
│ best = days 15-21: 1180  │          │ best = days 11-17: 1210      │
└─────────────────────────┘          └──────────────────────────────┘
 O(n * k) = O(210) worst               O(n) = O(30), 1 sum kept
```

The same shape solves the variable case. A log service keeps the
shortest time span that contains at least 100 error events. The code
grows `right` over the event list. It counts errors in the window.
While the count reaches 100, it records the span length, then moves
`left` forward and drops one event. `left` only moves forward, so the
scan stays linear even with 1 million events.

The rule is short. Keep one segment. Update two edges. Never recompute
the middle.

---

day - 23

## Zero-Copy Data Transfer

### Definition:

**Zero-copy** moves data from a source to a sink. No intermediate copy runs
in user space. The kernel moves the bytes. The application never holds the
bytes in its own buffer.

A classic file transfer uses two calls:

1. `read()` copies data from the page cache into a user-space buffer. The
   CPU performs this copy.
2. The application reads the buffer. A pure forwarder changes nothing. The
   copy cost is already paid.
3. `write()` copies data from the user buffer into a kernel socket buffer.
   The CPU performs this copy too.

Each call switches the CPU between user mode and kernel mode. One `read()`
and one `write()` pair costs four mode switches. The application also pays
CPU cycles and memory bandwidth for bytes it only forwards.

Zero does not mean zero movement. Zero means zero copies through user space.
The data still moves. The CPU just stops touching it.

```text
WITHOUT — read() + write()        WITH — sendfile()
══════════════════════════════    ══════════════════════════════
┌────────────────────────────┐    ┌────────────────────────────┐
│ 1 disk -> page cache (DMA) │    │ 1 disk -> page cache (DMA) │
│ 2 cache -> user buf (CPU)  │    │ 2 cache -> socket (DMA)    │
│    app touches each byte   │    │    kernel moves the bytes  │
│ 3 user buf -> socket (CPU) │    │    app never sees data     │
│    app touches bytes again │    │ => 2 DMA, 0 CPU copies     │
│ 4 socket -> NIC (DMA)      │    │ => 1 syscall, 2 mode sw.   │
└────────────────────────────┘    └────────────────────────────┘
4 copies, 2 on CPU                2 DMA transfers only
4 mode switches                   2 mode switches
```

The gain has three parts:

1. **No CPU copies.** DMA engines move the bytes. The CPU core stays free
   for other requests.
2. **Fewer mode switches.** One `sendfile()` call replaces the `read()` and
   `write()` pair.
3. **Less memory traffic.** Data crosses the memory bus fewer times. Cache
   pollution falls.

Systems use four mechanisms:

- `sendfile(2)` — the kernel copies from a file descriptor to a socket.
  Kafka, NGINX, and Netty use this call.
- `splice()` — the kernel moves data between two buffers. Pipe buffers link
  the two sides.
- `mmap()` — the kernel maps a file into the process address space. The
  application reads bytes in place. Page faults replace explicit copies.
- Scatter-gather I/O — one call moves many buffers. RDMA uses this shape on
  the network side.

Zero-copy has three hard limits:

- **No processing in user space.** The application cannot inspect or filter
  bytes it never touches. Compression must run before the transfer. Or the
  code returns to the `read()` and `write()` path.
- **Encryption breaks the path.** TLS encrypts bytes in user space in the
  classic path. Kernel TLS (kTLS) encrypts bytes in the kernel. kTLS keeps
  the zero-copy path alive. Without kTLS, the application encrypts first and
  pays the copies again.
- **Cold data still costs a disk read.** `sendfile()` reads from the page
  cache. A cold file misses the cache. Zero-copy removes copies. Zero-copy
  does not remove disk latency.

Zero-copy matters when copy cost rivals I/O cost. A fast NVMe disk or a
25 GbE NIC exposes the bottleneck. A slow disk hides it. Kafka brokers and
static file servers forward bytes at line rate. They hit the bottleneck
first.

### Example:

A reporting API serves a 500 MB `report.csv` file. The page cache holds the
file after the first request. 200 users download the file at the same time.

The first handler uses a Python loop. It reads 1 MiB chunks. It writes each
chunk to the socket. One download needs 500 rounds. The CPU copies every
byte twice.

The second handler calls `sendfile()` once. The kernel streams bytes from
the page cache to the socket. The handler returns at once. The CPU never
touches the file bytes.

```text
WITHOUT — read/write loop         WITH — one sendfile() call
══════════════════════════════    ══════════════════════════════
┌────────────────────────────┐    ┌────────────────────────────┐
│ handler opens the file     │    │ handler opens the file     │
│ loop: read 1 MiB chunk     │    │ handler calls sendfile()   │
│ loop: write to socket      │    │ kernel streams to socket   │
│ 500 rounds for one file    │    │ handler returns at once    │
└────────────────────────────┘    └────────────────────────────┘
CPU copies every byte twice       CPU copies nothing
100% CPU at 32 users              12% CPU at 200 users
```

Measurements in this setup:

```text
users    without CPU      with sendfile CPU
8        18%              2%
32       100%             5%
128      saturated        9%
200      saturated        12%
```

The without path saturates at 32 users. The CPU runs copies, not requests.
New downloads wait in queue. Latency climbs for every user.

The with path stays near 12% CPU at 200 users. Throughput follows the
network link. The handler code stays short.

The rule is short. If the application only forwards bytes, keep the bytes in
the kernel. Copy in user space only when the application changes the data.

---

day - 24

## Read Repair

### Definition:

**Read repair** fixes stale replicas during a read command. The coordinator reads one record from several replicas. The coordinator compares the version markers. The coordinator returns the newest version. The coordinator writes that newest version back to each stale replica. The read command performs the repair. No separate job scans the database for that record.

Replicas diverge for a simple reason. A write command reaches only some replicas. One replica can stay down during the write. A network split can block one replica. The write still succeeds. The write succeeds after a quorum of replicas confirms it. The replicas outside the quorum keep the old version.

Read repair needs a quorum read. The coordinator contacts R replicas. R is the read quorum size. The coordinator waits for R replies. Each reply carries a version marker. The marker can be a timestamp. The marker can be a version number. The coordinator selects the highest marker. That version is the newest version.

The coordinator then takes two actions. The coordinator returns the newest version to the client. The coordinator sends a repair write to each stale replica. Each stale replica stores the newest version. Later reads find matching versions on those replicas.

```text
WITHOUT READ REPAIR               WITH READ REPAIR
══════════════════════════════    ══════════════════════════════
┌────────────────────────────┐    ┌────────────────────────────┐
│ 1 write reaches 2 of 3     │    │ 1 write reaches 2 of 3     │
│   n3 stays down, keeps v1  │    │   n3 stays down, keeps v1  │
│ 2 read asks n3 only (R=1)  │    │ 2 read asks n2+n3 (R=2)    │
│   n3 returns v1 (old)      │    │   replies: v2 vs v1        │
│ 3 client sees old data     │    │ 3 coordinator returns v2   │
│   n3 never gets fixed      │    │ 4 coordinator repairs n3   │
│ => stale stays forever     │    │ => all replicas hold v2    │
└────────────────────────────┘    └────────────────────────────┘
```

```text
READ REPAIR FLOW (one record)
┌────────────────────────────────────────────┐
│ client sends read for key K                │
└──────────────────┬─────────────────────────┘
                   ▼
┌────────────────────────────────────────────┐
│ coordinator asks R replicas for K          │
│ R = 2, replies: n2=v2, n3=v1               │
└──────────────────┬─────────────────────────┘
                   ▼
┌────────────────────────────────────────────┐
│ compare markers, newest = v2               │
└──────────────────┬─────────────────────────┘
                   ▼
┌────────────────────────────────────────────┐
│ return v2 to client                        │
└──────────────────┬─────────────────────────┘
                   ▼
┌────────────────────────────────────────────┐
│ repair write: send v2 to n3                │
└────────────────────────────────────────────┘
```

Read repair moves cost to the read path. A read contacts R replicas, not one replica. The client waits for R replies. Each stale replica receives one extra write. The system pays this cost during the read. The system avoids a repair scan for hot records. Hot records become consistent through normal reads.

Two modes exist for the repair write. **Blocking** repair waits before the response returns. The coordinator sends the repair write first. The coordinator returns the newest version after the repair writes finish. A later quorum read cannot return an older version. **Background** repair returns the newest version at once. The coordinator sends the repair write after the response. The client waits less time. A fast next read can still reach a stale replica. The next read then repairs that replica again.

Cassandra uses blocking read repair as the default mode. Cassandra checks replica digests first. Matching digests prove equal versions. Different digests trigger a full data fetch and repair. The digest check avoids data transfer when replicas agree.

Read repair has one clear limit. The repair touches only the replicas in the read quorum. The repair touches only the record in the read command. Cold records keep stale copies for a long time. A separate anti-entropy job must scan all records. That job compares replica data in bulk. Read repair alone cannot guarantee full convergence.

The version marker creates one more risk. Last-write-wins trusts timestamps. A wrong clock can mark an old version as newest. The coordinator then returns the old version. The coordinator repairs good replicas with the old version. Correct clocks matter for timestamp based repair.

Read repair fits one pattern well. Reads happen often. Writes happen rarely. Hot records then become consistent through normal traffic. Rare reads leave stale copies in place for longer. Teams pair read repair with a periodic full repair job.

### Example:

A shop profile service stores user phone numbers. The service keeps three replicas for each record. The service uses N=3, W=2, and R=2. A write needs two confirmations. A read needs two replies.

At 10:00, a user changes a phone number. The old number is the version with the lower timestamp. The new number is the version with the higher timestamp. The write reaches replicas n1 and n2. Replica n3 restarts at the same moment. Replica n3 misses the write. The write returns success after two confirmations.

At 10:05, replica n3 finishes the restart. Replica n3 holds the old phone number. No read has touched the record yet. Replica n3 still holds stale data.

At 10:06, the user opens the profile page. The coordinator asks replicas n1 and n3 for the record. Replica n1 returns the new number. Replica n3 returns the old number. The coordinator compares timestamps. The coordinator selects the new number. The coordinator returns the new number to the user. The coordinator sends a repair write to replica n3. Replica n3 stores the new number.

```text
┌────────────────────────────────────────────┐
│ 10:00 user changes phone number            │
│ write reaches n1+n2, n3 is down            │
│ write succeeds with W=2 confirmations      │
└──────────────────┬─────────────────────────┘
                   ▼
┌────────────────────────────────────────────┐
│ 10:05 n3 restarts, holds old number (v1)   │
└──────────────────┬─────────────────────────┘
                   ▼
┌────────────────────────────────────────────┐
│ 10:06 read R=2 asks n1 and n3              │
│ n1=v2 (new), n3=v1 (old)                   │
│ coordinator returns v2, repairs n3         │
└──────────────────┬─────────────────────────┘
                   ▼
┌────────────────────────────────────────────┐
│ 10:07 next read: n2=v2, n3=v2              │
│ versions match, no repair needed           │
└────────────────────────────────────────────┘
```

At 10:07, a support agent opens the same profile. The coordinator asks replicas n2 and n3. Both replicas return the new number. The versions match. No repair write runs. The record is consistent again.

```text
replica  before read   after read
n1       new number    new number
n2       new number    new number
n3       old number    new number (repaired)
```

The path without read repair fails in a visible way. A single replica read can select replica n3. Replica n3 returns the old number. The user sees the old number and reports a failed update. A later read can select replica n1. That read returns the new number. The value flips between reads. The stale copy stays in place until a full repair job runs.

The rule is short. A quorum read finds stale copies. The coordinator returns the newest version. The coordinator fixes the stale copies at once.

---

day - 25

## Watermark (Stream Processing)

### Definition:

**A watermark** is a timestamp in event time.
The system promises one thing.
No more events will arrive with an event time before the watermark.
An event before the watermark counts as late data.
The watermark only moves forward.
The watermark never moves backward.

Event time is the time inside the event.
Processing time is the wall clock on the machine.
A window result must not depend on processing time.
Arrival order changes with every network delay.
Event time stays fixed for each event.
The watermark connects the two clocks.
The watermark tells the system when event time is complete enough.

Without a watermark, the system has two bad choices.
Choice one waits for all data.
The result never arrives.
Choice two closes the window by wall clock.
A slow event lands in the wrong window.
The same input gives a different result on each run.

```text
WITHOUT WATERMARK          WITH WATERMARK
═════════════════          ══════════════
┌──────────────────┐       ┌──────────────────┐
│ wall clock 12:01 │       │ WM passes 12:01  │
└────────┬─────────┘       └────────┬─────────┘
         │                        │
         ▼                        ▼
┌──────────────────┐       ┌──────────────────┐
│ late event lands │       │ late event still │
│ in wrong window  │       │ in right window  │
└──────────────────┘       └──────────────────┘
```

Most systems build the watermark with one formula.
The formula is called bounded out-of-orderness.

```text
watermark = max event time seen - bound
```

The bound is a duration.
A bound of 15 seconds allows 15 seconds of disorder.
An event is on time if its event time is at or after the watermark.
An event is late if its event time is before the watermark.

```text
events arrive out of order (event time)
 10:00:10 | 10:00:55 | 10:00:30 | 10:01:20
      │
      ▼
max event time seen     = 10:01:20
minus bound (15 sec)    = 10:01:05   <- watermark
      │
      ▼
watermark passes 10:01:00
window [10:00, 10:01) fires now
event at 10:00:30 arrived before this watermark
that event was late data (see the example below)
```
Late does not always mean dropped.
Allowed lateness decides the next step.

Allowed lateness keeps the window state for a short time.
The window fires when the watermark passes the window end.
Late events inside the lateness window update the result.
Late events after the lateness window leave the window.
The system sends those events to a side output.
A side output is a separate stream for late data.
The team inspects the side output and fixes the source.

One global watermark needs all partitions.
The global watermark is the minimum watermark across partitions.
One slow partition holds back every window.
The state grows while the watermark waits.
An idle partition is the common cause.
A partition with no data sends no new maximum.
Its watermark stops moving.

```text
WITHOUT IDLE HANDLING             WITH IDLE HANDLING
═══════════════════               ═══════════════════
┌────────────────────┐            ┌────────────────────┐
│ phone WM  12:05    │            │ phone WM  12:05    │
│ web   WM  12:04    │            │ web   WM  12:04    │
│ pos   WM  11:00 !  │            │ pos   idle: skip   │
└─────────┬──────────┘            └─────────┬──────────┘
          │                               │
          ▼                               ▼
 global WM = min() = 11:00         global WM = min(active)
 no window fires after 11:00       = 12:04, windows fire
 state grows for hours             pos rejoins on new data
```

The fix marks a source as idle after a timeout.
A common timeout is 30 seconds with no data.
The global watermark skips idle sources.
The source rejoins when new data arrives.
The rejoined data may be late.
Allowed lateness absorbs the late part.

The bound size is a trade-off.
A small bound gives fast results.
A small bound drops more late events.
A large bound gives complete results.
A large bound delays every result.
A large bound also keeps more window state in memory.

```text
bound      result delay    late events    state size
5 sec      fast            many dropped   small
5 minutes  slow            few dropped    large
```

Measure late data before you pick the bound.
Count events per delay bucket.
Pick a bound that covers most normal delay.
Send the rest to the side output.
Do not pick the bound by guess.

One name clash deserves a warning.
Kafka uses "high watermark" for an offset.
A stream watermark is an event-time timestamp.
Same word.
Different object.
Kafka offset watermark orders records in a partition.
Stream watermark orders event time in a window.

Engines such as Apache Flink and Spark Structured Streaming
use this mechanism.
Kafka Streams uses stream-time.
Stream-time follows the latest record timestamp in a task.
The names differ.
The job is the same.
Decide completeness by event time, not by wall clock.

### Example:

A shop computes revenue per minute.
The window is [10:00, 10:01).
The bound is 15 seconds.
Allowed lateness is 60 seconds.
Orders arrive from phones, web, and store terminals.

```text
arrival   event time   max seen   watermark   action
  1       10:00:10     10:00:10   09:59:55    count A ($40)
  2       10:00:55     10:00:55   10:00:40    count B ($25)
  3       10:00:30     10:00:55   10:00:40    C ($10) 10s late
  4       10:01:20     10:01:20   10:01:05    WM >= 10:01:00, fire
  5       10:00:45     10:01:20   10:01:05    D ($15) late, update
  6       10:02:30     10:02:30   10:02:15    WM >= 10:02:00, drop state
  7       10:00:20     10:02:30   10:02:15    E ($99) too late, side output
```

Step 3 shows one late event.
The bound was 15 seconds.
The event arrived 25 seconds behind the newest event.
The watermark already passed its event time.
Allowed lateness keeps the window open.
The event counts in the 10:00 window.

Step 4 fires the window.
The first result is revenue $75.
That number is A + B + C.
40 + 25 + 10 = 75.
The dashboard shows $75 at about 10:01:20 wall time.

Step 5 updates the result.
Event D arrives after the first fire.
Its event time sits inside the lateness window.
The system emits a new result.
The updated revenue is $90.
40 + 25 + 10 + 15 = 90.

Step 6 drops the window state.
The watermark passes window end plus lateness.
10:01:00 + 60 seconds = 10:02:00.
The watermark at 10:02:15 passes that point.
Memory for this window frees at once.

Step 7 loses $99 on purpose.
Event E arrives after the state dropped.
The system cannot update the closed window.
The event goes to the side output.
The team sees a $99 order in the side output.
The team replays the order by hand.
No silent loss occurs.

The numbers in this scenario are illustrative.
Real bounds come from measurement.
Measure the delay distribution first.
Then pick the bound and the lateness.

```text
without watermark                  with watermark
═════════════════                  ══════════════
┌──────────────────┐               ┌──────────────────┐
│ close by wall    │               │ close by WM      │
│ clock 10:01:00   │               │ >= window end    │
└────────┬─────────┘               └────────┬─────────┘
         │                                  │
         ▼                                  ▼
 C and D land in the                C counts, D updates,
 10:01 window, revenue              revenue correct,
 splits across windows              one late order visible
 wrong total, no warning            in the side output
└──────────────────┘               └──────────────────┘
```

One more failure hits the same shop.
At 18:00, one store terminal goes offline.
Its partition watermark stops at 18:00.
The global watermark is the minimum.
The global watermark stops at 18:00.
No window after 18:00 fires.
The dashboard freezes at the 18:00 result.
Window state grows for two hours.

The team marks the terminal idle after 30 seconds.
The global watermark skips the idle partition.
Windows fire again within one minute.
At 20:00 the terminal reconnects.
It sends 40 queued orders at once.
Most orders carry event times before the current watermark.
Allowed lateness absorbs orders from the last minute.
Older orders go to the side output.
The team reconciles 31 orders by hand.
The other 9 orders update live results.

The rule is short.
Use event time for windows.
Advance the watermark with a measured bound.
Keep late state for a short lateness window.
Send very late data to a side output.
Skip idle partitions in the global minimum.

---

day - 28

## Gradient Checkpointing

### Definition:

**Gradient checkpointing** is a memory saving method for training a neural network.

The training loop works in two passes. The forward pass computes the output. The backward pass computes the gradients. The backward pass needs the intermediate values from the forward pass. These values are called activations.

Without checkpointing, every activation stays in GPU memory. Memory grows with batch size, sequence length, and model depth. One large activation per layer can exhaust GPU memory.

With checkpointing, you keep only the input of each segment. You delete the intermediate activations. In the backward pass, you recompute the deleted activations. Then you compute the gradients. You discard the recomputed activations. You repeat this for every segment.

Checkpointing trades compute for memory. The model runs slower. Memory use falls sharply. The team can train a bigger model or a bigger batch on the same GPU.

```text
WITHOUT CHECKPOINTING              WITH CHECKPOINTING
keep every activation              keep segment inputs only
══════════════════════════         ═══════════════════════════
 ┌─────┐ ┌─────┐ ┌─────┐           ┌─────┐ ┌─────┐ ┌─────┐
 │ L1  │ │ L2  │ │ L3  │           │ L1  │ │ L2  │ │ L3  │
 └──┬──┘ └──┬──┘ └──┬──┘           └──┬──┘ └──┬──┘ └──┬──┘
    │       │       │                 │       │       │
    ▼       ▼       ▼                 ▼       ▼       ▼
 kept    kept    kept              input   input   input
 memory grows each layer           memory stays flat
 one segment per layer             recompute on backward
```

The classic result comes from the paper "Training Deep Nets with Sublinear Memory Cost" (2018). With checkpointing at every layer, activation memory grows with the square root of depth. A model with L layers keeps about √L activations. The paper reports about 30% extra compute for a very large memory saving.

The trade depends on where you place the checkpoints. Checkpoint every layer saves the most memory. Checkpoint every second layer saves less memory and costs less time. Selective checkpointing recomputes only the expensive activations, such as the attention scores in FlashAttention. Vera Rubin era GPU memory makes the choice harder. Weight and optimizer memory shrink per parameter. Activation memory does not.

Three numbers decide the choice. First, peak GPU memory without checkpointing. Second, the extra runtime with checkpointing. Third, the batch size or model size the memory saving unlocks. If the GPU fits the model comfortably, do not checkpoint. Recompute only pays when memory blocks a bigger model or batch.

Checkpointing changes one more property. Recomputed values must match the original values. Random operations such as dropout break the match. The framework records the random state and replays it. If replay fails, gradients go wrong in silence.

Hugging Face Transformers exposes this as `gradient_checkpointing_enable()`. PyTorch exposes `torch.utils.checkpoint.checkpoint`. Both follow the same rule: keep the input, delete the middle, recompute on backward.

### Example:

A team trains a 7B language model. The GPU has 80 GB. One training step uses this memory:

```text
weights (bf16)            14 GB
gradients (bf16)           14 GB
Adam state                56 GB
activations               12 GB
------------
total                     96 GB  >  80 GB GPU -> out of memory
```

The job crashes before step one ends. The team has two options. Option 1 buys a bigger GPU. Option 2 checkpoints activations. The team picks checkpointing.

With one checkpoint per layer, activation memory falls from 12 GB to about 3 GB. Three lines of code change:

```python
model.gradient_checkpointing_enable()
```

Step time rises from 0.90 s to about 1.20 s. Compute cost grows by about 33%. Total memory drops to 87 GB, still above 80 GB. Checkpointing alone does not fix the job. The team combines it with ZeRO stage 3. Memory per GPU falls to about 15 GB total. The batch size doubles.

```text
WITHOUT                          WITH
══════                           ════
 step 1 forward                  step 1 forward
   keep 12 GB activations          keep 3 GB checkpoints
 step 1 backward                 step 1 backward
   read kept activations           recompute activations
   crash: out of memory            grads OK, step time +33%
```

The rule is short. Keep segment inputs. Delete the activations inside. Recompute them on backward. Pay about 30% extra time. Gain the memory to train a bigger model or a bigger batch.

---

day - 29

## Segment Tree

### Definition:

**Segment tree** is a binary tree built over an array.
Each node stores one aggregate value for one segment of the array.
A leaf node holds a single array value.
An internal node stores the result of a merge operation on its two children.
Common aggregates are sum, minimum, maximum, and count.

The tree answers range queries fast.
The tree also accepts point updates fast.
One update changes one leaf.
The tree then recomputes every ancestor up to the root.

```text
array:  [5] [2] [7] [1] [9] [3] [4] [6]        total = 37

                     [0..7] = 37
                    /          \
             [0..3] = 15        [4..7] = 22
             /        \         /        \
       [0..1] = 7  [2..3] = 8  [4..5] = 12  [6..7] = 10
          /  \        /  \        /  \        /  \
       [0]=5 [1]=2 [2]=7 [3]=1 [4]=9 [5]=3 [6]=4 [7]=6
```

A query splits the range into a few tree nodes.
Each node covers one exact part of the range.
The code merges the node values into the answer.
A range over n values touches only O(log n) nodes.

```text
WITHOUT — scan the array          WITH — segment tree
query sum [l..r]: scan each       query sum [l..r]: visit
┌────────────────────────────┐    ┌────────────────────────────┐
│ value in range, 1 by 1     │    │ O(log n) nodes, merge them │
│ work = range length        │    │ work = tree depth          │
└────────────────────────────┘    └────────────────────────────┘
```

Three designs compete for range sum:

- **Scan.** The query reads every value in the range. Query cost is O(range length). Update cost is O(1).
- **Prefix sums.** The query reads two stored sums. Query cost is O(1). One point update rewrites every prefix after that point. Update cost is O(n).
- **Segment tree.** Query cost is O(log n). Update cost is O(log n). Memory cost is O(n).

The merge operation must be associative.
Sum, min, and max satisfy this rule.
String concatenation also satisfies this rule, if the code keeps the segment order.

The tree has two limits.
The array size is fixed at build time.
Insert or delete in the middle forces a rebuild.
The merge operation must stay associative.
A non-associative operation breaks the tree.

One neighbor deserves a note.
A Fenwick tree (binary indexed tree) gives similar costs with less memory.
Fenwick trees answer prefix aggregates.
Segment trees answer any range.
Segment trees also support aggregates such as min on any range.

### Example:

A finance dashboard stores revenue per minute for one year.
The array holds 365 × 24 × 60 = 525,600 values.
The dashboard asks range sums thousands of times per minute.
Finance also corrects single minutes after review.

The scan design reads 10,080 values for a 7-day query.
The segment tree visits about 20 nodes for the same query.
A correction updates about 19 ancestors in the tree.
A prefix sum design rewrites about 262,800 entries for the same correction.

```text
operation            scan            segment tree
7-day sum query      10,080 reads    ~20 node visits
point correction     1 write         ~19 node updates
```

A small trace shows the mechanism.
The array is [5, 2, 7, 1, 9, 3, 4, 6].
The dashboard asks for the sum of indexes 1 to 5.
The tree splits the range into three nodes.

```text
sum[1..5] = node[1..1] + node[2..3] + node[4..5]
          = 2          + 8          + 12
          = 22
```

Finance then corrects index 2 from 7 to 11.
The leaf changes.
The tree recomputes the path to the root.

```text
┌──────────────────────────────────┐
│ a[2]: 7 -> 11                    │
└─────────────────┬────────────────┘
                  ▼
┌──────────────────────────────────┐
│ leaf [2] = 11                    │
└─────────────────┬────────────────┘
                  ▼
┌──────────────────────────────────┐
│ [2..3] = 11 + 1 = 12             │
└─────────────────┬────────────────┘
                  ▼
┌──────────────────────────────────┐
│ [0..3] = 7 + 12 = 19             │
└─────────────────┬────────────────┘
                  ▼
┌──────────────────────────────────┐
│ [0..7] = 19 + 22 = 41            │
└──────────────────────────────────┘
```

The root now holds 41.
The old total was 37.
The correction added 4, and the total moved by 4.
Every later query reads the corrected values.

The rule is short.
Store one aggregate per segment.
Split a range query into O(log n) nodes.
Update one leaf and recompute its ancestors.

---

day - 30

## Count-Min Sketch

### Definition:

**A Count-Min Sketch** estimates the frequency of items in a stream.
The sketch keeps a fixed grid of counters.
The sketch stores no keys.
The sketch answers one query type.
The system gives the sketch one known key.
The sketch returns an estimated count for that key.

An exact hash map stores one entry per distinct key.
Memory grows with the number of distinct keys.
A stream with ten million clients needs ten million entries.
The map size sets the memory bill.

The sketch fixes the memory bill in advance.
The grid has W columns and D rows.
W is the width.
D is the depth.
The grid holds W × D counters.
The system picks D hash functions.
Each hash function maps a key to one column in its row.

Update works in D steps. One step runs per row.
The system hashes the key with hash function i.
The system increments cell (i, h_i(key)).
The system repeats this step for every row.

Query also works in D steps.
The system reads the D cells for the key.
The system returns the minimum value.
The minimum is the estimate.

```text
WITHOUT — EXACT MAP                  WITH — COUNT-MIN SKETCH
═══════════════════                 ═══════════════════════
┌──────────────────────────┐       ┌──────────────────────────┐
│ store every key in a map │       │ fixed W x D grid         │
│ key -> exact count       │       │ hash item D times        │
└────────────┬─────────────┘       └────────────┬─────────────┘
             │                                  │
             ▼                                  ▼
┌──────────────────────────┐       ┌──────────────────────────┐
│ 10M keys = 10M entries   │       │ counters only, no keys   │
│ memory grows with keys   │       │ estimate = min of D      │
└────────────┬─────────────┘       └────────────┬─────────────┘
             │                                  │
             ▼                                  ▼
┌──────────────────────────┐       ┌──────────────────────────┐
│ exact answer             │       │ never under-counts       │
│ memory unbounded         │       │ small over-count possible│
└──────────────────────────┘       └──────────────────────────┘
```

The minimum rule needs one explanation.
Collisions only add counts.
Two keys can hash to the same cell.
Each key adds its own increments to that cell.
No key ever subtracts from a cell.
So every row gives an over-estimate.
No row gives an under-estimate.
The minimum row sits closest to the true count.
The estimate never falls below the true count.

Not every row carries the same collision.
Key A can collide with key B in row 1.
Key A can collide with key C in row 2.
Row 3 can stay clean for key A.
The minimum picks the cleanest row.
D rows give D different collision sets.
One clean row is often enough.
More rows lower the chance that all rows collide.

The grid size sets an error bound.
Let N be the total number of increments.
The width is w = ceil(e / ε).
The depth is d = ceil(ln(1 / δ)).
With probability at least 1 − δ, the estimate stays
at or below f(x) + εN.
f(x) is the true count of key x.

Read the bound with care.
ε is a fraction of the total stream N.
ε × N is an absolute error in counts.
The bound grows when N grows.
A wide sketch separates heavy keys well.
A wide sketch cannot separate two rare keys
when the stream is very large.

One numeric case shows the scale.
Take ε = 0.001 and δ = 0.01.
The width is ceil(e / 0.001) = 2,719.
The depth is ceil(ln(100)) = 5.
The grid holds 2,719 × 5 = 13,595 counters.
At 4 bytes per counter, the grid needs about 54 KB.
With N = 10,000,000, the bound is εN = 10,000.
The sketch tells a key with 1,000,000 hits
from a key with 10,000 hits.
The sketch cannot tell 12 hits from 20 hits.

Width and depth trade against cost.
A wider grid causes fewer collisions.
A wider grid uses more memory.
A deeper grid lowers the failure chance.
A deeper grid makes each update slower.
Each event increments D cells.
Ingest pays D operations per event.

Four neighbors solve four different problems:

```text
structure          question it answers              error       keys stored
exact hash map     count of one key                 none        all keys
Bloom filter       was this key seen at all?        false hits  no
HyperLogLog        how many distinct keys exist?    approx.     no
Count-Min Sketch   how often did this key occur?    over-count  no
```

A Bloom filter answers membership only.
A HyperLogLog sketch answers distinct count only.
Neither sketch answers the frequency of one key.
The Count-Min Sketch answers that one question.
The sketch pays for the answer with a small over-count.

One variant improves the estimate.
Conservative update increments only the minimum cells.
Steps: read the D cells for the key.
Find the minimum value m.
Increment only the cells that hold value m.
Other cells stay unchanged.
Colliding keys then pollute fewer cells.
The estimate improves on skewed streams.
The update cost rises a little.

The sketch has clear limits.

- **No key list.** The grid holds counters only.
  The system cannot read keys back from the grid.
  A user must supply the key for each query.
- **One-sided error.** Estimates run high or exact.
  Estimates never run low.
- **No deletions.** Standard counters only increment.
  A delete breaks the one-sided guarantee.
  The signed Count Sketch variant handles updates
  with a different rule and a two-sided error.
- **Hash quality matters.** Correlated hash functions
  create correlated collisions.
  Correlated collisions defeat the minimum rule.
- **Counter overflow.** A small counter saturates
  on a very long stream.
  Pick the counter width for the stream length,
  or reset the grid per time window.

Use the sketch when the key set is huge.
Use the sketch when memory must stay fixed.
Use the sketch when a small over-count is acceptable.
Do not use the sketch when the answer must be exact.
Do not use the sketch to list keys by itself.

### Example:

An API gateway tracks request volume per client.
Client identifiers arrive from many tenants.
The key set grows past ten million clients.
An exact map grows with every new client.
The team installs a Count-Min Sketch at the gateway.
The grid has W = 4 columns and D = 3 rows.
The small grid exists for hand tracing.
Production grids use thousands of columns.

Four clients appear in the trace.
L is /login traffic from client L.
S is /search traffic from a second client.
C is /checkout traffic from a third client.
P is /profile traffic from a fourth client.
Hash functions map each client to one column per row.

```text
client   h1   h2   h3    true count in trace
  L       0    1    2          5
  S       0    3    1          3
  C       2    1    3          1
  P       3    0    2          1
```

Watch the collisions in the table.
L and S share column 0 in row 1.
L and C share column 1 in row 2.
L and P share column 2 in row 3.
Each pair collides in exactly one row.
No pair collides in all three rows.

The gateway receives 10 events in this order:

```text
L  S  L  C  L  S  P  L  S  L
5x L, 3x S, 1x C, 1x P. Total N = 10.
```

Each event increments 3 cells, one per row.
After 10 events, the grid holds these values:

```text
row 1: [8, 0, 1, 1]
row 2: [1, 6, 0, 3]
row 3: [0, 3, 6, 1]
```

Row 1 shows the first collision.
Cell (1, 0) holds 8.
L contributed 5 increments to that cell.
S contributed 3 increments to that cell.
5 + 3 = 8.
The cell mixes two clients.
No single client owns the full value 8.

A query reads one cell per row.
The answer is the minimum of the three cells.

```text
query(L): h = (0,1,2)  cells 8, 6, 6  min = 6   true 5
query(S): h = (0,3,1)  cells 8, 3, 3  min = 3   true 3
query(C): h = (2,1,3)  cells 1, 6, 1  min = 1   true 1
query(P): h = (3,0,2)  cells 1, 1, 6  min = 1   true 1
```

S, C, and P come back exact.
Each of those clients owns one clean row.
The clean row sets the minimum.
L comes back high by 1.
Every row for L carries one collision.
Row 1 adds S. Row 2 adds C. Row 3 adds P.
The minimum cell still holds one extra count.
The sketch over-counts L by 1 and never under-counts.

An unseen client also works.
Client X hashes to columns (1, 2, 0).
The cells hold 0, 0, and 0.
The estimate is 0.
The true count is 0.
The sketch invents no hits for X in this trace.

```text
WITHOUT SKETCH                       WITH SKETCH
════════════════                     ═══════════
┌──────────────────────┐             ┌──────────────────────┐
│ one map entry        │             │ same 12 cells        │
│ per distinct client  │             │ for any client count │
└──────────┬───────────┘             └──────────┬───────────┘
           ▼                                    ▼
   memory grows with                  memory stays fixed
   10M clients                       query needs the key
           │                                    │
           ▼                                    ▼
   exact count,                      exact for S, C, P
   unbounded memory                  L high by 1, alarm ok
└──────────────────────┘             └──────────────────────┘
```

The trace uses a tiny grid.
A production sketch needs a wider grid.
Wider grids cut collision rates sharply.
The error bound from the definition applies.
With ε = 0.001 and N = 10,000,000,
the error stays at or below 10,000 with
probability at least 99 percent at depth 5.
The gateway flags heavy clients reliably.
The gateway cannot rank rare clients by this sketch.

One operational limit remains.
The sketch stores no client identifiers.
The gateway cannot list heavy clients from the grid.
The team keeps a candidate list from sampled logs.
The gateway queries the sketch once per candidate.
The sketch returns full-stream estimates
for those sampled candidates.

The rule is short.
Hash each key D times.
Increment one cell per row.
Answer a query with the minimum cell.
Accept a small over-count.
Keep memory fixed while the stream grows.

---

day - 31

## Backplane

### Definition:

A **backplane** is the shared communication layer that connects the
parts of one distributed system. Server processes publish events on
it. Other processes subscribe. The backplane carries fan-out, presence,
and the shared state that servers keep in sync.

Every node must agree on the same backplane. One node on a different
backplane is invisible to the others. It still serves traffic. It
just misses every other node's updates.

The word comes from hardware. A physical backplane is a board that
connects slots and cards inside one chassis. Each card plugs into the
same shared bus. Software borrowed the shape.

The point of a backplane is consistency, not transport. Redis Pub/Sub
moves bytes. Kafka moves bytes. What makes it a backplane is the
contract: every node the backplane trusts hears every update the
backplane accepts.

A backplane must order updates the same way for every node. If two
nodes see the events in different orders, they diverge. A total
order avoids this. A per-key order also avoids this when keys never
interact. The guarantee has to be explicit. Many backplanes state
only at-least-once delivery and leave ordering to the consumer.

A backplane also carries membership. Nodes join. Nodes leave. Nodes
die. The backplane tells survivors who is still alive and who
stopped. Without that, each node keeps a stale view of the cluster.
That stale view becomes wrong routing, double work, and lost updates.

WITHOUT a backplane, each node keeps its own state. Nodes diverge.
WITH a backplane, one ordered log feeds every node. Nodes converge.

```text
THE SHAPE — isolated nodes vs one shared log

WITHOUT A BACKPLANE                WITH A BACKPLANE
───────────────────                ─────────────────

┌──────────┐                       ┌──────────┐
│  node 1  │                       │  node 1  │◄──┐
│  state A │                       │  state X │   │
└──────────┘                       └──────────┘   │
┌──────────┐                       ┌──────────┐   │
│  node 2  │                       │  node 2  │◄──┤
│  state B │                       │  state X │   │
└──────────┘                       └──────────┘   │
┌──────────┐                       ┌──────────┐   │
│  node 3  │                       │  node 3  │◄──┘
│  state C │                       │  state X │
└──────────┘                       └──────────┘
                                     ▲
no path between nodes                one ordered stream
states drift apart                   every node replays
                                     the same history
```

The classic backplane is a message bus.
Products such as Redis Pub/Sub, NATS, Kafka, and RabbitMQ provide
the transport. The team picks one and writes the contract.

A second family stores state, not events. etcd, Consul, and
ZooKeeper hold versioned keys. Nodes watch the keys. A write bumps
the version. Every watcher sees the new value in the same order.
This is a state backplane. It suits leader election, config, and
service discovery. It does not suit high-rate event streams.

A third family is a database the nodes all trust. A change-data
stream or a logical replication slot feeds the nodes. Each node
applies the same row changes in the same order. The database is
the backplane. This shape is simple. It is also a single point of
load and failure for every node.

Choosing wrong hurts fast.

```text
THREE WAYS TO BUILD ONE
BACKPLANE TYPES — three contract shapes

MESSAGE BUS (event backplane)
transport: Redis Pub/Sub, NATS, Kafka, RabbitMQ ----------------------
  topics, queues, ordered partitions
  best for: fan-out, presence, event sync
  risk: at-least-once, ordering unstated

STATE STORE (state backplane)
store: etcd, Consul, ZooKeeper ---------------------------------------
  versioned keys, watches, leases
  best for: leader election, config, discovery
  risk: write rate limits, watch storms

SHARED DATABASE (data backplane)
source: primary DB, CDC stream, replica slot -------------------------
  row changes applied in order by every node
  best for: small clusters, simple mental model
  risk: one hot primary, one failure domain
```

The real choice is ordering and durability.
A backplane that drops messages silently will lose updates.
A backplane that reorders silently will corrupt state.

Durability has three levels.

```text
THE DELIVERY CONTRACT
DURABILITY — what survives a backplane outage

at-most-once
  fire and forget. a crash loses the update.
  nodes diverge until the next resync.
  use: presence, typing indicators, best-effort hints

at-least-once
  the backplane redelivers. duplicates arrive.
  consumers must be idempotent.
  use: chat fan-out, cache invalidation, audit feed

exactly-once
  the backplane deduplicates before delivery.
  consumers on the bus see each update once.
  use: billing events, order state, payment holds
```

Most teams pick at-least-once and dedupe in the consumer.
That is honest. It puts the cost where the team can see it.

THE LEDGER — what a backplane gives and what it costs

```text
PRO                                 CON
----------------------------------------------------------------------
  one ordered truth                   one more system to run
  every node converges                ordering must be specified
  membership is automatic             a split backplane = silent divergence
  debugging is one log read           backplane outage = cluster outage
  scale-out needs no sticky state     watch storms can melt the store
```

The ledger has one trap that does not show up in local tests.
Two backplanes. Nodes split across them. Each half is healthy.
Each half serves traffic. No node sees the other half's updates.
The system looks up. The data is wrong. This is the failure the
contract exists to prevent.

```text

SPLIT BACKPLANE — the silent divergence

  bus A ──► node 1 ──► writes invoice 4711 as paid
  bus B ──► node 2 ──► writes invoice 4711 as paid

  same invoice, two payments, no error anywhere.
  the only fix is prevention:
  one bus per cluster, health-checked, alerted.
```

A backplane does not replace coordination.
It does not elect leaders. It does not fence stale writers.
It only guarantees that every trusted node hears the same updates
in the same order. Leader election and fencing need a consensus
store or a lease with a token on top of the backplane.

### Example:

A chat service runs on six stateless nodes behind a load balancer.
Each node holds open WebSocket connections for its users.
A message sent by a user on node 2 must reach a user on node 5.
Without a backplane the message stays on node 2. The recipient
sees nothing until refresh.

```text
THE FAILURE — message dies at the node boundary

  user A ──► node 2 ──╳──► (no path to node 5)
                     │
                     ▼
            user B on node 5 sees nothing

  user A ──► node 2 ──► node 2 users only
  user B ──► node 5 ──► node 5 users only
```

The team adds a Redis backplane.
Every node publishes each message to a channel. Every node subscribes.
A node delivers to its own sockets only.

```text
THE FIX
WITH — every node hears every message

  user A ──► node 2 ──► publish ──►┌──────────┐
                                   │  Redis   │
  user B ──► node 5 ──► subscribe◄─┤ backplane│
                                   └──────────┘
  node 2 ──► its sockets
  node 5 ──► its sockets
  node 1 ──► its sockets
```

Deployment goes in stages.
First, presence moves to the backplane. A node publishes join and
leave events. Users see who is online from every node.
Second, message fan-out moves. Typing indicators follow.
Third, the team adds a fencing token to the message envelope.
A stale node cannot publish an old message as new.

The rollout caught one bug at step two.
Redis Pub/Sub drops messages while a node reconnects.
A reconnecting node missed three messages. Users saw gaps.
The team switched the backplane to Redis Streams.
Streams keep a retention window. A reconnecting node replays
from its last position. Order is per-key and explicit in the
consumer. Delivery is at-least-once. The chat dedupes by
message id.

The rule is short.
One backplane per cluster.
State the order. State the durability. State the membership.
Test the split before production finds it.

---