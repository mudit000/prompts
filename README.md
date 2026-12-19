# Context Engineering for GitHub Copilot

> Give your AI assistant a memory that survives new chats, long breaks, and team handoffs.

## The problem

LLMs like GitHub Copilot Chat are **stateless**. Every new chat starts with an empty context window, so the model knows only what is placed in front of it right now. In day-to-day work this shows up as:

- Re-explaining the project, stack, and conventions in every chat
- Copilot forgetting yesterday's decisions, or last week's task
- Long chats that drift, repeat old mistakes, or contradict themselves
- Starting work again from scratch after a few days away
- Different teammates getting different answers because each supplies different context

## The objective

Make Copilot **stateful and consistent** across sessions and across the team, without relying on chat history.

We do this with **context engineering**: deciding what goes into the model's window on every request. The approach is to keep a small, curated, durable source of truth in the repo and load only what the current task needs.

Success looks like:

| Goal | Outcome |
|---|---|
| Stop re-explaining | Project knowledge lives in versioned files Copilot loads automatically or on demand |
| Resume after days | One living note per task; `/resume` restores where you left off |
| Keep context clean | Only relevant context is loaded; old noise is compressed or archived |
| Work as a team | Same setup, same rules, reviewed in PRs like code |
| Stay trustworthy | Notes are checked against git; guesses are marked UNVERIFIED |

## The five verbs (and where they come from)

The common vocabulary for context engineering comes from LangChain's "Context Engineering for Agents", which groups strategies into four buckets: **write, select, compress, isolate**. This project adds a fifth, **inspect**.

| Verb | Meaning | Origin |
|---|---|---|
| Write | Persist context outside the window (files, notes, memory) | LangChain's four buckets |
| Select | Load only what the current task needs | LangChain's four buckets |
| Compress | Shrink what must stay (summaries, trimmed logs) | LangChain's four buckets |
| Isolate | Keep concerns separate (one chat per task, sub-agents) | LangChain's four buckets |
| Inspect | Check what the model actually saw and fix the source | **Our addition**, borrowed from evals and observability practice |

Two honest notes:

- **This is a widely used framing, not an official standard.** No formal standard for context engineering exists. Anthropic describes the same problem as curating a finite attention budget, using techniques such as compaction, structured note-taking, just-in-time loading, and sub-agents.
- **The verbs are strategies, not a fixed sequence.** The sources present them as parallel tools to apply as needed. The flow diagrams in this repo show *our recommended workflow*, not an industry-defined pipeline.

Both sources are written mainly for people building agents. Applying them to Copilot Chat in a repo is an adaptation: the principles carry over, but the folder structure and slash commands here are this project's own design.

## How context helps the LLM, end to end

<p align="center">
  <img src="./context-flow-animated.svg" alt="Animated flow: files in the repo are selected into the context window, read by the LLM, produce an output that fits the project, are inspected, and are compressed and written back to the files" width="100%">
</p>

An HD still version for slides is in [`context-flow-still.png`](./context-flow-still.png).

**What the animation shows**

1. **Write and store:** knowledge lives in versioned files in the repo, not in chat.
2. **Select and assemble:** for each request, only the relevant files are loaded into the context window. Finished work in `archive/` is never loaded.
3. **LLM:** the model reads everything in the window and nothing outside it.
4. **Output:** answers fit your stack, rules, and past decisions.
5. **Inspect:** if an answer is wrong, check what was in the window and fix the file, not the prompt.
6. **Compress and write back:** `/save-context` merges what was learned into the task note, so the next chat starts informed. This loop is what makes the setup stateful.

**Same request, with and without context**

Request, Friday, in a brand-new chat: *"Add a refund endpoint to the orders API."*

| | Without context | With context |
|---|---|---|
| Window contains | System prompt plus your one line | Rules, scoped standards, task note, decisions, attached code, your request |
| The LLM must | Guess the language, database, framework, error format | Use what the files say |
| Typical result | Generic code, invented helpers, wrong error shape | Endpoint in the right file using your repository pattern, validation, and error format |
| Your effort | Re-explain and correct 3 to 4 times | Review and commit |

## Context engineering as a RAG pipeline

RAG (retrieval-augmented generation) means: store knowledge outside the model, retrieve the relevant pieces at question time, put them in the prompt, then generate. RAG is not a rival to context engineering. It is the **select** part of it. Write, compress, and isolate cover things a plain RAG pipeline doesn't.

**A standard RAG pipeline**

