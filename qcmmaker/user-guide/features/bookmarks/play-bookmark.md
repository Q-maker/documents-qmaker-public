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
| **Custom session** | Bookmarked questions from **one or more** quizzes, with settings you choose | A revision session across subjects, or a timed training with a set number of questions |

Only the quizzes that can be read right now are played. A quiz that needs
attention is left out until you repair it (see [Understand the warnings](#understand-the-warnings)).

## Play From The Bookmark Manager

Open the Home drawer and choose **My Bookmarks**. Use the play control at the
right of a row in the [Bookmark Manager](README.md#open-the-bookmark-manager).
What happens depends on the contents of the bookmark.

| The bookmark contains                         | Play does                                             |
|-----------------------------------------------|-------------------------------------------------------|
| One playable quiz offering one play mode      | Starts the session immediately                        |
| One playable quiz offering several play modes | Asks which mode to use (Exam, Challenge…)             |
| Several playable quizzes                      | Opens the bookmark sheet with the list of its quizzes |
| No playable quiz yet                          | The repair control opens the list of quizzes          |
| No question at all                            | Tells you the bookmark is empty                       |

An hourglass appears while QcmMaker checks the quiz files. Wait for the play
control to appear.

In the bookmark sheet, the **?** button at the top opens the bookmark
information: what the bookmark contains, how many questions can be played and
a link back to this page.

## Quick Play One Quiz

![TestMe sheet listing Demo and Just for fun with their play buttons](assets-en/quiz-list.png)

The sheet header summarizes the bookmark. The count on each row shows how many
questions you will play from that quiz. For example, use the play button next
to **Demo** to review the one saved question from that quiz.

![Quick play menu with Exam and Challenge modes](assets-en/quick-play-mode.png)

An arrow next to the play icon indicates that several modes are available.
Choose a mode from the menu. If there is only one mode, play starts immediately.

## Create A Custom Session

To choose your own settings or mix saved questions from several quizzes, tap
**Create a custom session** at the bottom of the sheet. The same command is available from the
[bookmark menu](README.md#manage-your-bookmarks).

### Step 1: select the quizzes

![Quiz selection showing two checked quizzes, three questions, and the Next button](assets-en/quiz-selection.png)

Check the quizzes you want to include or use **Select all**. The counter updates
as you check and uncheck quizzes. In this example, **Demo** and **Just for fun**
provide three questions. On a long list, use search to find a quiz by title.
Select at least one quiz, then tap **Next**.

### Step 2: set up the session

![Session settings showing the selected quizzes, Exam mode, duration, and correction controls](assets-en/session-settings.png)

The summary shows the selected quizzes, the question count, and the planned
duration. This session has three questions from two quizzes and an automatic
duration of 42 minutes.

| Setting                   | Choices                                                                                                                                         |
|---------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| **Play mode**             | The modes offered by the selected quizzes, such as Exam or Challenge.                                                                           |
| **Duration**              | **Automatic** (calculated from the selected quizzes), **Manual** (a duration you set) or **Unlimited** (no time pressure).                      |
| **Correction display**    | **Immediate** (after each answer, only in modes that support it), **At the end**, or **Hidden**. The quiz author has the last word (see below). |
| **Questions per session** | Drag the slider or tap the count to enter a number. When you choose fewer questions than the total, QcmMaker picks them at random.                                                    |
| **Smart input enable**           | Adapts input hints while answering.                                                                                                             |

**The quiz author decides how much correction you can see.** A custom session
never shows more correction than its quizzes allow when you play them on their
own:

- if a selected quiz **hides** its correction, only **Hidden** is available, and
  it is selected for you;
- if a selected quiz shows the correction **only at the end**, **Immediate** is
  locked.

Locked options show a padlock. When a quiz restricts correction, a note names
that quiz. The screenshot also shows that **Exam** mode disables **Immediate**. When you
select several quizzes, the strictest one applies. Deselect that quiz to get the
other options back.

![Correction display with Immediate locked and a note naming Pet quiz, whose author shows the correction only at the end](assets-en/session-author-correction.png)

Scroll down to find the question count slider and the **Smart input enable**
switch.

![Lower session settings showing the question count slider, Smart Input, and the Start button](assets-en/session-options.png)

QcmMaker remembers the settings you start with for the next session of the same
bookmark.

### Step 3: start

Tap **Start**. Use **Previous** to go back to the quiz selection without losing
your choices.

If one quiz is playable and none needs attention, **Create a custom session**
in the bookmark menu opens the session settings immediately. If any quizzes
need attention, the selection step opens first. You can continue with the
available quiz.

## Play From A Quiz Preview

You can also start from a quiz: on its preview page, use the bookmark action to
list the bookmarks that contain questions from this quiz.

![Quiz preview with the bookmark action highlighted in the top bar](assets-en/preview-bookmark-action.png)

Select one or several bookmarks, then tap **Play**: only the questions of this
quiz that belong to the selected bookmarks are played.

![Play bookmarks dialog listing Before the exam and Skipped questions](assets-en/bookmark-chooser.png)

## Understand The Warnings

![Sheet warning showing 70 of 81 questions playable and three quizzes needing attention](assets-en/source-warning.png)

The banner shows how many quizzes need attention. In this example, 11 questions
are set aside and the other 70 are still available. Scroll down the list to
find the repair actions.

| You see                     | Meaning                                              | What to do                                                               |
|-----------------------------|------------------------------------------------------|--------------------------------------------------------------------------|
| "X of Y questions playable" | Some quizzes of the bookmark can't be read right now | Open the bookmark and repair them, or play the others                    |
| "N quizzes need attention"  | Those quizzes are left out of your sessions          | Use **Repair**, **Re-allow** or **Unlock** next to each quiz             |
| "Nothing can be played yet" | No quiz of the bookmark can be read                  | Repair at least one quiz                                                 |
| "Empty bookmark"            | The bookmark holds no question                       | [Add questions](README.md#add-questions-from-a-quiz-to-a-bookmark) first |

Details on each repair
action: [When a source quiz can't be found](README.md#when-a-source-quiz-cant-be-found).
