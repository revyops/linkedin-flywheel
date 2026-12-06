---
name: engager-capture
description: Step 3 of the LinkedIn flywheel. Pulls every comment and reaction on the owner's own posts each night, and on competitors' posts each week, through Apify. Drops competitor staff, finds public profile links, and keeps one record per person. Use for "who engaged with my posts", "pull my engagers", "who engaged with my competitors' posts", or the nightly and weekly engager runs.
---

# Engager capture (step 3 of 6, MILL)

## What this does

People who react or comment are raising a hand. The ones on your posts already know you. The ones on a competitor's posts are shopping. This skill catches both groups and puts each person on one record.

For a deeper, step-by-step version of the pull, see the nine-skill repo: https://github.com/revyops/linkedin-engager-scraping-and-scoring

## How to use this skill

Ask Claude in plain words, for example:
- "Pull the engagers from my posts."
- "Who engaged with my competitors this week?"
- "How much Apify budget is left this month?"

Claude follows the steps below in order. It asks before it posts, sends or starts anything.

## What you need

- An [Apify](https://apify.com) account. Token in `~/.config/apify.key`. Your own LinkedIn account is never used to collect data, so it stays safe.
- Your LinkedIn profile URL, and up to ten competitor profiles (the founder and the company page). Save them in `flywheel/config.json`.
- [RevyOps](https://revyops.com/waitlist?utm_source=github&utm_medium=referral&utm_campaign=launch&utm_content=flywheel-skills), so each person has one record.

## Steps

1. **Check spend first.** Read this month's Apify usage. Ask for a monthly cap the first time. Stop and tell the owner if you are near it. Set a spend limit on every run.
2. **Nightly, your own posts.** Pull posts from the last 14 days with their comments and reactions. Save the raw pull to `flywheel/raw/<date>-own.json` before anything else, so you can rebuild without paying twice.
3. **Weekly, competitors' posts.** Pull the last 7 days of posts from each competitor profile, with comments and reactions. Add `competitor: <name>` to each row.
4. **Build one row per engagement.** Post, person, profile link, name, headline, type (comment or reaction), reaction kind, comment text, date.
   - Skip your own comments.
   - Skip company pages and private members. Count them in the report.
   - Give each row an id made from post + person + type, so a re-run never stores anything twice.
5. **Turn coded links into public ones.** Some reactors come back as `linkedin.com/in/ACoAA...`. Look up their public profile before you load them. Never load a coded link as if it were a person.
6. **Drop competitor staff.** If a headline says the person works at a watched competitor, mark them do not contact. Read the headline, because most commenters have no company record. Never exclude freelancers or consultants. A wrong exclusion costs more than a missed one.
7. **One record per person.** Match on the LinkedIn profile link. If the person is already in RevyOps, add the activity to that record. If not, create it.
8. **Never miss a comment.** For each post, comments read must match LinkedIn's count. Name any post that is short.

## Rules

- Read through Apify. Act as a person. Never open your own browser to collect data.
- Never raise the spend cap without the owner's yes.
- Never pay twice for the same lookup. Cache every paid result.
- If the scraper fails, say so. Do not fall back to the browser.
- Nobody is messaged here. Capture only reads.

## Example

A reactor returns as `linkedin.com/in/ACoAAB...` with the headline "VP Sales at a software company". Look up the public link first. Then check the record: if it exists, add the reaction to it. If it does not, create it. If the headline named a watched competitor, mark the person do not contact instead of loading them for outreach.

## If something goes wrong

- A competitor profile returns no posts: say so. They may have stopped posting, or the run hit its cap.
- A run stops on the spend cap: do not trim profiles or reactions to fit. Report it and let the owner decide.
- A headline is empty or unclear: keep the person. Doubt is never a reason to exclude.

## Done looks like

Every engagement from the last run sits on one person's record, once. The report shows posts checked, comments read against LinkedIn's count, reactions, new people, staff dropped, profiles skipped and Apify spend this month.
