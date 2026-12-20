# Repo review

A whole repo is too much to read line by line, and most of it isn't where the risk is. So do one pass to understand the repo and rank its risks. Then read the risky parts closely, sample the rest, and say plainly which was which. The repo's size sets breadth (how much you sample, how many readers) and the risk map sets depth. There's no promise of full coverage.

The answer is an assessment in words, not PASS or NEEDS FIXES. It judges the code and its current state. How the code got there (who wrote, approved or merged what) is left out unless the user asks.

## Pass 1: understand it and rank the risks

Do this pass yourself. Small probes in a throwaway copy, to show a finding is real, are welcome in both passes.

- **What it's for and where it stands.** Read the README, the agent docs and any plan. Find out what's built, what's missing and what's switched off. A repo that is a foundation with no product yet is judged as one.
- **Its rules and checks.** Read the agent and contributor docs and the CI file. Is the default branch green now? Which checks exist, which only warn, and which can't fail? Is each firm rule enforced by a check or only written down? Read the dependency audit: the CI job's output, or the package manager's audit command.
- **Its shape.** Count files and lines per folder (`git ls-files`, `fd`), leaving out dependencies, build output, lockfiles and generated files. Say what you left out.
- **The risk map.** Rank areas by how much harm a mistake there could do and how likely one is:
  - where data comes in from outside;
  - sign-in, sessions and permissions;
  - money;
  - tenant isolation;
  - anything that talks to another system;
  - settings and secrets, including the git history;
  - the build and deploy path;
  - the code with the weakest tests;
  - the largest and most-changed files.

Then say which areas get the close read and which get sampled, and carry on without waiting.

## Pass 2: read the risky parts closely

- **Read the top of the risk map in full,** with `what-to-look-for.md`.
  - When you can start agents, use up to four readers in parallel, one area each. Give each the repo's rules, its area and what the repo is for.
  - Ask each for findings, most serious first: the line, how it's triggered, whether it can be reached today, the fix. Then one line each for anything smaller.
  - When you can't start agents, read in order of risk and say where you stopped.
- **Sample the rest:** in each remaining area, the largest file, the most recently changed and one typical file.
- **Across areas, ask:**
  - Is the same job done in two different ways?
  - If someone broke this area tomorrow, would a test notice? For the riskiest area, break a handful of failure paths in a throwaway copy and see whether the tests notice.
  - Do the docs match the code?
- **A new repo:** compare its setup (CI, lint and type settings, structure, docs) with two or three recent repos on the same stack nearby. They're a reference, not law.
- **Open every serious finding yourself before reporting it.** A reader's finding is a claim until you've seen the line. Say for each whether it can be reached today.

## Output

```
## Repo review: <repo> at <commit>
<Two or three plain sentences: how good it is, what stage it's at, and the one thing to do first.>

### Where it stands
<What's built and what isn't; is the default branch green; the state of the tests.>

### What's strong
<Short: what to keep doing, with the file that shows it.>

### Issues (most serious first)
1. **<What's wrong>** (high | medium | low; reachable today or not). `path:line`. How it's triggered. Why it matters. Fix.

### What I read
<In full: … · Sampled: … · Not read: …>

### Next steps
1. <In order.>
```

Keep it to what a person can read in one sitting, about 60 to 90 lines. Explain each technical term in a few words the first time it appears.
