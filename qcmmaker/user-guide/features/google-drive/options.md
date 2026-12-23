# Options Of A Synchronized Quiz

The status sheet of a quiz, and the **⋮** button of its row in the Google
Drive settings, list the options that apply to its current state (see
[Synchronization states](sync-states.md)). An option you don't see does not
apply to this state.

## The (?) Button

In the status sheet, every option has a **(?)** button on its right, the main
action button included. Tap it to
read what the option does and **why it is offered to you now**. The
explanation ends with a "Click here to learn more" link that opens this page.

![Explanation of an option](assets-en/option-help.png)

## Every Option

| Option | What it does | When it is offered |
|---|---|---|
| **Open the quiz** | Opens the synchronized copy of the quiz on this device. | Whenever this device has a copy. |
| **View copies (n)** | Lists the copies of the quiz on this device and shows which one is synchronized. See [Another copy is synchronized](other-copy.md). | When several files share the identity of the quiz. |
| **Retry** | Runs the synchronization of this quiz again now. | After a failed attempt that may succeed again (network, Drive unavailable). |
| **Resolve** | Opens the screen that fixes the problem: version comparison, lost copy recovery or sign-in. See [Conflicts and problems](conflicts.md). | When synchronization is blocked until you decide. |
| **Download to this device** | Downloads the Drive copy into your workspace; it is then synchronized here. | The quiz is on Drive but not on this device. |
| **Resume on this device** | Synchronizes the quiz on this device again. | You stopped it on this device. |
| **Synchronize again on this device** | Synchronizes the quiz here again, from its Drive copy. | It is no longer synchronized here (local copy deleted) but still is on other devices. |
| **Re-enable on all devices** | Restarts synchronization on all your devices from the Drive copy that was kept. | It was stopped on all devices. |
| **Restart with this copy** | Creates a new Drive copy from this file and synchronizes it again everywhere. QcmMaker asks for a confirmation. | The Drive copy was deleted while this file was kept. |
| **Stop synchronization on this device** | Stops sending and receiving changes on this device only. Other devices continue; the Drive copy is kept; you can resume at any time. | The quiz is synchronized, waiting for its first synchronization, or has a problem. |
| **Stop synchronization on all devices** | Stops synchronization everywhere. The Drive copy and your local files are kept; you can re-enable it later. | The quiz is synchronized, on Drive only, or has a problem. |
| **Stop and delete the Drive copy** (in red) | Stops synchronization everywhere and **permanently deletes the Drive copy**. Local files are kept. QcmMaker asks for a confirmation. | The quiz is synchronized, on Drive only, or has a problem. |

Good to know: the stops never delete the files of your devices. Only
**Stop and delete the Drive copy** deletes something: the copy on Drive.

## From The Settings List

In **Your projects**, a paused or Drive-only quiz shows its main option as a
button on its row (**Resume**, **Resync**, **Re-enable**, **Restart**,
**Download**). The **⋮** button lists the other options.

![Options of a project in the settings](assets-en/settings-project-menu.png)
