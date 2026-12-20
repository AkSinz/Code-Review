# Output formats

The change-review format is in SKILL.md section 9. The others are below.

## Re-check

```
## Re-check: PASS | NEEDS FIXES
Reviewed: <new commit or tree> · <what changed since the last review>
- Blocker 1 · fixed | not fixed · <the evidence>
- What the fixes broke: <findings, or "nothing found">
- Missed earlier: <only if a real defect was missed the first time>
### Checks
- `<command>`: <result>
### Merge
- <checklist items, or "ready">
```

A follow-up that only changes text gets one line: `Re-check: text only, nothing to review.`

## Drafted comments for a merge request

Write these only when the user asks. Never post them.

- **Which findings:** every blocker, plus only the suggestions a person would thank you for. Skip anything minor.
- **One comment per finding,** anchored at `path:line`.
- **Label each one** so no reader can take a suggestion for a blocker: `blocking:` or `suggestion (non-blocking):`.
- **Keep them short:** one to three plain sentences on what and why, in a friendly tone. No jargon the author wouldn't use, and no lecture.
- **Small, complete fixes** get the host's suggestion block. On GitLab:
  ````
  ```suggestion:-0+0
  <replacement line>
  ```
  ````
  Leave the suggestion block out when the fix spans several places or needs follow-up steps.
- **One summary comment** comes first: the verdict in a sentence, plus the number of blocking items and suggestions.

```
### Draft comments (not posted)
Summary: <one or two sentences>

1. `path:line` · blocking: <comment>
2. `path:line` · suggestion (non-blocking): <comment>
```

## Repo review

See `references/repo-review.md`.
