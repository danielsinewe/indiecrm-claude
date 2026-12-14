# IndieCRM for Claude

![IndieCRM](assets/logo.png)

Connect IndieCRM to Claude, Cowork or Claude Code to review your pipeline, find
saved contacts and keep deals current with your existing account. The hosted
connector can also change records, permanently delete a selected product,
authorize eligible queued email and run research or AI analysis that consumes
usage credits. Available tools depend on your host, account access and settings.

## Start with your pipeline

> Review my open deals in my chosen workspace and recommend the next step for each.

> Find Acme in my saved contacts and show me its company details.

> Move the Acme demo deal to Negotiation and record that the demo went well.

Claude resolves your accessible workspace and asks when a target is ambiguous.
Deal, contact and company lists return at most 200 rows per call. Continue with
returned nextOffset values before treating a list as complete. Research imports
require New leads beta access and verified source identities.

## Claude and Cowork

1. Open **Customize → Connectors → Add custom connector** in Claude.
2. Name it **IndieCRM** and enter `https://indiecrm.app/mcp`. If asked, choose
   **Sign in now** and **Register automatically**. Leave client ID and secret empty.
3. Add the connector, choose **Connect**, and sign in to IndieCRM to approve access.
   On Team and Enterprise plans, an owner adds the connector first. Each person
   then connects their own IndieCRM account.

For guided workflows, download
[indiecrm-claude.zip](https://github.com/danielsinewe/indiecrm-claude/releases/latest/download/indiecrm-claude.zip).
Open **Customize → Plugins → Add → Upload plugin**, select the ZIP, and connect
IndieCRM on the plugin's **Connectors** tab. There are four skills, `indiecrm`,
`manage-crm`, `sales-navigator-audience` and `save-lead-research`.

## Claude Code

```sh
claude plugin install indiecrm --marketplace danielsinewe/indiecrm-claude
```

Start Claude Code, run `/mcp`, and authenticate IndieCRM in your browser. The four
entrypoints are `/indiecrm:indiecrm`, `/indiecrm:manage-crm`,
`/indiecrm:sales-navigator-audience` and `/indiecrm:save-lead-research`.

Older clients can use the two-step installation.

```sh
claude plugin marketplace add danielsinewe/indiecrm-claude
claude plugin install indiecrm@indiecrm-plugins
```

For the connector without guided skills, use this route instead of the plugin.

```sh
claude mcp add --transport http --scope user indiecrm https://indiecrm.app/mcp
```

Authenticate with `/mcp`. Choose one installation route per session to avoid
exposing duplicate CRM tool sets.

## Capabilities and effects

| Area | Supported effects |
| --- | --- |
| Pipeline and companies | Reads saved records, follow-ups and history. Creates and moves deals, pins them, repairs contact links, updates company fields and logs activities. An email or meeting activity is a saved history entry. |
| Products | Creates and updates private product context. Permanently deletes an exact selected product. Contacts, companies and deals remain, while assignments can change under workspace rules. |
| Email campaigns | Saves or replaces owned unactivated draft settings, copy and recipient evidence, previews copy and checks sender readiness. Explicit send authorization can activate eligible queued Gmail delivery through the official Gmail API. |
| Member requests and connections | Owners/admins can send an existing member a transactional Clerk email requesting their own LinkedIn/Sales Navigator connection and revoke the request link. This grants no membership or account access. Existing verified LinkedIn sender setup saves a paused connection. |
| People search and enrichment | Searches through a paired authenticated Sales Navigator/browser connection or metered Apify. Saves contact/company details and private images. Hunter/Pipedream operations are developer-restricted. |
| Saved research and audiences | Saves private research batches, results and images. Creates, updates, finalizes and archives audience drafts. Internal research publication saves workspace results. |
| Qualification and meeting analysis | Saved keyword rules can qualify leads on future scans and start metered recovery. Granola analysis retrieves linked notes/transcripts, sends evidence and target CRM context to the configured AI service, then applies supported field updates. |
| CLI setup | Completes an existing authorized setup request without minting credentials or granting membership. |

Campaign activation requires explicit send authorization and must still satisfy
service enablement, sender ownership/readiness, recorded recipient-specific
verification/permission evidence and workspace suppression checks. Saving a draft
or evidence does not send mail or independently verify the address or legal basis.
Activation is a saved state, so it does not prove delivery or current sending availability.
The connector has no arbitrary standalone email, calendar scheduling,
contact/company deletion, LinkedIn message/invitation or social-post action.

## Continuing work and stopping

Supported people searches collect all available pages by default unless collection
is limited, subject to source availability and usage limits. Search and media work
may continue after the initial call. Media completion can download source images
and use reserved provider recovery. Enabled qualification rules apply to future
scans. These operations can incur provider or AI usage.

Pause or stop campaigns and research separately in IndieCRM. Stopping affects
future eligible work and cannot recall an in-flight message or provider request,
refund consumed credits or erase saved results. Outreach emails include recipient
unsubscribe links and one-click headers. A valid unsubscribe suppresses the address
across that workspace's outreach campaigns and cancels queued or blocked jobs.
It does not suppress every workspace or the separate transactional member email.

## Privacy and support

The package contains instructions and a hosted connector, with no API keys,
account data, local executables or hooks. OAuth uses each person's existing
IndieCRM access. Returned records are processed by Anthropic. Research providers
and the configured AI service receive the information needed for those operations.
Disconnecting IndieCRM in Claude stops that host connection. Scheduled IndieCRM
campaigns and research need their own pause or stop action.

Each customer workspace controls its contact data and is responsible for a lawful
basis for its use. IndieCRM processes that data on the workspace's behalf. For
privacy or removal requests, contact hello@danielsinewe.com with the relevant
workspace context.

- [Setup and support](https://indiecrm.app/claude)
- [Privacy Notice](https://indiecrm.app/privacy)
- [Terms & Conditions](https://indiecrm.app/terms)
- [Support](https://indiecrm.app/support)

The repository and download support direct installation. IndieCRM is not currently
listed in Anthropic's directory. IndieCRM is operated by Daniel Sinewe. The hosted
service has its own terms. The bundled README groups the supported capabilities.

## Updates and package layout

The marketplace manifest lists `plugins/indiecrm`, which contains its own manifest,
MCP configuration, four skills, README, license and brand assets.

Run `claude plugin marketplace update indiecrm-plugins`, then
`claude plugin update indiecrm@indiecrm-plugins`. Apply the update in the next
session as directed by Claude Code. Uploaded ZIPs must be updated through the
host's plugin controls. The HTTPS service updates separately.

After updating, check the loaded version, all four skills and the MCP server,
then request a read in an explicitly named workspace. Audience workflows also
need their supported tools and an allowed signed-in source browser. Report a
missing operation and preserve the checkpoint. Installation and validation alone
do not establish an authenticated workflow in every host.
