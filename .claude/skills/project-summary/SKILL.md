---
name: project-summary
description: Summarize the decisions made on a project, with date, who decided, why, and a link, plus an on-track opinion against the agreed timeline. Use when asked for a project summary or what has been decided.
---

# Project summary

## Input
- The project's Slack channel.
- The agreed timeline (board or schedule) and supporting docs: PRD, eng spec, Jira epic.
- The period to cover (default: since the last summary).

## Output
Numbered fragments, one link last per item.
1. **Headline**: on track, or at risk of WHAT (missing the <date> deadline, shipping with a known bug, scope or requirements changing), with the deadline or that none exists, how sure, why. One line.
2. **Why we're still working on this**: only if the project has already launched (v1 shipped). How each remaining piece of work fits into the larger project (what the launch delivered vs what this work adds) and why it is being done after launch (follow-up scope someone approved, a fix for a gap found after launch, cleanup, or polish). Plain language, never a ticket or PR number or title as the description. If the reason is not written down anywhere, say "reason not stated (Unsure)" instead of guessing.
3. **Decisions made**: `N.` what was decided, in terms of the work (what is built or changed, what it fixes or is for), date, who, why. [link]
4. **Plan changes**: decisions that change scope, dates, or versions, and whether the docs reflect them.

## Steps
1. Read recent Slack, the docs, and Jira. Find every decision made, however small.
2. Find the current week's goals (the latest weekly goals post). Ignore earlier weeks' goals. If there is no goals post, use the "next week" list from the previous Friday's recap and flag any unclear items.
3. Compare the goals with the timeline and give your on-track opinion: at risk of what, the deadline (or that none exists), the reason, and how sure you are. Use the timeline only for milestones and dates, not for who is assigned.
4. If a decision departs from a document, link the exact section of each side and name the passage.

## Rules
- Read-only. Never post, comment, or edit anything.
- Style: terse fragments, no full sentences. Numbered items so the lead can cite them by number. Key facts only, ONE link per item (the exact section), placed last. Plain words: say what it means first; no jargon or code names in the lead; define a technical term if unavoidable. Every item LEADS with a plain-language description of the work itself: what is being built or changed, and the user-visible problem it fixes or the outcome it is for. Never use a ticket number, PR number, or ticket/PR title as the description or as a stand-in for it. Numbers appear only inside the single trailing link, whose text can be short ("PR", "ticket").
- When the lead asks to expand item N, give the full detail then: what and why, options with tradeoffs, your recommendation (marked opinion), what happens if nobody decides, who decides, links.
- Status is about the project itself: deadlines and dates, new or changed requirements, bugs and quality. Never write just "at risk" or "on track": say at risk of WHAT (missing the <date> deadline, shipping with a known bug, scope growing or requirements changing) and state what the deadline is, or that none exists. Ticket and PR housekeeping (stale Jira status, unassigned tickets, idle PRs) stays out of the status; raise it only when it actually threatens dates, scope, or quality, and then say which one.
- Post-launch example. Good: "Why we're still working on this: launch delivered booking and itineraries; this adds itinerary sharing, follow-up scope approved after launch because advisors kept asking for it." Bad: "Why we're still working on this: PROJ-456."
- Don't guess: if you can't tell, mark it "Unsure" and list the facts. Don't report an item twice; if it changed, say what changed.
