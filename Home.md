# Claude Code Token Usage Cockpit

A small always-on-top window that shows how much of your Claude **5-hour** and **weekly** usage limit you have used, whether you are ahead of or behind an even pace until the next reset, and the token use of Claude Code on your computer, per model and per day.

> **Status: pre-release 0.1.0 for Windows x64.** [Download and release notes](https://github.com/Josbrig/ClaudeCodeTokenUsageCockpit/releases/tag/v0.1.0). Read [What it cannot do](What-it-cannot-do) first: the percentages arrive live only while Claude Code runs in a **terminal**.

<p align="center">
  <img src="https://raw.githubusercontent.com/Josbrig/ClaudeCodeTokenUsageCockpit/main/docs/images/compact-view.png" alt="Compact view: the 5-hour and 7-day windows as bars with pace state, used percentage and time to reset" width="360">
</p>

## The idea

Use your whole quota, but never run dry before the reset. At any moment the cockpit answers one question at a glance:

**Am I using my quota faster or slower than an even pace?**

## What it does today

- Shows both windows: used, remaining, time to reset, with a chart of the current period.
- Pace indicator with three states (too slow, on pace, too fast), readable without relying on colour; deviation, pace factor, forecast of when 100 % would be reached, projected unused remainder, recommended pace, binding limit, weekly plan.
- Always shows how old the displayed data is.
- Token statistics from the session files of Claude Code on the same computer: per model and per day, with charts, in the detailed view.
- When a window has no current percentage, the tokens of the last 5 hours or 7 days are shown instead.
- One portable file, no installer. Setup and removal of the connection to Claude Code are buttons in the window.

<p align="center">
  <img src="https://raw.githubusercontent.com/Josbrig/ClaudeCodeTokenUsageCockpit/main/docs/images/detailed-view.png" alt="Detailed view: usage charts with target line, deviation, pace factor, forecast, weekly plan and token statistics" width="420">
</p>

## Where the numbers come from

1. **Percentages:** Claude Code hands them to a small bridge program through its documented *status line* interface. This works while Claude Code runs as the **terminal client**; the VS Code extension apparently does not call the status line.
2. **Token counts:** from the session files that Claude Code writes on your computer. They work any time, for this computer only.

The program makes no network connection of its own in this version.

## Pages

- [Getting started](Getting-started): start it so that it shows live values.
- [What it cannot do](What-it-cannot-do): the limits.
- [Documents](Documents): manual, technical documentation, requirements, concept and the look back at the project.
- [Development](Development): the state of the branch `develop` after 0.1.0: build script, test program, requirements and concept in work.

## Disclaimer and licence

This is an unofficial project. It is not affiliated with, endorsed by, or sponsored by Anthropic. "Claude" and "Claude Code" are trademarks of Anthropic, used here only to describe compatibility.

Licensed under the [Apache License 2.0](https://github.com/Josbrig/ClaudeCodeTokenUsageCockpit/blob/main/LICENSE). The licences of the components that are built in are listed in [THIRD_PARTY_LICENSES.md](https://github.com/Josbrig/ClaudeCodeTokenUsageCockpit/blob/main/THIRD_PARTY_LICENSES.md).
