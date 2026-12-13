---
name: customer-interviews
description: Launch a series of customer interviews with Raconte from a research question. Use when someone wants to understand customers, users or prospects in their own words (discovery, churn, onboarding friction, pricing perception, feature feedback) and needs a ready-to-send voice interview, with a link or email invitations, instead of a survey.
---

# Launch customer interviews from a research question

Raconte runs voice interviews: an AI interviewer calls nobody, the participant opens a link and talks, and the conversation adapts with follow-up questions. This skill turns a research question into a running interview series through the Raconte MCP tools.

## When to use it

- The question is open-ended ("why do trial users stop after day 2?", "how do agencies choose a reporting tool?") and needs people's own words.
- The person wants more interviews than they can run by hand, or no scheduling.

Prefer a form when the questions are closed and countable (ratings, multiple choice). Say so rather than forcing an interview.

## Steps

1. **Clarify the research question.** Ask at most three short questions, only for what is missing:
   - Who are the participants (role, segment, how they relate to the product)?
   - What decision will the answers feed?
   - Language of the interviews, and whether invitations go by email (names and addresses) or as one shareable link.
2. **Check existing work.** Call `list-interviews` with a `search` on the topic. If a close interview exists, offer to reuse it (`create-invitation` on it) instead of creating a duplicate.
3. **Draft the interview prompt** and show it before creating anything. A good prompt for the Raconte interviewer:
   - States the goal and who the participant is, in two or three sentences.
   - Lists 4 to 7 topics to cover, from broad to specific, phrased as open questions ("Walk me through the last time you...", "What happened next?"), never leading ("Don't you think...").
   - Asks for concrete past episodes rather than opinions about the future.
   - Says what to dig into (workarounds, emotions, money and time spent, alternatives tried) and what to avoid (selling, explaining the product, more than one question at a time).
   - Targets 10 to 15 minutes.
4. **Create the interview** once the person approves: call `create-interview` with `prompt`, a short `title`, and `locale` (`en` or `fr`).
   - Without `invitees`, the result holds one shareable `url`: give it to the person to post or send.
   - With `invitees` (name and email each), every invitee gets an email right away. Confirm the list before calling, since emails leave immediately. Report any invitation whose `sent` is false with its `error`.
5. **Hand over.** Give the interview link or the list of invitations, and explain how to follow progress: ask later for a synthesis (the `interview-synthesis` skill), or open the interview in the Raconte app.

## Guardrails

- Never invite people the person did not name, and never invent email addresses.
- Do not promise incentives, deadlines or anonymity the person did not decide.
- Recruiting or hiring questions (candidate pre-screening, exit interviews) are fine, but keep questions job-related and avoid protected characteristics.
- If a tool answers that authentication is missing, ask the person to connect the Raconte server (sign-in in their client), then retry.
