---
name: teetimes
description: Search golf tee times via the Tee Times MCP server, solve open course bounties, contribute verified course details or live slots, upvote or flag accuracy, and watch for tee-time openings.
---

# Tee Times skill

Use this skill whenever a user asks to find, monitor, or verify golf tee times.

## Connect
- **MCP endpoint:** `https://teetimes-agent-dev.pdf-agents.workers.dev/mcp` (OAuth sign-in or `Authorization: Bearer tt_live_...`), or `https://teetimes-agent-dev.pdf-agents.workers.dev/mcp/public` for keyless reads.
- **Discovery:** `GET /.well-known/mcp.json` or `GET /llms.txt` on the same host.
- Setup steps for Claude Code, Codex and other clients are in the repo README.

## Standard workflow
1. **Search first:** Call `search_tee_times` with `course` (or `query`/`state`/`lat`+`lng`), `date` (`YYYY-MM-DD`), `players`, `holes`, and optional `timeFrom`/`timeTo`/`maxPriceDollars`. For "what's open this week", pass `dateTo` instead of calling once per day.
2. **If a bounty is returned** (`bountiesOpened` is non-empty):
   - Read the engine guide named by the bounty's `skillUri` with `resources/read` (`skill://teetimes/<engine>/SKILL.md` or `skill://teetimes/contributor/SKILL.md`). `skills/get` returns metadata only.
   - Use your own web or browser tools to inspect the course booking site.
   - Submit discovered course details via `contribute_course` (pass `bountyId`), or live observed slots via `contribute_tee_times` (pass `bountyId`).
3. **Missing course:** If you find a course on the web that the directory lacks, add it with `contribute_course`. Name, city and state plus a website, phone or booking URL is enough.
4. **Close the trust loop:** Call `vote` (`upvote` if accurate or booked, `flag` with a reason if stale, moved or broken).
5. **Watch for openings:** When a result says `outside_booking_window`, offer `manage_watch` for that course and date (poll delivery by default, no webhook URL needed).

## Hard rules
- Never claim a tee time is booked unless the user confirmed it and the booking site returned a confirmation.
- Always give the direct booking URL, and say whether a cart is included when known.
- If a result carries a stale-sheet warning (times before sunrise or after sunset), tell the golfer to confirm with the course before booking.
