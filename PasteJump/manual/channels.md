<!-- Generated from docs/help/channels.html by tools/generate-markdown-help.py. Do not edit. -->

[Manual index](README.md)

# Channels and secrets

**A channel is a separate stack of clips. Keep work apart from everything else, or keep the snippets you paste every week where new copies cannot bury them. Secrets are a channel of their own: passwords, encrypted, shown by name only.**

There is one channel, **Default**, until you add another, and until then nothing on the overlay mentions them. Add one from **Channels and Secrets…** on the [tray menu](tray-icon.md).

## Going from one to another

| Key | Action |
| --- | --- |
| **Tab** | Show the next channel, and round again. Works while searching too, keeping what you typed. |
| **N** | Move this clip to the next channel and follow it there. Press again to move it on. The letter can be changed on the Keys tab of Settings. |

The channel's name is on the overlay's top line. An empty channel says so, and letting go of `Ctrl` there pastes whatever is on the Windows clipboard, so a plain `Ctrl`+`V` still works.

![The overlay with the name Snippets, and the key Tab beside it, on its top line](../help/images/overlay-channel.png)

*The channel on show, and the key for the next one.*

## Two kinds of channel

When you add a channel you choose whether new copies go to it.

| New copies go here | What it is for |
| --- | --- |
| **On** | A second working stack. Once you switch to it, what you copy lands in it and the next `Ctrl`+`V` opens on it, until you switch away. Only the channel you finish on counts: going past one on the way to another changes nothing. |
| **Off** | A collection, such as snippets. You visit it to paste; the next `Ctrl`+`V` is back where you were. Clips get in only when you move them in with `N` or from the history window, and the limit on the number of clips never removes any. |

Once there is more than one channel, the copy notification says which one a copy went to, and so does resting the pointer on the tray icon.

![The channel dialog: a name, and whether new copies go to the channel](../help/images/channel-editor.png)

*A name, and the one question that decides which kind it is.*

## Managing channels

![The Channels window: a list of channels on the left and a list of secrets on the right, each with its own buttons](../help/images/channels-window.png)

*Channels on the left, secrets on the right. The one new copies go to now says so.*

The Channels window adds, renames and removes them; a double-click on one opens it. Default is always there, and can be neither renamed nor removed. **Removing a channel does not remove its clips**: they go to the front of Default. If that takes Default over its limit on the number of clips, its oldest ones go, and you are told how many before you agree. The same if you let new copies go to a collection that already holds more than the limit, or move several clips to a channel that has no room for them. In the [history window](history-window.md) the Clips view shows one channel at a time, chosen beside the kind filter, and right-clicking a selection offers **Move to Channel**. History itself is one record of everything copied, whichever channel it went to.

## Secrets

For passwords and anything else you paste but would rather not see. Add one in the same window: a name of up to 60 characters, and the password. It then has a place at the end of the round `Tab` makes. The overlay shows the name and a row of dots, always eight, so the length is not given away either. Once you are on the secrets, search finds one by its name.

- **Kept encrypted** — The passwords are, with your Windows login: another Windows account cannot read them, and nor can another PC, from the database, its daily backups or any copy of them. The names are *not* encrypted, and neither are your clips and history.
- **One line** — Up to 8,192 characters, but on one line. Pasting more than one into the box is refused and says so, rather than keeping the first and losing the rest.
- **Never copied in** — Copying something never adds it to the secrets, and a secret is never in the clips, the history or the search index.
- **Taken back** — Pasting puts it on the clipboard for three seconds, marked so that Windows' own clipboard history and other clipboard programs leave it alone. Then what was there before comes back. If you have copied something else by then, that is left as it is. If what was there before was itself a password from a password manager, it is cleared after another thirty seconds, since the manager can no longer do that itself. A copy from a private browser window looks the same to PasteJump, so that is cleared too.
- **By hand** — `S` puts it on the clipboard for thirty seconds, to paste yourself.
- **Never by accident** — The gesture always opens on your clips, never on the secrets, even straight after you have pasted one. A secret cannot be deleted, edited or exported from the overlay.

![The overlay on a secret: its name, and a row of eight dots](../help/images/overlay-secret.png)

*What the overlay shows of a secret: its name, and eight dots whatever the password.*

![The secret dialog: a name, a password box and a box to show what is typed](../help/images/secret-editor.png)

*The password is hidden as you type it unless you ask, and an existing one is never shown.*

> **Warning**
>
> **This is not a password manager.** The encryption keeps the passwords in a stolen copy of the database closed. It cannot keep out a program running as you, which can ask Windows for the same key. And there is no way to carry secrets to another PC or to recover them after Windows is reinstalled, so do not let this be the only place a password is written down.

## Copies marked private

KeePass, KeePassXC and Bitwarden's desktop program mark what they copy, asking not to have it kept. PasteJump respects that and records nothing: no clip, no history, no notification. Browsers put a similar mark on what is copied in a private window, so those copies are left out too. The setting is **Leave Out Copies Marked as Private**, on the Capture tab. A program that does not mark its copies — some browser extensions do not — can be named on the [Excluded Apps](settings.md) tab instead.

**You can still paste it.** A copy that was left out comes first when the overlay opens, whatever the reason: it was marked private, came from an excluded program, was made while PasteJump was paused, or could not be saved. It says *On the clipboard* and which program it came from, with dots in place of the text. So `Ctrl`+`V` pastes what you have just copied, as it always does. It is gone as soon as something else is copied.

![The overlay saying On the clipboard, copied in keepass.exe, not recorded, with a row of dots](../help/images/overlay-unrecorded.png)

*A copy that was left out, first in the overlay and ready to paste.*
