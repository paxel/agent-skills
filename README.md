# agent-skills

A few working-style skills for Claude Code, shared as a courtesy. They follow the
[Agent Skills](https://agentskills.io/specification) format and ship as a Claude Code plugin.

## Install

```
/plugin marketplace add paxel/agent-skills
/plugin install agent-skills@paxel
```

Skills are then available as `agent-skills:<name>`.

## Skills

- [blunt-replies](skills/blunt-replies/SKILL.md): every reply opens with `OK` or `NO` and a time stamp; no flattery, no agreement rituals.
- [customer-service](skills/customer-service/SKILL.md): collect complaints without fixing anything until the queue is closed, then grill them one question at a time.
- [refresh](skills/refresh/SKILL.md): reload your standing policy skills ("take your pills") and acknowledge each one.
- [long-walk](skills/long-walk/SKILL.md): after a grilling, carry a whole milestone to committed code without asking, one commit per ticket.
- [ship-it](skills/ship-it/SKILL.md): after a long walk, run everything the CI would run, push, read the CI result and weigh the review comments; fix and repeat until green.

## Works best with Matt Pocock's skills

`customer-service` and `long-walk` are built around a grilling: an interview that settles
every decision before any code is written. That workflow comes from
[Matt Pocock's skills](https://github.com/mattpocock/skills), and especially his grilling
skill. I use them heavily and these skills rely on them. In my words: they are "really
fucking good".

```
/plugin install mattpocock-skills
```

It is in Claude Code's official marketplace, so there is nothing to add first.

## Extension files

The skills ship with defaults; you adapt them with files of your own instead of editing the skills.

- One file per skill: `~/.claude/agent-skills/<skill>.md` for all repos, and optionally
  `docs/agents/<skill>.md` in a repo. The repo file adds to the global one and wins where
  they disagree.
- A setting is a bullet `- <name>: <value>` under a `## Settings` heading. Each skill names
  its settings and their defaults; a setting you leave out keeps its default.
- A skill without settings or lists of yours needs no file.

### refresh.md

`refresh` loads the skills listed in `~/.claude/agent-skills/refresh.md`, then those in the
repo's `docs/agents/refresh.md`, one per line, in order. A line may carry arguments after the
skill name; empty lines and `#` comments are ignored. Until 0.4.0, `~/.claude/refresh.list`
is still read when `refresh.md` does not exist.

```
# standing policies, loaded in this order
style-plugin:terse-mode full
my-commit-rules
agent-skills:blunt-replies
```

### ship-it.md

`ship-it` checks the rules in `~/.claude/agent-skills/ship-it.md` (all repos) and in the repo's
`docs/agents/ship-it.md` (adds to the global ones). One rule per bullet under `## Rules`, in plain
language; a command in backticks is run exactly as written. Say "from now on, …" during a run and
`ship-it` writes the rule down for you. Until 0.4.0, `shipping-rules.md` is still read under its
old names when `ship-it.md` does not exist.

```
## Rules
- The changelog has an entry for every user-visible change.
- The version is bumped compared to the last tag.
- No dependency has a known vulnerability: `cargo deny check`
```

Settings, under `## Settings`:

- `early-pr` (default `off`): `on` pushes and opens a draft pull request before the local gate, so
  the CI runs while the local gate does; the draft is marked ready once everything is green.
- `default-branch-stop` (default `on`): ask once before pushing the repository's default branch;
  `off` pushes it like any other branch.

## License

MIT
