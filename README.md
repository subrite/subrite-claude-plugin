# Subrite

Subrite is a subscription platform. This plugin lets a Subrite admin work with their own Subrite account from Claude.

## What you can ask about

- Members and their subscriptions, consents, notes and activity
- Products, subscription plans and packages
- Invoices, payments, the ledger and accounting reports
- Statistics: active subscribers, churn, revenue, the checkout funnel and sales by referrer
- Segments, and email, SMS and push campaigns with their results
- Automation workflows, podcasts and other content, and surveys
- The account's settings, admin users and roles

## How it works

- You sign in with your own Subrite admin account. Claude acts with your rights and never more.
- You choose the access level when you approve the connection, and whether members' personal data is hidden from Claude.
- You can end the connection at any time under Profile > API keys in Subrite.

You need a Subrite account with admin access.

## What the plugin contains

The plugin holds one connector and no code. The connector points Claude at Subrite's MCP server at `https://mcp.subrite.no/mcp`. Nothing runs on your computer.

## Data

When you ask Claude about your Subrite account, Claude sends the request to Subrite's MCP server and gets the answer back from your account. That is the only place the plugin sends data. The plugin stores nothing itself.

See the [privacy policy](https://www.subrite.com/privacy) and the [documentation](https://www.subrite.com/docs).
