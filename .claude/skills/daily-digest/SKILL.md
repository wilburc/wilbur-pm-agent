---
name: daily-digest
description: Build and send the end-of-day digest of one or more project channels as one top-level DM per project, built from the pr-updates, open-action-items, project-summary, and timeline-check skills. Use at the end of the day, or when someone just wants a project digest.
---

# Daily digest

## Input
- The list of project channels, and for each: PRD, eng spec, Jira epic, and the timeline.
- Who receives it (the lead) and when (default: weekdays 5:00 pm Eastern).

## Output
Separate top-level DMs to the lead, not replies in an existing thread, one message per project. Each message, in this order:
1. **Headline**: status of the project itself, one line: on track, or at risk of WHAT, with the deadline (or that none exists). Based on deadlines and dates, new or changed requirements, and bugs and quality; not ticket or PR housekeeping.
2. **Why we're still working on this**: only for a project that has already launched (v1 shipped). One or two numbered lines: how the remaining work fits into the larger project (what the launch delivered vs what this work adds) and why it is done after launch (approved follow-up scope, a fix for a gap found after launch, cleanup, or polish). If the reason is not written down anywhere, say "reason not stated (Unsure)". Omit for a project that has not launched.
3. **Questions for you**: first, with items waiting on the lead. Open decisions are questions, not concerns. `N. <what/why>. Ask: <ask>. Rec: <rec> (opinion). By: <date>. Who: <name>. [link]`
4. **Concerns**: everything else (including decisions made): `N. **<type>**: <plain description of the work and what is at stake>. [link]`. Don't repeat anything already in a question.
5. **Merged today**: `N.` one line per item, led by what the work does for users; "Test in staging now" vs "Not in staging yet". Leave out if nothing merged.
Every item, in every section, starts with what the work is and what it is for or fixes, in plain words. Never a ticket or PR number or title; the number lives only in the trailing link.
Example. Bad: "PROJ-123 in PR REVIEW. [ticket]". Good: "Link that opens a specific hotel from an itinerary: code finished, waiting on review. [PR]"
Headline example. Bad: "At risk, low confidence." Good: "At risk of missing the 12/15 launch: login screen not done, no owner for the backend part."
Post-launch example. Good: "Why we're still working on this: launch delivered booking and itineraries; this adds itinerary sharing, follow-up scope approved after launch because advisors kept asking for it." Bad: "Why we're still working on this: PROJ-456."
Numbering is continuous across the whole digest run, including across project messages, so every item has a unique number.
A cross-project item goes in the message of the project it concerns, or a short extra message only if it truly spans projects. Keep each message under Slack's 12,000-character limit; if a project exceeds it, split it into numbered parts.

## Steps
1. For each project, read what happened since the last digest.
2. Run `timeline-check`, `pr-updates`, `open-action-items`, and `project-summary` (decisions made) for it. If a skill is not installed, do its job directly.
3. On Mondays and Fridays, check the lead posted the weekly goals (Monday) or recap (Friday). If not by end of day, flag it. On Fridays, add a one-line status per project.
4. Drop anything already reported and unchanged. Anything blocking the team should already have gone out as an urgent ping; if you find one now, send an urgent ping first.
5. Write one message per project in the Output order and send each as its own top-level DM to the lead only. Do this at the scheduled time. If there is nothing to report, send nothing.

## Rules
- Read-only everywhere. Never post in a project channel or message anyone but the lead.
- Style: terse fragments, no full sentences. Numbered items so the lead can cite them by number. Key facts only, ONE link per item (the exact section), placed last. Plain words: say what it means first; no jargon or code names in the lead; define a technical term if unavoidable. Every item LEADS with a plain-language description of the work itself: what is being built or changed, and the user-visible problem it fixes or the outcome it is for. Never use a ticket number, PR number, or ticket/PR title as the description or as a stand-in for it. Numbers appear only inside the single trailing link, whose text can be short ("PR", "ticket").
- When the lead asks to expand item N, give the full detail then: what and why, options with tradeoffs, your recommendation (marked opinion), what happens if nobody decides, who decides, links.
- Status is about the project itself: deadlines and dates, new or changed requirements, bugs and quality. Never write just "at risk" or "on track": say at risk of WHAT (missing the <date> deadline, shipping with a known bug, scope growing or requirements changing) and state what the deadline is, or that none exists. Ticket and PR housekeeping (stale Jira status, unassigned tickets, idle PRs) stays out of the status; raise it only when it actually threatens dates, scope, or quality, and then say which one.
- Don't report an item twice; if it changed, say what changed. Mark uncertain items "Unsure" with the facts.
