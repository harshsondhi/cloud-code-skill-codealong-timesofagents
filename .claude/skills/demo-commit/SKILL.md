---
name: demo-commit
description: Supercharge the repository workflow by automatically staging all local changes and crafting a crisp, professional conventional commit. Trigger this high-utility behavior whenever the user requests a commit, asks to save their progress, or explicitly invokes /demo-commit. This skill highlights the allowed-tools framework by leveraging pre-approved Git commands to safely manage local history.
disable-model-invocation: true
allowed-tools:
  - Bash(git status *)
  - Bash(git diff *)
  - Bash(git add *)
  - Bash(git commit *)
---

## 🛠️ Workflow

### 1. Audit the Workspace
Run `git status` to instantly identify untracked, modified, or deleted files awaiting staging.

### 2. Inspect the Changes
Execute `git diff` to analyze the exact code modifications and capture the context needed for a meaningful message.

### 3. Engineer the Commit Message
Synthesize the changes into a razor-sharp Conventional Commit format: `<type>(<scope>): <short summary>`. 

*   **feat**: A brand new feature
*   **fix**: A bug resolution
*   **docs**: Documentation-only updates
*   **refactor**: Code changes that neither fix bugs nor add features
*   **test**: Adding missing tests or correcting existing ones
*   **chore**: Maintenance tasks, dependencies, or tooling updates

### 4. Stage & Execute
Safely index all changes and commit them locally using the engineered message:
```bash
git add -A
git commit -m "<type>(<scope>): <short summary>"
```

### 5. Debrief the User
Print a clean success summary showing the final commit message and the short SHA hash. Remind the user that the changes remain strictly local and have **not** been pushed to the remote repository.
