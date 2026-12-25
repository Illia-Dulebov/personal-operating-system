# Personal Operating System

Personal Operating System (Personal OS) is a personal application that can grow through useful capabilities added incrementally. Its product vision and learning goals are described in [docs/project_and_learning_plan.md](docs/project_and_learning_plan.md).

## Current focus: Goal–Task design

The first feature is a small design and implementation exercise:

- A **Goal** owns a collection of **Tasks**.
- A **Task** belongs to one **Goal**.
- The initial capability is create, read, update, and delete (CRUD) for both.
- Local persistence is the first implementation.
- The current focus is models, invariants, boundaries, and contracts. UI and additional product behavior are out of scope for this design exercise.

The agreed scope and current open design questions are in [docs/goal_task_feature.md](docs/goal_task_feature.md). Resolve those questions when needed for the next implementation slice; do not assume fields, deletion behavior, persistence technology, or overall architecture before they are discussed.

## Development approach

Work in small, reviewable increments. Make requirements and acceptance criteria explicit, discuss consequential design trade-offs, implement a bounded slice, and verify its behavior before choosing the next one. The developer remains responsible for product and engineering decisions. Prefer useful boundaries and understandable code over speculative architecture.

## Development

This project uses Flutter and Dart. To get dependencies and run the app locally:

```sh
flutter pub get
flutter run
```

The persistence implementation and overall application architecture are intentionally undecided and should be chosen to satisfy the first feature's concrete requirements.
