# Google Drive Synchronization

QcmMaker can back up your quizzes on **your own Google Drive** and keep them
identical on all your devices. You keep working on the `.qcm` files of your
workspace as usual: QcmMaker sends your changes to Drive and brings back the
changes made on your other devices.

Good to know: the files on Drive are ordinary `.qcm` files that belong to you.
You can see them in Google Drive, but avoid editing or deleting them there:
use the actions of QcmMaker instead, so that every device stays informed.

Good to know: Google Drive synchronization is available in the QcmMaker
editions that include Google Drive backup.

## In This Guide

- [Open the Google Drive settings](#open-the-google-drive-settings)
- [Connect or sign out](#connect-or-sign-out)
- [Turn synchronization on or off on this device](#turn-synchronization-on-or-off-on-this-device)
- [Choose what to synchronize](#choose-what-to-synchronize)
- [Choose the Drive folder](#choose-the-drive-folder)
- [Your projects list](#your-projects-list)
- [Check the state of a quiz](#check-the-state-of-a-quiz)
- On their own pages:
  - [Choose the projects to synchronize](choose-projects.md)
  - [Synchronization states](sync-states.md)
  - [Options of a synchronized quiz](options.md)
  - [Another copy is synchronized](other-copy.md)
  - [Conflicts and problems](conflicts.md)

## Open The Google Drive Settings

Open the side menu of the home screen and tap the **Google Drive** icon at the
top of the menu. If you are not connected yet, QcmMaker first asks you to
choose a Google account and to allow access to Drive; once connected, the icon
opens the Google Drive settings below.

![Google Drive settings](assets-en/settings.png)

The **(?)** button at the top right of this screen opens this guide.

## Connect Or Sign Out

The first block shows the Google account used on this device.

- **Sign out** stops synchronization on this device. QcmMaker asks for a
  confirmation first. Your local files and the Drive copies are kept; only the
  synchronization data of this account is cleared from this device.
- **Connect** appears when no account is connected: it starts the sign-in.

## Turn Synchronization On Or Off On This Device

**Synchronization enabled** suspends or resumes synchronization **on this device
only**, without deleting anything. Your other devices are not affected.

## Choose What To Synchronize

Under **What to synchronize?**, pick one mode. The choice is made per device.

| Mode | What happens | Icons in the workspace |
|---|---|---|
| **Synchronize all my projects** | Every quiz of the workspace is synchronized, new ones included. | Only quizzes that have a problem, or another copy of a synchronized quiz, show an icon. A healthy quiz stays silent. |
| **Choose the projects to synchronize** | Only the quizzes you select are synchronized. | Every selected quiz shows its state icon. |

How to select quizzes in the second mode: see
[Choose the projects to synchronize](choose-projects.md).

## Choose The Drive Folder

**Drive folder** shows where new quizzes are saved on Drive. By default, it is
`QcmMaker/projects`. Tap **Change** to pick another folder of your Drive, or to
go back to the default folder.

Changing the folder only applies to quizzes backed up from now on: the quizzes
already on Drive stay where they are.

## Your Projects List

Below the settings, **Your projects** lists every quiz followed on this device,
with its state and the date of its last change.

![Projects list of the Google Drive settings](assets-en/settings-projects.png)

- The small badge on the picture of a quiz shows its state. See
  [Synchronization states](sync-states.md).
- When the list mixes several states, **filters** appear above it (All,
  Paused, On Drive, Synchronized), each with its count.
  In the **On Drive** filter, **Download all** downloads every quiz that is not
  on this device yet.
- A paused or Drive-only quiz shows its main action as a button on its row
  (for example **Resume** or **Download**).
- The **⋮** button of a row lists the other actions of that quiz.

![Actions of a project in the settings](assets-en/settings-project-menu.png)

Each action is explained in [Options of a synchronized quiz](options.md).

When a quiz needs your attention (a conflict, a missing copy…), a red banner
at the top of the list counts the problems; tap it to review them. See
[Conflicts and problems](conflicts.md).

## Check The State Of A Quiz

You can check the synchronization of any followed quiz from the home screen:

- tap the **Google Drive icon** shown on the quiz card, when there is one;
- or open the **⋮** menu of the quiz: when the quiz is followed by Google
  Drive, the button at the top right of the menu shows its **state icon**
  instead of the usual arrow. Tap it.

![State icon in the quiz options menu](assets-en/quiz-menu-status-icon.png)

Both open the **status sheet** of the quiz: what is going on, since when, and
what you can do. It shows in particular:

- the **last synchronization** date and time, or "Not synchronized yet";
- changes made on this device that are **waiting to be sent**;
- the **last check** of this copy against Drive;
- the **Drive folder** of the quiz;
- where the synchronized copy is, and how many copies of the quiz exist on
  this device.

![Status sheet of a synchronized quiz](assets-en/status-sheet-synchronized.png)

Below these facts, the sheet lists the actions available for this state. Each
one has a **(?)** button on its right: tap it to learn what the action does and
why it is offered. See [Options of a synchronized quiz](options.md).
