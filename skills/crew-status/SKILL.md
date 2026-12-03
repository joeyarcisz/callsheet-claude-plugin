---
name: crew-status
description: Use when a producer asks who has seen, opened, confirmed or declined a CallSheet call sheet, who still needs the latest revision, whose email bounced or failed, who is waiting on a text, or whether the crew is current for a shoot day.
---

# Who has it, who has seen it, who is confirmed

Tell the producer exactly where the crew stands on the latest version of a
sheet, and what to do about anyone who is not there yet.

## Tools

- `list_call_sheets` gives counts for each sheet: `total`, `delivered`,
  `seenLatest`, `confirmed`, `declined` and `needsUpdate`.
- `get_recipient_status` gives every person on one sheet, with their
  `recipientId`, `name`, `role`, `delivery`, `seenLatest`, `response` and
  `needsUpdate`, plus the sheet's current `revision`.

## What the fields mean

- `delivery`
  - `delivered`: the email arrived.
  - `sent`: the email went out and delivery is not yet confirmed.
  - `failed` or `bounced`: it never arrived. An address that complained or is
    suppressed also reads `failed`.
  - `not_sent`: nothing has gone to this person yet.
  - `link_only`: no email on the sheet, so CallSheet made their crew link but
    emailed nothing. The producer sends that link themselves, usually by text.
- `seenLatest`: they have opened the newest revision that changed something for
  them.
- `response`: `confirmed`, `declined` or `pending`. A confirmation counts only
  for the newest revision that changed their part of the sheet, so a person who
  confirmed revision 2 reads `pending` again after revision 3 moves their call.
- `needsUpdate`: the newest revision that changed something for them has not
  been sent to them.

## Answering

Lead with the headline for the current revision, then only the groups that have
people in them:

> Revision 3: 11 of 14 confirmed, 1 declined, 2 pending.

1. **Declined:** name and role. The producer needs a replacement or a call.
2. **Never received it:** `failed` or `bounced`. A resend to the same address
   will not help. The producer fixes the address in CallSheet first.
3. **Needs the latest revision:** `needsUpdate`. Offer to send it to them, using
   the preview and approval steps in the send-call-sheet skill.
4. **Waiting on a text:** `link_only`. The producer shares their link.
5. **Pending:** sent, but no answer on this revision.
6. **Has not opened the latest:** `seenLatest` is false.

List each person once, in the first group that fits. Use names and roles, never
recipient ids, when talking to the producer. For a
question across several shoot days, use the counts from `list_call_sheets`
instead of reading every sheet.

## What this connector cannot do

It never returns email addresses, phone numbers or private crew links, so it
cannot say which address bounced or text anyone. It cannot edit a recipient.
Those fixes happen in the CallSheet app or at calltimes.app. If CallSheet answers
"CallSheet Pro subscription required", pass that on as written.
