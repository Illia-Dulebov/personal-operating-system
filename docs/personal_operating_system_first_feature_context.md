# First Feature Context: Goals and Task Dashboard

## Purpose

This document captures the agreed design direction for the first Personal Operating System feature so work can resume later without repeating discovery.

The app should help the user maintain momentum across multiple long-running efforts, such as a pet project, job search, or learning a tool, programming language, or spoken language. The dashboard should help the user both check overall progress and choose what to work on.

## Product model

Use a general **goal** to represent an effort the user wants to move forward. Goals share the same core workflow; specialized workflows such as company and recruiter tracking are deferred.

### Goal fields and status

- Name: required.
- Desired outcome: optional.
- Deadline: not included; goal deadlines were judged to add unnecessary complexity.
- Status:
  - Active
  - Paused
  - Completed
  - Abandoned
- Goals appear in creation order.
- Active and paused goals appear on the dashboard.
- Completed and abandoned goals are available in an archive.
- A paused goal card shows its name and progress, plus an action to resume it.

### Task fields and status

- Title: required.
- Status: Not started, In progress, Blocked, or Done.
- New tasks start as Not started.
- Due date: optional.
- Notes: optional.
- Effort estimates: not included in the first version.
- File attachments: deferred to a future release.
- A task stays with its original goal.

## Dashboard and task ordering

The dashboard presents goal cards and a shared task list.

- The shared list is grouped by active goal.
- Goal groups use goal creation order.
- Tasks can be manually reordered within their goal.
- Due dates do not automatically affect task order.
- A new task is added to the bottom of its goal's list.
- The list includes all task statuses, including Done, so completed work remains visible.
- A future optional action can hide a completed task. Hiding preserves it in the goal's progress/history.
- Tasks from paused goals do not appear in the shared active task list.

## Progress

Progress is based on completed tasks:

`completed task count / total task count`

All tasks count equally. For example, one completed task out of four means 25% progress. A goal with no tasks displays “No tasks” instead of a percentage.

## Due dates and in-app reminders

- Only task due dates are supported; there is no separate reminder date.
- A task due today appears on an in-app reminders screen.
- The user can dismiss a reminder. Dismissal stays in effect unless the task's due date changes.
- Changing the due date makes the task eligible to appear again on the new due date.
- Overdue tasks receive a mild indicator in the goal's task list.
- An overdue task does not remain on the reminders screen after its due date.
- Due dates do not reorder tasks and should not communicate that the user is forced to finish on that date.

No device notifications, Firebase, backend, or synchronization are part of this feature.

## Completing a goal

When all tasks in a goal are marked Done, immediately offer to mark the goal Completed.

- The user can mark it Completed or keep it Active.
- If kept Active, the user can complete it later from the goal screen.
- Do not use a slider to confirm completion.
- A visual progress bar may show task-based progress.

## Visual direction

The user wants the experience to feel more engaging than plain spreadsheet tables. A mix of goal cards and task lists is preferred. A friendly visual theme and streaks may be explored as optional engagement details, but they should not complicate the core workflow.

## First-release boundaries

In scope:

- Create and view goals.
- Create tasks within a goal.
- Update task status, due date, and notes.
- Manually order tasks within each goal.
- Show goal progress.
- Pause and resume goals.
- Archive completed and abandoned goals.
- In-app screen for tasks due today and reminder dismissal.
- Offer goal completion when all tasks are done.
- Work offline with local data.

Deferred:

- Company/recruiter/job-board-specific tracking.
- Goal deadlines.
- File attachments.
- Effort estimates.
- Device notifications.
- Backend, accounts, and synchronization.
- Streaks (optional future design exploration).

The user mentioned SharedPreferences as a simple Flutter starting point, while keeping a future path to backend/sync in mind. Do not make backend or synchronization part of the current feature design.

## Next step

Turn this agreed direction into a concise feature specification with observable behavior and acceptance criteria. Then define a small implementation plan. Keep the initial implementation focused on this workflow and validate it with the pet project and job-search examples.
