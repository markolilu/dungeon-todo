# Dungeon To-Do: Project Spec
 
Last updated: 10 December 2026. Status: MVP approved, Stage 0 (setup) in progress.
 
## Overview
 
A to-do app played as a rogue-lite: real tasks are the dungeon rooms, and completing them keeps your character alive. It starts as a C# console app and later becomes a retro RPG visual app. "Dungeon To-Do" is a working title.
 
The project has three goals. When they conflict, learning comes first.
 
1. **Learn:** understand why each choice is made, weigh options, and write much of the code yourself.
2. **Work professionally:** plan, build in stages and use a realistic GitHub workflow.
3. **Show it:** produce a maintainable portfolio project aimed at back-end developer roles.
 
### How we work together
 
- Options with pros and cons come before significant decisions, and you make the call.
- You write code with guidance. Full blocks are written for you only when you ask.
- 1:1 learning sessions happen when you ask for one on a topic.
- You keep physical notes. This spec changes as the project does.
 
Items marked **Proposed** are suggestions that fill gaps in the original idea. They are open to change.
 
## Scope
 
**Proposed:** version 1.0 (the MVP) is one complete, small game loop in the console. Everything else builds on it.
 
| Area | In the MVP | Later |
| --- | --- | --- |
| Tasks | Add, list, edit, delete; repeatable and deadline types; repeat schedules; importance, size, time estimate | Long-term projects broken into subtasks; smaller steps inside a task (such as 10 squats within 1 hour of exercise); notes |
| Character | Name, HP, attack, level | More stats, randomised per character |
| Dungeon | Daily task list, capped manual picks, fixed number of rooms, 2–3 choices, time limits, difficulty, damage | Branching map, themed room types, longer dungeons with better loot and other modifiers |
| Boss | Turn-based: each completed task is one attack | Auto-battler or timed boss attacks |
| Progress | Level up, death, graveyard, saved between sessions | Items, rewards, history statistics, extra damage for finishing past the deadline, items that reduce penalties (kept for one run, kept between runs, or bought from a hub world before a run) |
| Interface | Console text with simple flavour text | Retro RPG visuals, timer warnings and notifications |
| Back end | Local file storage, one user | Database, web API, accounts |
 
## Tasks and game rules
 
### Task fields
 
| Field | Values |
| --- | --- |
| Title and description | Free text |
| Type | Repeatable (routine or habit) or deadline (one-off). Repeatables run every set number of days (such as 1, 3 or 7) or on chosen weekdays (such as Saturday and Sunday for cleaning) |
| Deadline | Date and time, for deadline tasks. Urgency is worked out from this, not set by hand. Proposed: urgent when due within 48 hours |
| Importance | Level 1 (low), 2 or 3 (high), for every task |
| Size | One-and-done or long-term project |
| Estimate | Minutes the task takes, or that you want to give it |
| Status | Open or completed (repeatable tasks reopen on their next scheduled day) |
 
### A dungeon run
 
1. Before the run, the app builds the day's task list. **Guaranteed** tasks sit at the top: every urgent task (due within 48 hours) and every repeatable that can only appear today, such as a Saturday-only chore.
2. Below them are the **choice** tasks, ordered by importance. Every-N-days repeatables are highlighted once they come due, and can also be picked early. You pick extra ones to add to the dungeon, up to a cap. **Proposed:** 3 picks.
3. Each room offers 2–3 tasks. Pick one and its timer starts.
4. Finish in time and you move on. Run out of time and you take damage, and the task returns later at the same difficulty.
5. Tasks you did not pick return later at a higher difficulty.
6. After the last room, fight the boss.
7. Win and you level up. Reach 0 HP and the character goes to the graveyard; a new level 1 character starts. Your task list is kept.
 
### Proposed rules
 
The numbers are placeholders to tune through play.
 
| Difficulty | Time allowed | Damage on failure |
| --- | --- | --- |
| 1 | 2 × estimate | 5 HP |
| 2 | 1.5 × estimate | 10 HP |
| 3 (maximum) | 1.25 × estimate | 15 HP |
 
- The time allowed never drops below the estimate, so a harder room stays physically possible.
- A character starts with 50 HP and 10 attack. A level adds 10 HP and 2 attack, and HP refills between runs.
- A run has 5 rooms by default and one run is meant to fit in a day. This stops recycled tasks looping forever.
- Guaranteed tasks must appear as a choice. Skipped ones come back until picked or the rooms run out. **Proposed:** if guaranteed tasks alone need more than 5 rooms, the dungeon grows to fit them and the app shows a warning, so nothing urgent is dropped.
- In the boss fight, a completed task damages the boss and a failed one lets the boss hit you.
- Completion is self-reported and timing is strict: the time you report is the time that counts. Each task saves its start and due times in UTC, so the timer keeps running while the app is closed. When the app reopens, it compares the due time with the current time and applies damage straight away for any task that expired while the app was closed.
 
