# IndieCRM for Claude

Your sales pipeline, one conversation away. This plugin connects Claude to your
IndieCRM account so you can review open deals, find the right contact, and keep
your pipeline current while you work.

## What it does

It reads and changes data in your IndieCRM workspace. Everything below runs
only when you ask for it.

| Area | Reads | Creates, changes or removes |
| --- | --- | --- |
| Pipeline | Deals, contacts, companies, follow-ups, notes, field history and the daily sales brief. | Creates deals, moves them between stages, pins deals, repairs a deal's contact link, updates company fields, and logs notes, calls, emails and meetings as activities. |
| Products | Products in the workspace. | Creates, updates and deletes products. Deletion acts only on the exact product you select. |
| Lead research | Saved lead lists, research batches and discovery leads. | Starts and finishes research batches, saves researched leads, company research and images to New leads, and moves saved images. |
| People search and enrichment | Saved searches and their results. | Starts, continues, stops and saves people searches through your own Sales Navigator browser or Apify, searches Hunter through Pipedream, and enriches a contact from LinkedIn. Apify, Hunter and LinkedIn enrichment can use metered provider credits. |
| Sales Navigator audiences | Audience drafts and their steps. | Creates, updates, finalizes and archives audience drafts. Archiving keeps saved contacts and companies. |
| Meeting notes | Linked meeting notes. | Applies source-checked facts from a linked meeting note to deal fields (using AI analysis) and attaches meeting links to it. |
| Connections and setup | Connection and sender status. | Creates sign-in links to connect Hunter, connects an already verified outreach sender in a paused state, and confirms command-line setup. A workspace owner or admin can ask a member to connect their own LinkedIn account, which sends that member one email, and can revoke the request. |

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

The connector does not send outreach messages, schedule meetings, or delete
contacts or companies. The only email it sends is the member connection
request described above. Returned CRM data is processed by Anthropic when used in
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
