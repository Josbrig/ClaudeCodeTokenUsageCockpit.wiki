# Claude Code Token Usage Cockpit

A tiny, always-on-top window that shows how fast you are using your Claude **5-hour** and **weekly** limits, and whether you are ahead of or behind an even pace until the next reset.

> **Status: in development. There is no download yet.**
> The requirements are approved, the concept is written and the first code is in place.

## The idea

Use your whole quota, but never run dry before the reset. At any moment the cockpit answers one question at a glance:

**Am I using my quota faster or slower than an even pace?**

## How it is planned to work

1. Claude Code hands its usage figures (percent used and reset time of both limits) to a small bridge program through its documented status line interface.
2. The bridge stores them on your computer. The cockpit is designed to work offline: no data leaves your machine.
3. The cockpit window reads them, calculates pace, forecast and recommended pace, and shows the result in a small window.

## Planned features (not available yet)

- Live view of both limits: used, remaining, time to reset
- Pace indicator with three states (too slow, on pace, too fast), readable without relying on colour
- Forecast of when 100 % would be reached, projected unused remainder, recommended pace
- Always shows how old the displayed data is
- Statistics from local session transcripts (tokens per model, cache share)
- One executable per platform, no installer: Windows x64, macOS Apple Silicon, Linux x64, Linux arm64 (Raspberry Pi)

## Good to know

- It works with Claude Pro and Max subscriptions and receives data only while Claude Code is running.
- The figures are percentages, because Anthropic does not publish absolute limits.

## Follow the project

The details live in the repository, not here. The links point to the development branch.

- [Project overview (README)](https://github.com/Josbrig/ClaudeCodeTokenUsageCockpit#readme)
- [Project description](https://github.com/Josbrig/ClaudeCodeTokenUsageCockpit/blob/develop/docs/project-description.md)
- [Requirements](https://github.com/Josbrig/ClaudeCodeTokenUsageCockpit/blob/develop/docs/requirements.md)
- [Concept](https://github.com/Josbrig/ClaudeCodeTokenUsageCockpit/blob/develop/docs/concept.md)
- [Milestones](https://github.com/Josbrig/ClaudeCodeTokenUsageCockpit/milestones)
- [Open issues](https://github.com/Josbrig/ClaudeCodeTokenUsageCockpit/issues)

## Disclaimer and licence

This is an unofficial project. It is not affiliated with, endorsed by, or sponsored by Anthropic. "Claude" and "Claude Code" are trademarks of Anthropic, used here only to describe compatibility.

Licensed under the [Apache License 2.0](https://github.com/Josbrig/ClaudeCodeTokenUsageCockpit/blob/main/LICENSE).
