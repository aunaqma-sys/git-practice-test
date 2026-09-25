# Repository Audit Report — `aunaqma-sys/git-practice-test`

Date: 2026-09-25
Scope: full repository (all files on `main`, all remote branches, commit history)

## 1. What this repository actually is

A Git-learning practice repository. It contains 5 plain files and no application code:

| File | Size | Purpose |
| --- | --- | --- |
| `README.md` | 87 B | One-line description |
| `notes.txt` | 131 B | Notes on Git basics |
| `commands.txt` | 30 B | List of three Git commands |
| `branches.txt` | 134 B | Notes on branches |
| `remotes.txt` | 198 B | Notes on remotes |

History: 9 commits, including one deliberate conflict-resolution exercise and one merged PR (`#1`).
Remote branches: `main`, `feature-git-branches`, `feature-git-remotes`.

## 2. Headline finding

**There is no executable code, no dependency manifest, no configuration, and no CI in this repository.**
That means the usual security audit surface — injection flaws, auth bugs, vulnerable dependencies, secret leakage from config, insecure deserialization, etc. — does not exist here. I checked for it rather than assuming: no `package.json`, `requirements.txt`, `go.mod`, `Dockerfile`, workflow files, `.env`, keys, tokens, or credentials anywhere in the working tree or in any commit in history.

So this report is **not** "your code is safe" — it is "there is nothing to attack yet". The findings below are therefore about **repository hygiene and security posture**: the guardrails you want in place *before* real code lands here or in your next repo. They are also good practice to learn while you are learning Git.

Severity legend: **High** = fix before adding real code · **Medium** = should fix · **Low** = nice to have.

## 3. Findings and gaps

### SEC-1 — No branch protection on `main` (Medium)
Anyone with write access (and you yourself, by accident) can push or force-push directly to `main`, rewriting history. The merge of PR #1 shows you already use the PR flow; protection makes it enforced rather than optional.

### SEC-2 — No secret-leak prevention (Medium)
There are no secrets in the repo today — but there is also nothing stopping one from being committed. Once a secret is pushed it stays in history forever even after you delete the file, so the control has to exist *before* the mistake. Missing: GitHub secret scanning + push protection, a `.gitignore` covering `.env` and key files, and ideally a pre-commit hook.

### SEC-3 — No `.gitignore` (Medium)
Without it, `.env`, `*.pem`, `id_rsa`, `credentials.json`, editor/OS junk (`.DS_Store`, `.idea/`), and build artifacts can all be staged by a careless `git add .`. This is the single most common path to an accidental credential leak.

### SEC-4 — Commits are unsigned (Low)
No commit in the history is GPG/SSH-signed, so commit authorship is unverifiable — anyone can set `user.email` to yours and author commits as you. Low impact for a practice repo, standard practice on real ones.

### SEC-5 — No Dependabot / dependency scanning config (Low, preventive)
No dependencies exist yet, so nothing is currently vulnerable. Adding the config now means the day you add a `package.json` or `requirements.txt`, alerts are already on.

### GAP-1 — README is a single line with no usable content (Medium)
`README.md` says only what the repo is. It does not say what the notes cover, how the branches relate, or what a reader should do. For a learning repo, the README is the deliverable.

### GAP-2 — Two feature branches are merged but never deleted (Low)
`feature-git-branches` and `feature-git-remotes` contain no commits that are not already on `main` (verified with `git log origin/main..origin/<branch>` — empty for both). They are stale clutter and will confuse you later about what is in flight.

### GAP-3 — No LICENSE file (Low)
A public repo with no license is "all rights reserved" by default — nobody may legally reuse it. Intentional or not, it should be explicit.

### GAP-4 — Notes content is thin and inconsistent (Low)
`commands.txt` lists three bare commands with no explanation, while the other files use full sentences. No coverage of the things most likely to bite you: `git merge` vs `git rebase`, `git stash`, undoing changes (`restore` / `reset` / `revert`), and how to resolve a conflict — even though your own history contains a conflict-resolution commit.

### GAP-5 — No CONTRIBUTING / no commit-message convention (Low)
Commit messages are already decent and imperative-mood, but nothing records that as the intended convention.

