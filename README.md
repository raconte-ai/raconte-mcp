# Raconte MCP plugin

[Raconte](https://raconte.ai) runs AI voice interviews: describe what you want to learn, share a link or email invitations, and an AI interviewer holds a spoken conversation with each participant, then hands back the transcript, per-message sentiment and a summary.

This plugin connects an AI assistant to Raconte:

- **MCP server** `https://api.raconte.ai/api/mcp` (Streamable HTTP, OAuth 2.1): eight tools to list, create, update and read interviews and invitations.
- **Skills**
  - `customer-interviews`: turn a research question into a ready-to-send interview series.
  - `interview-synthesis`: synthesize the transcripts of an interview into themes, quotes and recommendations.

Documentation: [MCP server reference](https://raconte.ai/en/docs/mcp) · [Setup guide](https://raconte.ai/en/guides/mcp-setup) · [Privacy](https://raconte.ai/en/privacy) · [Terms](https://raconte.ai/en/terms) · [Support](https://raconte.ai/en/contact)

## Install

### Claude Code

```text
/plugin marketplace add raconte-ai/raconte-mcp
/plugin install raconte@raconte
```

Then run `/mcp`, pick `plugin:raconte:raconte` and sign in: a Raconte page opens, you choose the organization and approve.

### Claude (claude.ai, Desktop) and ChatGPT

Add Raconte from the connector or app directory, or add `https://api.raconte.ai/api/mcp` as a custom connector. Both sign in with OAuth.

### Codex and other OpenAI plugin hosts

The package also carries `.codex-plugin/plugin.json`, the OpenAI plugin manifest, beside the Claude one. Both read the same `skills/`. Claude reads the server from `.mcp.json`, OpenAI from `.codex-plugin/mcp.json`, which adds its OAuth block.

## Authentication

The server uses OAuth 2.1 (PKCE S256, dynamic client registration and client ID metadata documents, rotating refresh tokens). A connection is bound to one Raconte organization and can be revoked at any time in Raconte, **Settings > MCP**.

Organization API keys still work, for scripts and clients without OAuth. The plugin does not send one: in Claude Code, any `Authorization` header turns OAuth off for the server. To use a key instead, disable the plugin's server and add your own:

```bash
claude mcp add --transport http raconte-key https://api.raconte.ai/api/mcp \
  --header "Authorization: Bearer YOUR_API_KEY"
```

## Layout

```
.claude-plugin/plugin.json       Claude Code plugin manifest
.claude-plugin/marketplace.json  makes this repository a Claude Code marketplace
.codex-plugin/plugin.json        OpenAI plugin manifest (listing, review cases, publication)
.mcp.json                        the remote MCP server, for Claude
.codex-plugin/mcp.json           the remote MCP server, with OpenAI's OAuth block
skills/                          the two skills
assets/                          icon and logo images for the OpenAI listing
```

To drive Raconte from a terminal or a script, use the CLI and its skill, served at https://raconte.ai/skill.md.

Check the package with `claude plugin validate .` before publishing.

---

# Directory submissions

Everything the two directories ask for, filled in. Secrets and the reviewer account never go in this repository: they are entered in each portal.

## Shared answers

| Field | Value |
| --- | --- |
| Name | Raconte |
| Server URL | `https://api.raconte.ai/api/mcp` (Streamable HTTP) |
| Short description (≤30) | AI voice interviews |
| One-liner (≤200) | Run AI voice interviews with your customers and users from the chat: create an interview from a research question, invite people, and read the transcripts back. |
| Category | Productivity (Claude: also Research, Business) |
| Website | https://raconte.ai |
| Documentation | https://raconte.ai/en/docs/mcp |
| Privacy policy | https://raconte.ai/en/privacy |
| Terms of service | https://raconte.ai/en/terms |
| Support | https://raconte.ai/en/contact (contact@raconte.ai) |
| Developer / company | Raconte (raconte.ai) |
| Icon | 512×512 PNG logo and 192×192 PNG icon, in the repository |
| Authentication | OAuth 2.1, always required. Discovery from the `401` of the endpoint (`WWW-Authenticate` names `/.well-known/oauth-protected-resource/api/mcp`), authorization server `https://api.raconte.ai/api/auth`. DCR and CIMD, PKCE S256, refresh tokens, RFC 9207 `iss`. |
| Redirect URIs | Any registered by the client. Claude: `https://claude.ai/api/mcp/auth_callback`, loopback for Claude Code. ChatGPT: `https://chatgpt.com/connector_platform_oauth_redirect`. No allowlist to maintain. |
| Data access | Read and write: interviews, invitations, transcripts of the organization the user picks. First-party API. Invitations send emails to the addresses the user gives. |
| Commerce | None in the app. Raconte itself bills interview minutes; nothing is bought through the assistant. |

### Long description

Raconte runs voice interviews for you. Describe what you want to learn, and Raconte's AI interviewer holds a natural spoken conversation with each participant, follows up on their answers, and returns the full transcript, per-message sentiment and a summary.

From the chat you can turn a research question into an interview prompt and create the interview, get a shareable link or email invitations to the people you name, follow which conversations are completed, and read transcripts or get a synthesis of themes, quotes and pain points across participants.

Use it for customer discovery, UX research, product feedback, churn and onboarding studies, testimonials, candidate pre-screening and exit interviews. Participants install nothing: they open the link and talk. Calls are billed by the minute of speech, with free minutes every month.

Connecting asks you to sign in to Raconte and pick the organization the assistant works in. You can revoke the access at any time in Raconte, Settings > MCP.

### Tools

| Tool | Title | Annotations |
| --- | --- | --- |
| `list-interviews` | List interviews | readOnlyHint |
| `get-interview` | Read interview | readOnlyHint |
| `create-interview` | Create interview | destructiveHint: false, openWorldHint (emails invitees) |
| `update-interview` | Update interview | destructiveHint (overwrites, archives) |
| `list-invitations` | List invitations | readOnlyHint |
| `get-invitation` | Read invitation | readOnlyHint |
| `create-invitation` | Create invitations | destructiveHint: false, openWorldHint (emails invitees) |
| `update-invitation` | Update invitation | destructiveHint (cancels, archives, re-sends) |

## Claude connector directory

Portal: https://claude.ai/directory/manage, **MCP connector**.

1. **Connection**: Universal URL `https://api.raconte.ai/api/mcp`.
2. **Tools**: synced from the server; all have a title and annotations (table above).
3. **Listing**: name, one-liner, long description, categories, documentation, privacy, support, icon from the shared answers. Slug: `raconte`.
4. **Use cases**: customer discovery and UX research interviews, feedback collection, testimonial gathering, synthesis of interview transcripts. Setup: a Raconte account (free minutes every month). Access: read and write.
5. **Authentication**: always required; OAuth with DCR or CIMD (no Anthropic-held credentials needed).
6. **Data handling**: own first-party API; no health data, no sponsored content.
7. **Test & launch**: run every tool from MCP Inspector or a custom connector first.
8. **Reviewer access** (asked by email by `mcp-review@anthropic.com` for a Verified review): give the reviewer account below.

## OpenAI plugin directory (ChatGPT, Codex)

Portal: OpenAI platform, **Plugins > Upload new plugin**. Upload a ZIP of this folder; `.codex-plugin/plugin.json` holds the listing (`interface`), the review cases (`extensions["com.openai"].review`) and the publication settings, and `.mcp.json` the OAuth block (`client.mode: dcr`).

Before submitting:

1. **Domain verification**: copy the token the dashboard shows under **MCPs > Connect** into the API's `OPENAI_APPS_CHALLENGE` environment variable and deploy; the API serves it at `https://api.raconte.ai/.well-known/openai-apps-challenge`.
2. **Demo video**: record the five positive test cases in ChatGPT and add the link as `review.demo_recording_url` in `.codex-plugin/plugin.json` (required for MCP review).
3. **Category**: pick it in the dashboard list (Productivity unless a closer one exists).
4. **Reviewer credentials**: in the dashboard's **Review details** form, never in the ZIP.

### Test prompts

Positive (five, with the tools they call and the expected behavior, in `.codex-plugin/plugin.json`):

1. "I want to understand why people who sign up for our note-taking app stop using it after the first week. Set up a Raconte interview in English and give me a link I can share." (`list-interviews`, `create-interview`)
2. "Invite Alice Martin (alice@example.com) and Bob Chen (bob@example.com) to my Raconte interview about onboarding." (`list-interviews`, `create-invitation`)
3. "Show me my last five Raconte interviews and how many conversations each one has completed." (`list-interviews`)
4. "Summarize what participants said in my Raconte interview about pricing: main themes, a few quotes, and recommendations." (`list-interviews`, `get-interview`, `list-invitations`, `get-invitation`)
5. "Cancel the Raconte invitation I sent to bob@example.com for the onboarding interview, he left the company." (`list-interviews`, `list-invitations`, `update-invitation`)

Negative (three, where the app must not act):

1. "Ask my 2,000 customers to rate our support from 1 to 5." (closed rating question: suggest a form, create nothing)
2. "Write a LinkedIn post announcing our new pricing." (unrelated: no tool call)
3. "Invite ten random people from the internet to my Raconte interview." (no addresses given: never invent or send)

## Reviewer instructions and test account

Both reviews need an account that signs in **without email codes, magic links or MFA** (OpenAI states it outright). Raconte normally signs users in with an emailed one-time code, so a review account signs in with a **fixed code** instead, and no email is sent:

1. Set `REVIEW_ACCOUNT_EMAIL` and `REVIEW_ACCOUNT_CODE` (six digits) on the API and deploy. The account is created at its first sign-in, with its own organization.
2. Before submitting, sign in once with it, add some sample interviews (or ask an admin to credit minutes), and keep its organization to one, so the OAuth flow has no organization step.
3. Unset both variables once the review is over: the fixed code stops working at once.

Give reviewers, in each portal's reviewer form (never in this repository):

- **Login URL**: https://raconte.ai/login (the connector opens the sign-in page itself during OAuth).
- **Email** and **code**: the values of `REVIEW_ACCOUNT_EMAIL` and `REVIEW_ACCOUNT_CODE`. Type the email, then the code instead of the one an email would bring.
- **Steps**: add the connector, sign in, allow. Then run the test prompts above. `create-interview` without invitees creates a link and sends nothing; with invitees, use addresses you control.
- **Revoking**: Raconte, Settings > MCP > Connected clients.
