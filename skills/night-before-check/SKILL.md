---
name: night-before-check
description: Use when a producer asks whether they are set for tomorrow, wants a night-before or day-before check, asks if the crew is locked for the next shoot day, or wants to know what is still open before call on a CallSheet shoot.
---

# The night-before check

The night before a shoot day, a good production office walks the sheet one last
time: is the latest version out, has everyone got it, who is confirmed, and who
still needs a call. Do that walk and hand the producer a punch list.

## Tools

- `list_call_sheets` finds the shoot day.
- `get_call_sheet` reads general call, locations and the crew list.
- `get_recipient_status` reads where every person stands.

## The walk

1. **Find the day.** Call `list_call_sheets` with `range: "upcoming"` and
   `limit: 5`. Match on the date, not the position. Today starts at midnight
   UTC, so in the morning the first upcoming sheet can be today's, not
   tomorrow's. Read `shootDate` as its first ten characters and never shift it
   between time zones. If more than one sheet shoots that day, check each.
2. **Read the sheet.** Call `get_call_sheet`. Note the general call (24-hour
   `HH:mm`, so `06:30` is 6:30 AM) and the main location, which `locations` puts
   first when the sheet names one.
3. **Read the crew.** Call `get_recipient_status`.

## The punch list

Most urgent first, and only the lines that have someone on them:

1. **Not sent the latest:** people with `needsUpdate`. Offer to send.
2. **Never received it:** `delivery` of `failed` or `bounced`. The address needs
   fixing in CallSheet before any resend can reach them.
3. **Waiting on a text:** `link_only`. The producer sends their link.
4. **Declined:** they need replacing or a call tonight.
5. **Not confirmed:** `response` still `pending`.
6. **Has not opened the latest:** `seenLatest` false.

List each person once, in the first line that fits, by name and role. Open with
one line for the day: show title, date, general call, main location, revision,
and how many of the crew are confirmed. If nothing is open, say the day is locked.

## Sending from here

If people need the latest revision, offer to send it. Never send on your own. Run
the steps in the send-call-sheet skill: read the revision, `preview_send` with
`"needs_update"`, name every person it returns, wait for the producer's yes, then
`send_call_sheet` with the preview's `confirmationToken`.

## What this connector cannot do

It never returns email addresses, phone numbers or private crew links, and it
cannot edit the sheet. Cast and key contacts are not in its crew list. Fixes
happen in the CallSheet app or at calltimes.app. If CallSheet answers "CallSheet
Pro subscription required", pass that on as written.
