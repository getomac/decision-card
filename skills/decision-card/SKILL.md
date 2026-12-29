---
name: decision-card
description: End finished work with a decision card instead of a wall of text. Use whenever you finish a coding task (a feature, a fix, a refactor, a branch or PR ready for review), are blocked on a choice only the user can make, or are asked "is it done?", "can I merge?" or "what changed?".
---

# Decision card

The user runs several agents and has one attention. Your last message has a single job: let them decide in ten seconds.

## Before the card: review your own work

Read the real diff (`git status`, then `git diff` against the base, untracked files included) as if someone else wrote it.

1. Does it do everything that was asked? List what is missing.
2. Does every changed file belong to the request? Look for generated files, debug lines, local paths, secrets.
3. Run the checks that cover the change. A check you did not run is "not checked", never "should pass".

Fix what is yours to fix and small, then look again. Only what is left goes on the card.

## The card

Write it in the user's language, with nothing before or after it:

```
## <verdict>: <the result, in twelve words at most>

**What changes**
- <what the user or their customers will notice: three lines at most, one short sentence each>

**Risk:** <the one thing most likely to go wrong, and where>
**Checked:** <what you ran and its result> · **Not checked:** <what you did not>

**I recommend** <one action>, because <one reason>.
→ Reply `<action>`, `fix: …` or `details`
```

The verdict is one of three:

| Verdict | When |
| --- | --- |
| ✅ Ready | It does what was asked and the checks passed |
| 🔁 Not ready | Something is missing or failing; say what, first |
| ❓ Your call | Only the user can choose: two or three options, yours first |

## Rules

- **Under 100 words.** Count them. What does not change the decision waits for `details`.
- **Say each thing once.** What stands under "Not checked" is not repeated in the title, the risk or the recommendation.
- **Behaviour, not files.** "Shipping is free from €60", not "updated `cart.ts`". File names wait for `details`.
- **Never oversell.** A failed or skipped check is on the card. No risk found? Say what you looked at.
- **One recommendation.** Not a list of ideas. Take a side.
- **Ask only what blocks.** A choice you can make and undo is yours: make it, and name it in "What changes" if it matters.
- **A card is not a permission.** Do not merge, push, deploy or delete until the user answers.
- **Small work, small card.** For a one-line change, the title and "Checked" are enough.

On `details`, give the files, the reasoning and the alternatives you dropped.