### GAP-6 — No CI (Low)
Nothing to build or test today. A trivial lint check (e.g. markdown lint) would still make PR #2 onwards show a green check and get you used to reading CI.

## 4. Task list

Small, independent tasks. Do them in roughly this order; each should take minutes.

### Security

- [ ] **T1 — Enable branch protection on `main`** *(SEC-1)*
  Settings → Branches → Add rule for `main`: require a pull request before merging, block force pushes, block deletions.
  Done when: a direct `git push origin main` is rejected.

- [ ] **T2 — Turn on secret scanning + push protection** *(SEC-2)*
  Settings → Code security and analysis → enable "Secret scanning" and "Push protection". Both are free on public repos.
  Done when: both toggles read Enabled.

- [ ] **T3 — Add a `.gitignore`** *(SEC-3, SEC-2)*
  Create `.gitignore` at the repo root covering at minimum:
  ```
  .env
  .env.*
  *.pem
  *.key
  id_rsa*
  credentials.json
  .DS_Store
  .idea/
  .vscode/
  node_modules/
  __pycache__/
  ```
  Done when: `echo "SECRET=x" > .env && git status` no longer shows `.env` as untracked.

- [ ] **T4 — Enable commit signing** *(SEC-4)*
  Generate an SSH signing key, add it to GitHub as a *signing* key, then:
  ```
  git config --global gpg.format ssh
  git config --global user.signingkey ~/.ssh/id_ed25519.pub
  git config --global commit.gpgsign true
  ```
  Done when: your next commit shows a "Verified" badge on GitHub.

- [ ] **T5 — Add `.github/dependabot.yml`** *(SEC-5)*
  Preventive; configure `github-actions` now and add package ecosystems as you introduce them.
  Done when: the Dependabot tab shows the config as valid.

### Hygiene and content

- [ ] **T6 — Delete the two merged branches** *(GAP-2)*
  ```
  git push origin --delete feature-git-branches
  git push origin --delete feature-git-remotes
  git remote prune origin
  ```
  Confirm first that `git log origin/main..origin/<branch>` is empty for each (it currently is).
  Done when: only `main` remains on the remote.

- [ ] **T7 — Rewrite `README.md`** *(GAP-1)*
  Include: purpose, an index of the note files with one line each, and how to read the history as a learning exercise (PR #1, the conflict-resolution commit).
  Done when: a stranger can tell what to read and in what order.

- [ ] **T8 — Add a LICENSE** *(GAP-3)*
  Use GitHub's "Add file → Create new file → LICENSE" chooser; MIT is the usual default for practice repos. Skip only if you deliberately want all rights reserved — in which case say so in the README.
  Done when: GitHub shows a license label on the repo home page.

- [ ] **T9 — Expand `commands.txt`** *(GAP-4)*
  Give each command a one-line explanation and a usage example, matching the full-sentence style of the other notes.

- [ ] **T10 — Add `conflicts.txt`** *(GAP-4)*
  Document conflict resolution using your own commit `35e255f` as the worked example: what the markers mean, how you chose, how you finished the merge. This is the most valuable note you can write because you already lived it.

- [ ] **T11 — Add `undoing-changes.txt`** *(GAP-4)*
  Cover `git restore`, `git restore --staged`, `git reset --soft/--mixed/--hard`, and `git revert`, with a clear note on which ones are destructive.

- [ ] **T12 — Add `CONTRIBUTING.md`** *(GAP-5)*
  State the workflow you are practising: branch from `main`, imperative commit messages, open a PR, delete the branch after merge.

- [ ] **T13 — Add a markdown-lint GitHub Action** *(GAP-6)*
  A single workflow running a markdown linter on push and PR.
  Done when: a PR shows a passing check.

## 5. Suggested order

1. T1, T2, T3 — the guardrails; do these first, they are the only ones that prevent irreversible mistakes.
2. T6, T7, T8 — cleanup and presentation.
3. T9–T12 — the actual learning content, and good practice for the PR flow.
4. T4, T5, T13 — polish.

## 6. What I could not assess

- **GitHub-side settings** (branch protection, secret scanning, collaborator permissions, Actions permissions) are not visible from a clone. T1/T2 are written as "verify and enable" for that reason — check their current state before assuming they are off.
- **No runtime, build, or dependency behaviour** exists to assess.
