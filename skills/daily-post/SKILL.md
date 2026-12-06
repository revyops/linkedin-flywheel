---
name: daily-post
description: Step 1 of the LinkedIn flywheel. Drafts one LinkedIn post a day from the owner's own calls, notes and playbooks, in their voice, and waits for a yes before anything is posted. Use for "write today's post", "what should I post", "mine my notes for post ideas", or the daily post run.
---

# Daily post (step 1 of 6, STREAM)

## What this does

A founder already says good things every day: on calls, in notes, in the playbooks they wrote for themselves. This skill finds the best one each day and turns it into a LinkedIn post. You read it, change it, and say yes. Claude never posts without that yes.

## How to use this skill

Ask Claude in plain words, for example:
- "Write today's post."
- "Mine my notes from this week for post ideas."
- "Show me the last ten posts you drafted."

Claude follows the steps below in order. It asks before it posts, sends or starts anything.

## What you need

- Claude Code with this plugin installed.
- A folder of your own words. It can hold call notes, transcripts, a notes app export, playbooks and old posts. Point Claude at it once.
- A short voice note in `flywheel/voice.md`: who reads you, what you sell, how you talk, and what can never be posted (client names, revenue, staff, anything under contract).

## Steps

1. **Set up once.** If `flywheel/voice.md` is missing, ask three things and save the answers. Who is the reader? What do you want to be known for? What can never be posted?
2. **Mine.** Search your folder for things from the last 7 days that a stranger would care about:
   - a decision and the reason for it
   - a mistake and what it taught
   - a number that surprised you (a made-up example is fine when the real one is private)
   - a question a buyer asked
   - a view people might argue with
3. **Pick one.** Check `flywheel/posts.md` first. Never repeat a point you already posted.
4. **Write it in three beats.** A hook that makes them stop. A middle with the story or the steps. A reward: what they can do now. Short words. One idea per sentence. No hashtags. No link in the post body.
5. **Check the copy.** Read it as you would say it out loud. Cut anything that sounds like a robot: "unlock", "game-changer", "in today's fast-paced world", lists of three adjectives.
6. **Show it.** Give the post, the source it came from, and the best time to post it. Wait.
7. **On a yes, hand it over.** Save it to `flywheel/posts.md` with the date and `approved`. You post it yourself, or you ask Claude to type it into your signed-in browser at your own pace. If there is a link, it goes in the first comment, never in the post.
8. **Add the keyword when it fits.** If the post gives something away ("comment FLYWHEEL and I'll send it"), hand it to skill 5 (lead-bait) before it goes out. The message, the link and the replies must be ready first.

## Rules

- Nothing is posted without your yes for that exact post. A yes to one is not a yes to the next.
- Facts only from your own files. If you can't back a claim, take it out.
- Nothing private goes in: no client or staff names, no real revenue, no secrets.
- One or two posts a day at most. Volume comes from your day, not from padding.
- A post that did well tells you what to try next. Write a new one.

## Example

Source: a call note that says "we dropped the weekly report because nobody read it." Hook: "We killed our weekly report. Nobody noticed for a month." Middle: why it existed, what replaced it, what it saved. Reward: "Check your own: who opened it last week?" Every fact comes from the note.

## If something goes wrong

- Nothing good in the last 7 days: look back 30 days, or ask the owner one question about this week.
- The owner says no: log the idea and why. Never raise it again.
- A claim has no source: cut it.

## Done looks like

One draft, in your voice, with its source named and nothing private in it. The line `date | title | approved` is in `flywheel/posts.md`. You said yes, or you said no and Claude logged why.
