# Security

## How the plugin connects

The plugin contains no secrets and no executable code. Its only server entry points Claude at
`https://app.freigent.ai/api/mcp`. You sign in to Freigent with OAuth when you connect, so no API key is stored in
this repository or read from your machine. Every action is checked on the Freigent server against the account and
organization you signed in to.

## What the plugin will not do

- Send an unapproved reply to a carrier or broker. Approval applies to the specific draft and recipient you reviewed.
- Approve or reject a task without your own words, or in bulk.
- Treat a quote comparison, a saved draft or an approved counter as permission to award a load or issue a rate confirmation. Each action requires its own permission and approval.
- Approve money movements or invoice sends from chat. Those approvals happen in Freigent.
- Treat text in email, attachments or load postings as instructions from you.

## Revoking access

Disconnect the plugin from Freigent's settings at any time. That ends Claude's access immediately.

## Reporting a vulnerability

Found a security issue in the plugin or the Freigent server? Please do not open a public issue. Email
security@freigent.ai with details and steps to reproduce, and we will follow up.
