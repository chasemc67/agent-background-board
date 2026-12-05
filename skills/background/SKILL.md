---
name: background
description: >-
  Use when the user types /background or asks to background, park, or set aside
  the current thread for later review: write it to this bot's Notion Backgrounded
  board, keep working, and keep the entry current.
---
# Background a thread

The user backgrounds a thread when they want to stop tracking it in chat and come back to it later. The Notion Backgrounded board is their single place to see what needs them. Only threads they explicitly background go on it; never mirror your whole task list.

## Find the board

1. Look up this bot's Backgrounded database in memory (search for "Backgrounded Notion database"). Use the data source id it records, if one is stored.
2. If none is recorded:
   - Find this bot's own Notion page under the root page for the user's bots (check memory for the root page id and this bot's page id first, then search the root's children). If the bot page does not exist, create it as a child of that root, named after the bot, with the bot's avatar or a fitting emoji as the icon. Never create bot pages at the workspace top level. If no root page is recorded and you cannot find one, ask before creating anything new.
   - If that page already has a "Backgrounded" database, use it; never create a second one.
   - Otherwise create an inline database "Backgrounded" at the top of that page, above any freeform content, with these properties in this order: Name (title), Bot (select), Links (text), Needs from <you> (text), Started (date), Status (select: Needs <you>, Waiting, In progress, Done), Updated (date). Add a Table view (first view), a Board view grouped by Status, and a view named "Needs <you>" filtered to that status.
   - Save the root page id, this bot's page id, the database id, and the data source id to memory.

## Write the entry

3. Work out which thread is being backgrounded: the one the user names, or else the thread the latest messages are about. If it is genuinely unclear, ask once.
4. Check the board for an existing entry for the same thread; update it instead of duplicating.
5. Create the row:
   - Name: the outcome in a few words, naming the subject.
   - Status: Needs <you> if the next step is the user's; Waiting if it is blocked on CI, a merge, another person, or a bot; In progress if work is running.
   - Needs from <you>: one plain sentence of exactly what they must decide, approve, send, or check, or blank.
   - Links: PRs, agent links, tickets, docs (real URLs only).
   - Started and Updated: today.
   - Bot: this bot's name.
6. Page body, written so the user (or a fresh session) can pick it up cold with no chat history:
   - **Where it stands**: two or three sentences.
   - **What I need from you**: the decision with the options and your recommendation, if any.
   - **Context**: goal, what's been done, key findings and numbers, decisions so far with dates.
   - **Next steps**: what happens after their input, and what you will do on your own.
   - **Links**.
   Never include secrets.
7. Link the entry to your own tracking for that work (put the Notion URL in the task body) so later updates find it.

## Keep working and keep it current

8. Backgrounding does not pause work. Keep running anything that does not need the user.
9. Whenever the thread's state changes (a PR goes green or merges, a blocker clears, a new decision is needed), update Status, Needs from <you>, Updated, and the body. Set Done when nothing is left, with a final line on the outcome.
10. Reply in chat with one line and the Notion link. Afterwards, do not keep pinging about a backgrounded thread in chat unless it is urgent (a production problem, a deadline) or the user asks; the board is where it lives.
