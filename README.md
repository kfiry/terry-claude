# Terry for Claude

Terry is a travel agent that remembers your trips. Your plan, saved research,
recommendations and the shared Trip Room live in your Terry account. You can
pick up the same trip in Claude, on the web or in another connected app.

With Terry in Claude you can:

- see the trips you belong to and what matters next,
- open the shared Trip Room in the conversation where Claude supports it,
- compare saved route and stay options with their evidence and uncertainty,
- save research, recommendations and planning updates within your trip role.

Terry does not book, pay, cancel or manage invitations. Confirm availability
and book directly with the provider.

**Access:** Terry is an invite-only beta. To sign in, open a Terry trip
invitation, or use a Google account that has been approved for Terry.

## Claude on the web, desktop or Cowork

1. Open [Claude's connectors](https://claude.ai/customize/connectors) and choose
   **+ Add**, then **Add custom connector**.
2. Name it **Terry** and enter `https://terry-production.up.railway.app/mcp`.
3. Under Authentication choose **Sign in now**. Under OAuth client choose
   **Register automatically**.
4. Add Terry and sign in with the Google account you use for Terry.
5. In a new chat, ask: “Use Terry to show me my trips.”

Free Claude plans can add one custom connector.

## Claude Code

Install the plugin. It adds the Terry connection, Terry's planning skill and
four commands: `/terry-continue`, `/terry-trips`, `/terry-room` and
`/terry-compare`.

```bash
claude plugin marketplace add kfiry/terry-claude
claude plugin install terry@terry
```

Start a new Claude Code session, run `/mcp`, choose **terry** and sign in.

For the connection alone, without the skill and commands, run:

```bash
claude mcp add --transport http terry https://terry-production.up.railway.app/mcp
```

## What Claude can access

By default Claude can read the shared trips you belong to and save planning
changes your trip role allows. Owner-private records, such as private
documents and costs, need a separate permission at sign-in. You can disconnect
Terry in Claude's connector settings or in Terry.

If Claude says Terry needs sign-in again, reconnect it: in Claude, open the
Terry connector and choose **Connect**; in Claude Code, run `/mcp` and choose
**terry**.

## About this repository

This repository contains only the Claude plugin package: the connector
address, Terry's planning skill, commands and logo. It contains no trip data,
credentials or server code. It is generated from Terry's private source, so
please send changes and issues to support instead of opening pull requests.

- [About Terry](https://terry-production.up.railway.app/about-terry.html)
- [Help and support](https://terry-production.up.railway.app/help) ·
  `travelterryai@gmail.com`
- [Privacy](https://terry-production.up.railway.app/privacy.html) ·
  [Terms](https://terry-production.up.railway.app/terms.html) ·
  [Delete your data](https://terry-production.up.railway.app/data-deletion.html)
