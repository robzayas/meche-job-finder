# Notes for Claude

- `profile.toml` is the resume the scan scores against. The repo is public, so keep contact
  info out of it.
- A GitHub Action commits to `main` every 5 hours, so run `git pull --rebase` before pushing.
- Run `python -m unittest discover tests` before committing; the Action runs them before each scan.
- Write short, plain commit messages that say what changed.