## Architecture and technology
 
**Proposed:** keep the rules of the app separate from how it is shown and stored. A web API or visual interface can then be added without rewriting the game.
 
The console app and the tests both depend on Core. Core depends on nothing else, so a web API or visual interface can reuse it later.
 
| Choice | Proposal | Why |
| --- | --- | --- |
| Platform | C# on .NET 10 | It is the long-term support (LTS) release ([Microsoft support policy](https://dotnet.microsoft.com/Support/Policy)) |
| Core | Class library with no console or file code | Rules can be tested and reused |
| Interface | Console app that calls Core | Keeps attention on back-end logic |
| Storage | JSON files behind an interface | Easy to inspect; can be swapped for SQLite later |
| Tests | xUnit | Widely used in .NET; catches broken rules early |
| Time and randomness | Passed into Core, not read directly | Tests can control the clock and dice rolls |
 
Planned folders: `src/DungeonTodo.Core`, `src/DungeonTodo.Cli`, `tests/DungeonTodo.Core.Tests` and `docs/`.
 
Starting concepts for the model: `TaskItem`, `Character`, `DungeonRun`, `Room` and `Boss`. We will design these together before coding.
 
## GitHub workflow and quality
 
**Proposed:** work as if on a team, even when working alone. Each change leaves a record an employer can read.
 
1. Write an issue with acceptance criteria (how you know it is done).
2. Create a short-lived branch from `main`, such as `feature/12-add-task`.
3. Make small commits using [Conventional Commits](https://www.conventionalcommits.org/), such as `feat: add deadline tasks`.
4. Open a pull request that links the issue and explains what changed and why.
5. Let GitHub Actions build and test it.
6. Review your own diff, ask for feedback if wanted, then merge. `main` always works.
 
A GitHub Projects board tracks the issues, and each roadmap stage is a milestone.
 
### Definition of done
 
- Acceptance criteria are met.
- The build passes with no new warnings, and tests pass.
- New game rules have tests.
- You can explain every line, including any written for you.
- The README or spec is updated if behaviour changed.
 
Significant decisions get a short record in `docs/decisions/`: the options, the choice and the reason. These are useful material for interviews.
 
## Roadmap
 
Each stage ends with something that works. There are no deadlines yet.
 
| Stage | You build | You learn | Done when |
| --- | --- | --- | --- |
| 0. Setup | Repository, solution, README, CI, issue board | Git flow, project structure | A first pull request merges with a passing build |
| 1. Tasks | Task model, add and list | Classes, enums, validation, unit tests | Both task types can be created and listed |
| 2. Saving | Edit, delete, JSON storage | Interfaces, serialisation, error handling | Tasks survive a restart |
| 3. Rooms | Character, daily task list, room choices, recycling | State, collections, testing randomness | A run can be walked through |
| 4. Stakes | Timers saved as due times, difficulty, damage, death | Dates and time, game rules as code | Failing tasks can kill a character |
| 5. Finale (v1.0) | Boss, levels, graveyard, repeat schedules | Refactoring, release notes | A full run is playable and released |
| 6. Back end | Database and web API | SQL, Entity Framework Core, HTTP | The same Core works through an API |
| 7. Visuals | Retro RPG interface | Front-end choices | A run is playable visually |
 
## Decisions made
 
| Question | Decision |
| --- | --- |
| Is the smaller MVP in the Scope table right? | Yes. |
| Should failing a chosen task also raise its difficulty? | No. Failing already causes damage, and a character can die before the boss. Skipping a task still raises its difficulty. |
| If the app closes mid-task, does the timer keep running? | Yes, and reporting is strict: the time you report is the time that counts. |
| Who decides whether a task is urgent? | It is worked out from the deadline only. |
| What does a long-term project task count as before subtasks exist? | One timed work session. |
| Do every-N-days repeatables count as "can only appear that day"? | No. They are optional choices, highlighted once due, and can be picked early. |
| Is 3 the right cap on manual picks? | Yes for now. Other limits can be added later. |
 
## Open questions
 
- [ ] Can you give up on a room early, and what does it cost? Decide later.
- [ ] What happens to a repeatable task that is missed? Decide later.
 
## Learning session topics
 
Ask for any of these as a 1:1 session:
 
- Git branching, commits and pull requests
- Object-oriented design: composition and inheritance
- Interfaces and dependency injection
- Unit testing and test-driven development
- JSON files compared with databases
- State machines for the dungeon run
 