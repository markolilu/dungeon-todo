# 1. Choice of Unit test framework

- Status: Accepted
- Date: 2026-12-17

## Context
- Core holds the game rules, which need checking automatically (damage, timers, difficulty).
- Time and randomness are passed into Core so tests can control them.
- I need a test framework for the Tests project, and it will run in CI.
- I'm learning unit testing for the first time.

## Options considered
- xUnit v3: current version, already named in the spec, works with the new test runner (MTP). // Con: many tutorials still show v2.
- xUnit v2: built-in template, most tutorials, common in the industry. // Con: older, maintenance only.
- MSTest: Microsoft's own, built-in template. // Con: would mean changing the spec, no strong reason to switch.
- NUnit: long-standing, built-in template. // Con: same as MSTest.

## Decision
- xUnit v3, because it's modern and current, and likely what I'll meet in a professional environment in the future (as opposed to what is available currently)

## Consequences
- An extra one-off template install (xunit.v3.templates).
- The template added global.json's test runner setting and a sample test (kept so test runs aren't empty).
- Some tutorial code won't match exactly.
- The ideas carry over to other frameworks if a job uses one.