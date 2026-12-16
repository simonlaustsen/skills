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

- **[review-pr](./skills/engineering/review-pr/SKILL.md)**: Review a pull request, yours or someone else's, on separate axes run as parallel sub-agents: Spec, Correctness, Standards (the repo's own rules plus a [clean-code baseline](./skills/engineering/review-pr/references/clean-code.md) from labs42io/clean-code-typescript) and Accessibility (UI changes, [WCAG 2.2 AA checklist](./skills/engineering/review-pr/references/accessibility.md)). Posts one inline comment per finding, marked Blocking, Should fix or Optional, with one-click `suggestion` blocks for small fixes, in a polite, plain-English tone. Posts straight away, and never approves or requests changes.
- **[rename-chat](./skills/engineering/rename-chat/SKILL.md)**: Rename the current chat to `<id> - <topic> - <activity>`, such as `#1234 - Asset filters - review`, so it is easy to find in the sidebar. Uses the harness's own rename tool, re-renames when a better ID appears, and keeps a `(waiting: ...)` suffix while blocked.

## Adding a skill

1. Create `skills/<bucket>/<name>/SKILL.md` with `name` and `description` frontmatter. The description is what the agent reads to decide when to reach for it, so say when to use it.
2. List it in `skills` in [`.claude-plugin/plugin.json`](./.claude-plugin/plugin.json) and in this README.
3. Bump `version` in `plugin.json` and `marketplace.json`.

## Credits

Inspired by [Matt Pocock's skills](https://github.com/mattpocock/skills) (MIT). The clean-code baseline in `review-pr` is distilled from [labs42io/clean-code-typescript](https://github.com/labs42io/clean-code-typescript) (MIT).
