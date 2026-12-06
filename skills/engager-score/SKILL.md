---
name: engager-score
description: Step 4 of the LinkedIn flywheel. Sets weights for every engagement so each one adds points that fade over time, then grades every person from 1 to 5 for fit. Use for "score my engagers", "set up engagement scoring", "who is hottest today", or "why is this person scored so high".
---

# Engager score (step 4 of 6, MILL)

## What this does

Gives every person two things. The **heat** number says how warm they are now. The **fit** grade, from 1 to 5, says how close they are to your ideal buyer. Heat fades. Fit is a judgement you make once per person.

## How to use this skill

Ask Claude in plain words, for example:
- "Score my engagers."
- "Show me my hot list."
- "Why is this person scored so high?"

Claude follows the steps below in order. It asks before it posts, sends or starts anything.

## What you need

- Engagements from step 3, held in [RevyOps](https://revyops.com/waitlist?utm_source=github&utm_medium=referral&utm_campaign=launch&utm_content=flywheel-skills). It scores each activity and fades it for you.
- A one-page description of your ideal buyer in `flywheel/icp.md`: titles, company size, what they buy, and who is never a fit.

## Suggested starting weights

Change them to fit. Write the final version in `flywheel/scores.md` so you remember why.

| Activity | Points | Half-life |
|---|---|---|
| Comment on your post | 10 | 30 days |
| Reaction on your post | 3 | 14 days |
| Comment on a competitor's post | 12 | 21 days |
| Reaction on a competitor's post | 4 | 10 days |
| Asked for your lead bait | 15 | 30 days |

A competitor's post counts more because the person is looking at a product like yours right now. A comment fades slower because it takes effort.

## Steps

1. **Add one scoring rule per activity** above, with its points and its fade.
2. **A comment counts once per post.** Five replies in one thread are one comment's worth of interest.
3. **Let other signals stack.** A site visit, an email reply or a form fill adds to the same score. A commenter who also visits your pricing page rises fast.
4. **Grade fit 1 to 5.** For each new person with real heat, read the headline and company and compare them with `icp.md`.
   - 5: exactly your buyer. 3: could be. 1: never a fit (a competitor, a student, a vendor).
   - If you can't tell, write 3 and say why. Don't guess higher.
5. **Build the hot list.** A saved view: fit 4 or 5, highest heat first, with exclusions applied (competitors, do not contact).
6. **Check it.** Pick three people you know: a fan, a stranger who commented once, a competitor's engager. Their order should match your gut. If it is off, fix the points and leave the list alone.

## Rules

- Change a weight and everyone is re-scored. Tell the owner before a big change.
- Re-grade everyone when your ideal buyer description changes.
- Fit grades and heat are separate. A cold person with a perfect fit still sits low on the list.
- Never grade from a guess about a person's private life. Use the headline and company only.

## Example

Person A comments on your post this morning and is a founder in your market: heat 10, fit 5, top of the list. Person B liked a post six weeks ago and has the same fit: heat near 0, fit 5, low on the list. Person C commented on a competitor's post yesterday and is a student: heat 12, fit 1, kept off the list.

## If something goes wrong

- Everyone is scored the same: the weights are too flat. Raise the gap between a comment and a reaction.
- The list is all fans: add more weight to competitor-post engagement, because those people are shopping.
- A record has no headline: grade 3 and say why.

## Done looks like

Every person with engagement has a heat number and a fit grade. A hot list exists and its top ten match what you would call warm. `flywheel/scores.md` holds the weights and the date.
