# Dungeon To-Do

A to-do app played as a rogue-lite. Your real tasks are the dungeon rooms, and finishing them keeps your character alive.

> **Status:** early development (Stage 0, setup). Nothing runs yet.

## Why I'm building this

- A personal project to help me with remembering tasks, building better habits: by gamifying the process via one of my favourite genres (Rogue-lite / RPG)
- Improving knowledge of software development from a hands on project and improving skills/understanding of core coding concepts.
- Demonstrating practice of real-world work flow on planning a project, developing features and maintaining a clean Repo.

## How I use AI

I plan and learn with Claude, and I write the code myself.

- Claude helps me plan the project, weigh design options, and review my work. The spec in docs/SPEC.md was drafted with Claude, and the decisions in it are mine.
- If Claude writes or substantially shapes a block of code, I say so in the pull request.
- I only commit code I can explain line by line. It has to build and pass its tests in CI before it merges.
- Key decisions and my reasons for them are recorded in docs/decisions/.

## Planned features

- Repeatable and deadline tasks with importance, size and time estimates
- A daily dungeon built from your task list, with urgent tasks guaranteed
- Timed rooms: fail one and your character takes damage
- A boss fight, levelling up, and a graveyard when a character dies

## Tech

C# on .NET 10, xUnit for tests, GitHub Actions for CI. Console first, a visual interface later.

## Docs

- [Project spec](docs/SPEC.md)

## Running it

Coming in Stage 1.

## Licence

MIT