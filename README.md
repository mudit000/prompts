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

## The five verbs

The whole approach reduces to five actions:

```
WRITE  ->  SELECT  ->  COMPRESS  ->  ISOLATE  ->  INSPECT
persist    load only   shrink        separate      check what the
to files   what's      what stays    chats and     model actually
           needed                    agents        saw
```

## What's in this repo

Three documents, meant to be read and used in this order:

| # | File | What it is | Use it when |
|---|---|---|---|
| 1 | [`context-engineering-end-to-end.md`](./context-engineering-end-to-end.md) | The concept guide, from Level 0 (LLMs have no memory) to advanced techniques. Includes diagrams, the architecture of where each `.md` file fits, and a master table of issues and fixes | You want to understand **why** this is needed and how the pieces fit together |
| 2 | [`setup-save-resume-context-prompt.md`](./setup-save-resume-context-prompt.md) | A paste-ready prompt that creates the minimal save and resume system (`/save-context`, `/resume`, task note template) | You want the **fastest start**: memory across days in a few hours |
| 3 | [`setup-full-context-structure-prompt.md`](./setup-full-context-structure-prompt.md) | A paste-ready prompt that generates the complete structure: project knowledge, instructions, workflow commands, PR checklist. Save and resume is Phase 1 of it | You want the **full team setup** |

## Quick start

1. **Read** the Level 0 to Level 4 sections of the end-to-end guide (about 15 minutes).
2. **Open** Copilot Chat in VS Code and switch to **Agent mode**.
3. **Paste** the prompt from `setup-save-resume-context-prompt.md`. This gives you memory across days.
4. **Test it:** run `/save-context`, open a new chat, run `/resume`.
5. **Expand** later by pasting the full-structure prompt (it skips files that already exist).
6. **Commit** everything so the team shares it.

## The architecture at a glance

```
DISK (repo, durable, shared)                      CONTEXT WINDOW (per request)
-----------------------------                     ----------------------------
.github/copilot-instructions.md   [always]  --->
.github/instructions/*.md         [by file]  --->    instructions
context/project.md, conventions   [on demand] ->    + selected context files
context/work/<task>.md            [on /resume] ->    + attached code
context/archive/                  [never]            + recent chat + question
        ^                                                     |
        |                                                     v
        +-------- /save-context, /promote-decision <---------LLM
                  (write back = this is what makes it stateful)
```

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
| 5 | CI nudges, scheduled archiving, MCP/RAG sources | As needed |

Start at stage 1. Most of the value comes early.

## Contributing

Treat these files like code: propose changes in a PR, keep them short, and remove anything outdated rather than adding exceptions.
