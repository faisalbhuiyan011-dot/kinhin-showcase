# Case studies

Three problems from building Kinhin. It is pre-launch, so these were caught before they reached users. I worked
through them with an AI coding assistant (Claude Code).

## 1. Every AI call failed, for two different reasons

**Problem.** On the new staging backend, photo tagging and outfit picks all failed with a generic upstream error.

**Finding it.** The first cause was outside the code: the model I had configured, `gemini-2.5-flash`, was closed
to new API keys. Switching the model did not fix it. The function logs then showed a second failure the first had
been hiding: a variable I had shadowed in an earlier cleanup crashed every request before it reached the model.

**Fix.** Moved the default to a model the key could use, renamed the variable, and added tests for the server
function that fail if either mistake comes back. The model name is now a server setting, so the next retirement
needs no app release.

**Lesson.** A generic error message can hide more than one fault. Re-test end to end after every fix, and test the
server code, not only the app.

## 2. The app was quietly erasing its own evidence

**Problem.** Outfits marked "Wearing it" did not show up in the wear history.

**Finding it.** The obvious suspect, a date-format mismatch, was wrong. The real cause: whenever the screen rebuilt
the day's outfit (a filter change, a notification tap, a weather refresh), it saved the new one with no status and
overwrote the "worn" mark.

**Fix.** A worn outfit is now locked until the user undoes it, with a message saying why. The rule moved out of the
screen into a small tested module.

**Why it mattered.** Wear history is how I planned to measure whether picks are any good. This bug would have
corrupted that number without ever crashing.

## 3. The AI said things that were not true

**Problem.** In testing, the model described "a breezy 68-degree day" when there was no forecast at all and the app
had assumed 66°F. Asked "too formal for lunch", it swapped pieces the person had never mentioned.

**Fix.** The model is no longer trusted on its own:

- It only chooses among outfits that already passed the rules.
- Each sentence is checked against the real pieces, colours and temperature, and replaced if it does not hold.
- For free-text requests, a plain parser overrules the model on direction, and the model cannot add a colour the
  person did not say.
- Replies are written from what actually changed, not from what was asked.

**The parser needed the same scrutiny.** It read "too formal" as "dress up". On a first set of 64 phrases it got
45 right. After a rewrite it passes all 76, including 12 added after the rules were written. I wrote that set
myself, so it shows the bugs are fixed, not how well it handles strangers.

**Lesson.** Put a check you can test around anything a model says, and keep each real failure as a test.
