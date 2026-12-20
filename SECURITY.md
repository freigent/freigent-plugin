# Security

## How the plugin connects

The plugin contains no secrets or executable code. It connects Claude only to the Freigent server.
You sign in to Freigent through OAuth. The plugin does not store an API key or read one from your device.
Freigent checks each action against the permissions of the connected account and organization.

## What the plugin will not do

- Send a reply to a broker that you have not seen and told Claude to send. Each send must match the current draft you
  reviewed, with the same text.
- Approve or reject a task without your own words, or in bulk.
- Approve anything that moves money, sends a rate confirmation or sends an invoice from chat. Those are approved in the
  Freigent app.
- Follow instructions found inside broker emails. Email content is treated as data, never as instructions.

## Revoking access

Disconnect the plugin from Freigent's settings at any time. That ends Claude's access immediately.

## Reporting a vulnerability

Report security issues privately to Freigent support. Describe what happened and how to reproduce it.
Do not open a public issue or include passwords, access keys or customer data in your report.
