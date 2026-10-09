# Getting started

Windows x64 is the only system that has been tried. Linux and macOS code is compiled and checked but has never been run.

## 1. Get the program

Download `usage-cockpit-0.1.0-windows-x64.exe` and `SHA256SUMS` from the [release](https://github.com/Josbrig/ClaudeCodeTokenUsageCockpit/releases/tag/v0.1.0). Compare the checksum before you start the file:

```
Get-FileHash usage-cockpit-0.1.0-windows-x64.exe -Algorithm SHA256
```

The program is not signed, so Windows SmartScreen may warn. Choose *More info*, then *Run anyway*, if you trust the file.

## 2. Start it and connect it

1. Start the file (any folder; nothing is installed). A small window opens and stays on top.
2. Press **Set up bridge** and confirm. This changes one entry in your Claude Code settings, after showing what changes, and makes a backup of the file first.

## 3. Use Claude Code in a terminal

Open a terminal (in VS Code: *Terminal*, *New Terminal*), type `claude` and send a message. After the answer the rows fill with the percentages of both windows.

<p align="center">
  <img src="https://raw.githubusercontent.com/Josbrig/ClaudeCodeTokenUsageCockpit/main/docs/images/starting-claude-code-in-a-terminal.png" alt="The input box of Claude Code in a terminal with a sample request; the name of the Windows user in the path is blacked out" width="640">
</p>

Press `D` or the small button at the lower right for the detailed view.

## If you work in the VS Code extension

The extension apparently does not call the status line, so no new percentages arrive from it. The rows then show the last percentage, grey and marked *stale*, or, when it has expired, the tokens of the last 5 hours or 7 days counted from the session files. Start `claude` in a terminal once to get percentages again.

## Removing everything

Press **Remove everything** in the detailed view. It removes the entry in the Claude Code settings (with the backup copies kept), an entry for starting with the system that an earlier version may have made, and, if you choose, the data and configuration folders. Then delete the program file.

The full manual: [user-guide.md](https://github.com/Josbrig/ClaudeCodeTokenUsageCockpit/blob/main/docs/user-guide.md).

## Build it yourself

On Windows, `scripts\setup-dev-windows.ps1` checks and installs the tools, and `scripts\build.ps1` builds everything and asks how. Details: [development guide](https://github.com/Josbrig/ClaudeCodeTokenUsageCockpit/blob/develop/docs/development-guide.md).
