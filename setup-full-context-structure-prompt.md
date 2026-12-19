# Setup Prompt: Full Context Engineering Structure (GitHub Copilot in VS Code)

The save and resume system is **Phase 1** of this prompt. If you already ran the earlier save/resume prompt, the agent is told to skip files that exist and only add what is missing.

## How to use

1. Open Copilot Chat in VS Code and switch to **Agent mode**.
2. Paste the prompt below and send it.
3. Review the created files. Pay special attention to `context/project.md` and `context/conventions.md`, which the agent fills from your repo and marks `TODO` where it is unsure.
4. Fix anything wrong, then commit so the whole team gets it.

---

## The prompt

```
Set up a context engineering system in this repo for GitHub Copilot Chat
in VS Code. Goal: Copilot keeps useful context across chats and days,
loads only what a task needs, and the whole team shares the same setup.

General rules:
- Do NOT overwrite existing files. If one exists, skip it and tell me.
- Inspect the repo first (package files, folders, README) to detect the
  stack. Where you cannot determine something, write "TODO: confirm"
  instead of guessing.
- Keep every file short and terse.
- At the end, print the folder tree and a 10-line usage guide.

PHASE 1: Save and resume (core memory)

1. context/work/_template.md with sections: Task, Last updated,
   Branch and last commit, Goal, Current state, Decisions made (with
   reasons), Key files, Constraints and gotchas, Open questions,
   Next steps, UNVERIFIED.

2. .github/prompts/save-context.prompt.md (frontmatter: mode: agent,
   description). Input ${input:task}. Create or update
   context/work/<task>.md from the template based on our conversation.
   MERGE with an existing note: keep what is valid, remove what is
   obsolete, never append a diary. Max 300 words. Keep goal, decisions
   with reasons, state, key files, gotchas, open questions, next steps.
   Drop exploration and failed attempts unless the lesson prevents a
   repeat mistake. Run git branch --show-current and
   git log -1 --format=%h for the header and list uncommitted files.
   Put assumptions under UNVERIFIED. Show me the note, touch no other
   files.

3. .github/prompts/resume.prompt.md (frontmatter: mode: agent,
   description). Input ${input:task}. Read context/work/<task>.md, run
   git status and git log --oneline -10, open the Key files to verify
   the note still matches the code. Reply with: where we left off
   (3-4 lines), what changed since the note, anything stale or wrong,
   proposed next step. Do not edit code until I confirm.

PHASE 2: Durable project knowledge (context/)

4. context/README.md: index explaining what each file is for and how
   often it changes (stable, semi-stable, volatile, dead).
5. context/project.md: goal, stack, architecture overview, main
   modules, how to run and test. Fill from the repo.
6. context/conventions.md: coding standards, naming, patterns, error
   handling, testing approach. Infer from existing code.
7. context/status.md: current focus, in-progress work, blockers.
   Keep under 30 lines.
8. context/glossary.md: domain terms (start with a few from the code).
9. context/decisions/_template.md: short ADR format (Context,
   Decision, Reason, Consequences) and context/decisions/README.md.
10. context/archive/.gitkeep for finished or old notes.

PHASE 3: Always-on and scoped instructions (.github/)

11. .github/copilot-instructions.md: max 40 lines, sent with every
    request. Include stack summary, pointers to context/project.md,
    context/conventions.md and context/status.md (not their contents),
    plus rules: never invent APIs or file paths, ask when unsure, mark
    unverified claims "UNVERIFIED", read context/status.md before large
    changes.
12. .github/instructions/ with scoped files using frontmatter
    applyTo (detect real folders from the repo, for example frontend,
    backend, tests). Each file max 20 lines of rules for that area only.

PHASE 4: Workflow prompts (.github/prompts/)

13. start-task.prompt.md: input ${input:task}. Read context/project.md,
    context/status.md and any related note in context/work/. Reply with
    the goal as you understand it, relevant files, and open questions.
    Do not code yet. Use this for NEW tasks (resume is for existing).
14. promote-decision.prompt.md: take a decision from this chat or a
    work note and write it as an ADR in context/decisions/ using the
    template, with the next number. Show me before saving.
15. finish-task.prompt.md: input ${input:task}. Promote lasting
    decisions to context/decisions/, update context/status.md, then
    move context/work/<task>.md to context/archive/. Show a summary
    of changes first and wait for my confirmation.
16. context-audit.prompt.md: review context/ and
    .github/copilot-instructions.md. Report contradictions, facts that
    no longer match the code, duplicated content, files over 150 lines,
    and work notes older than 30 days. Output a table, make no edits.

PHASE 5: Team guardrails

17. .github/pull_request_template.md (if none exists, otherwise tell me
    what to add): include a checklist with "context/status.md and
    context/work note updated" and "decision recorded in
    context/decisions/ if applicable".
18. .vscode/settings.json (merge, do not replace existing settings):
    enable prompt files and instruction file usage for Copilot Chat.
    Tell me the exact setting names you used, since they vary by
    VS Code version.

Finally: list all files created, all files skipped, and every TODO I
need to fill in.
```

---

## What gets created

```
your-repo/
├── .github/
│   ├── copilot-instructions.md
│   ├── pull_request_template.md
│   ├── instructions/
│   │   ├── frontend.instructions.md      (names depend on your repo)
│   │   ├── backend.instructions.md
│   │   └── tests.instructions.md
│   └── prompts/
│       ├── save-context.prompt.md        ← Phase 1
│       ├── resume.prompt.md              ← Phase 1
│       ├── start-task.prompt.md
│       ├── promote-decision.prompt.md
│       ├── finish-task.prompt.md
│       └── context-audit.prompt.md
├── .vscode/
│   └── settings.json
└── context/
    ├── README.md
    ├── project.md
    ├── conventions.md
    ├── status.md
    ├── glossary.md
    ├── decisions/
    │   ├── README.md
    │   └── _template.md
    ├── work/
    │   ├── _template.md                  ← Phase 1
    │   └── <task>.md                     (created by /save-context)
    └── archive/
```

## Which command when

| Situation | Command |
|---|---|
| Starting a brand new task | `/start-task` |
| Stopping work, chat getting long | `/save-context` |
| Coming back after days | `/resume` (in a new chat) |
| Made a lasting decision | `/promote-decision` |
| Task is done | `/finish-task` |
| Monthly health check | `/context-audit` |

## Tips

- **If the prompt is too long for one go,** run it phase by phase. Paste the general rules plus one phase at a time. Phase 1 alone gives you most of the value.
- **Review `project.md` and `conventions.md` carefully.** The agent infers them from code, and these files shape every future answer.
- **Keep `copilot-instructions.md` under about 40 to 100 lines.** It is sent with every request, so bloat hurts quality.
- **Assign an owner** for `context/` and run `/context-audit` monthly.
- **If slash commands don't appear,** prompt files may be disabled by your VS Code version or org policy. The files are still useful: attach them with `#file` and say "follow this prompt".
- Setting names and frontmatter fields (`mode`, `applyTo`, variables like `${input:task}`) change between VS Code releases. Check the current Copilot customization docs if something doesn't load.
