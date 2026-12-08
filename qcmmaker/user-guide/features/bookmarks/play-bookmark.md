# Play A Bookmark

Playing a bookmark starts a quiz session made **only of the questions you
saved**. It is the fastest way to review what matters to you without replaying
whole quizzes.

New to bookmarks? Start with [Bookmarks](README.md) to learn how to fill them.

## In This Guide

- [How a bookmark is played](#how-a-bookmark-is-played)
- [Play from the Bookmark Manager](#play-from-the-bookmark-manager)
- [Quick play one quiz](#quick-play-one-quiz)
- [Create a custom session](#create-a-custom-session)
- [Play from a quiz preview](#play-from-a-quiz-preview)
- [Understand the warnings](#understand-the-warnings)

## How A Bookmark Is Played

A bookmark can gather questions from **several quizzes**. Each quiz keeps its
own settings (play modes, duration, scoring), so QcmMaker offers two ways to
play:

| Way                | What it plays                                                                        | When to use it                                                                         |
|--------------------|--------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------|
| **Quick play**     | The bookmarked questions of **one** quiz, with that quiz's settings                  | A focused review of one subject                                                        |
| **Custom session** | Bookmarked questions of **several** quizzes mixed together, with settings you choose | A revision session across subjects, or a timed training with a set number of questions |

Only the quizzes that can be read right now are played. A quiz that needs
attention is left out until you repair it (see [Understand the warnings](#understand-the-warnings)).

## Play From The Bookmark Manager

Open the Home drawer, choose **My Bookmarks**, then tap the **Play** button of a
bookmark. What happens depends on its content:

| The bookmark contains                         | Play does                                             |
|-----------------------------------------------|-------------------------------------------------------|
| One playable quiz offering one play mode      | Starts the session immediately                        |
| One playable quiz offering several play modes | Asks which mode to use (Exam, Challenge…)             |
| Several playable quizzes                      | Opens the bookmark sheet with the list of its quizzes |
| No playable quiz yet                          | Opens the list of its quizzes so you can repair them  |
| No question at all                            | Tells you the bookmark is empty                       |

While QcmMaker checks the quiz files ("Resolving sources…"), wait a moment
before playing.

In the bookmark sheet, the **?** button at the top opens the bookmark
information: what the bookmark contains, how many questions can be played and
a link back to this page.

## Quick Play One Quiz

In the bookmark sheet, each quiz shows how many of its questions are
bookmarked. Tap its **Play** button to start those questions only. If the quiz
offers several play modes, choose one in the menu that opens.

> [human] Screenshot to add: the bookmark sheet with its list of quizzes.

## Create A Custom Session

A custom session mixes the bookmarked questions of the quizzes you choose. Open
it with **Create a custom session**, either at the bottom of the bookmark sheet
or from the bookmark item menu (⋮).

### Step 1: select the quizzes

Check the quizzes to include. **Select all** checks every playable quiz; the
counter shows how many quizzes and questions you selected. With many quizzes, use
the search field to find one by its title. Then tap **Next**.

> [human] Screenshot to add: the quiz selection step.

### Step 2: set up the session

| Setting                   | Choices                                                                                                                                         |
|---------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| **Play mode**             | The modes offered by the selected quizzes, such as Exam or Challenge.                                                                           |
| **Duration**              | **Automatic** (calculated from the selected quizzes), **Manual** (a duration you set) or **Unlimited** (no time pressure).                      |
| **Correction display**    | **Immediate** (after each answer, only in modes that support it), **At the end**, or **Hidden**. The quiz author has the last word (see below). |
| **Questions per session** | From 1 to all the available questions. When you choose fewer, QcmMaker picks them at random.                                                    |
| **Smart Input**           | Adapts input hints while answering.                                                                                                             |

**The quiz author decides how much correction you can see.** A custom session
never shows more correction than its quizzes allow when you play them on their
own:

- if a selected quiz **hides** its correction, only **Hidden** is available, and
  it is selected for you;
- if a selected quiz shows the correction **only at the end**, **Immediate** is
  locked.

Locked options show a padlock, and a note names the quiz concerned. When you
select several quizzes, the strictest one applies. Deselect that quiz to get the
other options back.

The summary at the top tells you what you will play, for example "10 random
questions out of 18 · 3 quizzes · ≈ 8 min". QcmMaker remembers your settings for
the next session of the same bookmark.

> [human] Screenshot to add: the session settings step.

### Step 3: start

Tap **Start**. Use **Previous** to go back to the quiz selection without losing
your choices.

If the bookmark has only one playable quiz, the sheet opens directly on the
session settings.

## Play From A Quiz Preview

You can also start from a quiz: on its preview page, use the bookmark action to
list the bookmarks that contain questions from this quiz.

![Preview bookmark list](images/preview-bookmark-list.jpg)

Select one or several bookmarks, then tap **Play**: only the questions of this
quiz that belong to the selected bookmarks are played.

![Bookmark chooser](images/bookmark-chooser.jpg)

## Understand The Warnings

| You see                     | Meaning                                              | What to do                                                               |
|-----------------------------|------------------------------------------------------|--------------------------------------------------------------------------|
| "X of Y questions playable" | Some quizzes of the bookmark can't be read right now | Open the bookmark and repair them, or play the others                    |
| "N quizzes need attention"  | Those quizzes are left out of your sessions          | Use **Repair**, **Re-allow** or **Unlock** next to each quiz             |
| "Nothing can be played yet" | No quiz of the bookmark can be read                  | Repair at least one quiz                                                 |
| "Empty bookmark"            | The bookmark holds no question                       | [Add questions](README.md#add-questions-from-a-quiz-to-a-bookmark) first |

Details on each repair
action: [When a source quiz can't be found](README.md#when-a-source-quiz-cant-be-found).
