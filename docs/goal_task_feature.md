# First Feature Context: Goals and Tasks

## Purpose

Use this feature to practice designing clear, reusable software components and cooperating with an AI coding partner. The product domain is intentionally simple; the engineering decisions are the focus.

Dart and Flutter are the current implementation tools. The design ideas should be understandable and transferable to other languages.

## Feature scope

The first feature contains two related concepts:

- **Goal**: an entity that owns a collection of tasks.
- **Task**: an entity that belongs to one goal.

The relationship is one goal to many tasks. The initial capability is CRUD for both entities: create, read, update, and delete goals and tasks.

UI design and additional product behavior are outside this design scope for now. Keep the real-world meaning of a goal minimal; it is enough to model and work with the relationship.

## Design direction

We will design core models, boundaries, and simple contracts before choosing an overall architecture.

Components should have clear responsibilities and depend on abstractions where that provides a useful seam. The purpose is to make changes local and understandable—for example, allowing a persistence implementation to be replaced without spreading storage-specific changes through the rest of the codebase.

The first persistence implementation will be local. Future implementations should be able to satisfy the same contract. The contract must describe behavior clearly enough that implementations are meaningfully interchangeable; details such as combining data sources, synchronization, replication, backup, and conflict handling are deferred until there is a concrete need.

Use SOLID, GRASP, and design patterns as reasoning tools when they help explain or solve a design problem. They are not a checklist or a requirement to add abstractions without a current purpose.

## Working approach

1. Establish the model concepts and required invariants.
2. Propose the smallest useful contracts for the CRUD operations.
3. Discuss design alternatives and trade-offs before committing where choices matter.
4. Implement a small slice and review the result together.
5. Use what implementation teaches us to guide the next design step.

Prefer making enough decisions to produce useful code over polishing speculative requirements.

## Open design questions

Keep unresolved decisions visible and resolve them when needed for the next implementation slice. Initial examples include:

- Which fields are necessary on Goal and Task?
- What should happen to a goal's tasks when that goal is deleted?
- Which operations belong in the contracts, and what behavior must each guarantee?
- What persistence behavior should be shared by every implementation?

These questions are not a reason to design every future case in advance.
