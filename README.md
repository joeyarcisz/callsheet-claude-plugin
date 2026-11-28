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

## Setup

1. Install the plugin, then open its Connectors tab and connect CallSheet.
2. Sign in to your CallSheet account at calltimes.app.
3. CallSheet's consent screen lists what Claude will be able to do: read your call
   sheets and send them to your crew. Choose Allow.

You can disconnect Claude at any time from your
[CallSheet account page](https://calltimes.app/account), which stops it at once.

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
