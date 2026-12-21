# Tests

Every later card runs a test, waits for it and repairs it. It earns that cost only when it catches a defect
nothing else catches. **The goal is that a real defect turns one test red, and nothing else ever does.**

## Before you write one

One "no" and the test is not written:

1. **Which defect?** Name the mistake in the product code that would turn it red: a wrong branch, a dropped
   filter, a missing check. "It covers the function" names no defect.
2. **Is it caught already?** Search the tests for the rule. One that goes red for that defect is the proof.
3. **Is this the lowest level that decides it?**

   | The rule is | Level |
   |---|---|
   | a calculation, a validation, a state change, its inputs passed in | a unit test |
   | what needs storage, the network layer, sign-in, files or a migration | a test through the product's real entry point, on its own storage |
   | what a piece of a screen shows for a result, and how it reacts | a component test, its data faked |
   | a path through several of these that no lower level can prove | an end-to-end test; one per important path, not per rule |

   A higher level never repeats a lower one's cases.
4. **Can it fail for the right reason only?** One that turns red on a slow machine, beside another test or after
   a rewording is worse than none.

## Not a test

- a text, constant, default or style compared with its own copy; a snapshot of markup;
- a check that a function was called on a fake, and nothing else; a pass-through; the framework's own behaviour;
- a check a wrong result passes too: "is not null", "no error was thrown";
- a test of a test helper; a test that something removed is still gone.

## A test stands alone

- It creates what it reads, with unique values, and asserts on that: never a count or an order over a whole table,
  never a change of rows it did not create.
- No shared process state left behind: environment, globals, working folder, fixed port or path.
- **It never waits for real time.** The clock is passed in or faked. Waiting for something to happen uses the
  awaited result or the tool's own waiting assertion, never a sleep. No assertion on elapsed time.
- Nothing outside the machine is called: an outside service is replaced at the project's own boundary.
- No code in the product that exists only for a test.

## After you wrote them

Read each one again: the defect still turns it red, nothing else covers it, its name says the behaviour. A test
that fails this is removed or rewritten before the commit. Never disable, weaken or retry a test to get green.
