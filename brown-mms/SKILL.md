---
name: Brown M&Ms
description: Use this before sharing a document, memo, or Teams/Slack post, and when checking replies to one. It audits the draft for AI tells and signs it was never read, then plants a per-document code phrase so the author can tell who actually read it.
---
# Brown M&Ms: read your own draft, then check who read it

Van Halen's tour rider asked for a bowl of M&Ms with the brown ones removed. If brown M&Ms showed up backstage, the promoter hadn't read the rider, and the serious technical and safety requirements might be wrong too.

Who it's for: an executive, or anyone who wrote a document and wants feedback and input on it from a team.

AI made it cheap to create content and pass it on without reading it. This skill does two jobs:
1. Make sure the author's own draft was actually read and is free of AI tells.
2. Give the author a way to tell whether the people they share it with read it.

## Mode A: Prepare a document before sharing

1. **Get the draft.** Pasted text, an uploaded file, or a path. If it's missing, ask for it.
2. **Audit it for AI tells and unread content.** Read every line. Don't skim. Flag and fix:
   - **Contrast formulas:** "This isn't X, it's Y", "rather than", "instead of", "but rather", "as opposed to", "more than a X, it's a Y", "not simply", "not merely". State the point directly.
   - **Staged reveals:** "Here's what I noticed / learned / found", "Here's the thing", "Here's why". Delete the announce and lead with the claim.
   - **Witness theater:** "I've watched", "I've noticed", "I keep seeing", "I've read", "in my experience watching". State the claim.
   - **Puffery:** "stands as a testament", "plays a vital role", "nestled in", "rich tapestry", "seamless", "enduring legacy". Replace with a specific fact.
   - **AI vocabulary:** leverages, encompasses, facilitates, utilized, commenced, delve, tapestry, landscape, robust, navigate.
   - **The "matters" family:** "this matters", "why this matters", "together these", "the result is", "in today's world", "looking ahead". Delete and state the fact.
   - **Filler intensifiers:** incredibly, massive, deeply, fundamentally, remarkably, quietly.
   - **Shape tells:** an opening that previews what the piece covers, a closing that recaps it, sections that end with a summary, formulaic headers like "The bottom line:".
   - **Signs nobody read it:** leftover placeholders like [Name] or [insert], names or numbers that don't match elsewhere in the doc, references to sections that don't exist, answers to a question nobody asked, chatbot leftovers like "Certainly!" or "I hope this helps".
   - **Unreadability:** choppy fragments with no transitions, jargon a smart stranger wouldn't understand, sentences that don't say who does what.
   - **Style:** follow AP style. No em dashes.
   Fix every issue in the draft. List what changed.
3. **Ask for the code phrase.** Ask once: "What's the code phrase for this document?" If the author says to pick one, write a full sentence that clearly does not belong or make sense in this document, such as "The lighthouse keeps the spare key under the third stair." Never reuse a phrase from an earlier document, and never use "brown M&Ms" or anything with M&Ms in it, since people learn to search for it.
4. **Plant it.** Put the phrase once, somewhere a skimmer misses: mid-document, inside a paragraph or a table cell, not in the title, first line, or last line. It must clearly not belong or make sense there, so a reader who reaches it would question it, comment on it, highlight it, or remove it. Keep it harmless: no false facts about real people, numbers, or commitments that someone could act on. If the document asks for a response, it can be an instruction, such as "in your reply, start with the phrase X", which makes the check yes or no.
5. **Log it.** Append one line to `brown-mms-log.csv` in the author's working folder (create it with the header `date,document,audience,code_phrase,planted_location,sent_by`). The log is private to the author. Never put the code phrase in the document's comments, file name, or sharing message.
6. **Deliver.** Return the cleaned document with the phrase planted, a short list of what the audit changed, and, in a separate note to the author only, the code phrase and where it sits.

## After planting

The author sends the document to the team as a shared file for review and feedback. The skill never sends or shares it.

## Mode B: Check who read it

1. Look up the document in the log to get its code phrase.
2. Go through the replies, comments, highlights, and reactions from each recipient.
3. Mark each recipient:
   - **Read:** they flagged, questioned, commented on, removed, or correctly used the code phrase.
   - **No sign:** nothing in their response touches the phrase. That is not proof they skipped it, only that there's no evidence they read it. Say it that way.
4. Report a short table: recipient, verdict, evidence (quote or link).
5. If nobody in the review chain caught the brown M&M, say so plainly to the author and draft a short note the author can use to call it out and address it with the team. The author sends it; the skill never does.

## Rules
- The author's own read comes first. A document that fails the audit isn't ready for a code phrase.
- One phrase per document, never repeated across documents.
- Built for internal team documents and drafts. Before planting in anything legal, contractual, or going to customers, tell the author and get a yes, since a planted phrase there can cause real confusion.
- Never invent facts while fixing the draft. Never send or share the document yourself.
- If asked to check a document someone else wrote, run Mode A steps 1 and 2 only, and report the AI tells and signs of unread content.