```
OFFLINE (when knowledge changes)
  Sources -> Load -> Chunk -> Embed -> Index

ONLINE (every question)
  Question -> Retrieve top-k -> (filter / rerank)
           -> Build prompt: [instructions] + [retrieved chunks] + [question]
           -> LLM -> Answer
           -> Evaluate and log
```

**Where your files sit in it**

```
KNOWLEDGE BASE (the repo)
  Policy layer     .github/copilot-instructions.md
  Scoped rules     .github/instructions/*.instructions.md   (applyTo patterns)
  Reference docs   context/project.md, conventions.md, glossary.md
  Decisions        context/decisions/*.md
  Task memory      context/work/<task>.md   <-- written back by /save-context
  Source code      src/**
  Excluded         context/archive/
        |
        v   RETRIEVAL: four ways content gets in
  1 Always inject    copilot-instructions.md        no retrieval, every request
  2 Metadata filter  instructions/*.md via applyTo  rule match on file pattern
  3 Direct lookup    #file, /resume <task>          key -> document
  4 Search           #codebase, @workspace, MCP     semantic or keyword search
        |
        v
  PROMPT ASSEMBLY (the context window) -> LLM -> answer or code
        |
        +--> EVALUATE (Inspect): References list, /context-audit
        +--> WRITE-BACK (memory): /save-context, /promote-decision, /finish-task
                                  -> back to the knowledge base
```

**Concept mapping**

| RAG concept | Your equivalent |
|---|---|
| Knowledge base | The repo: `context/`, instructions, code |
| Loading and chunking | Short, single-topic files with clear headings; each small file is effectively a chunk |
| Metadata filtering | `applyTo` patterns, folder names, keeping `archive/` out |
| Index | Git plus Copilot's own workspace search (details vary by Copilot version) |
| Retrieval | `#file` and `/resume` (explicit lookup), `#codebase` and `@workspace` (search), scoped instructions (rule-triggered) |
| System prompt | `copilot-instructions.md`, injected on every request |
| Prompt assembly | The context window |
| Evaluation | The References list, `/context-audit` |
| Index refresh | Updating files and committing them |
| Memory (not in basic RAG) | `context/work/<task>.md`, written back after each session |

**RAG problems and their fixes here**

| RAG problem | Cause | Fix |
|---|---|---|
| Missing recall | Right info not attached, matched, or indexed | Attach with `#file`, widen `applyTo`, add a pointer in `copilot-instructions.md` |
| Low precision | Broad searches, huge files | Select specific files, keep files short, use scoped instructions |
| Stale knowledge | Docs behind the code | `/resume` checks git; monthly `/context-audit` |
| Conflicting chunks | Same fact in two places | One source of truth per fact |
| Chunks too big or small | Poor file design | One topic per file, under about 150 lines |
| Poisoned corpus | A wrong fact written into memory | Review every save; UNVERIFIED section |

**Where the analogy breaks**

- **Mostly deterministic.** Classic RAG retrieves by vector similarity. Most routing here is explicit (always-on, file pattern, or name), which is more predictable and easier to debug but needs a human to maintain it.
- **Read and write.** A basic RAG knowledge base is read-only. This one has a write path, so it is agent memory as well as retrieval.
- **An always-on layer.** `copilot-instructions.md` is prepended every time rather than retrieved, so it must stay short.
- **Whole files, not tuned chunks.** You don't control Copilot's chunking or embedding. File size, structure, and naming are your levers.

**When to add a real vector RAG layer.** The current setup works while the relevant knowledge fits in a few dozen files. Add a retrieval server when you have material too large to attach by hand (hundreds of wiki pages, tickets, API docs, runbooks). Connect it through MCP, and keep the curated `context/` files as the trusted core.

## What's in this repo

Read and use these in order:

| # | File | What it is | Use it when |
|---|---|---|---|
| 1 | [`context-engineering-end-to-end.md`](./context-engineering-end-to-end.md) | The concept guide, from Level 0 (LLMs have no memory) to advanced techniques, with diagrams and a master table of issues and fixes | You want to understand **why** this is needed and how the pieces fit |
| 2 | [`setup-save-resume-context-prompt.md`](./setup-save-resume-context-prompt.md) | A paste-ready prompt that creates the minimal save and resume system (`/save-context`, `/resume`, task note template) | You want the **fastest start**: memory across days in a few hours |
| 3 | [`setup-full-context-structure-prompt.md`](./setup-full-context-structure-prompt.md) | A paste-ready prompt that generates the complete structure. Save and resume is Phase 1 of it | You want the **full team setup** |
| - | [`context-flow-animated.svg`](./context-flow-animated.svg) and [`context-flow-still.png`](./context-flow-still.png) | The animated end-to-end diagram and an HD still | Embedded above; reuse in slides and docs |

