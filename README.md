# CallSheet: Crew Calls for Claude

Run the production office side of a shoot day from Claude. This plugin connects
Claude to [CallSheet](https://calltimes.app), the call sheet app for film and
video producers on iPhone, iPad, Mac and the web. Ask what is shooting this week,
when the Gaffer is called, who has not confirmed for tomorrow, or whether you are
set for the morning, and have Claude send the latest revision to everyone who
needs it once you have approved every name.

## Ask it the way you would ask your office

- "What's shooting this week?"
- "When is the Gaffer called tomorrow, and where are we?"
- "Who's in first on Harbor Lights, Day 2?"
- "Give me Camera's call times."
- "Who hasn't confirmed for tomorrow?"
- "Did everyone get revision 3? Whose email bounced?"
- "Are we set for tomorrow?"
- "Send the new revision to everyone who needs it."

Claude reads the sheet before it answers, quotes call times exactly as the sheet
resolves them, and never sends without showing you the list first.

## What is inside

### Five skills Claude uses on its own

| Skill | What it handles |
| --- | --- |
| `shoot-schedule` | What is shooting and what just wrapped: shoot dates, general call, revision, main location, and which days still need attention. |
| `call-times` | Who is called when, by person, role or department, who is in first, and where the company is shooting. It knows production shorthand, so "DP", "G&E" and "HMU" find the right people. |
| `crew-status` | Who has the latest revision, who has opened it, who confirmed or declined, whose email bounced, and who is waiting on a text. |
| `send-call-sheet` | Sends or resends a sheet to everyone who needs the update, the whole crew, or named people, through a preview you approve. |
| `night-before-check` | Walks the next shoot day and hands you a punch list: not sent the latest, never received it, waiting on a text, declined, not confirmed, not opened. |

### Three commands

| Command | What it does |
| --- | --- |
| `/callsheet-crew-calls:week [days]` | The coming shoot days, one line each, with general call, main location, revision, confirmations and flags. Seven days unless you give a number. |
| `/callsheet-crew-calls:status [sheet]` | Where the crew stands on one sheet, grouped by what each person still needs. The next shoot day unless you name one. |
| `/callsheet-crew-calls:send-update [sheet]` | Sends the latest revision to everyone who needs it, after you approve the list. The next shoot day unless you name one. |

The commands only read, except `send-update`, which still waits for your yes.

### The CallSheet connector

A remote MCP server at `https://calltimes.app/api/mcp` with five tools: list call
sheets, read a call sheet, read recipient status, preview a send, and send a call
sheet.

## How a send works

A send emails real crew and cannot be taken back, so every send runs the same
way:

1. Claude reads the sheet and notes its current revision.
2. Claude previews the send. The preview emails nobody. It returns the name of
   everyone who will receive the sheet and an approval for that exact list.
3. Claude shows you the sheet, the revision and every name, and waits for your
   yes.
4. Only then does Claude send, using that approval.
5. Claude tells you who it went to, who failed and why, and who was left out.

The approval covers exactly those people, that sheet and that revision, and it
lapses after thirty minutes. If the sheet was edited, the revision moved, or the
list changed since you approved it, the send is refused rather than sent, and
Claude reads the sheet again and asks again. Sends go through the same delivery
checks as pressing Send in the CallSheet app.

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
- **In Claude, without the plugin:** add CallSheet from Claude's connector
  directory, or add a custom connector with the URL
  `https://calltimes.app/api/mcp`.
- **In Claude Code:** run
  `claude mcp add --transport http callsheet https://calltimes.app/api/mcp`, then
  `/mcp` to sign in.

Then:

1. Sign in to your CallSheet account at calltimes.app.
2. CallSheet's consent screen lists what Claude will be able to do: see your call
   sheets, who is on them and who has confirmed, and send and resend them to your
   crew. Choose Allow.

If a connection can only read, Claude still answers every question here but
cannot preview or send, and CallSheet says so: "This connection can only read
call sheets." Disconnect CallSheet and connect it again with sending allowed.
You can disconnect Claude at any time from your
[CallSheet account page](https://calltimes.app/account), which stops it at once.

## What Claude can and cannot see

Claude can read the call sheets your account can open: titles, shoot dates,
general call, locations and addresses, crew names, roles, departments and call
times, and each recipient's delivery and response state. CallSheet never gives
Claude crew email addresses, phone numbers, private crew links, or your PDF and
attached files. Cast and key contacts stay on the sheet and are not returned.
Claude cannot create, edit or delete a call sheet. Edits happen in the CallSheet
app or at calltimes.app.

- Privacy policy: https://calltimes.app/privacy
- Terms: https://calltimes.app/terms
- Support: https://calltimes.app/support

## License

MIT. See [LICENSE](LICENSE).
