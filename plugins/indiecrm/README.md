# IndieCRM for Claude

Your sales pipeline, one conversation away. This plugin connects Claude to your
IndieCRM account so you can review open deals, find the right contact, and keep
your pipeline current while you work.

## What it does

| Workflow         | What Claude can do                                                                                      |
| ---------------- | ------------------------------------------------------------------------------------------------------- |
| Pipeline review  | Review recent open deals, group values by currency, and suggest next steps.                             |
| Contact lookup   | Find contacts and companies in the workspace you choose.                                                |
| Deal updates     | Create deals, move them between pipeline stages, and record notes or calls.                             |
| Research handoff | Save verified lead research and available images to New leads, for workspaces with private beta access. |

The plugin has three skills: Manage CRM, Sales Navigator audience, and Save lead
research. They guide Claude through the IndieCRM tools.

## Try it

> Review my open deals. Which ones should I focus on this week, and why?

> Find Acme in my contacts and show me what is saved about the company.

> Move the Acme demo deal to Negotiation and record that the demo went well.

Claude asks which workspace to use when you have more than one, and asks when a
target is ambiguous.

## What it sends and where

The plugin contains instructions and one connector. It runs no local programs.
The connector is IndieCRM's own hosted service. You sign in with your IndieCRM account through
OAuth, and every request uses that account's workspace permissions.

- CRM records you ask about are read from IndieCRM and shown to Claude.
- Changes you ask for, such as new deals, stage moves and notes, are saved to
  your IndieCRM workspace.
- Lead research and images are saved only when you ask, and only for
  workspaces with New leads access. LinkedIn enrichment can use metered
  provider research and runs only when you request it.

The connector cannot send emails, schedule meetings, or delete contacts or
companies. Product deletion is a separate tool that acts only on the exact
product you select. Returned CRM data is processed by Anthropic when used in
Claude. You can disconnect IndieCRM in Claude whenever you no longer need it.

## Data sources, legal basis and opt-out

IndieCRM stores business contact details that each workspace adds itself:
records entered by its users, contacts saved from the user's own LinkedIn Sales
Navigator session, and, when a user requests it, public professional information
from research providers (Apify, and Hunter through Pipedream). Each customer
workspace is the controller of its contact data and holds it on the basis of its
legitimate interest in business-to-business sales. IndieCRM processes it as
their processor. If you are listed in an IndieCRM workspace and want your data
removed, email the IndieCRM privacy contact given in the repository's main
README and in the privacy notice. We'll pass the request to the workspace
concerned and reply within one month.

Setup steps, the privacy notice, terms and support contacts are in the
repository's main README.
