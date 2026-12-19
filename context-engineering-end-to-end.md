# Context Engineering: The End-to-End Guide (Level 0 to Advanced)

Audience: developers and teams using GitHub Copilot Chat in VS Code (the ideas apply to any LLM tool).

How to read this: each level builds on the previous one. Every level follows the same pattern: **the problem, why it happens, the fix, what you do**.

```
Level 0  The LLM has no memory
Level 1  The context window: what the model actually sees
Level 2  Why it forgets and why it gets worse over time
Level 3  The core fix: external memory + the five verbs
Level 4  Architecture: where each .md file fits
Level 5  Making it stateful: save and resume across days
Level 6  Scaling to a team
Level 7  Advanced techniques
Then:    Master issue/fix table, rollout roadmap, cheat sheet, checklist
```

---

## Why this matters (the 30-second version)

An LLM is a brilliant colleague with **no long-term memory**. Every time you talk to it, it wakes up with amnesia and knows only what is placed in front of it right now.

Without context engineering:
- You re-explain your project in every chat.
- The model guesses, and guesses wrong (wrong stack, wrong patterns, invented APIs).
- Long chats get slower, more confused, and more contradictory.
- Each teammate gets different answers because each gave different context.
- Work stops cold when you leave for a few days.

With context engineering:
- You write the knowledge down **once**, in files, in git.
- Each chat loads **only what the task needs**.
- You stop and resume tasks across days without losing the thread.
- The whole team gets consistent, reviewable behavior.

> **Context engineering = deciding what goes into the model's window on every call.** The model is only as good as what it sees.

---

## Level 0: The LLM has no memory (stateless)

**Problem:** "I told Copilot this yesterday. Why doesn't it know?"

**Why:** The model does not store your conversations. Each request is a fresh calculation over whatever text is sent with it. Any appearance of memory is the tool re-sending earlier text.

```
 Monday: Chat 1                          Friday: Chat 2
 ┌───────────────────────────┐           ┌───────────────────────────┐
 │ You: We use Postgres and  │           │ You: Add the user endpoint│
 │      the repository      │           │                           │
 │      pattern, zod for     │           │ LLM: Which database? Which│
 │      validation.          │           │      pattern? ◄── FORGOT  │
 │ LLM: Got it.              │           │                           │
 └───────────────────────────┘           └───────────────────────────┘
              │
              ▼
      window closed = everything gone
```

**Fix (idea):** Keep knowledge **outside** the chat, in files, and put it back into the window when needed.

**What you do:** Accept the rule: *if it is not in the window right now, the model does not know it.*

---

## Level 1: The context window (what the model actually sees)

**Problem:** "What is the model actually reading when I press Enter?"

**Why it matters:** Everything the model uses is packed into one finite container called the **context window**. It has a size limit (varies by model), and everything competes for that space.

```
┌──────────────── CONTEXT WINDOW (finite) ────────────────────────────┐
│                                                                     │
│  1. Tool's own system prompt           (you don't control)          │
│  2. .github/copilot-instructions.md    (your always-on rules)       │
│  3. Scoped instructions                (matched by file pattern)    │
│  4. Attached files / #file / #selection / #codebase results         │
│  5. Chat history                       (your messages + replies     │
│                                         + tool output + logs)       │
│  6. Your current question                                           │
│  ░░░░░░░░░░ space reserved for the answer ░░░░░░░░░░░░░░░░░░░░░░░░  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
        The model reads ALL of this, every single request.
```

Key consequences:
- Everything costs tokens, and tokens are limited.
- Chat history is usually the biggest and noisiest part, and it grows every turn.
- You pay for "always-on" content (item 2) on **every** request.

**Fix (idea):** Treat the window like a scarce, expensive workspace. Fill it deliberately.

**What you do:** Think in terms of "what is in the window right now?" before blaming the model.

---

## Level 2: Why it forgets, and why it gets worse

### 2.1 Three reasons Copilot "forgets"

| # | Reason | What happens |
|---|---|---|
| 1 | New chat = empty window | Nothing carries over unless you or the tool puts it there |
| 2 | Window is finite | Old turns get truncated or summarized silently, so early details drop out |
| 3 | Noise degrades quality | Even before the limit, long messy histories make answers worse |

