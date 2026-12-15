# Skills

My agent skills. Small, composable, and meant to be adapted. The layout and the plugin packaging follow [mattpocock/skills](https://github.com/mattpocock/skills), which is where the idea of two-axis, sub-agent code review comes from.

## Installation

### Claude Code

```bash
claude plugin marketplace add simonlaustsen/skills
claude plugin install simonlaustsen-skills@simonlaustsen
```

If the repo is private, Claude Code reads it with your git credentials, so `gh auth login` as the owning account first.

### Any other agent

```bash
npx skills@latest add simonlaustsen/skills
```

## Skills

### Engineering

- **[review-pr](./skills/engineering/review-pr/SKILL.md)**: Review a pull request, yours or someone else's, on three separate axes (Spec, Correctness, Standards) run as parallel sub-agents, plus a merge-danger call. For your own PR it is a pre-review to-do list; for someone else's it drafts comments you can send. Never posts, approves or requests changes without an explicit yes.

## Adding a skill

1. Create `skills/<bucket>/<name>/SKILL.md` with `name` and `description` frontmatter. The description is what the agent reads to decide when to reach for it, so say when to use it.
2. List it in `skills` in [`.claude-plugin/plugin.json`](./.claude-plugin/plugin.json) and in this README.
3. Bump `version` in `plugin.json` and `marketplace.json`.

## Credits

Inspired by [Matt Pocock's skills](https://github.com/mattpocock/skills) (MIT).
