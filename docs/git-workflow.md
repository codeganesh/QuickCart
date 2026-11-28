\# Git Workflow



\## Branching

* `main` is always releasable. Nobody commits to main directly.
* Every piece of work occurs in a short-lived feature branch, named `feature/<short-name>` (for example, `feature/git-workflow`).
* Work reaches main only via a pull request.



\## Commit messages

We follow Conventional Commits: `<type>: <short-description>`.

Types: `feat`, `fix`, `docs`, `test`, `refactor`, `chore`, `ci`.



\## Pull requests

* The title follows the same convention as a commit message.
* The description says what changed and why.
* We follow `Squash and merge` so each PR becomes one neat commit on main.

