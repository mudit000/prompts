# Setup Prompt: Save and Resume Context (GitHub Copilot in VS Code)

## How to use

1. Open Copilot Chat in VS Code and switch to **Agent mode** (so it can create files).
2. Paste the prompt below and send it.
3. Check that the three files were created. Open the two `.prompt.md` files and confirm the frontmatter is at the very top.
4. Test: type `/save-context` and enter a task name. Then open a **new chat**, type `/resume`, and enter the same task name.
5. Commit the files so teammates get them.

---

## The prompt

```
Set up a save-and-resume context system in this repo so that I can stop
work, come back after days, and have you continue with full context.

Create these files:

1. context/work/_template.md with these sections:
   Task, Last updated, Branch and last commit, Goal, Current state,
   Decisions made (with reasons), Key files, Constraints and gotchas,
   Open questions, Next steps, UNVERIFIED.

2. .github/prompts/save-context.prompt.md (frontmatter: mode: agent,
   description). Takes input ${input:task}. Behavior:
   - Create or update context/work/<task>.md from the template based on
     our conversation.
   - If the file exists, MERGE: keep what is still valid, remove what is
     obsolete, add new decisions and state. Never append a diary.
   - Max 300 words, terse.
   - Keep goal, decisions with reasons, current state, key files,
     gotchas, open questions, next steps. Drop exploration and failed
     attempts unless the lesson prevents a repeat mistake.
   - Run git branch --show-current and git log -1 --format=%h for the
     header, and list uncommitted files under Current state.
   - Put anything assumed but not confirmed under UNVERIFIED.
   - Show me the final note and touch no other files.

3. .github/prompts/resume.prompt.md (frontmatter: mode: agent,
   description). Takes input ${input:task}. Behavior:
   - Read context/work/<task>.md.
   - Check reality: run git status and git log --oneline -10, and open
     the Key files to confirm the note still matches the code.
   - Reply with: where we left off (3-4 lines), what changed since the
     note was written, anything in the note that looks stale or wrong,
     and a proposed next step.
   - Do not edit code until I confirm.

Rules: do not modify any existing files. After creating the files, list
them and explain in 5 lines how I use /save-context and /resume.
```

---

## Fallback: if `/save-context` doesn't appear as a slash command

Your VS Code version or org policy may not have prompt files enabled. Skip the two `.prompt.md` files and use these two short messages instead.

**To save** (end of session):

```
Update context/work/<task>.md (create if missing): goal, current state,
decisions with reasons, key files, gotchas, open questions, next steps,
unverified. Merge with existing content, max 300 words, drop exploration.
```

**To resume** (new chat):

```
Read context/work/<task>.md, check git status against it, tell me what
is stale, and propose the next step. Don't edit code until I confirm.
```

---

## Habits that make it work

- **Save before closing, not after.** Treat `/save-context` like `git commit`.
- **Review every save.** Models sometimes write guesses as facts; that is why the template has an UNVERIFIED section.
- **Keep notes short.** If a note grows past about 400 words, condense it.
- **One task per note.** Mixed notes confuse the resume step.
- **When the task is done,** move the note to `context/archive/` and promote any lasting decisions into a permanent doc.

## Note

Prompt file support, the `mode:` field, and variables like `${input:task}` have changed across VS Code versions. If something doesn't run, check the current VS Code Copilot docs on prompt files, or use the fallback above.
