# What it cannot do

The first brief asked for a program that shows the token use "as live as possible". Version 0.1.0 does that only in one way of working. The details and the reasons are in [current-state.md](https://github.com/Josbrig/ClaudeCodeTokenUsageCockpit/blob/main/docs/current-state.md).

| Situation | What the window shows |
|---|---|
| You chat in Claude Code in a **terminal** | live percentages, pace, forecast and charts |
| You work only in the **VS Code extension** | no new percentage; the last one goes grey (*stale*), later the token count of the last 5 hours or 7 days from the session files |
| Windows has just started and nobody chats | the last values, grey, or the token count |
| You use another computer | not visible; the program reads only its own computer |
| No Claude Code on the computer | nothing, except older records |

## The reasons

- The 5-hour and 7-day **percentages** exist only in the *status line* data that Claude Code hands to a program. The terminal client calls it after every answer; the VS Code extension apparently does not.
- For a Pro subscription there is no official, documented interface that returns these percentages without a running Claude Code. Anthropic does not publish absolute limits, so the program can show percentages, not a number of tokens that are left.
- The **token counts** come from session files whose format Anthropic does not document; a new version of Claude Code can change them.
- The program is portable: nothing starts it with Windows any more (the switch was removed because a window that starts with the system has no live values to show).

## Not done yet

- Linux and macOS: the code is compiled and checked from Windows only.
- Not tried on a Windows without development tools.
- Not signed.
- The check on GitHub only looks for required files; it does not build or test.

## What happens next

The look back at the project says what went wrong and what is to be done differently: [retrospective.md](https://github.com/Josbrig/ClaudeCodeTokenUsageCockpit/blob/main/docs/retrospective.md). The way of the project changes after this release; what is in work is on the page [Development](Development), the discussion is in [issue 175](https://github.com/Josbrig/ClaudeCodeTokenUsageCockpit/issues/175).