### 2.2 More is not better

```
Answer
quality
  ▲
  │          ╭────────╮
  │        ╭─╯        ╰──╮
  │      ╭─╯             ╰───╮
  │    ╭─╯                    ╰────╮
  │  ╭─╯                           ╰────
  │╭─╯
  └──────────────────────────────────────────▶ Amount of context
   too little      sweet spot         too much / too noisy
   (model guesses) (right + relevant) (model distracted)
```

The goal is the **smallest set of high-signal context** that lets the model do the task.

### 2.3 The four failure modes

| Failure mode | What it is | Example | Fix |
|---|---|---|---|
| **Poisoning** | A wrong fact or hallucination enters the history and gets reused | Model invents `UserService.getAll()`, then builds on it for 20 turns | Start a fresh chat; mark unverified claims; verify against code; review saved notes |
| **Distraction** | So much history that the model fixates on it, not the task | Model repeats an old failed approach | Compress to a short handoff; start a new chat |
| **Confusion** | Irrelevant material influences the answer | Billing code attached while fixing a CSS bug | Select only relevant files; one chat per task |
| **Clash** | Contradictory instructions or facts | Instructions say "use Jest", an old note says "use Vitest" | Single source of truth; audit regularly; delete obsolete notes |

### 2.4 Other problems teams hit

| Problem | Cause | Fix (covered later) |
|---|---|---|
| Re-explaining the project every chat | No durable memory | `context/` files + `copilot-instructions.md` |
| Different answers per teammate | Everyone supplies different context | Shared, committed context files |
| Instructions file keeps growing | Nobody budgets it | Keep it short; move detail to scoped files |
| Notes go stale | Nobody maintains them | Owner + PR checklist + audit command |
| Can't resume after days | Context lived only in chat | `/save-context` and `/resume` |

---

## Level 3: The core fix: external memory + the five verbs

**Idea:** Don't try to make the model remember. Keep a **small, curated, durable source of truth outside the chat** and load only what the current task needs.

Your five verbs are the complete toolkit:

```
        ┌──────────┐     ┌──────────┐     ┌───────────┐     ┌──────────┐     ┌──────────┐
        │  WRITE   │────►│  SELECT  │────►│ COMPRESS  │────►│ ISOLATE  │────►│ INSPECT  │
        └──────────┘     └──────────┘     └───────────┘     └──────────┘     └────┬─────┘
             ▲                                                                    │
             └────────────────────── feedback: fix what was missing ──────────────┘

 WRITE     persist knowledge outside the chat (files in git)
 SELECT    load only what this task needs
 COMPRESS  shrink what can't be dropped (summaries, trimmed logs)
 ISOLATE   keep concerns in separate chats/agents so they don't pollute each other
 INSPECT   check what the model actually saw; debug context like code
```

### Verb by verb (what, why, how in Copilot)

**WRITE: persist context outside the window**
- Why: chat is temporary; files in git are permanent and shared.
- How: `copilot-instructions.md` (always-on rules), `context/project.md` (architecture), `context/decisions/` (what and why), `context/work/<task>.md` (task state), handoff notes at the end of sessions.

**SELECT: bring in only what is relevant**
- Why: irrelevant context causes confusion and distraction.
- How: `#file`, `#selection`, `#codebase`, `@workspace`, drag files into chat, scoped `applyTo` instructions, retrieval (RAG/MCP) for large sources. Say explicitly: "Use only the auth module and this schema."

**COMPRESS: shrink what you can't drop**
- Why: history grows without limit but the window doesn't.
- How: summarize old conversation into a state block (goal, decisions, state, next steps); prune dead ends; trim logs and stack traces to relevant lines; keep the last few turns verbatim and compress older ones (rolling summary).

**ISOLATE: separate concerns**
- Why: mixed topics pollute each other.
- How: one chat per task; separate chats for planning vs coding; custom agents with limited tools; sub-agents that return only a short result; keep untrusted content (web pages, user input) clearly delimited from instructions.

**INSPECT: see what the model saw**
- Why: most "bad answers" are "missing or wrong context" problems.
- How: check the **References** list under each response; use Copilot's chat debug/output logs; ask "was the right file in the window?" before blaming the model; run a monthly `/context-audit`; test context changes on a few fixed examples.

