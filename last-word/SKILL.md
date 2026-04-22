---
name: last-word
description: Use when ending a session, clearing context, or leaving Claude Code - performs structured session cleanup with learning capture, memory management, and work continuation setup
---

# Last Word — Session Cleanup

## Overview

Structured session wind-down that captures learnings, archives them to the right place, prepares continuation for unfinished work, and cleans up stale state. Run this before `/clear` or exiting Claude Code.

**Core principle:** Don't let context die silently. Extract value from every session before clearing.

## When to Use

- Context usage approaching 40%+
- About to `/clear` or exit Claude Code
- Switching to a different project/task that needs fresh context

## The Workflow

Execute these steps **in order**. Do NOT skip steps.

### Step 1: Review the Conversation

Scan the full conversation and identify:
- **Stuck points** — where did we get blocked? What was the root cause?
- **Effective patterns** — what approaches worked well and should be repeated?
- **CLAUDE.md gaps** — did we discover any repo conventions or rules that aren't captured yet?

### Step 2: Classify and Archive Learnings

For each learning identified in Step 1, decide where it belongs:

```dot
digraph classify {
  "Learning identified" [shape=diamond];
  "General rule for this repo?" [shape=diamond];
  "Design decision for a feature?" [shape=diamond];
  "Temporary state?" [shape=diamond];
  "Already in git/issues?" [shape=diamond];

  "CLAUDE.md" [shape=box, style=filled, fillcolor="#d4edda"];
  "Design doc / OpenSpec" [shape=box, style=filled, fillcolor="#cce5ff"];
  "Memory" [shape=box, style=filled, fillcolor="#fff3cd"];
  "Skip — don't duplicate" [shape=box, style=filled, fillcolor="#f8d7da"];

  "Learning identified" -> "General rule for this repo?";
  "General rule for this repo?" -> "CLAUDE.md" [label="yes"];
  "General rule for this repo?" -> "Design decision for a feature?" [label="no"];
  "Design decision for a feature?" -> "Design doc / OpenSpec" [label="yes"];
  "Design decision for a feature?" -> "Temporary state?" [label="no"];
  "Temporary state?" -> "Memory" [label="yes"];
  "Temporary state?" -> "Already in git/issues?" [label="no"];
  "Already in git/issues?" -> "Skip — don't duplicate" [label="yes"];
}
```

| Destination | What goes here | Example |
|---|---|---|
| **CLAUDE.md** | Universal repo rules, conventions, patterns | "Tests must hit real DB, no mocking" |
| **Design doc** | Feature-specific decisions with rationale | "Chose approach A over B because of X constraint" |
| **Memory** | Temporary session state, in-progress work | "Feature X done through step 3, steps 4-5 remain" |
| **Skip** | Anything already tracked in git history or GitHub issues | Don't duplicate |

**Execute the writes** — don't just list them. Actually update CLAUDE.md, create/update memory files, or note design doc updates needed.

### Step 3: Handle Remaining Work

If there is unfinished work:

1. **Save state to memory** — what was done, what remains, relevant branch/files
2. **Generate a starter prompt** — a copy-pasteable prompt for the next session that includes:
   - What was accomplished
   - What remains to be done
   - Relevant branch name, file paths, GitHub issues
   - Any context the next session needs to pick up efficiently

**Format the starter prompt in a fenced code block** so the user can copy it directly.

### Step 4: Sync GitHub Issues

If we worked on anything tracked by GitHub issues:
- Check that issue status matches actual progress
- Add comments to issues if significant progress was made but issue isn't closeable yet
- Close issues if the work is actually complete

**Ask the user before modifying any issues.**

### Step 5: Clean Stale State

Review and clean up:
- **Memory files** — delete expired entries, merge duplicates, remove anything now captured in CLAUDE.md or code
- **CLAUDE.md** — remove rules that have been superseded or moved to more specific locations, merge duplicates, trim outdated entries

### Step 6: Check Uncommitted Changes

Run `git status` in all relevant repos. If there are uncommitted changes:
- **Alert the user** — list what's uncommitted
- **Ask if they want to commit** before clearing

**Do NOT proceed to Step 7 if there are uncommitted changes without user acknowledgment.**

### Step 7: Confirm Ready to Clear

Present a summary:
- Learnings archived (count and destinations)
- Remaining work saved (if any)
- Starter prompt generated (if any)
- Issues synced (if any)
- Stale state cleaned (what was removed)
- Git status: clean or acknowledged

Then say: **"Ready to /clear."**

## Common Mistakes

- Archiving everything to memory instead of classifying properly — use the flowchart
- Forgetting to check git status — uncommitted work is lost after clear
- Writing vague starter prompts — be specific about branch, files, and next steps
- Not actually executing the writes — listing what should be saved without saving it
