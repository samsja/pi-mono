---
name: setup
description: Initialize a new research memory in the current directory. Creates structure for tracking workstreams and papers.
---

# Setup Research Memory

Initialize research memory in the current directory.

## Instructions

### 1. Ask for the project name

### 2. Check if git repo exists

If not, run `git init`.

### 3. Create structure

```
.gauss/
  memory.yaml
workstreams/
  .gitkeep
papers/
  .gitkeep
README.md
```

### 4. File contents

`.gauss/memory.yaml`:
```yaml
name: <project-name>
created: <ISO date>
```

`README.md`:
```markdown
# <Project Name>

## Workstreams

_None yet. Use `/explore` to start one._

## Papers

_None yet._
```

### 5. Commit

```bash
git add .
git commit -m "Initialize research memory"
```

### 6. Done

Tell user to use `/explore` to start a workstream.

## Important

- Use current directory
- Keep it quick
