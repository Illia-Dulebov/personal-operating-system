# Personal Operating System

Personal Operating System (Personal OS) is a personal life-management app for keeping meaningful efforts moving. It brings goals and their tasks together so you can see your progress and choose what to work on next.

Examples include building a pet project, searching for work, or learning a tool, programming language, or spoken language.

## First feature: Goals and Task Dashboard

The first feature is a dashboard for multiple goals. Each goal has a required name, an optional desired outcome, and tasks with statuses, optional due dates, and optional notes.

The dashboard will:

- Show active and paused goals in creation order.
- Group a shared task list by active goal.
- Let you manually order tasks within each goal.
- Show progress based on completed tasks; tasks count equally.
- Keep completed tasks visible so progress is easy to review.
- Show tasks due today on an in-app reminders screen.
- Offer to complete a goal when all its tasks are done.

The initial experience is intended to work offline with local data. Due dates are optional and do not reorder tasks. The first release does not include device notifications, goal deadlines, file attachments, effort estimates, company-specific job tracking, accounts, or synchronization.

The detailed agreed behavior and scope are in [the first feature context](docs/personal_operating_system_first_feature_context.md).

## Development

This project uses Flutter. To run it locally:

```sh
flutter pub get
flutter run
```

The initial persistence approach is still to be confirmed during implementation. Keep the first version simple and local; backend services and synchronization are future possibilities, not current requirements.

## Product and learning goals

This project has two aims:

1. Build a useful, coherent personal organization app.
2. Practice turning product needs into requirements, making engineering decisions, directing AI-assisted development, and verifying the resulting work.

The workflow should start small: define observable behavior, implement a bounded increment, review and verify it, then reflect before expanding scope.
