---
name: explore
description: Create a new research workstream. Sets up folder structure and forks a codebase as a submodule.
---

# Create New Workstream

Create a workstream with a forked codebase.

## Prerequisites

Check if `.gauss/memory.yaml` exists. If not, tell user to run `/setup` first.

## Instructions

### 1. Ask what they want to explore
Get a 1-2 sentence description of the research direction.

### 2. Ask for a short name
kebab-case, e.g., "adam-warmup", "lr-schedules"

### 3. Find the codebase

Ask what codebase they want to use. Then:

```bash
gh search repos "<query>" --limit 5
```

Show the top results and ask user to confirm which one (or provide exact URL).

### 4. Fork the repo

Once confirmed, fork it:

```bash
gh repo fork <owner>/<repo> --clone=false
```

This creates a fork under the user's GitHub account.

### 5. Add as submodule

Add the FORK (not original) as a submodule:

```bash
git submodule add https://github.com/<USER>/<repo>.git workstreams/<name>/code
```

Where `<USER>` is the authenticated GitHub user (get via `gh api user -q .login`).

### 6. Create workstream files

Create `workstreams/<name>/README.md`:
```markdown
# <Name>

## Goal

<what they want to explore>

## Codebase

- Original: https://github.com/<owner>/<repo>
- Fork: https://github.com/<USER>/<repo>
- Local: `./code/`

## Experiments

- [ ] _Define experiments here_

## Findings

_None yet._
```

Create `workstreams/<name>/notes.md`:
```markdown
# Notes: <Name>

## Log

### <today's date>
Created workstream. Forked <repo>.
```

### 7. Update main README

Add workstream to "## Workstreams" section.

### 8. Commit

```bash
git add .
git commit -m "Add workstream: <name>"
```

### 9. Done

Tell user:
- Fork created at: https://github.com/<USER>/<repo>
- Code is at: workstreams/<name>/code/
- They can push changes to their fork

## Important

- Always confirm repo choice before forking
- Fork to user's account, not original
- Use submodule so they can push to their fork
- Keep it quick - don't start exploring the code
