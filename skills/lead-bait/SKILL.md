---
name: lead-bait
description: Step 5 of the LinkedIn flywheel. Runs "comment a word, get a link" posts. Sends each requester a message with a link that carries their record ID, so a later sign-up lands on the same person, then replies on the comment and logs the request. Use for "run a keyword post", "send the link to everyone who commented FLYWHEEL", or "set up lead bait".
---

# Lead bait (step 5 of 6, CART)

## What this does

A lead bait post says "Comment WORD and I'll send you this." This skill sends each person the thing they asked for, by message, and makes sure the link in that message is theirs alone.

## The key idea: the link carries the record ID

Someone who comments on your post is, at that moment, only a LinkedIn profile. In your CRM they are one record, made in step 3.

Every link you send them ends with that record's ID: `yourdomain.com/go/<code>/<record ID>`. When they click and type their email into a form, the page reads the ID from the link. The email lands on the **same record**. No second, anonymous person is made.

Without the ID, the sign-up looks like a stranger. You end up with two records for one human, and the engagement history stays on the wrong one. With the ID, the profile, the comment, the click and the email are one person.

Never send a generic link to everyone. Each person gets their own.

## How to use this skill

Ask Claude in plain words, for example:
- "Send the link to everyone who commented FLYWHEEL."
- "Who is waiting to connect?"
- "Test the link with a new email."

Claude follows the steps below in order. It asks before it posts, sends or starts anything.

## What you need

- A giveaway that exists and works, checked signed out in a private window. This repo is an example.
- [RevyOps](https://revyops.com/waitlist?utm_source=github&utm_medium=referral&utm_campaign=launch&utm_content=flywheel-skills) for one record per person, and the short link that carries the record ID.
- Comments read by skill 2 (comment-replies).
- Ready **before the post goes out**: the keyword, the link, three or four message wordings, a "please connect" reply, a nudge reply and four "just sent it" replies.

## Steps

1. **Read the new comments** that contain the keyword (any case, with or without a full stop).
2. **Find or create the person's record** (step 3). Get their record ID.
3. **Check the rule: one message per person per word, ever.** If this person already got this word's message, stop. Do not send again.
4. **Check the connection.** First-degree means you are connected.
   - Connected: draft the DM. Pick a wording not used on the last few people. It gives the giveaway link first, then one line on your main offer with their personal link, then one yes-or-no question.
   - Not connected: reply on their comment asking them to send a connection request. Wait. One nudge after 3 days. Accept their request when it comes, then send the DM. Never send them a request yourself.
5. **Show the DM** the first time you run this, and whenever you change the wording. Wait for a yes.
6. **Send at human pace.** Type it in small chunks. At most 15 a day from your own browser, with random gaps. If the requests outrun that, move the first message to your outreach tool (HeyReach, optional) and keep the public replies in Claude.
7. **Reply on their comment** ("Just sent it to you."), vary the words, and like the comment.
8. **Log it.** A "requested lead bait" activity on their record: word, post, link sent or waiting to connect.
9. **Answer a yes.** If they reply yes to your question, mark them interested and tell the owner. A person replies; you do not reply for them without a yes.

## Rules

- Only first-degree connections get a DM.
- One message per person per word, ever.
- No link in any public comment or reply. Links go by message only.
- In lead bait, never send a connection request. Only accept them.
- Stop at the first LinkedIn warning. Never solve a captcha.
- Nobody is messaged by Claude unless you started the post and said yes to the wording.

## Example DM

"Here is the flywheel you asked for: github.com/revyops/linkedin-flywheel. By the way, we launch soon. Here is the waitlist: yourdomain.com/go/wl/48213. We need beta testers. Any interest?" The number 48213 is a made-up record ID. It is the only part that changes from person to person.

## If something goes wrong

- Two records for one person: the link had no ID. Merge them, then fix the link template.
- Someone asks twice: they already got the message. Do not send again. Reply on their comment instead.
- Too many requests for 15 a day: move the first message to your outreach tool.

## Done looks like

Every keyword comment has a message sent, or a connect reply waiting. Each link carried a record ID. A test sign-up with a new email landed on the same record and made no second one. Every request is logged.
