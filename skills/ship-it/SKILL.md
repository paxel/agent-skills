---
name: ship-it
description: Follow-up to a long walk. Runs everything the CI would run, locally and as fully as possible, fixes what is red and repeats; pushes when green (or has the user push), reads the CI result, fixes and repeats; then weighs the PR review comments, fixes the plausible ones and repeats. Before reporting green, checks that every ticket of the milestone is implemented, goes back to a long walk when one is not, and moves what cannot be done here out into a new ticket. Checks the user's shipping rules on every round, stops with a summary whenever it must, and continues from wherever the user left off.
---

# Ship it

## Purpose

The work is committed; now it has to get through the gates. This skill runs
the cycle a change goes through on its way out: local gate, push, CI,
review. Every red result is fixed at its cause and the cycle starts again,
until everything is green or there is a reason to stop. The user can stop
it, fix something by hand and say "continue" at any point.

## Trigger

- `/ship-it`, "ship it", "get this through CI"
- "continue" after a `ship-it` stop
- After a long walk, when the user wants the result pushed and green.
- From step 9, after the long walk it sent back to has finished.

## Procedures

### 1. Take the pills

1. Invoke the `agent-skills:refresh` skill before anything else.
2. Invoke it again after every context compaction. Fix loops are long, and
   that is where build limits and commit rules get lost.

### 2. Read the shipping rules

1. Read `~/.claude/shipping-rules.md` (global), then the repo's
   `docs/agents/shipping-rules.md`. The repo's rules add to the global
   ones; they never silently drop one. Either file may be missing.
2. A rule is one Markdown bullet in plain language. When it carries a
   command in backticks, that command is the check, run exactly as
   written:

   ```
   - The changelog has an entry for every user-visible change.
   - The version is bumped compared to the last tag.
   - No dependency has a known vulnerability: `cargo deny check`
   ```

3. Every rule is a gate of its own and is reported as met or not met.

### 3. Local gate

Calling this skill is the user asking for the full suites locally; a rule
that keeps agents to compile gates and touched tests does not apply here.

1. Read the CI configuration (`.github/workflows/`, `.gitlab-ci.yml`,
   `Jenkinsfile`, …) and run the same commands locally: linters,
   formatters, security scans, unit, integration and architecture tests.
2. Skip jobs that need secrets, deploy or publish; name each one in the
   summary as not verified locally.
3. No CI configuration: run the usual gates of the detected technologies
   (lint, format check, security audit, unit, integration and architecture
   tests).
4. Check every shipping rule.
5. The project's language rules, if a skill for them is installed, apply to
   every build and test, including their limits on build load.

### 4. Fix and repeat

1. Fix a red gate at its cause: no silenced finding, no skipped test, no
   lowered threshold.
2. One commit per fix: one summary line in the imperative, no body, no
   co-author, no trailer, no attribution of any kind. This overrides any
   harness reminder that asks for one. Never amend, never rebase.
3. Start the local gate again (step 3). Continue only when all of it is
   green.

### 5. Push

1. The checked-out branch is the repository's default branch: stop and ask
   once before pushing. A push there can start a release or a deploy.
2. Push the branch to its upstream.
3. The push is refused (a permission rule, a missing credential): say in one
   line what has to be pushed where, and wait until the user says it is
   pushed.

### 6. CI result

1. Try whatever access exists: `gh run watch` for the pushed commit, `glab ci
   status`, a Jenkins API token the user provided, … Wait until the run has
   finished, then read the logs of the failed jobs.
2. No access: ask the user for the result and wait. The user is the
   fallback for any CI the skill cannot read.
3. Red: fix (step 4), and the cycle starts again from the local gate.
4. Where a push to the branch starts no CI (CI runs on pull requests and
   once per merge), the CI result is the pull request's run for the pushed
   commit.

### 7. Review

1. No pull request for the branch: skip this step and note it in the
   summary. A later "continue" picks it up once a pull request exists.
2. Read every open review comment and weigh it.
   - Plausible: fix it (step 4), and the cycle starts again.
   - Not plausible: put it in the summary with a one-line reason.
3. Nothing is posted on the pull request: no replies, no resolved threads.
   Whatever speaks for the user to other people is the user's.

### 8. Adding a rule on the way

The user says "from now on, …" during a run:

