# Synchronization States

Every quiz followed by Google Drive has a **state**. QcmMaker shows it:

- as a small **icon** on the quiz card of the home screen (always in
  "Choose the projects" mode; only when something needs your attention in
  "Synchronize all" mode);
- as a **badge** on the quiz picture in the Google Drive settings;
- as the **icon at the top right of the ⋮ menu** of the quiz.

Tapping the icon opens the screen that explains the state: the **status
sheet** of the quiz in most cases, the [Another copy](other-copy.md) sheet, or
a dedicated screen for a conflict, a lost copy or a sign-in problem (see
[Conflicts and problems](conflicts.md)).

![Status sheet of a synchronized quiz](assets-en/status-sheet-synchronized.png)

## The Status Sheet

The sheet always shows, from top to bottom:

1. the quiz, its state badge and the **name of the state**;
2. a sentence explaining the state;
3. the **facts** that apply: last synchronization, changes waiting to be sent,
   last check, Drive folder, number of copies on this device, when and from
   which device the quiz was stopped or deleted…;
4. for a paused or Drive-only quiz, its **main action** as a large button;
5. the other **options**, each with its **(?)** explanation
   ([Options of a synchronized quiz](options.md));
6. a **Google Drive settings** link.

## Every State

| State shown | What it means | Options offered |
|---|---|---|
| **Synchronized** | The quiz is identical on this device and on Drive. Your changes are sent and reach your other devices. | Open the quiz · View copies (when several) · the three stops |
| **Synchronizing…** / **Synchronization scheduled** | A transfer is running or about to run. | Same as Synchronized |
| **Changes waiting (offline)** | Changes were made without a connection; they will be sent when the connection is back. | Same as Synchronized |
| **Waiting for its first synchronization** | The quiz was just added; it will be sent at the next synchronization. | Open the quiz · Stop synchronization on this device |
| **On Drive, not on this device** | The quiz is backed up on Drive but has no copy on this device yet. | **Download to this device** · Stop on all devices · Stop and delete the Drive copy |
| **Synchronization stopped on this device** | You stopped this quiz on this device; it stays synchronized on your other devices. | **Resume on this device** · Open the quiz |
| **Not synchronized on this device** | The quiz is no longer synchronized here, usually because its local copy was deleted; it may still be synchronized elsewhere. | **Synchronize again on this device** (when still possible) |
| **Stopped on all devices** | No device synchronizes this quiz anymore; the Drive copy is kept. | **Re-enable on all devices** · Open the quiz |
| **Deleting the Drive copy** | The Drive copy is being deleted; this file is kept. | Open the quiz |
| **No longer backed up on Google Drive** | The Drive copy was deleted; synchronization is stopped everywhere; this file is intact. | **Restart with this copy** · Open the quiz |
| **Conflict to resolve** | The quiz was changed on two devices at the same time. | **Resolve** and the usual options |
| **Local copy missing or ambiguous** | QcmMaker no longer knows which file of this device is the synchronized one. | **Resolve** and the usual options |
| **Sign-in or authorization required** | The Google account must be connected or authorized again. | **Resolve** and the usual options |
| **Operation failed** / **Invalid or corrupted content** | The last synchronization of this quiz failed. | **Retry** (when possible) and the usual options |
| **Another copy is synchronized** | This card is a copy of a synchronized quiz, not the synchronized one. Not an error. | See [Another copy is synchronized](other-copy.md) |

The options in **bold** are the main action of the state.
