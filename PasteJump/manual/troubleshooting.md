<!-- Generated from docs/help/troubleshooting.html by tools/generate-markdown-help.py. Do not edit. -->

[Manual index](README.md)

# Troubleshooting

**The symptoms that have actually been reported, and what each one means.**

## Copying works, pasting does nothing

Almost always another clipboard manager holding `Ctrl`+`V`. The asymmetry is the tell — capture watches the clipboard, so it keeps working while the injected paste is being swallowed. See [Running alongside another clipboard manager](coexisting.md).

## Ctrl+Shift+V has stopped pasting in my terminal

It should not have, and it does not in this version. `Ctrl`+`Shift`+`V` is left alone on purpose: it belongs to terminals and to paste-as-plain-text in browsers and editors, so PasteJump declines to open the gesture when `Shift` is already held at the trigger. Paste popping is reached by pressing `Shift` *after* the overlay is up.

## Ctrl+Alt+V or Ctrl+Win+V does nothing

Deliberate. Only `Ctrl`+`V` opens the gesture, and any extra modifier is left to whoever owns it — on many keyboard layouts `AltGr` *is* `Ctrl`+`Alt`, so claiming that chord would swallow a keystroke you were using to type a character. See [The gesture](gesture.md).

## The gesture does nothing in one particular window

Three likely causes:

- **The window is running as administrator.** A non-elevated keyboard hook cannot see keystrokes in elevated windows, so the gesture cannot start there. **Always Run as Administrator** on the tray menu gets past that.
- **Another program's hook is ahead of ours.** As above.
- **Security policy is intercepting that application's keyboard.** See the next section.

## Ctrl+V does nothing in one application, usually a browser

Everything else works. Copying in that application still works. Only the gesture is dead, and only there. On a managed machine this is usually not PasteJump at all.

Endpoint data-loss-prevention policy can route one application's keyboard input through a component running with more privilege than PasteJump has. Windows then excludes PasteJump's keyboard hook from that input — deliberately, as a security boundary — so the trigger key never arrives and no overlay can appear. Copying is unaffected because capture watches for clipboard changes instead of keystrokes, and no policy suppresses those. That asymmetry is what makes it look like a fault in PasteJump.

> **Note**
>
> PasteJump notices this and says so, once per application per run, naming the application. If you would rather it stayed quiet, turn off **Tell Me When PasteJump Cannot See The Keyboard In A Program** on the Paste Mode tab of Settings.

**The fix is to run PasteJump as administrator.** Right-click the tray icon and tick **Always Run as Administrator**. PasteJump asks Windows for permission once, registers a logon task so it starts elevated from then on, and restarts itself. Rest the pointer on the tray icon to see whether it is running as administrator now.

If you would rather not run it elevated, the clipboard history window is unaffected: open it from the tray, select the clip you want, press **Copy**, then paste with your own Ctrl+V in the application. Your own keystrokes still reach it — it is only PasteJump that is prevented from seeing them.

Two things worth knowing before assuming this is the cause. It can come and go: the same application may work for an hour and then stop, because the policy is evaluated on the fly. And it is not confined to one program — a second clipboard manager, or any tool driven by a keyboard hook, fails in exactly the same application at the same time, which is the quickest way to confirm what you are looking at.

## An application pastes the previous clip

Raise **Pause Before Pasting** under **Settings, System**. Office, Electron-based apps and remote-desktop clients cache the clipboard, and a paste keystroke arriving too early is served from that stale cache. 25 ms is the default; try 60–100.

## An image reports a size far larger than the file it came from

That figure is correct. The clipboard carries images uncompressed, so a 146 KB PNG arrives as several megabytes of raw pixels, and the size column reports what the clipboard actually handed over. What is stored on disk is a small fraction of it — duplicate encodings of the same image are dropped at capture and everything stored is compressed.

Comparing the figure against Clipjump's is misleading: Clipjump shows the size of the lossy JPEG thumbnail it generates, not of the clip.

## My history is several times too long