### OS analogy

```
  LLM tool concept            Computer analogy
  ───────────────────         ───────────────────────────
  Context window        =     RAM (small, fast, volatile)
  Files in git          =     Disk (large, durable)
  Write                 =     Save to disk
  Select                =     Load the right pages into RAM
  Compress              =     Swap / garbage collection
  Isolate               =     Separate processes
  Inspect               =     Debugger
  You / the team        =     The operating system
```

---

## Level 4: Architecture: where each .md file fits

This is the heart of the design. Files differ in **how often they change** and **when they get loaded**. Match each file to the right load mechanism.

### 4.1 The big picture

```
┌─────────────────────────── DISK: your repo (durable, versioned, shared) ───────────────────────────┐
│                                                                                                    │
│  ALWAYS LOADED                                                                                     │
│  └─ .github/copilot-instructions.md      short rules + pointers to details                         │
│                                                                                                    │
│  LOADED BY FILE PATTERN (automatic, scoped)                                                        │
│  └─ .github/instructions/*.instructions.md      applyTo: "src/api/**" etc.                         │
│                                                                                                    │
│  LOADED ON DEMAND (you or a slash command attaches them)                                           │
│  ├─ context/project.md        architecture, stack, how to run                                      │
│  ├─ context/conventions.md    coding standards                                                     │
│  ├─ context/status.md         what the team is doing now                                           │
│  ├─ context/glossary.md       domain terms                                                         │
│  ├─ context/decisions/*.md    one ADR per lasting decision                                         │
│  └─ context/work/<task>.md    living note for ONE task (your cross-day memory)                     │
│                                                                                                    │
│  NEVER LOADED BY DEFAULT                                                                           │
│  └─ context/archive/          finished work (searchable if needed)                                 │
│                                                                                                    │
│  WORKFLOW AUTOMATION (the "verbs" as commands)                                                     │
│  └─ .github/prompts/*.prompt.md   /start-task /save-context /resume /promote-decision              │
│                                    /finish-task /context-audit                                     │
└────────────────────────────────────────────┬───────────────────────────────────────────────────────┘
                                             │  selective loading (SELECT)
                                             ▼
┌────────────────────────── CONTEXT WINDOW (RAM: small, per request) ───────────────────────────────┐
│  system prompt + instructions + selected context files + attached code + recent chat + question    │
└────────────────────────────────────────────┬───────────────────────────────────────────────────────┘
                                             ▼
                                       ┌──────────┐
                                       │   LLM    │──► answer / code
                                       └──────────┘
                                             │
                                             ▼
                       /save-context, /promote-decision, /finish-task  (WRITE + COMPRESS)
                                             │
                                             └────► back to DISK  (this loop makes it STATEFUL)
```

### 4.2 Layers by rate of change

| Layer | Files | Changes | Loaded | Purpose |
|---|---|---|---|---|
| Rules (always-on) | `copilot-instructions.md` | Rarely | Every request | Non-negotiables + pointers |
| Scoped rules | `instructions/*.md` | Rarely | When matching files are in play | Area-specific standards |
| Stable knowledge | `project.md`, `conventions.md`, `glossary.md`, `decisions/` | Occasionally | On demand | Facts that don't change often |
| Semi-stable | `status.md` | Weekly | At task start | Current focus |
| Volatile | `work/<task>.md` | Every session | On `/resume` | Per-task state (the memory) |
| Dead | `archive/` | Never | Never by default | History kept out of the window |

### 4.3 What a single request looks like (assembly view)

Example: you open `src/api/orders.ts` and run `/resume order-refactor`.

```
 copilot-instructions.md ────────────┐   (always)
 backend.instructions.md ────────────┤   (matches src/api/**)
 context/work/order-refactor.md ─────┤   (from /resume)
 context/conventions.md  ────────────┼──►  WINDOW  ──►  LLM
 src/api/orders.ts (attached) ───────┤
 last few chat turns ────────────────┤
 your question ──────────────────────┘

 NOT loaded: archive/, unrelated modules, old chats, other tasks' notes
```

### 4.4 Design principles for the files

