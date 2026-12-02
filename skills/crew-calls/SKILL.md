---
name: crew-calls
description: Use when a film or video producer asks about their CallSheet call sheets, such as upcoming shoot days, general call and crew call times, locations, who is on a sheet, who has seen or confirmed the latest version, or when they want a call sheet sent or resent to their crew.
---

# Crew calls with CallSheet

CallSheet holds a producer's call sheets: the shoot day, locations, who is called
when, and whether each crew member has received, seen and confirmed the latest
version. The CallSheet connector gives you five tools:

| Tool | What it does |
| --- | --- |
| `list_call_sheets` | Lists call sheets (`range`: `upcoming`, `recent` or `all`; `limit` up to 25) with delivery and response counts for each |
| `get_call_sheet` | Reads one sheet's shoot date, general call, locations and crew list with roles, departments and call times |
| `get_recipient_status` | Reads, for one sheet, each recipient's delivery state, whether they have seen the latest revision, and whether they confirmed or declined |
| `preview_send` | Sends nothing. Returns the names a send would reach and a `confirmationToken` for that exact list |
| `send_call_sheet` | Sends or resends a sheet to everyone who needs the update, everyone active, or a list of recipient ids, and only with the `confirmationToken` from `preview_send` |

The connector never returns crew email addresses, phone numbers, private
recipient links or attached files. It cannot edit a call sheet. Edits happen in
the CallSheet app or at calltimes.app.

## Answering questions

- **What is shooting this week?** Call `list_call_sheets` with `range: "upcoming"`.
  Give the title, shoot date and general call for each, and point out any sheet
  where `needsUpdate` or `declined` is above zero.
- **Who has not confirmed?** Find the sheet with `list_call_sheets`, then call
  `get_recipient_status`. Group people by `response` (`pending`, `declined`).
  List anyone whose `delivery` is `failed` or `bounced` separately: they never
  received it, so a resend to the same address will not help and the producer
  needs to check the address in CallSheet.
- **When is someone called, or where is the set?** Call `get_call_sheet` and read
  the crew list and locations. Quote call times exactly as returned.
- A `delivery` of `link_only` means the person has no email on the sheet, so
  CallSheet made their link but did not email it. The producer shares that link
  themselves, for example by text.

## Sending

A send emails real crew and cannot be taken back, so:

1. Read first. Call `get_recipient_status` for the sheet and note its `revision`.
2. Call `preview_send` with `expectedRevision` set to that revision and the
   audience the producer chose: `"needs_update"`, `"all"`, or
   `{ "recipientIds": [...] }`. It sends nothing.
3. Tell the producer which sheet and revision you will send and name every person
   `preview_send` returned. Wait for a clear yes.
4. Only then call `send_call_sheet` with the same `callSheetId`,
   `expectedRevision` and audience, and the `confirmationToken` from step 2.
5. Report who it was sent to, who failed and why, and how many were skipped.

The token covers exactly the people the producer saw, and it lapses after thirty
minutes. If the send answers that it has no valid approval, the list of people or
the sheet changed, or the approval expired: preview again and ask again.

If the send is refused because the sheet changed, someone edited it after you
read it. Read it again, tell the producer what changed, and ask again before
sending. If CallSheet answers that this connection can only read call sheets, the
producer connected without allowing sending; they can disconnect CallSheet and
connect it again with sending allowed. If CallSheet answers that a Pro
subscription is required, pass that on as written.
