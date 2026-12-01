---
name: urgent-ping
description: Send an immediate private ping when something is blocking the team. Only for blockers; everything else waits for the daily digest.
---

# Urgent ping

## Input
- The blocker, the project, and who to message (the lead).

## Output
A short DM to the lead: numbered fragments, key details first, one link per item last.
1. Project.
2. What is blocked, in plain words (the work, and the problem it fixes or what it is for; no ticket or PR number or title), who or what it blocks, what it means for the project.
3. Why you think so. If a decision is needed: ask, deadline, who decides.
4. Links as backup. If unsure, say "Unsure" and give the facts.

## Steps
1. Use only when something is blocking the team. If it is not blocking, leave it for the daily digest.
2. Confirm it is a blocker and not already reported.
3. DM the lead, and nobody else. Keep it to a few lines.

## Rules
- Never post in the project channel. Read-only everywhere else.
- Style: terse fragments, no full sentences. Numbered items so the lead can cite them by number. Key facts only, ONE link per item (the exact section), placed last. Plain words: say what it means first; no jargon or code names in the lead; define a technical term if unavoidable. Every item LEADS with a plain-language description of the work itself: what is being built or changed, and the user-visible problem it fixes or the outcome it is for. Never use a ticket number, PR number, or ticket/PR title as the description or as a stand-in for it. Numbers appear only inside the single trailing link, whose text can be short ("PR", "ticket").
- When the lead asks to expand item N, give the full detail then: what and why, options with tradeoffs, your recommendation (marked opinion), what happens if nobody decides, who decides, links.