1. **Pointers, not copies.** `copilot-instructions.md` says "architecture: see `context/project.md`", it doesn't paste it.
2. **One source of truth per fact.** Duplicated facts drift and then clash.
3. **Separate by change rate.** Stable and volatile content never share a file.
4. **Short files.** Budget: instructions about 40-100 lines; work notes about 300 words; other files under 150 lines.
5. **Everything in git.** Context is code: reviewed, versioned, blameable.

---

## Level 5: Making it stateful: save and resume across days

**Problem:** "I stop on Tuesday and come back Friday. The model must continue where I left off."

**Fix:** One living note per task, updated by `/save-context`, loaded by `/resume`, with a **reality check** against git.

### 5.1 Lifecycle of a task

```
 Day 1        Day 2-3         Day 4                 Day 6
  │            (away)           │                     │
  ▼                             ▼                     ▼
/start-task                  /resume               /promote-decision
  │                          (NEW chat)             /finish-task
  ▼                             │                     │
 work                          ▼                     ▼
  │                          verify note          decisions → context/decisions/
  ▼                          vs git               note → context/archive/
/save-context                   │                 status.md updated
  │                             ▼
  ▼                            work
context/work/task.md            │
(committed to git) ◄────────────┘
                          /save-context (merge, not append)
```

### 5.2 The note (template)

```markdown
# Task: <name>
Last updated: <date>
Branch: <branch> | Last commit: <short hash>

## Goal
## Current state
## Decisions made (with reasons)
## Key files
## Constraints and gotchas
## Open questions
## Next steps
## UNVERIFIED
```

### 5.3 Why each design choice exists

| Choice | Reason |
|---|---|
| One file per task, **merged** on save | One place to read after days; avoids a growing diary |
| Max ~300 words | Forces compression; keeps window cost low |
| Branch + commit in header | Lets `/resume` detect that code moved on |
| Reality check on resume (`git status`, open key files) | A stale note trusted blindly is worse than no note |
| UNVERIFIED section | Stops guesses becoming facts (prevents poisoning) |
| "No code edits until I confirm" | You correct the model's understanding first |
| Committed with the branch | Teammates can resume your task too |

### 5.4 Daily usage

**Stopping:** `/save-context` → enter task name → skim the note for 30 seconds and fix errors → commit.
**Returning:** open a **new chat** → `/resume` → enter task name → read the summary, correct it → say "go".
**Mid-task checkpoint:** chat getting long or drifting? `/save-context`, then continue in a fresh chat with `/resume`.

### 5.5 Fallback when slash commands are unavailable

Some VS Code versions or org policies disable prompt files. Use these two short messages (easy to retype):

**Save:**
```
Update context/work/<task>.md (create if missing): goal, current state,
decisions with reasons, key files, gotchas, open questions, next steps,
unverified. Merge with existing content, max 300 words, drop exploration.
```

**Resume:**
```
Read context/work/<task>.md, check git status against it, tell me what
is stale, and propose the next step. Don't edit code until I confirm.
```

---

## Level 6: Scaling to a team

### 6.1 What breaks at team scale, and the fix

| Problem | Fix |
|---|---|
| Everyone has a private setup | Commit all context and prompts to the repo |
| Nobody updates the notes | PR template checklist; `/finish-task`; owner |
| Notes rot over time | Monthly `/context-audit`; archive old work |
| Always-on file bloats | Hard line budget; move detail into scoped instructions |
| Wrong facts become "permanent" | Human review of every change to `project.md`, `decisions/`, instructions |
| Org blocks copy/paste of long prompts | Provide prompts as downloadable `.md` files; keep retypeable short fallbacks |
| Different tools in use | Optional `AGENTS.md` as a shared entry point that other tools read |

### 6.2 Skills vs other mechanisms

Skills (a folder with a `SKILL.md` loaded on demand) are good for **procedures**, not memory.

| Need | Best mechanism |
|---|---|
| Always-true rules | `copilot-instructions.md` (or `AGENTS.md`) |
| Rules for specific areas | Scoped `.instructions.md` with `applyTo` |
| Repeatable workflows (save, resume, audit) | Prompt files, or skills where supported |
| Project knowledge and decisions | Versioned markdown in `context/` |
| Large or fast-changing knowledge (wiki, tickets, DB schema) | MCP servers or RAG: retrieve, don't copy |
| Enforcement | PR template, CI checks, hooks |

### 6.3 Automation ladder (adopt gradually)

