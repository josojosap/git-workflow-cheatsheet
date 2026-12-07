# 🔁 Git Workflow Cheatsheet (`Git` + `HTML`)

A quick-reference Git & GitHub workflow guide for Information Technology students ("Bites the Dust" safe recovery, branching, and daily commits).

## 🚀 Essential Commands

| Action | Command |
| :--- | :--- |
| Initialize repo | `git init` |
| Check status | `git status` |
| Stage all changes | `git add .` |
| Commit with message | `git commit -m "feat: add page"` |
| Create & switch branch | `git switch -c feature/ui` |
| Push to remote | `git push -u origin main` |
| Undo last commit (keep changes) | `git reset --soft HEAD~1` |

## 🌿 Recommended Student Branching Flow
1. Create a feature branch (`git switch -c feat/my-task`)
2. Commit small, meaningful changes
3. Push and open a Pull Request on GitHub
4. Merge cleanly into `main`
