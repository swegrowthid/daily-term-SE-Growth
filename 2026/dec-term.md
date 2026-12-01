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