<!-- Generated from docs/help/stores.html by tools/generate-markdown-help.py. Do not edit. -->

[Manual index](README.md)

# Clips and history

**PasteJump keeps what you copy in two places. They are cleared separately, bounded differently, and hold different amounts of each copy — and confusing them is the easiest mistake to make here.**

|  | Clips (the stack) | History (the archive) |
| --- | --- | --- |
| **What it is** | The clipboards the gesture pastes from. | A log of everything you have copied. |
| **Reached by** | `Ctrl`+`V`, held. | The history window, from the tray icon or the optional global shortcut. |
| **Holds** | **Every clipboard format** of each copy. | One preview, plus at most one image or one block of archived text. |
| **Bounded by** | A clip count: **Clips Kept in the Stack**. | A period: **Days of History to Keep**. |
| **Searchable** | By content and tags, during the gesture. | Full-text, in the history window. |
| **Pinning** | Yes. | No. |
| **Cleared by** | `X` three times, then release, during the gesture. Or **Clear Clips** in the history window's Clips view. | **Clear History** in the history window. |

## Why there are two

A clip in the stack is the *complete* clipboard. Copy a range of cells from Excel and that is around 25 formats and 90 KB — `Biff12`, `XML Spreadsheet`, HTML, RTF, a bitmap, and twenty more. Replaying all of it is what makes a PasteJump paste indistinguishable from the original `Ctrl`+`V`, and it is why the stack is capped by count rather than kept for ever.

History stores a flattened record of the same copy — the text, or one image — which is cheap enough to keep tens of thousands of and to index for search.

## What follows from that

- Deleting a clip during the gesture does **not** remove its history entry.
- Clearing history does **not** shorten what `Ctrl`+`V` offers.
- A clip pushed out of the stack by the count limit is still in history. You can find it and copy it back, but what comes back is the flattened version.
- **Copy** in the history window puts the entry on the clipboard *and* adds it to the stack as the newest clip, so `Ctrl`+`V` offers it first. That is what makes an archive worth having rather than merely searchable. Formatting survives only while a clip is still in the stack.
- **Copy** in the Clips view replays every format and moves that clip to the front, as `M` does during the gesture. A clip of another [channel](channels.md) stays where it is, and a copy of it goes to the front of the one `Ctrl`+`V` opens on.

> **Note**
>
> **Long text is archived in full.** The preview column is capped — 4096 characters by default, adjustable under **Settings, History** — and anything longer is stored whole alongside it, so copying a long entry back out of history returns the complete text rather than the first few thousand characters. Note that full-text search still only reaches as far as the preview.

## Where they are on disk

Both live in one SQLite database, `data\pastejump.db`, beside the executable by default, as the `clip` and `history` tables. Payloads too large to sit in a row go to `data\blobs`, content-addressed and compressed — so copying the same screenshot five times costs one file.

![Where Data Is Kept, on the System tab, with the clip store pointed at a folder of its own](../help/images/settings-custom-folder.png)

***Settings, System** — *Where Data Is Kept*. The two are set separately, and the resolved path is shown under each so you can see where it has actually landed. Changing either takes effect on the next start: PasteJump copies the data across and leaves the old copy behind for you to delete once you are satisfied.*

The two locations are configurable and independent; see [Settings, System](settings.md).

## Safe on disk, and backed up daily

**Every clip is on disk the moment it is copied.** Each one is written and synced as it arrives, so a power cut, a crash or a hard reset loses nothing that was copied before it — not merely what was copied before PasteJump last closed. The capture log says so at every start, with a line ending `survivesPowerLoss=True`.

**A copy of the database is kept for each of the last seven days**, in `data\backups`, named by date: `pastejump-2026-10-18.db`. The day's copy is taken about ten minutes after PasteJump starts and, on a machine that is never restarted, within the hour after midnight; the oldest is removed once there are seven. A copy is consistent — it holds everything committed when it was taken — and is written under a temporary name first, so a copy that fails part way is never mistaken for a good one.

The backup is of the database only. Pictures and other large payloads in `data\blobs` are written once and never changed, so they cannot be half-updated, and copying several hundred megabytes of them every day would cost more than it saves. The backups sit on the same disk as the store, so they guard against a damaged or deleted database, not against the disk failing — anything that backs up your files can copy the folder elsewhere. To restore one, see [Troubleshooting](troubleshooting.html#restore).
