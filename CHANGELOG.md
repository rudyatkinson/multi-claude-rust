# Changelog

All notable changes to Multi Claude. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
This file is shown inside the app under **What's new**.

## [0.6.6] - 2027-01-01

### Fixed
- A session of a new token account (**Add account → OAuth token**) stopped at Claude Code's "Select login method" although its token was set. Claude Code's first-run setup asks for a login without looking at the token; the app now marks that setup as done in the account's own `.claude.json` before a session starts. This covers token accounts you already have as well. Accounts with a browser login keep the setup, since it is where they log in.

## [0.6.5] - 2026-12-08

### Changed
- macOS: the app no longer carries the files of the Windows File Explorer menu, which only Windows uses. The DLL among them was the one Intel (x86-64) file in the app. macOS says of 0.6.4 that it "includes a component that will not open in macOS 28"; if the notice still comes with this version, the Intel component is outside the app: a `claude`, Node or shell that is installed in its Intel build.

## [0.6.4] - 2026-11-18

### Changed
- Putting idle sessions to sleep is a switch in Settings → Sessions, on by default, next to the minutes. Switched off, a tab sleeps only when you choose **Sleep now**; the minutes are kept for when it is on again. A saved "0 = never" opens as switched off.

### Fixed
- Tabs that came back asleep after a restart all looked alike: only the folder and the account, over an empty terminal, so each had to be woken to see what it was. A sleeping tab is now called by its conversation's title (as Claude Code named it, else the start of the last message), its tooltip adds the last message, and its terminal shows the output it fell asleep with. The output is kept in `replays/` in the app's data folder while the tab sleeps.

## [0.6.3] - 2026-11-09

### Fixed
- An Ultra account was labelled Max and kept a stale 5-hour row. Claude Code now reports the plan tier (`planTier`, `max_20x` for Ultra), which the badge follows, and a `/usage` report that lists weekly limits only drops the 5-hour window instead of keeping the one from before the plan changed.
- The Claude Code version in the sidebar footer stayed at what was found at start. Claude Code updates itself in the background; the version is now read again when the window comes to the front, at most every 10 minutes.

## [0.6.2] - 2026-11-09

### Added
- **Tabs in the sidebar.** Settings → Window → **Tab strip: Sidebar** lists every tab under the account cards, grouped under "Area 1", "Area 2" headers when the window is split; the areas then have no strip of their own. Drag the line between the accounts and the tabs to share the room, double-click it for the default height. **+ New session** at the foot of the list starts a session in the area that has the keyboard. Drag a tab within the list, onto another area's header, or out onto the areas to split them; a folder dropped on the list opens there. Collapsed, the sidebar shows one mark per tab.
- **A single account card.** Drag the line up to the top and the accounts fold to the card of the active tab's account. Its **Other accounts** button lists the rest with their usage bars, refresh and menu, over the terminal if need be; click one to show it in the card until another tab comes to the front.

### Changed
- **Tab strip: Left is now Sidebar.** The column of tabs beside each area gives way to the list in the sidebar; a saved "Left" opens as Sidebar.
- **Add account** moved from its own row into the footer's icon row, as its first, double-width button.
- An account's menu opens above its button where the window ends, and a list that scrolls no longer cuts it off.

## [0.6.1] - 2026-11-09

### Fixed
- The update bar came back only at the next daily check after the window was reloaded. A waiting update is now shown again as soon as the window listens.
- Release builds for Intel Macs are no longer attempted; the app is released for Windows x64 and Apple silicon.

### Changed
- CI runs on the current GitHub Actions versions (Node 24).

## [0.6.0] - 2026-11-08

### Added
- A **What's new** button at the bottom of the sidebar opens this changelog. A dot on the button marks a version you have not read yet.
- **Tab overflow menu.** When an area has more tabs than fit in its strip, a `▾` button with their number appears next to `+` and lists them all; pick one to bring it into view.
- **Vertical tabs.** Settings → Window → **Tab strip: Left** puts each area's tabs in a column on its left instead of a row on top, with `+` and `▾` at its foot.
- **Workflows and Library open as tabs.** They sit in an area like any session, can be split off, dragged between areas, reached with Ctrl+Tab and come back after a restart. The sidebar buttons bring the tab to the front, or close it when it is in front already; Escape or Ctrl+Shift+W closes it too.
- **Sleeping tabs.** A Claude tab that has been idle for 15 minutes ends its process but keeps its place, its name, what its terminal showed and its conversation; its mark becomes a grey crescent. A click into its terminal or any key there wakes it, and Claude continues the conversation in the same tab. Tabs that wait for you, work in the background, belong to a running workflow or are in front of you never sleep. Settings → Sessions → **Put idle sessions to sleep after … minutes** sets the time (0 never); the tab menu has **Sleep now**, **Wake** and **Keep awake**, and Ctrl+Shift+Z puts the active tab to sleep or wakes it. Tabs that are asleep when the app quits come back asleep.
- The sidebar footer shows both versions: `Claude Code <version> | Multi Claude <version>`.
- **Automatic updates from GitHub Releases.** The app looks for a new version at start and once a day. A bar above the tabs then offers **What's new**, **Install and restart** and **Later**; installing ends the running sessions and their tabs come back after the restart. After **Later**, the `↑` next to the version in the sidebar footer brings the bar back. Settings → Window → **Check for updates automatically** turns the daily check off, and **Check now** looks right away.

