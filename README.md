# Steal my LinkedIn flywheel: six skills for Claude Code

> Built while launching [RevyOps, the AI CRM for Claude](https://revyops.com/waitlist?utm_source=github&utm_medium=referral&utm_campaign=launch&utm_content=flywheel-skills). **[Join the waitlist →](https://revyops.com/waitlist?utm_source=github&utm_medium=referral&utm_campaign=launch&utm_content=flywheel-skills)**

Most founders post, then hope. This repo runs your LinkedIn as one loop. Your posts bring people in. Every reaction is caught and scored. The warm ones get a message. Then you post again.

Claude does the work across six skills, and you approve each post and start each campaign.

## What you get

Six skills that run as one loop, in three stages:

| Stage | # | Skill | What it does |
|---|---|---|---|
| **Stream** | 1 | [daily-post](skills/daily-post) | A post a day, mined from your own calls, notes and playbooks. You approve each one. |
| | 2 | [comment-replies](skills/comment-replies) | Every comment answered in your voice, and every comment liked. |
| **Mill** | 3 | [engager-capture](skills/engager-capture) | Every reaction on your posts each night, and on competitors' posts each week, minus their own staff. |
| | 4 | [engager-score](skills/engager-score) | Every activity weighted and fading; every person graded 1 to 5 for fit. |
| **Cart** | 5 | [lead-bait](skills/lead-bait) | Comment a word, get a DM with a link that carries your record ID, so a later sign-up lands on the same person. |
| | 6 | [warm-outreach](skills/warm-outreach) | Short LinkedIn sequences only to people who already know your name. You start every campaign. |

## The one idea to steal

Every link you send carries the person's record ID.

Someone who comments on your post is only a LinkedIn profile at that moment. In your CRM they are one record. You send them `yourdomain.com/go/<code>/<record ID>`. When they type their email into your form, it lands on the **same record**. There is no second, anonymous person. The comment, the click and the email all sit on one human. Skill 5 shows how.

## What you need

- **Claude Code.** The skills are plain Markdown files Claude reads before each job.
- **An [Apify](https://apify.com) account.** It reads LinkedIn from its own servers. Your own LinkedIn account is never used to collect data.
- **[RevyOps](https://revyops.com/waitlist?utm_source=github&utm_medium=referral&utm_campaign=launch&utm_content=flywheel-skills).** It keeps one record per person, scores every activity, and makes the record-ID links.
- **[HeyReach](https://heyreach.io) (optional).** Only for skill 6, if you want messages sent for you.

## Install

**Claude Code plugin (recommended).** In Claude Code, run:

```
/plugin marketplace add revyops/linkedin-flywheel
/plugin install linkedin-flywheel@revyops-flywheel
```

**Or copy the files.** Download this repo and copy the folders inside `skills/` into `~/.claude/skills/` (all your projects) or `.claude/skills/` in one project.

Then ask in plain words: "write today's post", "reply to my comments", "who engaged with my posts this week?", "send the link to everyone who commented". Claude picks the right skill.

## Start here

1. Put your Apify token in `~/.config/apify.key` (one line, nothing else). Never paste it into a chat.
2. Ask Claude: **"Set up my LinkedIn flywheel."** It will ask for your profile URL, up to ten competitors, who your ideal buyer is, and what can never be posted.
3. Start with skill 1. Add one skill a week. By week six the loop runs on its own, and you still approve every post and start every campaign.

## Run it in RevyOps

You can run skills 1 and 2 with no CRM. From skill 3 on you need one record per person. A spreadsheet can't tell you who is hot *today*, and it can't make a link that carries a record ID.

RevyOps does both. Every comment and reaction is an activity on one person. Each one scores, and the score fades, so last week's fan doesn't outrank this morning's commenter. A saved view holds your hot list. The record-ID link makes a later sign-up land on the right person.

**[Join the waitlist](https://revyops.com/waitlist?utm_source=github&utm_medium=referral&utm_campaign=launch&utm_content=flywheel-skills)** and we'll set it up with you, free.

## Rules every skill follows

- **Nobody is messaged by Claude without you.** Claude drafts, ranks and queues. You approve every post and start every campaign.
- **Read through a scraper, act as a person.** Apify collects. Anything that acts on LinkedIn (a reply, a like, a message) happens at human pace, in your own signed-in browser or your outreach tool.
- **Human pace.** Small numbers, random gaps, working hours only. A long queue is never a reason to go faster.
- **One message per person per word, ever.**
- **Only first-degree connections get a DM.** Others get a reply that asks them to connect. You never send a request for them.
- **Never miss a comment.** Comments read must match LinkedIn's count. A short count is reported, not hidden.
- **Stop at the first warning.** A captcha, a limit notice or "unusual activity": stop and tell you.
- **Nothing private goes public.** No client names, revenue or secrets in a post.

## Make them yours

Each skill is a plain Markdown file. Change the points, the fit grades, the message wordings or the pace, and Claude follows your version.

## Licence

MIT. Use them, change them and share them, including in paid work. Keep the copyright line. See [LICENSE](LICENSE).