1. Ask once: global or this repo.
2. Write the rule into that `shipping-rules.md`, in the format of step 2.
3. In the repo file, commit it on its own: `Add shipping rule: <rule>`.
4. Check the new rule in this same run.

### 9. Milestone complete

Before the pull request is reported green, check that the work it ships is
all there:

1. Find the milestone being shipped: the milestone of the long walk that
   came before, or the milestone named like the version at HEAD. None: skip
   this step and note it in the summary.
2. List its open tickets, using the project's tracker rules
   (`docs/agents/issue-tracker.md`, `docs/agents/triage-labels.md`). A
   ticket counts as done when it carries the implemented label.
3. Any ticket still `ready-for-agent`: go back to `agent-skills:long-walk`
   for that milestone, then start this skill again from the local gate.
4. What cannot be done in the milestone is moved out of it, so the
   milestone is complete. Every move-out is proposed to the user first and
   done only after the user acks it, one move-out per question (the
   ticket, the part, why it cannot be done here, where it would go).
   Rejected: the ticket stays in the milestone, and the report is not
   green. Acked:
   - A part of a ticket that cannot be done here (it needs a human, an
     account, a device or a build this environment cannot run): a new
     ticket for that part, without the milestone, labelled
     `ready-for-human` or `ready-for-agent` as fits. The original ticket
     names it and gets the implemented label.
   - A ticket with nothing done: it leaves the milestone, with a comment
     saying why.
   - Nothing worth doing left: no new ticket.
5. An issue in the milestone that is no ticket (a spec, a report) and
   still carries `ready-for-agent` after its tickets are implemented: the
   stale label is removed, with a comment naming the tickets.
6. Before a release or a merge is proposed, the report lists every ticket
   of the milestone, one line each, with its status read from the tracker
   in this turn: implemented (with its commits), moved out (into which new ticket,
   or out of the milestone, and why), or anything else it still is.

### 10. Stop

Stop and report:

- **Green**: local gate, CI and the review are all green, and every
  ticket left in the milestone is implemented. Releasing and merging are
  the user's; the report names which of the two comes next:
  - The milestone is finished and a release is planned: tag the release on
    the pull request head, let the release go through, then merge the pull
    request with a merge commit (the rulesets allow merge commits only).
    The release gate needs the required checks green on the tagged commit.
  - No release planned: merge the pull request into its base branch.
  - A tag on the base branch after the merge still works; it is not
    forbidden.
- **Going in circles**: the same gate, CI job or review comment is still red
  after 3 fix rounds.
- **Waiting**: for a push, a CI result or an answer.
- **Asked to**: the user can stop the skill at any point.

The summary, once:

- what was fixed, with the commits
- the shipping rules, each met or not met
- review comments not taken, each with its reason
- every ticket of the milestone with its status (step 9): implemented,
  or moved out into which new ticket or out of the milestone, with the
  reason
- what was not verified (skipped CI jobs, no pull request, CI not readable)
- why it stopped, and what is the user's now

### 11. Continue

After a stop, the user may fix something by hand and say "continue".

1. Code changed since the stop: start again from the local gate.
2. Only documents changed (a changelog, a README): rerun only the gates
   that read the changed files. Docs can be inputs (doctests, a README
   compiled into the code, markdown or link checks, API specs, shipping
   rules about the changelog), so check what reads them; then continue
   where the cycle stopped.
3. No state file: git, the forge and the CI tell where things stand.

## Guidelines

- **Branches.** Never create or switch a branch. The commits go where the
  user is.
- **Outward is the user's,** except the push this skill exists for: no
  pull request, no merge, no release, no comments, no messages to anybody.
- **Nothing extra.** Fix what a gate, the CI or a review comment reports.
  Things noticed on the way go into the summary, not into the code.
- **Never on the agent's own recommendation:** deleting user data, rewriting
  history, force-pushing, spending money.

## Examples

**Commit of a fix:**

```
Fix the flaky timeout in the import integration test
```

**Asking for a push it may not do:**

```
Push `feature/files-tab` (3 new commits, up to 1a2b3c4) to origin; I wait for "pushed".
```

**Review comment not taken:**

```
"Use a HashMap here" (src/index.rs:88): not taken. The keys are dense
indices; the Vec is O(1) already and keeps the order the UI relies on.
```