### Changed
- **Rewritten in Rust.** The backend that used to run on Electron and Node is now a Rust program on Tauri 2 with the system WebView. The installer is a fraction of its former size, the app starts faster and uses far less memory. Accounts, tabs, workflows and settings in `~/.multi-claude` are read as they are; nothing has to be migrated.
- Sidebar footer icons are larger (18 px in 30 px buttons); they were hard to hit, above all on macOS.
- Plans without a 5-hour limit (Ultra) show only their weekly rows; such an account counts as having all the room when the app suggests one to continue on, and its plan badge reads Ultra.
- Tabs are dragged with the pointer directly instead of the browser's drag-and-drop, which makes the drop preview follow the mouse without delay.
- OAuth tokens of token accounts are kept in the operating system's credential store (Windows Credential Manager, macOS Keychain). Tokens saved by the Electron version cannot be read by this one; such accounts ask for the token again once.

## [0.5.1] - 2026-10-19

### Fixed
- Desktop notifications for a session that stopped were not shown in some cases.
- macOS: the packaged app starts sessions, shows its menu bar icon and quits cleanly.

## [0.5.0] - 2026-10-08

### Added
- **Usage limits.** Every tab reports its turn through hooks the app adds to the session: the tab mark and the notification say whether Claude finished, asks for a permission, asks a question, presents a plan, stopped at a usage limit or ended with an error.
- A bar under a session that ran into its limit offers **Continue on …** with the account that has the most room left. The conversation is copied over and Claude picks the task up where it stopped.
- Settings → Accounts → **Move a conversation to another account by itself** does that without asking, within strict rules (two things must confirm the limit, at most two moves in five hours, the target needs room).
- The app reads Claude Code's own wait at a usage limit and tells you how it ended.
- `~/.multi-claude/limit-events.json` keeps the last twenty failed turns.

## [0.4.0] - 2026-10-08

### Added
- **Library** panel with four sections: Skills, Agents, Memory and Instructions, all edited as text with conflict detection when a file changed on disk.
- **Agents:** subagent files per account or project, with a form for their frontmatter.
- **Memory:** Claude Code's auto memory per account and project, with search, warnings about a long or stale `MEMORY.md`, and sharing the main account's memory with other accounts (`autoMemoryDirectory`). **Bring into main's memory** merges an account's own notes.
- **Instructions:** `CLAUDE.md`, `CLAUDE.local.md` and rules per account and project, imports listed, and a view of what a session reads and in which order.

## [0.3.0] - 2026-10-08

### Added
- **Skills** manager: personal and project skills, a form and a source view of `SKILL.md` that edit the same text, checks Claude Code and claude.ai would stumble over, rename, duplicate, copy or move between folders, export and import as `.zip` / `.skill`, and **Ask Claude…** to hand a request about a skill to a session.

## [0.2.0] - 2026-10-07

### Added
- **Workflows:** chain sessions across accounts. Each step has its own account, model, effort and permission mode, continues a new or an earlier conversation and can wait for approval. Prompts use `{{task}}`, `{{folder}}`, `{{previous.output}}` and `{{steps.Name.output}}`. A bar above the terminals shows each run with Continue, Retry, Use last answer and Stop.

## [0.1.0] - 2026-10-07

### Added
- Accounts with separate Claude Code profile folders, login in the browser or by OAuth token, shared `agents`, `skills`, `commands` and `plugins` folders, copied `settings.json`, `CLAUDE.md` and `keybindings.json` with a sync indicator, and **Copy MCP servers from Main**.
- Terminal tabs with Claude Code's topic as title, arranged in areas that split, resize and merge; drag and drop of tabs, files and folders; search in the terminal; a list of past conversations of every account.
- Usage per account from `/usage` and the live status line, with alerts at 80% and 95%.
- Tray icon, start with Windows, **Open in Multi Claude** in the File Explorer menu, and per-account launchers `claude-<name>` for any terminal.