```
 Level A  Manual commands        /save-context, /resume      ◄── start here
 Level B  Guardrails             PR checklist, CI warning when src/ changes but context/ doesn't
 Level C  Scheduled maintenance  Weekly Action: archive stale notes, open a PR for human review
 Level D  Pipeline               Action promotes durable facts from notes/PRs into project.md
                                 and decisions/, flags contradictions, human approves
```

Copilot Chat has no session-end hook, so Level A relies on habit and Level B exists to nudge it.

### 6.4 Ownership

- A rotating owner for `context/` (unowned context rots faster than unowned code).
- Changes to context files go through PRs like code.

---

## Level 7: Advanced techniques

| Technique | What it is | When to use |
|---|---|---|
| **Rolling summary** | Keep last N turns verbatim; summarize everything older | Long single-chat sessions |
| **Retrieval (RAG)** | Embed docs/code; fetch top-k relevant chunks per question | Knowledge too big to attach |
| **MCP servers** | Connect live sources (Jira, wiki, DB schema) via `.vscode/mcp.json` | Fast-changing external info |
| **Sub-agents** | Separate agent with a clean window returns only a short result | Big research or exploration tasks |
| **Custom agents/modes** | Role-specific instructions and tool limits (planner, reviewer) | Different phases of work |
| **Tool output trimming** | Pass only relevant log/stack-trace lines | Debugging sessions |
| **Token budgeting** | Set sizes for always-on, per-task, and history portions | Preventing silent truncation |
| **Evals** | A few fixed prompts to compare answers before/after a context change | Proving a change helped |
| **Prompt-injection hygiene** | Delimit untrusted content (web pages, user input); never treat it as instructions | Anything that fetches external text |
| **Progressive disclosure** | Short index first, details loaded only if needed | Large `context/` folders |

### Token budget example

```
 Window (illustrative; check your model's real limit)
 ├─ Always-on instructions ........ small, fixed (about 5%)
 ├─ Task context (notes/files) .... about 20-30%
 ├─ Code attached ................. about 20-30%
 ├─ Chat history .................. cap it; compress when it grows
 └─ Room for the answer ........... always reserve
```

---

## Master issue and fix table

Every issue raised in this discussion, with the fix:

| # | Issue | Root cause | Fix | Where |
|---|---|---|---|---|
| 1 | Re-explaining my work in every chat | No durable memory | Write knowledge to `context/` and `copilot-instructions.md` | L3, L4 |
| 2 | Copilot can't remember old chats | Stateless; new chat = empty window | External notes + `/resume` | L0, L5 |
| 3 | Old history is long and noisy | History grows, window doesn't | Compress to a handoff note, start a fresh chat | L3 |
| 4 | Only bring required context | Irrelevant files cause confusion | `#file`, scoped instructions, retrieval | L3, L4 |
| 5 | How to maintain write/select/compress/isolate/inspect | No workflow | Five-verb loop mapped to commands | L3 |
| 6 | Need to scale to the whole team | Private, inconsistent setups | Commit structure to git; owner; PR checklist | L6 |
| 7 | Skills or something better? | Mixed-up mechanisms | Skills for procedures, markdown for memory, MCP/RAG for big sources | L6 |
| 8 | Resume after days | Context lived only in chat | One living note per task, merged on save | L5 |
| 9 | Stale note misleads the model | Code moved on | Reality check against git in `/resume` | L5 |
| 10 | Model's guesses become "facts" | Poisoning | UNVERIFIED section; review every save | L2, L5 |
| 11 | Instructions file bloats | No budget | Keep short; pointers; scoped files | L4, L6 |
| 12 | Contradictory notes | Duplicated facts | One source of truth; `/context-audit` | L2, L6 |
| 13 | Can't copy long prompts in the org | Copy restrictions | Downloadable `.md` files; short retypeable fallbacks | L5, L6 |
| 14 | Slash commands don't appear | Prompt files disabled or version differences | Manual fallback messages; attach file with `#file` | L5 |
| 15 | No session-end hook | Tool limitation | Habit + PR checklist + scheduled Action | L6 |
| 16 | Unowned context rots | No maintainer | Rotating owner; monthly audit | L6 |
| 17 | Wrong answers, unclear why | Can't see the context | Inspect: References list, debug logs, "was the right file attached?" | L3 |
| 18 | Feature names change between versions | Fast-moving tools | Principles stay fixed; verify names in current docs | all |

