# Another Copy Is Synchronized

A quiz can exist several times on the same device: a downloaded copy, a
backup, a file received twice… QcmMaker recognizes these files as **copies of
the same quiz**. Only **one** of them is synchronized with Google Drive: the
others stay untouched, and nothing is lost.

When a card of your workspace is one of these other copies, it shows a cloud
icon with a small document. **This is not an error.**

## The "Another Copy" Sheet

Tap the icon on the card, or the same icon at the top right of the card's
**⋮** menu, to open this sheet:

![Another copy is synchronized](assets-en/other-copy-sheet.png)

| Option | What it does |
|---|---|
| **Understand the situation** | Explains why this file is not the synchronized copy. |
| **Open the synchronized copy** | Opens the copy that is synchronized with Drive on this device. |
| **Use this copy for synchronization** | Makes this file the synchronized copy. Its content is compared with the Drive copy; if they differ, QcmMaker asks you to review the differences. The previous synchronized copy stays untouched. |
| **See all copies** | Lists every copy of the quiz on this device. |

Each option has a **(?)** button on its right with its explanation and a link
to this page.

![Understand the situation](assets-en/understand-the-situation.png)

## All The Copies Of A Quiz

**See all copies** (or **View copies** in the status sheet) lists every copy
found on this device, with its folder and file name:

![Copies of a quiz on this device](assets-en/copies-sheet.png)

- **Synchronized copy**: the one sent to and received from Drive.
- **Identical to the synchronized copy** / **Different from the synchronized
  copy** / **Not compared**: how each other copy compares with it.
- **Track this one**: makes that copy the synchronized one. A copy that differs
  goes through the version comparison first (see
  [Conflicts and problems](conflicts.md)).

## When You Edit Another Copy

If you open the editor on a copy that is not synchronized, QcmMaker warns you
first (**This copy is not synchronized**): editing it will not change the
synchronized version. You can **Edit this copy** anyway, **Use for
synchronization**, or **Open the synchronized copy**.
