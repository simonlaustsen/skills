---
name: rename-chat
description: "Rename the current chat so it is easy to find in the sidebar: a work item ID (PR number or issue ID), a one-or-two-word topic, and the kind of work being done, e.g. `#1234 - Asset filters - review`. Use when the user asks to rename or name the chat, when starting a piece of work tied to a PR or issue, or when another skill or workflow says to name the chat. Also keeps a `(waiting: ...)` suffix up to date while work is blocked."
---

# Rename the chat

Give the chat a short, scannable title so the user can find it again among many.

## Rename with the harness's own tool

Use whichever rename mechanism the harness offers:

- Claude Code desktop: the session title tool, `mcp__ccd_session_mgmt__set_session_title`.
- Claude Code CLI: the user's `/rename` command. You cannot run it yourself, so suggest the title and tell the user to type it.
- Anything else: look for a tool whose name or description mentions renaming or titling the chat or session.

If there is no way to rename, skip it and say so in one line. Do not fake it by repeating the title in every message.

## Format

`<id> - <topic> - <activity>`

- **`<id>`**: the work item the chat is about, first match wins:
  1. `#<number>` for a single pull request.
  2. `Stack #<number>` for a stack of PRs, using the stack number the host shows, not a PR number.
  3. The issue ID, such as `ABC-123`, when there is no PR yet.
  4. Omit the ID, and its separator, when neither exists yet.
- **`<topic>`**: one or two words for what the PR or issue changes. Name the thing, not the verb: `Asset filters`, not `Fixing the filters`.
- **`<activity>`**: a short lowercase verb or verb phrase for what this chat is doing, such as `build`, `plan`, `scope`, `review`, `address reviews`, `babysit`, `create PR`, `debug`, `investigate`, `refactor`, `write tests`. Pick one the user would search for. Do not invent a long one.

Examples:

- `#1234 - Asset filters - review`
- `Stack #7 - Alarm rules - address reviews`
- `ABC-123 - Asset filters - build`
- `Alarm rules - scope` (no ID yet)

Keep the whole title short enough to survive a narrow sidebar, ideally under 50 characters. Shorten the topic before anything else.

## When to rename

- **When the work starts.** Name the chat as soon as you know the ID or have a topic. Do not wait for the end.
- **When a better ID appears.** A new PR replacing the issue ID, or a stack replacing a single PR. Rename again, keeping topic and activity unless they changed too.
- **When the activity changes** in a way the user would look for, such as `build` turning into `address reviews`. Not for every small step.
- **Only the workflow the user started names the chat.** A skill followed from inside another skill keeps the existing name. A user who has already named the chat themselves is not overridden unless they ask.

If the user gives an ID or topic in their request, use theirs as written. If you would have to guess, use what is known and leave the rest out rather than inventing it.

## Waiting suffix

While blocked on something that frees up by itself, append ` (waiting: <what>)`, such as ` (waiting: CI)` or ` (waiting: port)`. Remove it when work resumes. Any skill or workflow may add or remove this suffix, but only for waits on something other than the user.

Example: `#1234 - Asset filters - babysit (waiting: CI)`

## Do not

- Put personal details, customer names, or secrets in the title. Titles show in sidebars and screenshots.
- Rename again just to reword the same title.
- Ask the user to confirm the title. Renaming is cheap and they can change it. Tell them the new name in one short line after.
