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

Use the bookmark action on the question screen to save the current question.

![Add a question from Challenge mode](images/add-from-challenge.jpg)

### During correction

You can also add a question while reviewing the correction after a test.

![Add a question from correction](images/add-from-correction.jpg)

Correction is a good moment to bookmark questions you missed, skipped, or want
to explain again before the next attempt.

### Choose the bookmarks

The **Add to bookmark** dialog lists your bookmarks:

1. Check every bookmark the question should belong to. A question can be in
   several bookmarks at once.
2. Uncheck a bookmark to take the question out of it.
3. No suitable bookmark yet? Use **Create bookmark**: give it a title and,
   optionally, a description that reminds you of its purpose.

Once a question is saved, the bookmark is linked to the quiz it comes from. The
same bookmark can receive questions from other quizzes later on.

> Tip: the first time, QcmMaker invites you to create your first bookmark. Pick
> a short, goal oriented title such as "Before the exam" or "To understand".

## Open The Bookmark Manager

Open the Home drawer, then choose **My Bookmarks**.

![Open bookmarks from the drawer](images/drawer-bookmarks-entry.jpg)

The Bookmark Manager lists your bookmark groups. Each item shows how many
questions can be played, from how many quizzes, and warns you when some of its
quizzes need your attention.

![Bookmark activity](images/bookmark-activity.png)

Tap a bookmark to open its **information**: title, description, number of
questions and quizzes, the questions that can be played right now, and a short
reminder of [how to play it](play-bookmark.md).

## Manage Your Bookmarks

![Bookmark manager](images/bookmark-manager.jpg)

| To | Do this |
|---|---|
| **Create** a bookmark | Use the add action of the Bookmark Manager, then enter a title and an optional description. |
| **Rename** it or **edit its description** | Open the item menu (⋮), then **Rename**. |
| **Clear** it | Item menu, then **Clear**: every question leaves the bookmark, the bookmark itself stays. |
| **Delete** it | Item menu, then **Delete**, and confirm: the bookmark and its content are removed. |
| **Reorder** your bookmarks | Long press an item, then drag it up or down. |
| **Review its quizzes** | Item menu, then **Review sources (N to fix)**, shown when some quizzes need attention. |

![Add bookmark](images/bookmark-add-dialog.png)

What these actions never do: clearing or deleting a bookmark **does not delete
any quiz or question** from your quiz files. Only the bookmark is affected.
Clearing and deleting can't be undone, so QcmMaker asks you to confirm.

System bookmarks are managed by QcmMaker: a question leaves **Weakness points**
or **Skipped questions** by itself once you answer it correctly or answer it at
all.

## When A Source Quiz Can't Be Found

A bookmark needs the quiz files its questions come from. If one of them is moved,
deleted, protected, or no longer allowed in your workspace, the bookmark item
shows a warning and the quiz is marked in the bookmark list:

| Label | What happened | What you can do |
|---|---|---|
| **File not found** | The quiz is no longer in your workspace (file moved or deleted, folder removed from the workspace) | **Repair**: pick the quiz file again. QcmMaker checks that it really is the same quiz. |
| **Access lost** | QcmMaker no longer has permission to read the file | **Re-allow**: grant access to the file or its folder again. |
| **Password** | The quiz is protected | **Unlock**: enter the quiz password. |
| **Quiz modified** | The quiz file changed since you bookmarked it: some of the bookmarked questions are no longer in it | Play: the questions still present are played. **Clean up** (broom button): remove the missing ones from the bookmark (see below). |
| **No question left** | None of the bookmarked questions exists in the quiz anymore | Remove the quiz from the bookmark. |

You can also **remove** a quiz from the bookmark when you no longer need its
questions; an **Undo** action is offered right after.

When you repair a quiz with a file that is **another version** of it, QcmMaker
tells you how many bookmarked questions were found; the missing ones are removed
from the bookmark. A file of **another quiz** is refused.

Other quizzes of the bookmark stay playable while one of them needs repair.

### When A Quiz Has Been Modified

When the author of a quiz edits it and deletes some questions, the bookmark still
holds those questions. The quiz row then shows **Quiz modified** and tells you
how many questions are no longer in the quiz and how many can still be played,
for example "1 question no longer in the quiz · 13 playable".

> [human] Screenshot to add (`images/bookmark-quiz-modified.jpg`): a modified quiz row in the Skipped questions bookmark, with its broom button.

- **The quiz stays playable.** The missing questions are simply skipped.
- **Nothing is removed automatically.** The same file may come back in an older
  version where those questions still exist; your bookmark keeps them until you
  decide.
- **Clean up**, the round broom button placed just before **Play**, removes the
  missing questions from the bookmark, and the label disappears. **Undo** is
  offered right after. Long-press the button to see its name.

This matters most for the system bookmarks **Skipped questions** and **Weakness
points**. A question only leaves them when you answer it, and a question deleted
from its quiz can't be answered anymore. Without **Clean up**, the **Quiz
modified** label would stay there forever.

## Study Tip

Use bookmarks as short review sets. After a test, replay failed questions,
skipped questions, or a personal selection instead of restarting the whole quiz
every time.

Next step: [Play a bookmark](play-bookmark.md).
