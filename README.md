# Project playbook

How to take any project from an idea to a finished product with Claude Code. Copy the parts you need and replace everything in `[BRACKETS]`.

**Two kinds of advice are in here.** Parts 1 to 9 are a method that was used on a real project. Part 10 is a list of improvements that were **not** tried there yet. Treat those as good ideas to test.

## Contents

1. [The idea in one minute](#1-the-idea-in-one-minute)
2. [Choose your size first](#2-choose-your-size-first)
3. [From idea to first step](#3-from-idea-to-first-step)
4. [Files to create](#4-files-to-create)
5. [How every step is done](#5-how-every-step-is-done)
6. [The rules, with reasons](#6-the-rules-with-reasons)
7. [Files to copy](#7-files-to-copy)
8. [Prompts to copy](#8-prompts-to-copy)
9. [What went wrong, and the fix](#9-what-went-wrong-and-the-fix)
10. [What to do better next time](#10-what-to-do-better-next-time)
11. [Checklists](#11-checklists)

---

## 1. The idea in one minute

- Claude forgets everything between chats. **So the project's memory lives in files**, not in the chat.
- Big tasks go wrong quietly. **So the work is cut into small steps**, one per chat.
- Claude can sound sure and be wrong. **So every claim needs proof**: a test, a number or a source.
- The one who wrote the work misses its mistakes. **So a fresh reviewer checks it.**
- Only you know what you want. **So you look at the result after each stage** and say yes or no.

## 2. Choose your size first

The full method is slow on purpose. Do not use all of it for a small thing.

| Size | Example | Use |
| --- | --- | --- |
| **Small**, up to a week | A script, a landing page, a class project | `CLAUDE.md`, build plan, progress, limitations. Tests for the main parts. No step pages |
| **Medium**, a few weeks | An app with login and a database | All of the above, plus git rules, pull requests, a fresh review and automatic checks |
| **Large or risky** | Health, money, safety, research, many users | Everything in this file |

**Risk matters more than size.** A small tool that handles money or health needs the strict version.

## 3. From idea to first step

1. **Write the idea in five lines.** Who has the problem, what it is, what they do today, what you will build, how you will know it worked.
2. **Check that the problem is real.** Find numbers and real stories, and talk to at least a few people who have it.
3. **Check who already solves it.** Look at products, open code and papers. Write what is still missing.
4. **Decide when you would stop.** For example: "If the test is not better than the simple way, I change the idea."
5. **Fix the big decisions.** Tools, budget, web or mobile, private or public, what you will *not* build.
6. **Test the riskiest part first** with a small experiment. Do this before any login page or design.
7. **Write the rules and the record files** (part 7).
8. **Write the build plan** in small steps and stages.
9. **Set up GitHub** with automatic checks.
10. **Start step 1** with the new chat prompt (part 8).

## 4. Files to create

```text
[project]/
├── Readme.md                     what it is, how to run it, links
├── CLAUDE.md                     main rules, read in every chat
├── .gitignore                    keeps secrets and big files out
├── .claude/rules/
│   ├── git.md                    branches, commits, pull requests
│   ├── research.md               how to research before building
│   ├── proof.md                  how to test and prove things
│   ├── safety.md                 people, privacy, secrets
│   └── visuals.md                only if it has screens
├── .github/
│   ├── pull_request_template.md  questions every pull request answers
│   └── workflows/checks.yml      runs the tests on GitHub
├── docs/                         the idea: problem, solution, design, risks
├── research/sources.csv          everything you read
├── project/                      the code
└── work/
    ├── build-plan.md             all steps and stages
    ├── PROGRESS.md               where we are now
    ├── limitations.md            every known weakness, as a checklist
    ├── lab-book.md               every measured number, good or bad
    ├── ideas.md                  good ideas for later
    ├── start-prompt.md           the prompt for a new chat
    ├── scripts/check_progress.py fails when a finished step has no proof
    └── steps/TEMPLATE.md         blank page, copied for each step
```

**Which file answers which question?**

| Question | File |
| --- | --- |
| What do I do next? | `PROGRESS.md` |
| How do I do it? | `build-plan.md` and `CLAUDE.md` |
| Why did we choose this? | The step page in `work/steps/` |
| What is still weak? | `limitations.md` |
| Where does this number come from? | `lab-book.md` |
| Where does this claim come from? | `sources.csv` |

Keep each fact in **one** place and link to it. Two copies will soon disagree.

## 5. How every step is done

| # | Part | What you do | Finished when |
| --- | --- | --- | --- |
| 1 | **Understand** | Write what must be true at the end, in plain words | A stranger could check it |
| 2 | **Research again** | Search in different words, open and read the sources | New searches bring nothing new |
| 3 | **Choose** | Compare at least three options, one not in the plan. Measure the best two if you can | The reason is written down |
| 4 | **Test first** | Write the tests and run them | They fail for the right reason |
| 5 | **Build completely** | Include errors, empty screens, slow internet, wrong input, phone size | The tests pass, with no `TODO` or fake data |
| 6 | **Attack** | Try to break it. Then a fresh reviewer looks | Every finding is fixed or answered |
| 7 | **Second pass** | Name the three weakest things and improve them | All three are better or on the limitations list |
| 8 | **Record** | Update progress, limitations, numbers and sources | The checks pass |

**A good step** fits in one chat, ends in something you can check, and can be undone alone. If you need "and" to describe it, split it.

**A stage** is 3 to 5 steps that end in something you can see and try. Stop there until you have said yes.

### Attack ideas

Try each feature with: nothing, one, too many, the same thing twice, too late, wrong order, wrong unit, wrong clock or time zone, no internet, a full disk, a huge file, strange letters and emoji, two people at once, and someone who wants to cheat.

## 6. The rules, with reasons

### Work

| Rule | Why |
| --- | --- |
| One chat = one step = one branch = one pull request | Long chats lose details, and mixed work is hard to review or undo |
| The plan is a starting point | You know more on step 10 than on day one |
| Change the plan first, then build | Otherwise the plan and the code tell different stories |
| A good idea at the wrong time goes in `ideas.md` | It is not lost, and it does not stop the current step |

### Honesty

| Rule | Why |
| --- | --- |
| Never invent a number, source, quote or result | One false number makes all the others worthless |
| Say what failed or is weak first | You decide better when bad news is not hidden |
| Write "not known" and what would settle it | A visible gap can be fixed |
| Open the source, do not trust the search summary | Summaries are often wrong in the detail that matters |
| Say "done" only after running the checks in this chat | "Should work" is not a result |
| Keep the failed tries | Otherwise someone tries them again |

### Tests and numbers

| Rule | Why |
| --- | --- |
| See each test fail before it passes | A test that never failed may test nothing |
| Break the code on purpose once | If no test notices, the tests are too weak |
| Never loosen a test to get green | That hides the bug |
| Keep some data locked until the end | If you tune on your test data, your result is too good to be true |
| Every number has a range, number of cases, date and command | So anyone can check it |

### Git

| Rule | Why |
| --- | --- |
| Nothing goes straight to `main` | `main` must always work |
| Order: research, failing tests, code, fixes, second pass, records | The history shows that it really happened that way |
| Small commits, one idea each | Easy to review and undo |
| Add files by name | `git add .` picks up secrets and leftovers |
| Merge only when checks are green and a fresh reviewer has looked | Two different safety nets |
| Never force-push or skip the checks | Both can destroy or hide work |
| Delete the branch after the merge | Keeps the repo clean |

### Safety and privacy

- No passwords, keys, emails, phone numbers or real people's data in git. **If a secret was ever committed, replace it.** Deleting it is not enough.
- Collect only the data you need, and decide when it is deleted.
- Anything that sends messages, spends money or deletes data needs your yes.
- If a mistake could hurt someone, a person must approve the action.

### Writing

- Simple words, short sentences, no buzzwords.
- Explain a technical word the first time you use it.
- No copies, no leftover files, no `final_v2_new`.

## 7. Files to copy

### `CLAUDE.md`

Keep it short, because it is read in every chat. Put details in `.claude/rules/`.

```markdown
# [PROJECT]: rules for Claude

[One sentence: what it is and who it is for.]
This is the real product, not a demo with fake parts.

**Read first in every session:** `work/PROGRESS.md`, `work/limitations.md`, the current step in `work/build-plan.md`, and its page in `work/steps/`. Do not start from memory.

**Where things are:** `project/` code, `docs/` the idea, `research/` sources, `work/` plan and records.

## Main rule: take the long way

Long means deeper: more research, real comparison, harder tests. It never means filler or extra code.

| Thought | What to do |
| --- | --- |
| "The plan already says how" | Research again and try to beat it |
| "I know this library" | Open its current docs and check |
| "I will add the hard part later" | Finish it now, or say it is blocked |
| "The test is annoying, I will loosen it" | Fix the code, not the test |
| "It works on my example" | Try real, ugly data |
| "I can do three steps at once" | One step at a time |

## Every step, in this order

1. Understand. 2. Research again. 3. Choose. 4. Test first. 5. Build completely. 6. Attack, then a fresh review. 7. Second pass. 8. Record.

Copy `work/steps/TEMPLATE.md` to `work/steps/NN-short-name.md` and fill it in **while** you work.

One step = one branch = one pull request. After each stage, stop, show me the result and wait for a clear yes.

## Checks before you say "done"

    python work/scripts/check_progress.py
    [YOUR TEST COMMAND]
    [YOUR LINT OR TYPE CHECK COMMAND]

Run them in this session and read the output. If something failed or was skipped, say so first.

## Change the plan, or ask?

- Change it yourself when a better method does the same job. Write why.
- Ask me when it removes a feature, costs money, needs a login, sends real messages, deletes data, or breaks a fixed decision.

## Fixed decisions

- Tools: [LANGUAGES, FRAMEWORKS]
- Budget: [FREE ONLY, OR AN AMOUNT]
- Platform: [WEB, MOBILE, DESKTOP]
- Repo: [PRIVATE OR PUBLIC]
- We will not build: [LIST]

## Never

- Invent a number, source, quote, test result or user reaction.
- Put a secret or personal data in git, chat or a log.
- Fill a gap in silence. Write "not known".

## Writing

Simple English, short sentences, no buzzwords.
```

### `.claude/rules/git.md`

```markdown
# Git

- `main` always works. Everything reaches it through a pull request.
- Branch names: `step-07-short-name`, `fix/...`, `docs/...`, `chore/...`.
- Commit order in a step: research, plan change if any, failing tests, code, fixes from the attack, second pass, records.
- One idea per commit. First line: `type(step-NN): what it does`, up to 72 characters. Types: feat, fix, test, docs, refactor, perf, data, ci, chore.
- Say why in the message: what was tried, the number, what is still weak.

## Before every commit

1. Run the tests of the changed part.
2. Read all of `git diff --staged`.
3. Add files by name. Never `git add .`.
4. No secrets, no personal data, no file over 5 MB.

## Before a merge

1. Every check on GitHub is green on the last commit.
2. The checks in `CLAUDE.md` ran in this session.
3. A fresh reviewer read the changes. Every finding is fixed or answered. After fixes, it looked again.
4. The step page and `work/PROGRESS.md` are up to date.

Wait for my yes when the change breaks a fixed decision, removes a feature, costs money, deletes data or could hurt someone.

## After a merge

Delete the branch. Check that `main` is green. If something broke, undo it with `git revert` in a new pull request, then find the cause.

## Never

Push to `main`, force-push, use `--no-verify`, merge while a check is red or running, or throw away work you did not make.
```

### `.claude/rules/research.md`

```markdown
# Research before every step

- At least four searches: everyday words, technical words, one for code, one from another field with the same problem.
- At least five sources opened and read, not only seen in search results.
- At least three options, one not in the plan.
- One search for failure: who tried this and gave up, and why?
- Stop when three searches in a row bring nothing new.

Judge options by: how good the result is on a case like ours, whether we can test it, cost, licence, age, and what happens if its author stops.

Every source goes in `research/sources.csv` with: id, title, link, date, read (full, part, abstract, summary), what it taught us. A claim needs a source read in full or in part.

Check library facts in their current docs, never from memory.
Newer or more complicated does not mean better.
```

### `.claude/rules/proof.md`

```markdown
# Proof

- See each new test fail first, for the reason you expect.
- Break the code on purpose once and check that a test notices.
- Test the edges: nothing, one, too many, late, twice, out of order, wrong unit, no internet, hostile.
- Made-up data says so in its name.
- Never skip, delete or loosen a test to get green. If a test is wrong, say why in the commit.
- Every measured number goes in `work/lab-book.md` with its range, number of cases, date and command. Bad news too.
- Never choose or tune anything on the locked test data: [PATH].
- A screen is finished only after you opened it and tried it at phone size.
```

### `.claude/rules/safety.md`

```markdown
# Safety and people

- What could go wrong for a real person: [LIST].
- Who must approve before something real happens: [ROLE].
- Data we store: [LIST]. Why: [REASON]. Deleted after: [TIME].
- Words we never show: [FOR EXAMPLE "guaranteed", "100% safe"].
- Secrets live in [PLACE], never in git.
- Not sure if a change could hurt someone? Treat it as if it could. Stop, test it, tell me.
```

### `.claude/rules/visuals.md`

```markdown
# Screens

- A new person understands the screen in five seconds.
- Each screen has one main action.
- Every screen has: loading, empty, error, offline and full states.
- Works at 360 px wide, with fingers, with a keyboard, and in bright and dark mode.
- Text contrast is at least 4.5 to 1. Colour is never the only sign.
- All text lives in word files, so it can be translated.
- Look at real examples first. Do not accept the default look.
- Put screenshots, phone and computer, in the pull request.
```

### `work/build-plan.md`

```markdown
# Build plan

**Goal:** [one sentence]
**How it is built:** [three sentences]
**Tools:** [list]
**Left out on purpose:** [what and why]

## How sure we are

| Part | Method | Evidence | Tested by us? |
| --- | --- | --- | --- |

## Stages

| Stage | Steps | What you can see and try at the end |
| --- | --- | --- |

## File structure

[folders and what each is for]

## Step 1: [name]

- **Must be true at the end:** ...
- **Needs first:** [earlier steps, accounts]
- **Beat this plan first:** [questions to research]
- **Files:** ...
- **Tests:** ...
- **Build:** ...
- **Main commit:** `feat(step-01): ...`
```

### `work/PROGRESS.md`

```markdown
# Progress

**Read this first in every session.**

## Now

| | |
| --- | --- |
| Working on | ... |
| Next action | ... |
| Waiting for the owner | ... |

## Numbers to beat

| What | Now | Goal | Where from |
| --- | --- | --- | --- |

## Stages

The date is written only after the owner said yes.

| Stage | Steps | Owner said yes on |
| --- | --- | --- |
| A. [name] | 1-4 | not yet |

## Steps

| Step | State | Page | Pull request |
| --- | --- | --- | --- |
| 1. [name] | Not started | | |
```

### `work/limitations.md`

```markdown
# Limitations

Everything we know is weak, missing or not proven.

- At the start of a step: read the list. Fix every line that names the step.
- Small ones can be fixed in any step, with a test.
- At the end: tick what is fixed, with the proof. Add what is new.
- Never delete a line. It keeps its number.

- [ ] **L1** [What is weak, in one sentence.] Found: step 1. Fix: step 3.
- [x] **L2** [What was weak.] Found: step 1. Fix: step 2. Proof: [test or link].
```

### `work/lab-book.md`

```markdown
# Lab book

Every measured number, good or bad.

## YYYY-MM-DD: [question in plain words]

- **Command:** `...`
- **Data:** [what, how many cases]
- **Result:** [number, with its range]
- **Means:** ...
- **Weak point:** ...
```

### `work/steps/TEMPLATE.md`

```markdown
# Step NN: name

**State:** Researching
**Started:** YYYY-MM-DD
**Finished:** not yet

## 1. What must be true at the end

...

## 2. Searches

| # | Words | Where | What was new |
| --- | --- | --- | --- |
| 1 | ... | ... | ... |

Why I stopped searching: ...

## 3. What I read

| Source | What it taught us |
| --- | --- |
| ... | ... |

## 4. Options compared

| Option | In the plan? | Evidence | Weak point | Our own trial |
| --- | --- | --- | --- | --- |
| ... | ... | ... | ... | ... |

## 5. Decision

Better than the plan? What and why: ...

## 6. Proof

| Claim | How I checked | Result |
| --- | --- | --- |
| ... | ... | ... |

## 7. Attack

| Attack or review finding | What happened | Fix |
| --- | --- | --- |
| ... | ... | ... |

## 8. Second pass

The three weakest things, and what I changed: ...

## 9. Still not known

...
```

When a step is finished, set `**State:** Done` and replace every `...`.

### `.github/pull_request_template.md`

```markdown
<!-- Fill in every heading. "None" is an answer, empty is not. -->

## In plain words

## Weak, skipped or not tested

## Better than the plan?

## Proof

| Command | Last line of the output |
| --- | --- |
| | |

## What it looks like

## Attack and review

## Could it hurt someone, lose data or cost money?
```

### `.github/workflows/checks.yml`

Check the current version numbers of the two actions before you use this.

```yaml
name: checks
on:
  pull_request:
  push:
    branches: [main]
permissions:
  contents: read
jobs:
  checks:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.13"
      - run: python work/scripts/check_progress.py
      # Add your own install and test commands here
```

### `work/scripts/check_progress.py`

It fails when a step says "Done" but its page is unfinished, or when a limitation that step had to fix is still open. If a line names several steps, the last one must fix it.

```python
"""Fails when a finished step is not really finished."""
import re
import sys
from pathlib import Path

WORK = Path(__file__).resolve().parents[1]
HEADINGS = [
    "What must be true at the end", "Searches", "What I read",
    "Options compared", "Decision", "Proof", "Attack", "Second pass",
    "Still not known",
]


def check(work):
    problems, done = [], set()
    for page in sorted((work / "steps").glob("[0-9][0-9]-*.md")):
        text = page.read_text(encoding="utf-8")
        if not re.search(r"^\*\*State:\*\*\s*Done\s*$", text, re.M):
            continue
        done.add(int(page.name[:2]))
        parts = re.split(r"^##\s+\d+\.\s+(.+?)\s*$", text, flags=re.M)
        sections = dict(zip(parts[1::2], parts[2::2]))
        for heading in HEADINGS:
            body = sections.get(heading, "").strip()
            if not body:
                problems.append(f"{page.name}: '{heading}' is missing or empty")
            elif re.search(r"(^|[\s|])\.\.\.(?=[\s|]|$)", body):
                problems.append(f"{page.name}: '{heading}' still has '...'")
        if "**Finished:** not yet" in text:
            problems.append(f"{page.name}: no finish date")

    limits = work / "limitations.md"
    if not limits.exists():
        return problems + ["limitations.md is missing"]
    for line in limits.read_text(encoding="utf-8").splitlines():
        match = re.match(r"- \[( |x)\] \*\*(L\d+)\*\*", line)
        if not match:
            continue
        ticked, name = match.group(1) == "x", match.group(2)
        fix = re.search(r"Fix: steps? ([\d, ]+)", line)
        if ticked and "Proof:" not in line:
            problems.append(f"{name}: ticked without 'Proof:'")
        if not ticked and not fix:
            problems.append(f"{name}: no step will fix it")
        elif not ticked:
            last = max(int(n) for n in re.findall(r"\d+", fix.group(1)))
            if last in done:
                problems.append(f"{name}: step {last} is done, line still open")
    return problems


if __name__ == "__main__":
    found = check(WORK)
    print("\n".join(found) if found else "progress is honest")
    sys.exit(1 if found else 0)
```

It checks that the pages are filled in, **not** that what they say is true. The fresh reviewer and you do that.

## 8. Prompts to copy

### Start a new project

```text
I want to build [IDEA] for [WHO]. I have put the playbook at [PATH TO THIS FILE]. Read it in full. Do not write app code yet.

1. Ask me only what you cannot find out or decide yourself.
2. Tell me which size from part 2 fits, and why.
3. Research the problem, who solves it already, and what is missing. Save every source.
4. Tell me honestly if the idea is weak, and what would make me stop.
5. Test the riskiest part with a small experiment.
6. Create the files from part 7 that fit this size, filled in for this project.
7. Write the build plan in small steps and stages. Each stage ends with something I can see and try.

Fixed decisions: [TOOLS, BUDGET, PLATFORM, PRIVATE OR PUBLIC].
Then stop, show me the plan in simple words, and wait for my yes.
```

### Every new chat

```text
Work on [PROJECT]. The folder is [PATH]. I say yes to the plan.

Do ONE step completely: the open one in work/PROGRESS.md, or the next one not started. Do not begin a second step. If a stage is finished and I have not said yes to it, show me that instead.

BEFORE WORK
1. Read CLAUDE.md, every file in .claude/rules/, work/PROGRESS.md, work/limitations.md, work/lab-book.md, work/ideas.md, the newest page in work/steps/, and this step in work/build-plan.md.
2. Run the progress check, git status, git log and the list of open pull requests.
3. Tell me in a few lines which step it is, what must be true at the end, and anything that does not match. Then go on.

HOW TO WORK
- All eight parts in CLAUDE.md, in order. Try to beat the plan.
- Fix every limitation that names this step. Add new ones.
- Follow .claude/rules/git.md.
- Use a fresh reviewer that sees only the changes, the step page and the rules. Fix what it finds, then let it look again.
- Leave no copies or leftover files.

ASK ME ONLY FOR: a login, money, sending a real message, deleting data, removing a feature, breaking a fixed decision, a merge that needs my yes, or the end of a stage.

AT THE END
Run all checks and read the output. Then tell me in very simple words:
1. What failed or is still weak.
2. What works now and how I can try it.
3. What you measured.
4. Where you beat the plan, or why nothing did.
5. The pull request link and what you need from me.
```

### Fresh reviewer

```text
You did not write this. Review only the changes between main and this branch, the step page and the rules. Try to prove that it is wrong.

Look for: wrong results, lost data, edge cases, security holes, claims without proof, tests that would pass even if the code was broken, and rules that were not followed.

For each finding give the file and line, what input breaks it, what happens, and how bad it is. Run the code when you can. Do not report matters of taste. End with "fit to merge" or "not fit to merge", and why.
```

### Fix a bug

```text
Bug: [WHAT I SAW], on [SCREEN OR COMMAND]. I expected [WHAT].
First make it happen again. Then find the cause, not only the place where it shows. Write a test that fails because of it, fix it, and check if the same mistake is anywhere else.
```

### Short messages

| When | Write |
| --- | --- |
| A chat stopped halfway | Paste the new chat prompt again |
| You like a finished stage | "Yes to stage A. Write the date, add the tag, and stop." |
| Ready to merge | "Merge it when the reviewer says fit and the checks are green. Delete the branch." |
| It feels rushed | "Show me the three weakest things, and what you tried that failed." |
| You do not understand | "Explain it in everyday words, with one example." |
| Claude sounds too sure | "How do you know? Show me the command or the source." |
| The project feels messy | "List files nobody uses. Do not delete anything yet." |

## 9. What went wrong, and the fix

| What happened | What to do |
| --- | --- |
| Two chats worked in the same folder. One switched the branch, and commits landed in the wrong place | One chat at a time, or a separate folder for each: `git worktree add ../[project]-[branch] -b [branch]` |
| A fix that passed its tests could still change correct data. Only the fresh reviewer saw it | Always use a fresh reviewer, and let it look again after the fixes |
| A search summary left out an important detail of a paper | Open the source before you use it |
| Weaknesses were spread over many pages and easy to forget | One numbered list, with the step that fixes each line |
| The project got a new name late, so many files had to change | Choose the name early, and keep it in one setting in the code |

## 10. What to do better next time

**Not tried yet.** Start with the first five.

### Product

1. **Put something online in the first week**, even one plain page. Hosting, login and database problems then show up early.
2. **Show it to 3 to 5 real users in every stage.** Give them a task, stay silent and watch. Tests cannot tell you that nobody wants it.
3. **Build one thin path through everything first.** One user, one action, one saved result. Then make each part better.
4. **Give each step a size limit.** If it does not fit in one chat, split it. If research finds no winner, take the simplest option and go on.
5. **Match the effort to the risk.** A button colour does not need five sources. Mark each step in the plan as light, normal or strict.
6. **Set one main number** that says if the product works, such as "a new user finishes the task in two minutes".

### Less work for you

7. **Turn the new chat prompt into a command.** Save it as `.claude/skills/next-step/SKILL.md`, then type `/next-step`:

   ```markdown
   ---
   name: next-step
   description: Do the next step of the build plan
   disable-model-invocation: true
   ---

   [paste the "Every new chat" prompt here]
   ```

8. **Let the computer enforce the rules.** Claude can forget a written rule. Permission settings and hooks (scripts that Claude Code runs by itself) are stronger. In `.claude/settings.json`:

   ```json
   {
     "permissions": {
       "deny": [
         "Read(./.env)",
         "Read(./.env.*)",
         "Bash(git push --force *)",
         "Bash(git commit --no-verify *)"
       ]
     }
   }
   ```

   This catches the usual forms, not every possible one. GitHub's branch protection is stronger, but may need a paid plan for a private repo.
9. **Run format, lint, type and secret checks on every pull request**, so the reviewer can look for real mistakes.
10. **Clean the rules after each stage.** Delete the ones nobody needs. Long rule files are followed less well.

### Safety and quality

11. **Write down what an attacker could do** before you build login, payments or uploads.
12. **Test your backup** by restoring it once. A backup that was never restored is a hope.
13. **Add error alerts and a simple health page** before real users come.
14. **Keep a short decision list:** date, decision, reason, and what would change your mind.
15. **Set a spending limit** on every paid service on day one.
16. **Check the licence** of code, pictures, fonts and data before you use them.
17. **Check the name** for existing products, domains and trademarks before you show it.

### Learning

18. **After each stage, answer four questions:** What was slow? What broke? Which rule helped? Which rule was useless? Then change this playbook.

## 11. Checklists

### Before the first line of code

- [ ] The problem is real, and I talked to people who have it
- [ ] I know who already solves it and what is missing
- [ ] The riskiest part was tested
- [ ] Tools, budget, platform and "will not build" are fixed
- [ ] The name is checked
- [ ] The rules, plan and record files exist
- [ ] The repo has automatic checks, and `.env` is in `.gitignore`

### At the end of a step

- [ ] What had to be true is true, with proof
- [ ] The tests failed first and pass now
- [ ] I tried to break it, and a fresh reviewer looked
- [ ] The limitations list and progress file are up to date
- [ ] The checks are green, the work is merged and the branch is deleted

### At the end of a stage

- [ ] I opened it and tried it myself, also on a phone
- [ ] A real user tried it
- [ ] I read the limitations list and can live with what is open
- [ ] I looked at `ideas.md`
- [ ] I said yes, and the version has a tag

### Before real users

- [ ] No secrets in git, and every key is in a safe place
- [ ] The backup was restored once
- [ ] Error alerts work
- [ ] Spending limits are set
- [ ] People can see what data you keep, and can have it deleted
- [ ] You can go back to the last version quickly
- [ ] Someone who never saw it can use it without help