An import from Clipjump run more than once, before imports became idempotent. Use **Remove Duplicates** in the [history window](history-window.md).

## Thousands of imported entries vanished overnight

History retention. It means "do not keep history older than N days" and runs at every start-up, so an imported history spanning years is mostly deleted at the next launch. Set **Days of History to Keep** to `0`. PasteJump offers this after an import for exactly this reason.

## The history window shows fewer entries than exist

It says so in the status line when it is showing a subset. Raise **Rows the History Window Loads** under **Settings, History**.

## One copy became two clips

Some applications publish a copy **twice** — the plain text first, then the same text again a fraction of a second later with the formatted versions added. Windows Terminal running a busy console application does this, and each publish raises its own clipboard notification.

PasteJump treats the second one as the same copy: within one second, an identical copy carrying *more* than what was stored replaces the stored clip in place, so you get one entry and the richer formats. Two knobs govern it, both in **Settings, Advanced** and both fine to leave alone:

| Setting | What it does |
| --- | --- |
| **ClipboardSettleMs** | How long to let the clipboard stop changing before reading it, in milliseconds. 120 by default, measured rather than chosen. `0` reads on every notification, which is what PasteJump did before. |
| **ClipboardRepublishMs** | How long after storing a clip a second publish of the same content counts as that same copy rather than a repeat. 1000 by default; `0` switches the behaviour off. |

## "Same as the last copy" on a copy you made once

Fixed in **2026.1.0.167**. It was the second publish described above being recognised as a repeat. If you see it on a build at least that new, the capture log below will say what happened.

## Reading the capture log

PasteJump keeps a one-line-per-decision account of what capture did, in `logs\capture.log` beside the clip database — **Settings, Advanced** shows where that is. It looks like this:

| Line | Meaning |
| --- | --- |
| **notify seq=… read scheduled** | A clipboard change arrived; the read waits for it to settle. |
| **notify … coalesced** | Another notification for the same copy; the wait starts again. |
| **read … kind=… bytes=…** | What was actually on the clipboard. |
| **STORED clip …** | A new clip was added. |
| **ENRICHED clip …** | The same copy was published again with more formats, so the clip was upgraded in place. |
| **SUPPRESSED as a repeat** | You copied the same thing twice; this is what shows the "Same as the last copy" notice. |
| **read … nothing read** | Another program had the clipboard open, or was too slow to hand over what is on it. It is tried again. |
| **skipped: …** | An excluded application, a copy marked as private, or our own write. |
| **UNEXPECTED …** | Something went wrong that PasteJump has no answer for, such as a full disk. It carries on, and this line is the one to send when reporting it. |
| **settings: NOT SAVED** | The settings file could not be written. What you changed applies until PasteJump closes. |

`logs\gesture.log` beside it is the same for the keyboard and the mouse: what the gesture did with `V`, `Ctrl`, `Shift`, `Alt` and the Windows key, and in which program. Any other key is written down only as *other*, so nothing you typed can be read from it. Both files start again when they are full, at 512 KB and 2 MB.

## A clip says `[binary: something]`

That is a clip which is not text, a picture or files, and the name is the clipboard format it holds: something one program copies for itself or its own kind, such as shapes in a drawing. PasteJump cannot show it, but it is kept as it was given, and pasting it hands it back to a program that understands it.

## A copy was not recorded

The clipboard is a machine-wide lock, and another process can hold it. PasteJump retries with backoff and then twice more on a delay, but if a program holds the clipboard longer than that the copy is dropped. This is inherent to the Win32 clipboard rather than fixable — only made rarer.

## The history hotkey does nothing

Another process already owns that chord; a registration that is refused is reported when it happens. Pick a different combination under **Settings, Paste Mode, Open History With**.

## PasteJump will not start, or seems to start and vanish

An instance is already running — check the notification area. A second copy would install a second keyboard hook and fight the first over the clipboard, so it closes again, and the one that is running shows a brief notification saying so.

## Nothing is being recorded at all