## Quick start

1. **Read** the Level 0 to Level 4 sections of the end-to-end guide (about 15 minutes).
2. **Open** Copilot Chat in VS Code and switch to **Agent mode**.
3. **Paste** the prompt from `setup-save-resume-context-prompt.md`. This gives you memory across days.
4. **Test it:** run `/save-context` and enter a task name (letters, numbers, hyphens, underscores; for example your branch name). Open a new chat, run `/resume` with the same name.
5. **Expand** later by pasting the full-structure prompt (it skips files that already exist).
6. **Commit** everything so the team shares it.

## The resulting structure

```
your-repo/
├── .github/
│   ├── copilot-instructions.md      # always-on rules, kept short
│   ├── pull_request_template.md     # "context updated?" checklist
│   ├── instructions/                # scoped rules by file pattern
│   └── prompts/                     # slash commands
│       ├── start-task.prompt.md
│       ├── save-context.prompt.md
│       ├── resume.prompt.md
│       ├── promote-decision.prompt.md
│       ├── finish-task.prompt.md
│       └── context-audit.prompt.md
└── context/
    ├── project.md                   # stack, architecture
    ├── conventions.md               # coding standards
    ├── status.md                    # current focus
    ├── glossary.md
    ├── decisions/                   # one record per lasting decision
    ├── work/                        # one living note per task
    └── archive/                     # finished work
```

## Everyday commands

| Situation | Command |
|---|---|
| Starting a new task | `/start-task` |
| Stopping, or chat is getting long | `/save-context` |
| Back after days (use a new chat) | `/resume` |
| Made a lasting decision | `/promote-decision` |
| Task finished | `/finish-task` |
| Monthly health check | `/context-audit` |
| Answer looks wrong | Check the **References** under the response, then ask whether the right file was in the window |

## Design principles

1. **Chat is temporary, files are permanent.** Anything worth keeping goes into the repo.
2. **Less is more.** Load the smallest set of high-signal context the task needs.
3. **One source of truth per fact.** Duplicates drift and then contradict each other.
4. **Pointers, not copies.** Always-on files link to details instead of pasting them.
5. **Verify before trusting.** Saved notes are checked against git; guesses are marked UNVERIFIED.
6. **Humans review memory.** Changes to durable context go through PRs, so wrong facts don't become permanent.
7. **Context is code.** Versioned, reviewed, owned.

## Team guidelines

- Assign a **rotating owner** for `context/`.
- Keep `copilot-instructions.md` under about 100 lines and work notes around 300 words.
- Add the "context updated?" checklist to your PR template.
- Run `/context-audit` monthly to catch stale or conflicting content.
- Archive finished work with `/finish-task`.

## Known limitations

- Copilot Chat has no session-end hook, so `/save-context` can't run automatically. The PR checklist and scheduled maintenance exist to compensate.
- Prompt files, `mode`, `applyTo`, `${input:...}` variables, and agent/chat-mode names change between VS Code and Copilot versions. The principles stay the same; check the current Copilot customization docs for exact syntax.
- Some orgs disable prompt files. Each guide includes short manual fallback messages that work in any chat.
- This reduces forgetting but doesn't remove the need to review model output.

## Suggested adoption path

| Stage | Adopt | Effort |
|---|---|---|
| 1 | Save and resume only | Hours |
| 2 | Project knowledge files and a short instructions file | A day |
| 3 | Scoped instructions and workflow commands | A few days |
| 4 | PR checklist, audit command, owner | A week |
| 5 | MCP/RAG sources and scheduled maintenance | As needed |

Start at stage 1. Most of the value comes early.

## Sources and further reading

- LangChain, [Context Engineering for Agents](https://www.langchain.com/blog/context-engineering-for-agents): the write, select, compress, isolate taxonomy.
- Anthropic, [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents): context as a finite attention budget; compaction, structured note-taking, just-in-time retrieval, sub-agents.
- The failure modes used in the end-to-end guide (poisoning, distraction, confusion, clash) come from Drew Breunig's writing on long-context failures; verify the original before citing.
- The "LLM as operating system" analogy is attributed to Andrej Karpathy in the LangChain post.

## Contributing

Treat these files like code: propose changes in a PR, keep them short, and remove anything outdated rather than adding exceptions.
