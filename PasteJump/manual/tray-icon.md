<!-- Generated from docs/help/tray-icon.html by tools/generate-markdown-help.py. Do not edit. -->

[Manual index](README.md)

# The tray icon

**PasteJump has no main window. The notification-area icon is the whole of its user interface when the gesture is not running.**

## Clicking it

- **Left-click** — Opens the clipboard history window, unless you choose something else. A double-click does the same.
- **Right-click** — Opens the menu below.

What a left click does is a setting, under **Settings, System** — it can open the history, open the menu, open Settings, or do nothing. **Right-clicking always opens the menu** whatever that is set to, which is the one convention every tray program shares and the way back from any choice made there.

## Pointing at it

Rest the pointer on the icon and a small window says how things are, without a click:

![The window the tray icon opens: the version, watching the clipboard, and lines for Ctrl+V, the newest clip, today, history, channels and secrets](../help/images/tray-popup.png)

*What resting the pointer on the icon shows.*

| Line | What it tells you |
| --- | --- |
| **PasteJump and its version** | All four parts, as a bug report needs it. |
| **Watching the clipboard** | Or **Paused** or **Disabled**, with how to switch it back on. Also says when PasteJump is running as administrator. |
| **Ctrl+V** | How many clips your key reaches now — and in which [channel](channels.md), once there is more than one. |
| **Newest clip** | When it was copied, what kind it is and from which program: the quickest way to see that copies are arriving. |
| **Today, History** | Copies made since midnight, and how many entries the history holds, with its shortcut if you have set one. Not shown when no history is kept. |
| **Channels, Secrets** | How many clips are in each, and how many secrets there are, once you have any. |

It never shows *what* you copied, since it opens whenever the pointer comes to rest there. A screen reader reads a shorter version of the same.

## What the colour means

The icon reports the state by colour *and* by glyph, so it still reads in greyscale and for anyone who would not distinguish the colours:

| Icon | Meaning |
| --- | --- |
| **Orange** | Running normally: watching the clipboard, and the gesture works. |
| **Blue, with pause bars** | Capture is paused. Nothing new is recorded, but the gesture still pastes from the clips already held, and what you have just copied comes first. |
| **Grey** | Disabled. The keyboard hook is uninstalled, so `Ctrl`+`V` passes straight through as if PasteJump were not running. |

> **Note**
>
> **Pause and Disable are not the same thing.** Pause stops recording and is remembered between runs, because it is a preference. Disable also releases `Ctrl`+`V`, and is deliberately *not* remembered — a clipboard manager that quietly started up dead weeks later would look broken. When both apply, the icon shows disabled: it is the stronger condition, and it is the one that explains why nothing is happening.

## The menu

![The tray menu, with Run at Startup and Always Run as Administrator ticked](../help/images/tray-menu.png)

*Right-click the icon. The two ticked items are states rather than actions — the tick is read from the machine each time the menu opens, not from a saved preference, so it tells you what is really set up.*

| Item | What it does |
| --- | --- |
| **About PasteJump…** | Version, build stamp, the credits and the third-party notices. **Copy Details** there puts the version and environment on the clipboard, which is what to paste into a bug report. |
| **Clipboard History…** | The history window. See [The history window](history-window.md). |
| **Channels and Secrets…** | Adds and removes [channels and secrets](channels.md). This is the only way to them until you have a second channel. |
| **Pause Capture (keep pasting)** | Stops recording new clips; the gesture keeps working on the clips already held. Reads **Resume Capture** while paused, in bold. |
| **Settings…** | Every option, tab by tab. See [Settings](settings.md). |
| **Help…** | This manual. |
| **Paste-Mode Keys…** | A card listing every key that works while the gesture is open. The same list as [The gesture](gesture.md), in a window you can leave open while you learn them. |
| **Check for Updates…** | Asks the website whether a newer release exists. See below. |
| **Disable PasteJump (Ctrl+V passes through)** | Uninstalls the keyboard hook, so the chord behaves as it would with PasteJump closed. Reads **Enable PasteJump** while disabled, in bold. |
| **Run at Startup** | **A ticked item**, not a command: the tick is the answer to "does this start with Windows". It is a shortcut in your Startup folder, or with **Always Run as Administrator** on, a scheduled task: a shortcut cannot ask for that. |
| **Always Run as Administrator** | **Also a ticked item**: the tick says that PasteJump starts as administrator when you sign in. Whether it is running as administrator *now* is said by the information that appears when the pointer rests on the icon. Turning it on needs the privileges it grants, so PasteJump relaunches under a UAC prompt once and the elevated copy registers the task — one prompt for both halves. If the password you give is another account's, nothing is changed: PasteJump would run as that account, with its clips. This is the fix for the case in [Troubleshooting](troubleshooting.md) where `Ctrl`+`V` does nothing in one application. |
| **Restart PasteJump** | Stops and starts it, keeping elevation if it had it. |
| **Exit PasteJump** | Closes it. Your clips are on disk and are still there next time. |

***Resume Capture* and *Enable PasteJump* are in bold**, being the way back from an off state, and both are when both apply, because a paused-and-disabled PasteJump genuinely has two things to switch back on. So are *About* and any row that is ticked.

## Knowing it has started

PasteJump has no window, so when Windows signs you in there is nothing on screen to say it is there. It announces itself instead, briefly, in the corner:

![The notice shown when PasteJump starts, naming the version and the paste chord](../help/images/startup-notice.png)

*The version you are running and the chord to paste with. It never takes focus, so it cannot interrupt whatever you happen to be typing as you sign in.*

Under **Settings, System**, **Say So When PasteJump Starts** offers three answers:

- **Every time it starts** — The default. Useful if you stop and start PasteJump yourself and want to see that each restart took.
- **Only after an update** — Silent from day to day, and says so once after the version changes — which is the one moment the program has genuinely become something else.
- **Never** — Say nothing.

> **Note**
>
> The notice tells you if PasteJump started **paused**, rather than simply claiming to be running. Pausing persists across a restart, so this is the one place that state is easy to miss.

## The notification after a copy

![The brief notification shown after a copy](../help/images/toast.png)

*The clip count and a preview of what was copied. It never takes focus, and it can be switched off under **Settings, Appearance** — as can where on the screen it appears.*

## Checking for updates

Right-click the icon and choose **Check for Updates…**. PasteJump reads a small version file published on its website and tells you whether the copy you are running is newer, older or the same.

It happens **only when you ask**. Nothing checks at start-up: a clipboard manager that contacts a server the moment you sign in is doing something you did not request, and it would put a network round trip in front of the tray icon appearing.

When a newer release exists you are offered it. **Update** downloads it, checks it against its published SHA256 and installs it when PasteJump restarts, which it asks about first; your clips and settings are left alone. Say no to restarting and the download is kept for the next time you check. **Open Page** shows the release in your browser instead.

**Which releases you are offered is a setting**, under **Settings, System, Update Channel** — Stable, Stable (delayed 1 week), or Developer (includes pre-releases). The three are described in [Settings](settings.md).

> **Note**
>
> **Only one copy runs at a time, per signed-in user.** Starting PasteJump when it is already running shows a brief notification saying so and points at the notification-area icon, rather than starting a second copy or appearing to do nothing. Two copies would fight over the clipboard and install two keyboard hooks. Another user signed in to the same computer is unaffected: they get their own.
