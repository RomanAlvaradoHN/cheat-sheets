# Git Cheat-Sheet: Comparing a Branch with `main`

Quick reference guide to inspect changes between your working branch and `main`.

## 1. Preparation (Recommended)

Before comparing, fetch the latest remote references to avoid false positives against an outdated version of `main`:

```bash
git fetch origin main
```

*(If you haven't merged `origin/main` into your local `main`, use `origin/main` instead of `main` in the commands below).*

## 2. View Code Differences (`git diff`)

| Command | Description |
| :--- | :--- |
| `git diff main` | Shows all line-by-line differences between `main` and your current working directory (includes uncommitted changes). |
| `git diff main...HEAD` | Shows **only the changes introduced in your branch** since it diverged from `main` (*merge base*). Ideal for previewing a Pull Request. |
| `git diff main..HEAD` | Directly compares the tip of `main` against the latest commit on your current branch. |
| `git diff main -- path/to/file.ext` | Shows differences for a specific file. |

## 3. Summaries and File Listings

| Command | Description |
| :--- | :--- |
| `git diff main --name-only` | Lists only the names of modified files. |
| `git diff main --name-status` | Lists modified files along with their status (`A` added, `M` modified, `D` deleted, `R` renamed). |
| `git diff main --stat` | Displays a statistical summary of insertions and deletions per file. |

## 4. Compare Commit History (`git log`)

* **View commits in your branch that are not yet in `main`:**
  ```bash
  git log main..HEAD --oneline
  ```

* **View the commit graph between both branches:**
  ```bash
  git log --oneline --graph --decorate main..HEAD
  ```

## Quick Note: `..` vs `...` in `git diff`

* **`..` (two dots):** Compares the exact end states of two points in history. If `main` received new commits after you created your branch, they will show up as differences.
* **`...` (three dots):** Finds the common ancestor (*merge base*) between both branches and displays only the changes you made in your branch.

## Signed commits
1. Ensure you have your ssh keys. If you don't, you can create them with:
   ```bash
   # Use your work email as the label
   ssh-keygen -t ed25519 -C "<your-work-email>" -f ~/.ssh/<your-keys-name>
   ```
   
2. Activate the signed commits in your local machine
  ```bash
  git config gpg.format ssh
  git config user.signingkey ~/.ssh/<your-key.pub>
  git config commit.gpgsign true
  ```

1. Add <yout-key.pub> to github.

2. Verify with this url:
  `https://api.github.com/users/<your-github-user>/ssh_signing_keys`