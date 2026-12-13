---
name: interview-synthesis
description: Synthesize the transcripts of a Raconte interview into findings. Use when someone asks what participants said, wants the key insights, themes, quotes, pain points or recommendations from an interview series run on Raconte, or wants to compare answers across participants.
---

# Synthesize the transcripts of an interview

Each Raconte invitation holds a full transcript (every message with its role and sentiment) and an AI summary once the participant has finished. This skill reads them through the Raconte MCP tools and writes a synthesis grounded in what people actually said.

## Steps

1. **Find the interview.** If the person did not give an id, call `list-interviews` (with `search` when they named a topic) and pick the one they mean; ask if two are plausible. `completedCount` tells how many transcripts are ready.
2. **Read the research goal.** Call `get-interview` to get the prompt: the synthesis answers the questions it set out to explore.
3. **List the completed conversations.** Call `list-invitations` with the `interviewId`, paging with `offset` while `hasMore` is true. Keep those whose `status` is `completed`. Say how many are still pending.
4. **Read every transcript.** Call `get-invitation` for each completed one. Work from the `messages` (participant turns have the `user` role); the `summary` is a shortcut, not a source.
5. **Write the synthesis**, in the language the person used:
   - **Context**: interview goal, number of completed conversations, date range.
   - **Key findings**: 3 to 6 themes, each with how many participants raised it, one or two short verbatim quotes attributed by first name or "participant N", and what it means for the goal.
   - **Pain points and workarounds**, **surprises** (what contradicts the team's assumptions), and **open questions** worth a follow-up interview.
   - **Recommendations**, clearly separated from what participants said.
6. Offer next steps: invite more people on the same interview (`create-invitation`), or draft a follow-up interview on an open question.

## Rules

- Quote exactly; never paraphrase inside quotation marks. Do not invent participants or numbers.
- With fewer than 5 completed conversations, say the findings are early signals.
- Keep personal data out of the synthesis beyond first names, unless the person asks for it.
- Use the per-message sentiment as a hint, never as a finding on its own.
