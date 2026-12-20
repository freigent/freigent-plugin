# Freigent plugin for Claude

Dispatchers and freight brokers can review offers, calculate counters from their own numbers and draft email replies in Claude. The plugin connects to one Freigent company at a time. Its six skills guide Claude through the tools your account provides. Installing a skill does not grant permission to use a tool.

## Try it

- **Dispatch:** “Which brokers replied this week? If two offers match, show me both senders before we pick one.”
- **Brokerage:** “Compare these carrier quotes. Show me the gross margin, who can make pickup and what hasn't been verified.”
- **Negotiation:** “Draft a counter for $2,050. Show me the recipient and text. Don't send it.”
- **Workflow:** “Show the first task waiting for my approval and explain the decision. Don't change anything.”

You can paste an offer for pricing help without a connected inbox. For email conversations, connect your mailbox in Freigent. Review the recipient, terms and exact draft before authorizing a reply. A changed offer needs a new decision. Recording a booking is not an instruction to accept an offer.

## Install

In Claude Code, add the marketplace and install the plugin:

```
/plugin marketplace add freigent/freigent-plugin
/plugin install freigent@freigent
```

Then sign in to your [Freigent account](https://freigent.ai) through OAuth and choose the company you want to work with. If the wrong company appears, reconnect before continuing. Never paste a password or key into chat.

## Skills

| Skill | What it helps with |
| --- | --- |
| `get-started` | Connect Freigent, confirm the company and choose the right workflow. |
| `negotiate-load` | Review an offer, price a counter, revise a draft and check terms before sending. |
| `carrier-clear-my-queue` | Review a carrier task and approve or reject one eligible item at a time. |
| `work-through-queue` | Review pending work and recover saved drafts. A local skip is not a recorded pass. |
| `broker-coverage` | Compare carrier bids and flag pickup conflicts or missing checks. Matching a bid to a load requires coverage tools. |
| `load-boards` | Check setup and review requested searches where board tools and the Freigent Chrome extension are available. |

The daily panel, load-board actions, coverage tools and rate confirmations are not available on every connection. A status question should never start a new search. A saved grade does not establish current driver availability.

## Data and approvals

The plugin connects only to `https://app.freigent.ai/api/mcp`. The package contains no executable code, hooks or credentials. You can disconnect it in Freigent's settings.

- **Reads:** Depending on your permissions, Claude can retrieve offer threads, saved rates, carrier quotes, pending tasks and related load or search records for the connected company.
- **Drafts and email:** Freigent saves drafts for review. Where delivery is enabled, an approved reply goes to the carrier or broker in the existing thread from your Freigent address or connected mailbox. Free plans may add a Freigent footer. Internal limits and customer pricing stay out of counterparty drafts.
- **Other changes:** You can set follow-up reminders, record confirmed bookings and act on individual tasks where authorized. A queue recap does not authorize any of these. Money movements and invoice sends require approval in Freigent.

## Privacy, terms and support

- [Privacy policy](https://freigent.ai/privacy)
- [Terms](https://freigent.ai/terms)
- [Support](https://freigent.ai/contact) or support@freigent.ai
- [Security reports](SECURITY.md)
