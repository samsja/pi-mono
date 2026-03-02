---
name: status
description: Show overview of all research workstreams in the current memory.
---

# Research Status

Show a simple overview of the research memory.

## Prerequisites

Check if `.gauss/memory.yaml` exists. If not, tell user to run `/setup` first.

## Instructions

1. Read `.gauss/memory.yaml` for the project name

2. List all folders in `workstreams/`

3. For each workstream, read its `README.md` and extract:
   - Name
   - Goal (first line)
   - Codebase URL

4. Output a simple summary:
```
# <Project Name> Status

## Workstreams

### <workstream-1>
Goal: <goal>
Codebase: <url>

### <workstream-2>
...

(or "No workstreams yet" if empty)
```

5. Done.

## Important

- Just read and summarize - don't suggest anything
- Keep output concise
- This should take < 30 seconds