Check the tray icon. Blue with pause bars means capture is paused; grey means PasteJump is disabled. Also check **Watch the Clipboard** under **Settings, Capture**, and whether the application you are copying from is on the **Excluded Apps** list.

**Pausing survives a restart**, which is the easiest way to be caught out by this — so the notice shown at start-up says so rather than simply reporting that PasteJump is running:

![The start-up notice reporting that capture is paused](../help/images/startup-notice-paused.png)

Disabling does not: PasteJump always starts switched on. Both are undone from the tray menu, where the row that switches the state back on is shown in bold:

![The tray menu, showing Pause Capture and Disable PasteJump](../help/images/tray-menu.png)

## This manual opens with every page blank

Windows has marked the file as downloaded from the internet, and blocks compiled help files from that source: every topic shows "Navigation to the webpage was canceled" and nothing else. Right-click `PasteJump.chm` in the PasteJump folder, choose **Properties**, tick **Unblock** at the bottom of the General tab, and press OK. PasteJump warns about this before opening the file, but only when it can tell — the mark is on the file, so unzipping the download without unblocking it first is the usual way to get here.

## Help on the tray menu does nothing

`PasteJump.chm` is not beside the executable. It ships in the release download; a copy built from source does not include it, because the manual is compiled separately. The key list under **Paste-mode keys** is built into the program and always available.

## My clips are gone, or the history is damaged

PasteJump keeps a copy of its database for each of the last seven days in `data\backups` — see [Clips and history](stores.html#backups). To go back to one:

Clips copied after that backup was taken are not in it. Pictures are not part of the backup, but they are not lost either: they live in `data\blobs`, which a restore leaves alone, so a restored clip's picture is still there.

## What a message means

| Message | What to do |
| --- | --- |
| **The clips cannot be reached** | The folder they are kept in is on a drive that is not connected, or cannot be written to. Connect it and choose OK. PasteJump does not start without it, since an empty stack from somewhere else would look as though everything was lost. |
| **There are no clips where you keep them** | The folder you chose for them is empty. It has been moved or renamed, or another drive has its letter now. Put it back and choose OK. Cancel starts with no clips, in that folder; the ones you had are still wherever the folder went. |
| **PasteJump cannot tell where your clips are** | `data-location.json`, beside `PasteJump.exe`, is damaged or in use by another program. If you edited it by hand, a folder is written with two backslashes: `D:\\Clips`. Put it right and choose OK. |
| **The settings cannot be reached** | The same for the settings, when they are kept apart from the clips. Cancel starts PasteJump with the default ones. Yours are not touched, and are back once PasteJump is started with that drive connected. |
| **Some settings could not be read** | What could be read is used, and the rest is at its default, so look through Settings. No clips are deleted because of it. The message says what becomes of the file: a damaged one is kept under another name when the settings are next saved, and one that could not even be opened is left as it is. |
| **The settings could not be saved** | They apply until PasteJump closes. Usually the disk is full, or the file is read-only. After **The settings cannot be reached** it means that your own are not written over: start PasteJump again. |
| **PasteJump reconnected its keyboard** | Nothing. On a very busy PC Windows can stop sending PasteJump the keys; it noticed, and `Ctrl`+`V` works again. Said once each time it runs. |
| **PasteJump ran into a problem** | Something failed that it has no better answer for. It carries on. If it keeps happening, the capture log above has the line to send. |

## PasteJump is gone after an update was cut off

The last step of an update takes under a second. If the power fails in it, `PasteJump.exe` may be missing, or not start. Your clips and settings are not touched by an update. In PasteJump's folder is one called `.update`: copy everything that is in its `incoming` folder into PasteJump's own, replacing what is there. That completes the update. Or download PasteJump again and unzip it there.

## Where the data is

`data\pastejump.db` and `data\blobs`, beside the executable by default, or under `%LOCALAPPDATA%\PasteJump` if you moved them there or PasteJump cannot write to its own folder. The settings are `PasteJump.json` in whichever location **Store Settings In** names; the two pointers themselves live in `data-location.json` beside the executable. The Advanced tab shows all of these resolved.
