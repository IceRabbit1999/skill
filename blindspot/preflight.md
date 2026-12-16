# Preflight

Check a piece of work through the user's lenses before a reviewer sees it, and look for what the lenses don't cover yet.

## 1. The user's prediction first

Before you dig into the work, ask in one short message: what are the risky parts, and what do you expect the reviewer to raise? If it isn't clear who will review, ask that too. The user may skip.

This comes first on purpose. Once the user has seen your findings they can't unsee them, and the gap between their prediction and the actual review is what the debrief learns from. It also keeps their own judgment at work instead of handed off.

## 2. Gather

Read the work: the diff (`gh pr diff`, `git diff`), the query, the plan, or the user's description of the approach. Read enough around it to see what it touches: callers, schema, existing data, config. Load `data/lenses.md` and `data/ideas.md`.

## 3. Fire lenses

Check each lens's `Fires when` against the work. A lens fires when one of its signals is actually present, not because it could apply to anything. If the reviewer is known, put the lenses seen from them first.

For each fired lens, ask its question of this specific work. Answer it yourself where the code, schema or data can (count the rows, find the callers, read the indexes) and show the evidence. Where only the user knows, leave an open question with your best guess.

Don't walk through lenses that didn't fire: a review that raises every point every time trains its reader to skim. List their names in one line so the user can pull one in.

If the library is empty, say so and go straight to step 4.

## 4. Look beyond the library

The library holds only what past reviews revealed. To find what it doesn't cover yet:

- Check each idea's `Recognize it by` against the work, and against how the user describes it and argues for it. An idea can apply when no lens fires, because it matches the structure of a past miss rather than its surface. That is the case it exists for: name the idea and the past case it came from.
- Read the `Why it ranks` lines across all lenses. Together they describe what the user's reviewers protect against. Ask what in this work they would see through that.
- Look outside the work itself. A diff shows what changed, not what it meets, and most misses live in what the work touches but doesn't show:
  - what already exists: data, state, callers, caches, in-flight jobs, users mid-session
  - what it runs into: peak load, concurrency, growth, slow or failing dependencies
  - who else it reaches: consumers, other teams, on-call
  - how it ships and how it comes back: rollout order, migration, rollback, partial failure
  - time: what drifts in six months

Report at most three findings here, each tied to something concrete in this work and marked unconfirmed. Three sharp ones are worth more than ten plausible ones.

## 5. Report and save

    ## Preflight: <work>
    Your prediction: <their words, or skipped>

    ### Lenses fired
    1. <Lens>: <its question, as it applies here>
       Found: <evidence and verdict>
       (or) Open: <question for the user, with your guess>

    ### Beyond the library (unconfirmed)
    - <finding>: <why, pointing at the work; name the idea behind it, if one applies>

    ### Not fired
    <lens>, <lens>

Save `data/preflights/<date>-<slug>.md` with the prediction, the fired lenses and their outcome, and the beyond-the-library findings, so the debrief can compare them with what the reviewer actually raised.

When a finding turns out to be a real issue the user fixes, offer to record it: a `Seen` entry with source `self`, or `ai` for a beyond-the-library finding, creating the lens if needed.
