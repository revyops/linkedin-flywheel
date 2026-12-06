---
name: comment-replies
description: Step 2 of the LinkedIn flywheel. Reads every comment on the owner's own LinkedIn posts, drafts a reply in their voice for each open thread, and likes every comment it handles, at a human pace. Use for "reply to my comments", "who commented on my post", or the twice-daily reply run.
---

# Comment replies (step 2 of 6, STREAM)

## What this does

A reply under your post tells LinkedIn the post is alive, and it tells the person you saw them. This skill makes sure no comment is missed. It drafts one reply per open thread, and it likes every comment it handles.

## How to use this skill

Ask Claude in plain words, for example:
- "Reply to my comments."
- "Which comments have no reply yet?"
- "Switch replies to approve first."

Claude follows the steps below in order. It asks before it posts, sends or starts anything.

## What you need

- An [Apify](https://apify.com) account to read comments. The token is in `~/.config/apify.key` (one line). Never print it or paste it into a chat.
- Your voice note from step 1 (`flywheel/voice.md`).
- Your signed-in browser, only to reply and like. Never to collect data.
- A mode. In **approve first** you see the replies before they go. In **auto-post** you look afterwards. Start on approve first.

## Steps

1. **Read every comment** on posts from the last 14 days, through Apify. Never open LinkedIn and scrape. Save the raw pull to `flywheel/raw/` first.
2. **Count check.** For each post, the comments you read must match LinkedIn's comment count. If they don't, name the post in the report. Never hide a short count.
3. **Find open threads.** A thread is open when someone else spoke last. Skip your own comments, company pages, spam and pitches.
4. **Build a fact bank per post.** The post text plus everything you have said in its comments. A reply may use only these facts.
5. **Draft one reply per open thread.**
   - Name one detail from that person's comment.
   - No two replies on one post open the same way.
   - Keep it short and warm, with one idea.
   - No link in any reply, ever.
6. **Show the batch** (in approve-first mode) and wait for a yes. In auto-post mode, post and show the list afterwards.
7. **Post at a human pace.** Type in small chunks. Wait 45 to 150 seconds between replies. At most 20 an hour. Working hours only.
8. **Like every comment you handled,** including ones that need no reply. Check the button first: a second click removes the like. Never like spam or a pitch.
9. **If it is a keyword post** (someone commented FLYWHEEL), pass that comment to skill 5 (lead-bait). It sends the link by message. Then reply on their comment: "Just sent it to you." Vary the words each time.

## Rules

- Only your own posts. Never comment on anyone else's.
- Never miss a comment. A queue is never a reason to speed up.
- Older than 14 days: skip, unless the comment asks a direct question.
- Stop at the first warning, such as a captcha, a limit notice, a sign-in page or "unusual activity". Do nothing more and tell the owner.
- Never type a password. Never solve a captcha.

## Example

Someone comments: "The part about killing the weekly report is exactly our problem." A good reply names that part: "Glad the weekly report bit hit home. What did your version look like?" A bad reply says "Thanks for your comment!" and could go under any post.

## If something goes wrong

- The count is short: report the post and the gap. Try a second pull with comments only. Do not guess.
- A reply failed to post: leave it, tell the owner, and never delete or repost to fix it.
- The scraper errors: say so. Do not read comments in the browser as a fallback.

## Done looks like

Every open thread has a reply or a reason it was skipped. Every handled comment is liked. The report shows comments read against LinkedIn's count for each post, replies posted, likes, and anything skipped.
