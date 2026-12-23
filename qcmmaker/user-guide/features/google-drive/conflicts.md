# Conflicts And Problems

Most of the time, synchronization works without you. This page explains the
few situations where QcmMaker needs your decision.

When problems exist, the Google Drive settings show a red banner at the top of
the project list ("1 conflict to resolve", "2 problems to review"…). Tap it: a single
problem opens its own screen directly; otherwise **Synchronization status**
lists every problem with the button that fixes it (**Open the resolver**, **Recover**, **Sign in / authorize**,
**Inspect, try again**). When everything is fine, it shows "Everything is up
to date".

## A Conflict To Resolve

A conflict happens when the same quiz was changed **on two devices** while
they could not exchange their changes (offline, for example). QcmMaker never
chooses for you: the quiz stays unavailable until you decide. Tap **Resolve**
(or the conflict icon of the quiz) to open **Resolve the differences**.

The first step asks how to continue:

- **Review the differences in detail** (recommended): nothing is lost without
  your approval. QcmMaker then walks you through the steps that apply:
  project info, added questions, deleted questions, conflicting changes,
  question order, and a final review. Use **Continue** and **Previous** to
  move between steps, then **Save**.
- **Keep only one complete version**: you choose the version to keep; the
  changes of the other version are lost.
- **Disable synchronization**.

**Give up** leaves the screen; the conflict stays open.

When you save, the chosen version is written on this device and on Drive, and
reaches your other devices.

## The Synchronized Copy Is No Longer Found

If the synchronized file was moved, renamed or deleted outside QcmMaker, the
quiz shows **Local copy missing or ambiguous**. **Resolve** opens **Recover the
synchronized copy**:

| Option | What it does |
|---|---|
| **Download the synchronized file again** | Installs a new copy from Drive, then links it. |
| **Locate or associate a local file** | Lets you pick the file; only a file with the right content identity can be linked. |
| **Resolve the differences before associating** | When the chosen copy differs from the synchronized version. |
| **Ignore synchronization on this device** | Stops this quiz here; your other devices are not affected. |

## You Deleted A Synchronized Quiz

When you delete the synchronized copy of a quiz on this device, QcmMaker asks
**Also delete on Google Drive?**

- **Keep the Drive copy**: the quiz is only removed from this device; it stays
  synchronized on your other devices. It then appears as **Not synchronized on
  this device**, and you can synchronize it again later.
- **Delete and stop**: the Drive copy is deleted and synchronization stops on
  all your devices. Their files are kept.

## Sign-In Or Authorization Required

If Google asks you to sign in again or to renew the access to Drive, the
quizzes show **Sign-in or authorization required**. Tap **Resolve** or
**Sign in / authorize** and follow the Google screens. Nothing is lost
meanwhile: your changes wait on this device.

## A Synchronization Failed

**Operation failed** means the last attempt did not succeed, often because of
the network. Tap **Retry** in the status sheet, or wait: QcmMaker tries again
automatically.