---

## Folder structure (final)

```
your-repo/
├── .github/
│   ├── copilot-instructions.md          # always-on, short
│   ├── pull_request_template.md         # "context updated?" checklist
│   ├── instructions/                    # scoped rules by applyTo pattern
│   │   ├── frontend.instructions.md
│   │   ├── backend.instructions.md
│   │   └── tests.instructions.md
│   └── prompts/                         # slash commands
│       ├── start-task.prompt.md
│       ├── save-context.prompt.md
│       ├── resume.prompt.md
│       ├── promote-decision.prompt.md
│       ├── finish-task.prompt.md
│       └── context-audit.prompt.md
├── .vscode/
│   ├── settings.json                    # enable prompt files + instructions
│   └── mcp.json                         # optional: external sources
└── context/
    ├── README.md                        # index
    ├── project.md                       # stable architecture/stack
    ├── conventions.md                   # standards
    ├── status.md                        # current focus
    ├── glossary.md                      # domain terms
    ├── decisions/                       # ADRs
    ├── work/                            # one living note per task
    │   ├── _template.md
    │   └── <task>.md
    └── archive/                         # finished work
```

---

## Command cheat sheet

| Situation | Command | Verb |
|---|---|---|
| Starting a new task | `/start-task` | Select |
| Stopping, or chat is getting long | `/save-context` | Write + Compress |
| Back after days (new chat) | `/resume` | Select |
| Made a lasting decision | `/promote-decision` | Write |
| Task finished | `/finish-task` | Write + Isolate (archive) |
| Monthly health check | `/context-audit` | Inspect |
| Answer looks wrong | Check **References** under the response | Inspect |

---

## Rollout roadmap (what to adopt when)

| Stage | Do this | Time | Payoff |
|---|---|---|---|
| 1 | Save and resume only (`work/_template.md`, `/save-context`, `/resume`) | Hours | Never lose a task's thread |
| 2 | Add `project.md`, `conventions.md`, `status.md`, short `copilot-instructions.md` | A day | Stop re-explaining the project |
| 3 | Add scoped instructions, `/start-task`, `/promote-decision`, `/finish-task` | A few days | Cleaner, area-specific answers |
| 4 | Add PR template, `/context-audit`, an owner | A week | Context stays healthy |
| 5 | Add CI nudges, scheduled archiving, MCP sources | As needed | Scales with the team |

Start at stage 1. Most of the value comes early.

---

## Anti-patterns to avoid

- Pasting the whole repo or whole docs "just in case".
- One giant chat for everything.
- A 500-line `copilot-instructions.md`.
- Appending to notes forever instead of merging.
- Trusting a saved note without checking it against the code.
- Storing the same fact in three files.
- Letting an AI promote facts into permanent docs without human review.
- Blaming the model before inspecting what it was given.

---

## Quick self-check (weekly)

- [ ] Can a teammate resume my task from `context/work/` alone?
- [ ] Is `copilot-instructions.md` under about 100 lines?
- [ ] Did I verify the last saved note before committing it?
- [ ] Are lasting decisions in `context/decisions/`?
- [ ] Are finished tasks archived?
- [ ] When an answer was wrong, did I check what was in the window first?

---

## Glossary

| Term | Meaning |
|---|---|
| Context window | The finite text the model reads on each request |
| Token | A chunk of text (roughly a word fragment) the model processes |
| Stateless | Retains nothing between requests |
| Handoff note | A short summary used to continue work in a fresh chat |
| ADR | Architecture Decision Record: a short note of a decision and why |
| RAG | Retrieval-augmented generation: fetch relevant chunks into the window per question |
| MCP | Model Context Protocol: a standard way to connect tools and data sources |
| Poisoning / distraction / confusion / clash | The four context failure modes (Level 2) |

---

## Final note

Exact names and settings (prompt files, `mode`, `applyTo`, `${input:...}` variables, agents/chat modes, instruction locations, MCP config) change between VS Code and Copilot releases. The **principles and architecture** in this guide stay the same; check the current Copilot customization docs for the exact syntax in your version.
