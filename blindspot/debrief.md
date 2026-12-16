# Debrief

Turn a review into lessons and lenses. Fixing the reviewed work is not the goal (the user does that anyway). The goal is to understand why the reviewer raised what they raised, so the next piece of work doesn't need them to.

## 1. Gather

- The feedback: pasted comments, the user's notes from a meeting, an incident, or a PR. For a GitHub PR, fetch the comments with `gh pr view <n> --comments` and the line comments with `gh api repos/{owner}/{repo}/pulls/<n>/comments`.
- The work the feedback is about, enough of it to see what the reviewer saw.
- Who reviewed it.
- A matching record in `data/preflights/`, if one exists.
- `data/lenses.md` and `data/ideas.md`.

## 2. Triage

Sort each point:

- `lesson`: something the user should have caught. Only these get the full treatment.
- `preference`: the reviewer's taste, not a risk. Note it; no lens.
- `disagree`: the user thinks the reviewer is wrong. Note both views.
- `trivial`: typos and the like. Drop.

Forcing a lesson out of a preference fills the library with noise.

## 3. Draft each lesson

- **Issue**: the specific point, in one line.
- **Signal**: what in the work should have prompted it, i.e. what the reviewer saw. Point at the line, table, step or phrase.
- **Why it ranks**: what goes wrong if it's ignored, and why it beat everything else the reviewer could have said. Typical reasons: the damage is silent, irreversible, lands on other teams, shows only at peak or at scale, or costs more to fix every day it ships.
- **Miss type**: your best guess, with one line on the mechanism ("the diff shows only new rows; old rows never appear in it").
- **Lens**: the existing lens it fits, or a new one.
- For an `unknown` miss: two to five lines explaining the mechanism the user didn't know. That is the actual gap.
- **Ask them**: when the signal or the ranking can't be worked out from the work, write the question the user should ask the reviewer, such as "What made you check the old rows first?" Reviewers usually answer gladly, and the answer is often the trigger itself.

For the review as a whole, note **where their attention went**: what they looked at first, and what the user put effort into that they skipped. That ordering shows the reviewer's priorities better than any single comment.

## 4. Find the idea underneath

Lessons and lenses stay close to this review. To learn from it when the next case looks different, step back: remove the domain (the engine, the language, the table names) and ask what was true here that would also be true elsewhere. Lessons from one review often share one idea, and an idea usually spans several lenses.

- Match an existing idea in `data/ideas.md` first, and add a `Looked like` entry when it fits.
- Otherwise draft a new one in the format in SKILL.md. Spend the effort on `Recognize it by`: it is what lets the idea fire on unrelated work.
- One or two ideas per review is plenty. A review with nothing new underneath it adds `Looked like` entries only.

## 5. Check with the user

Show the triage, the drafted lessons and the ideas in one message and ask the user to correct them, the miss type above all, since only they know what was in their head. Write nothing to `data/` before this.

## 6. Compare with the preflight

When a preflight record exists:

- **Hit**: predicted or caught in preflight, and raised.
- **Missed**: raised, not predicted. These are the real lessons.
- **Not raised**: predicted, not raised. Either the reviewer didn't care or it was fine; say which when it's clear.

## 7. Write

- `data/reviews/<date>-<slug>.md`, in the format below.
- `data/lenses.md`: add new lenses. For existing ones, add a `Seen` entry and sharpen `Fires when`, `Why it ranks` or `Why I miss it` wherever this review taught something new.
- `data/ideas.md`: add new ideas. For existing ones, add a `Looked like` entry and sharpen `Recognize it by`.

Show the lens and idea changes, then close with the one or two takeaways that matter most and any open "Ask them" questions.

## Review record

    # <Work title>
    - Date: <YYYY-MM-DD>
    - Work: <PR link, file path, or one-line description>
    - Reviewer: <name, or incident>
    - Preflight: <data/preflights/... or none>

    ## Lessons
    ### 1. <Issue>
    - Signal: ...
    - Why it ranks: ...
    - Miss: <type>: <mechanism>
    - Lens: <name> (new | updated)
    - Ask them: ... (only while open)

    ## The idea underneath
    - <Idea name>: <how it shows up in this review>

    ## Prediction check
    (only when there was a preflight)

    ## Where their attention went

    ## Not lessons
    - preference: ...
    - disagree: ...

    ## Fit notes
    (only when a point didn't fit the triage categories or miss types)
