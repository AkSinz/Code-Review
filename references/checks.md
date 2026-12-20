# Checks and tools

## Search fast

Searching is most of a review: every caller, every string use, every consumer. Use the fastest tool installed:

| Job | Use | Otherwise |
|---|---|---|
| Search code | `rg` (ripgrep: faster, and skips `node_modules` and ignored files) | `grep -rn` |
| Find files | `fd` | `find` |
| Exact call sites, by code structure rather than text | `ast-grep run -p 'name($$$)' -l <lang>` | `rg` plus reading each hit |
| Read JSON (CI output, API answers) | `jq` | the language at hand |
| Secrets in history | `gitleaks` | `rg` for key-shaped strings |

Never stop a review to install anything. When a faster tool was missing, the report's last line offers it once, for example: "Faster next time: `brew install ripgrep fd ast-grep`." Install only after the user says yes.

## What to run

Run checks the way the repo's CI runs them (its CI file: environment flags, worker counts, the toolchain it pins), in the throwaway copy (`references/git.md`).

| The change | Run yourself | Leave to CI, if CI runs it before the merge |
|---|---|---|
| Text only | nothing, or the repo's text checks if it has them | everything else |
| Low risk | lint, type check, the tests for the touched files | the full suite, the build, browser tests |
| Typical | lint, type check, the tests around the change and its impact map | the full suite, the build, browser tests |
| Risky, or a repo with no CI | the repo's full gate, once | nothing |
| UI | also the repo's visual and keyboard checks for the changed screens, if it has them, and look at the screenshots yourself, including empty, error and narrow-screen states | |

Checks left to CI go under Merge in the report, named, with "must pass on <head>".

## Reuse, don't repeat

A run on exactly this code counts and isn't repeated: a CI pipeline on this commit; a run you watched after the last edit; the author's run with its full output, on the same commit or tree. Say which. A result reported without its output is "reported, not run again". For a risky change, still run the tests on the risky path yourself.

## Results

- **passed** or **failed**.
- **fails without this change too:** show it on the unchanged code in the copy. It goes under "outside this change" and doesn't block.
- **flaky:** it failed, then passed on a rerun. It's a blocker only if the change brought it in.
- **failed under load:** a timeout or processor-budget failure on a busy machine. Rerun once the way CI runs it, then record the outcome.
- **reused from <where>**, or **left to CI**.
- **couldn't run: <why>:** never counts as passed. If CI will run it before the merge, list it under Merge. If not, and it's a check the change needs, say so in the summary.

## Busy machines

If the workspace or repo names a lock or queue for heavy runs, use it. Give every heavy run a time limit, so a stall ends as a failure. Never wait indefinitely for a lock: leave that check to CI and say so.

## Never

- Checks never write to the repo under review: no fix flags, no snapshot or baseline updates.
- No installs beyond the lockfile, and those only in the throwaway copy.
- No repo or no shell (pasted code): run nothing, and say the verdict rests on reading alone.
