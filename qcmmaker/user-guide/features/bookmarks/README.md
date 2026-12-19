# Bookmarks

Bookmarks help you save specific questions so you can find them again, review
them, and replay them later.

![Bookmark introduction](images/bookmark-introduction.jpg)

Good to know: bookmarks are a study tool, not a copy of the whole quiz. They point you back to selected questions so you can focus on what matters most during review.

## In This Guide

- [What a bookmark is](#what-a-bookmark-is)
- [Add questions from a quiz to a bookmark](#add-questions-from-a-quiz-to-a-bookmark)
- [Open the Bookmark Manager](#open-the-bookmark-manager)
- [Manage your bookmarks](#manage-your-bookmarks)
- [When a source quiz can't be found](#when-a-source-quiz-cant-be-found)
- [Play a bookmark](play-bookmark.md), on its own page

## What A Bookmark Is

A bookmark is a collection of quiz questions. You can use bookmarks to group
questions by study goal, difficulty, or revision status.

Common bookmark ideas include:

- **Weakness points**: questions you failed and want to train again.
- **Skipped questions**: questions you did not answer during a run.
- **Next exam**: questions you want to prepare before an upcoming test.
- **Personal selection**: questions you manually choose for your own review.

A bookmark does not store the questions themselves: it remembers **which
questions of which quiz** you saved. When you play it, QcmMaker opens the quiz
files of your workspace and keeps only those questions. That is why a bookmark
can gather questions coming from **several quizzes**, and why it needs the quiz
files to stay available in your workspace.

There are two kinds of bookmarks:

| Kind | Who fills it | What you can do |
|---|---|---|
| **Personal bookmark** | You, question by question | Create, rename, edit the description, clear, delete, reorder, play |
| **System bookmark** (Weakness points, Skipped questions) | QcmMaker, automatically, from your results | Play it; it can't be renamed, cleared or deleted |

## Add Questions From A Quiz To A Bookmark

You add questions **while you study a quiz**: the current question is the one
saved. Repeat the action on every question you want to keep.

### While playing in Challenge mode

When a question has been corrected, tap the bookmark icon at the bottom right
of the screen to save it.

![Corrected question in Challenge mode with the bookmark icon at the bottom right](assets-en/add-from-challenge.png)

### During correction

You can also add a question while reviewing the correction after a test: tap
the bookmark icon in the top bar.

![Correction review with the bookmark icon in the top bar](assets-en/add-from-correction.png)

Correction is a good moment to bookmark questions you missed, skipped, or want
to explain again before the next attempt.

### Choose the bookmarks

The **Add to bookmark** dialog lists your bookmarks:

1. Check every bookmark the question should belong to. A question can be in
   several bookmarks at once.
2. Uncheck a bookmark to take the question out of it.
3. No suitable bookmark yet? Tap **Add** a new entry (**Create bookmark** the
   very first time): give it a title and, optionally, a description that
   reminds you of its purpose.

![Add to bookmark dialog with the Before the exam bookmark checked](assets-en/bookmark-adder.png)

Once a question is saved, the bookmark is linked to the quiz it comes from. The
same bookmark can receive questions from other quizzes later on.

> Tip: the first time, QcmMaker invites you to create your first bookmark. Pick
> a short, goal oriented title such as "Before the exam" or "To understand".

## Open The Bookmark Manager

From Home, open the drawer ☰, scroll to **Information**, and tap **My Bookmarks**.

![My Bookmarks in the Home drawer](assets-en/drawer-bookmarks.png)

![Bookmark Manager with three bookmarks, quiz counts, and play controls](assets-en/bookmark-manager.png)

Use the control on each row that matches what you want to do.

- **Tap the title** to see the bookmark description and counts.
- **Tap the play control** to review. In this example, the **TestMe** button
  shows **2** and opens the list of its two playable quizzes.
- **Tap the menu on the right** to edit the bookmark, review its sources, or
  [create a custom session](play-bookmark.md#create-a-custom-session).

![TestMe information showing three playable questions across two quizzes](assets-en/bookmark-info.png)

The information dialog shows the total saved question count and how many are
**playable**. You can launch the bookmark with the **Play** button in this dialog.

## Manage Your Bookmarks

![Bookmark menu with options to manage it, review sources, and create a custom session](assets-en/bookmark-menu.png)

| To | Do this |
|---|---|
| **Create** a bookmark | Tap the bookmark icon with a **+** at the top right. Enter a title and an optional description, then tap **Create**. |
| **Rename** it or **edit its description** | Open the item menu (⋮), then **Rename**. |
| **Clear** it | Item menu, then **Clear**: every question leaves the bookmark, the bookmark itself stays. |
| **Delete** it | Item menu, then **Delete**, and confirm: the bookmark and its content are removed. |
| **Reorder** your bookmarks | Long press an item, then drag it up or down. |
| **Create a custom session** | Use the bookmark menu to choose the quizzes and settings for your session. |
| **Review its quizzes** | Item menu, then **Review sources (N to fix)**, shown when some quizzes need attention. |

![Bookmark form with a title, an optional description, and the Create button](assets-en/bookmark-add.png)

What these actions never do: clearing or deleting a bookmark **does not delete
any quiz or question** from your quiz files. Only the bookmark is affected.
Clearing and deleting can't be undone, so QcmMaker asks you to confirm.

System bookmarks are managed by QcmMaker: a question leaves **Weakness points**
or **Skipped questions** by itself once you answer it correctly or answer it at
all.

## When A Source Quiz Can't Be Found

A bookmark needs the quiz files its questions come from. If one of them is moved,
deleted, protected, or no longer allowed in your workspace, the bookmark item
shows a warning and the quiz is marked in the bookmark list. Open **Review sources**
from the bookmark menu, then scroll to the quizzes that need attention.

![Missing quiz with a Repair button and password-protected quizzes with Unlock buttons](assets-en/quiz-unavailable.png)

In this example, **Repair** opens the file picker so you can locate the missing
quiz. **Unlock** lets you enter the password for a protected quiz.

| Label | What happened | What you can do |
|---|---|---|
| **File not found** | The quiz is no longer in your workspace (file moved or deleted, folder removed from the workspace) | **Repair**: pick the quiz file again. QcmMaker checks that it really is the same quiz. |
| **Access lost** | QcmMaker no longer has permission to read the file | **Re-allow**: select the quiz file again to restore access. |
| **Password** | The quiz is protected | **Unlock**: enter the quiz password. |
| **Quiz modified** | The quiz file changed since you bookmarked it: some of the bookmarked questions are no longer in it | Play: the questions still present are played. **Clean up** (broom button): remove the missing ones from the bookmark (see below). |
| **No question left** | None of the bookmarked questions exists in the quiz anymore | Remove the quiz from the bookmark (trash button). |

When you tap **Repair** or **Re-allow**, a short guide opens over the file
picker. It names the quiz to look for, its last known location, and what happens
with the file you pick. Tick **Do not show this message again** once you no
longer need it.

![Guide over the file picker naming the quiz to find](assets-en/picker-guide.png)

### The Quiz Menu

Tap a quiz row to open its menu. It only shows the actions that make sense for
that quiz:

![Menu of the Demo quiz with Preview the quiz and Unlink from this bookmark](assets-en/quiz-menu.png)

| Action | When it appears | What it does |
|---|---|---|
| **Preview the quiz** | The quiz file can be read, including a password-protected quiz (then listed right after **Unlock**) | Opens the quiz preview. |
| **Repair**, **Re-allow**, **Unlock** or **Clean up** | The quiz needs attention | Same action as the button on the row. |
| **Unlink from this bookmark** | Always | Removes all the questions of this quiz from the bookmark, after confirmation. **Undo** is offered right after. |

**Unlink** and the trash button of a quiz that needs attention ask for
confirmation first. The warning tells you how many questions of the quiz will
leave the bookmark. Tick the box confirming you understand, then tap
**Continue**. **Abandon** changes nothing. If you tap **Undo** right after, the
quiz goes back to its place in the list.

![Unlink warning naming the questions and the quiz, with the agreement box](assets-en/unlink-warning.png)

Unlinking a quiz from the system bookmarks **Skipped questions** or **Weakness
points** is not final: its questions can come back the next time you play the
quiz and skip them or get them wrong again.

![Snackbar after unlinking a quiz from Skipped questions, with Undo](assets-en/quiz-unlinked.png)

The **Play** button of a row keeps its own action: it plays the quiz right away.

When you repair a quiz with a file that is **another version** of it, QcmMaker
tells you how many bookmarked questions were found; the missing ones are removed
from the bookmark. A file of **another quiz** is refused.

Other quizzes of the bookmark stay playable while one of them needs repair.

### When A Quiz Has Been Modified

When the author of a quiz edits it and deletes some questions, the bookmark still
holds those questions. The quiz row then shows **Quiz modified** and tells you
how many questions are no longer in the quiz and how many can still be played,
for example "1 question no longer in the quiz · 14 playable".

![Animal sounds row labeled Quiz modified, with the broom button before Play](assets-en/quiz-modified.png)

- **The quiz stays playable.** The missing questions are simply skipped.
- **Nothing is removed automatically.** The same file may come back in an older
  version where those questions still exist; your bookmark keeps them until you
  decide.
- **Clean up**, the round broom button placed just before **Play**, removes the
  missing questions from the bookmark, and the label disappears. Long-press the
  button to see its name.
- **Clean up asks for confirmation first.** A warning tells you how many
  questions will be permanently removed from the bookmark. Tick the box
  confirming you understand, then tap **Continue**. **Abandon** changes nothing.

  ![Clean up warning naming the missing questions and the quiz, with the agreement box](assets-en/clean-up-warning.png)
- **The removal is final** once the **Undo** message offered right after has
  disappeared. If an older version of the file comes back with those questions,
  they won't return to the bookmark.

  ![Snackbar after a clean-up, with Undo](assets-en/clean-up-undo.png)

This matters most for the system bookmarks **Skipped questions** and **Weakness
points**. A question only leaves them when you answer it, and a question deleted
from its quiz can't be answered anymore. Without **Clean up**, the **Quiz
modified** label would stay there forever.

## Study Tip

Use bookmarks as short review sets. After a test, replay failed questions,
skipped questions, or a personal selection instead of restarting the whole quiz
every time.

Next step: [Play a bookmark](play-bookmark.md).
