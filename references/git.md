# Git: ids, throwaway copies, history, merge readiness

Read this when the review runs checks or probes, covers uncommitted work or someone else's merge request, or reports on merge readiness.

## Which code the review covers

- **A commit, branch or merge request:** its head commit. The change is `git diff <base>...<head>`; the three dots mean "since it split off the base".
- **Uncommitted work:** a *tree id* (git's fingerprint of a whole snapshot of files) for everything together, built without touching the real staging area:
  ```
  tmp=$(mktemp); cp "$(git rev-parse --git-path index)" "$tmp"
  GIT_INDEX_FILE="$tmp" git add -A && GIT_INDEX_FILE="$tmp" git write-tree
  ```
  This adds objects to `.git` and changes nothing else. The change is `git diff HEAD <tree>`.
- **New files:** list them with `git ls-files --others --exclude-standard`. One that looks accidental (a scratch script, an env or key file, build output) is a suggestion. It's a blocker if it holds a secret.
- **Outside git** (pasted code, a single file): there's no id. The verdict covers only what you were shown, and the report says it rests on reading alone.
- **The report's coverage line:** for a branch, `git diff <base>...<head> | git patch-id --stable` gives a fingerprint of the change itself. It stays the same after a clean rebase and changes when the change, or the lines right around it, change. Add it when the caller may rebase before merging.

## The throwaway copy

All checks, probes and deliberate breaks run here.

1. Clone by path, with hooks off: `git -c core.hooksPath=/dev/null clone -q <repo path> <tmp>`. Cloning by path brings along the objects written for uncommitted work.
   - With no local clone, clone the remote.
   - A plain copy of the folder is fine when it's quicker and `.git` is a folder. When `.git` is a file (a worktree or a submodule), clone instead: a copy would still point at the real repository.
2. Someone else's merge request, or a commit you don't have: fetch it into the copy only, never into the repo under review. On GitLab that's `git -C <tmp> fetch <remote URL> refs/merge-requests/<iid>/head`; on GitHub, `refs/pull/<n>/head`.
3. Put HEAD on the id:
   - a commit: `git -C <tmp> checkout -q --detach <id>`;
   - uncommitted work: `git -C <tmp> checkout -q --detach <the repo's HEAD>`, then `git -C <tmp> read-tree -u --reset <tree>`, then `git -C <tmp> -c core.hooksPath=/dev/null -c user.name=review -c user.email=review@localhost commit -q --allow-empty -m scratch`.
4. Confirm `git -C <tmp> rev-parse HEAD^{tree}` prints the id's tree before the first check.
5. Give anything that compares with the base the base's commit sha, never a branch name. In a clone made from a local path, `origin/<branch>` is the local branch, not the server's.

Everything you write, scripts included, stays in the copy. Never use a git worktree for this: it leaves records in the real repo that others see. Install only what the lockfile pins, and only in the copy.

**Is the local clone current?** Compare `git ls-remote origin refs/heads/<branch>` with `git rev-parse origin/<branch>`, and say so if it's behind. Never fetch into the repo under review.

## Secrets in the history

Scan the added lines of every commit, not only the final diff: `git log -p --no-merges <base>..<head>`. Look for key-shaped strings: tokens, private keys, connection strings, `.env` contents. Use `gitleaks` if it's installed.

A secret that one commit adds and a later commit deletes stays in the history, and on the code host once pushed. That's a blocker: the fix is to rewrite the branch before it's pushed, or to rotate the secret if it already was.

## Merge readiness, locally

- **Conflicts:** `git merge-tree --write-tree <base sha> <head sha>` exits non-zero and lists the conflicting files when there are conflicts.
- **Behind:** `git rev-list --count <head>..<base>`. It matters when the base has since changed files the change touches (`git diff --name-only <head>...<base>` against the change's own files), or when the repo merges only up-to-date branches.
- **Code host, read-only:** read the merge request's own state: mergeability, the head pipeline's commit and result, unresolved threads.
  - GitLab: `glab mr view <iid> -F json`. With `glab api`, always pass `--method GET`: adding any field otherwise turns it into a write.
  - GitHub: `gh pr view <n> --json mergeable,mergeStateStatus,statusCheckRollup,reviewDecision`.
  - Or use the host's connector, with its read tools only.
- **CI job retries:** a test job that failed and then passed on retry in the same pipeline is flaky, not green. Name the test.
