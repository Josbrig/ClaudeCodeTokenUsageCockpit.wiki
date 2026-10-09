# Development

The released version is 0.1.0 (branch `main`). Work after it happens on the branch `develop`. This page says what is there and what is still a draft.

## Build everything with one script (Windows)

`scripts\build.ps1` makes a CMake build folder, **asks** which build tool to use (only what is installed; Ninja is recommended for VS Code) and what to build, shows the plan and builds: the program, the test program, the checks, the tests and the release file with its checksum. With `-Yes` it asks nothing and never deletes a folder; `-ReplaceFolder` deletes an existing build folder of another tool. A real run built everything and all six ctest tests passed.

- Script: [scripts/build.ps1](https://github.com/Josbrig/ClaudeCodeTokenUsageCockpit/blob/develop/scripts/build.ps1)
- How to set up the tools, build and change the program by hand: [development guide](https://github.com/Josbrig/ClaudeCodeTokenUsageCockpit/blob/develop/docs/development-guide.md)

## Test program for the account usage

[tools/usage-probe](https://github.com/Josbrig/ClaudeCodeTokenUsageCockpit/blob/develop/tools/usage-probe/README.md) is a small cargo project of its own. It reads the 5-hour and 7-day percentages of the own subscription with the sign-in token that Claude Code stored, a few times at an interval, and shows what the interface answers. It never prints, writes or renews the token. The interface is not documented by Anthropic. How the terms of use apply is described in [research/token-dimensions-and-terms.md](https://github.com/Josbrig/ClaudeCodeTokenUsageCockpit/blob/develop/docs/research/token-dimensions-and-terms.md).

## Requirements in work (drafts)

| Requirement | Subject |
|---|---|
| REQ-121 | a local database for the usage history, without a time limit, deletion only by the owner |
| REQ-122 | the token use of every Claude Code client on the computer, live within 2 seconds |
| REQ-123 | transfer of the history to another computer |
| REQ-124 | usage percentages from the account with the stored token of Claude Code |
| REQ-019 | other server-side sources, deferred |

All of them are drafts, none is built. [Requirements](https://github.com/Josbrig/ClaudeCodeTokenUsageCockpit/blob/develop/docs/requirements.md), [concept for REQ-124](https://github.com/Josbrig/ClaudeCodeTokenUsageCockpit/blob/develop/docs/concept-account-usage.md), [research on data sources](https://github.com/Josbrig/ClaudeCodeTokenUsageCockpit/blob/develop/docs/research/data-sources.md).

## Follow the work

[Issue 175](https://github.com/Josbrig/ClaudeCodeTokenUsageCockpit/issues/175) holds the discussion of the new concept; [open issues](https://github.com/Josbrig/ClaudeCodeTokenUsageCockpit/issues) and [milestones](https://github.com/Josbrig/ClaudeCodeTokenUsageCockpit/milestones) show the rest.
