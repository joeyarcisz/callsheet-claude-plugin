# CallSheet: Crew Calls for Claude

Ask Claude about your call sheets and keep your crew current. This plugin connects
Claude to [CallSheet](https://calltimes.app), the call sheet app for film and video
producers, so you can ask what is shooting this week, who has not confirmed for
tomorrow, or when a department is called, and have Claude send the latest revision
to everyone who needs it after you approve the list.

## What it includes

- **The CallSheet connector**, a remote MCP server at `https://calltimes.app/api/mcp`
  with four tools: list call sheets, read a call sheet, read recipient status, and
  send a call sheet.
- **The `crew-calls` skill**, which tells Claude how to answer common production
  questions and to read the sheet and confirm every recipient with you before it
  sends anything.

## What you need

- A CallSheet account, from the CallSheet app or at calltimes.app.
- CallSheet Pro to read a call sheet's details and crew status, and to send it.
  Without Pro, Claude can still list your call sheets, and the one free send every
  account gets works here too: until you use it, Claude can read any of your
  sheets, and once it is used, Claude can read and send only that sheet. Anything
  else answers "CallSheet Pro subscription required".

## Setup

Connect CallSheet in one of these ways:

- **With this plugin:** install it, then open its Connectors tab and connect
  CallSheet.
- **In Claude, without the plugin:** add a custom connector with the URL
  `https://calltimes.app/api/mcp`, or add CallSheet from Claude's connector
  directory once it is listed there.
- **In Claude Code:** run
  `claude mcp add --transport http callsheet https://calltimes.app/api/mcp`, then
  `/mcp` to sign in.

Then:

1. Sign in to your CallSheet account at calltimes.app.
2. CallSheet's consent screen lists what Claude will be able to do: read your call
   sheets and send them to your crew. Choose Allow.

You can disconnect Claude at any time from your
[CallSheet account page](https://calltimes.app/account), which stops it at once.

## Sending

A send emails real crew and cannot be taken back. Claude is asked to read the
sheet and name everyone who will receive it before it sends, and every send
carries the revision Claude read, so a sheet someone changed in the meantime is
refused rather than sent stale. Sends go through the same delivery checks as
pressing Send in the CallSheet app.

## What Claude can and cannot see

Claude can read the call sheets your account can open: titles, shoot dates, general
call, locations, crew names, roles, departments and call times, and each
recipient's delivery and response state. CallSheet never gives Claude crew email
addresses, phone numbers, private recipient links, or your PDF and attached files,
and Claude cannot edit a call sheet.

- Privacy policy: https://calltimes.app/privacy
- Terms: https://calltimes.app/terms
- Support: https://calltimes.app/support

## License

MIT. See [LICENSE](LICENSE).
