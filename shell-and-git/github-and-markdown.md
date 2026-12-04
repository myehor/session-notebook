# Git Branches & Pull Requests

## Git Branches

A branch is a separate line of development that allows developers to work on features independently without affecting the main branch.

### Useful commands

```bash
git switch -c branch-name  # Create and switch to a new branch
git switch branch-name     # Switch to an existing branch
git branch                 # List local branches
git branch -a              # List all branches
git branch -d branch-name  # Delete a local branch
git merge branch-name      # Merge a branch into the current branch
```

## Pull Requests (PR)

A Pull Request is a request to merge changes from one branch into another.

It allows team members to review code, suggest changes and approve work before merging.

### Pull Request Workflow

1. Create a feature branch.
2. Make changes and commit them.
3. Push the branch to GitHub.
4. Create a Pull Request.
5. Share it with the team for review.
6. Make changes if needed and push again.
7. Merge the Pull Request into `main`.
8. Switch to `main` and run `git pull`.
9. Delete the feature branch.

### Useful commands

```bash
git push -u origin branch-name  # Push a new branch to GitHub
git push                        # Push further changes
git pull                        # Get and integrate remote changes
```

## Key Concepts

- **Branch:** An independent line of development.
- **Pull Request:** A request to review and merge changes.
- **Merge:** Combines changes from one branch into another.
- **Code Review:** Reviewing code and suggesting improvements.
