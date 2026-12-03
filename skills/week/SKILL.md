---
name: week
description: Lays out the coming shoot days from CallSheet with general call, main location, revision and anything that needs attention before call.
argument-hint: "[days ahead, default 7]"
disable-model-invocation: true
---

# The week ahead

Days to cover: $ARGUMENTS. If that is blank or not a number, cover the next 7
days.

1. Call `list_call_sheets` with `range: "upcoming"` and `limit: 25`. Keep the
   sheets whose `shootDate`, read as its first ten characters, falls inside the
   window. Never shift a shoot date between time zones. Today starts at midnight
   UTC, so in the evening across the US and Canada today's shoot is already in
   `recent`: check that range too and include today if it is there.
2. For each day kept, call `get_call_sheet` for its main location, which
   `locations` puts first when the sheet names one.
3. Lay it out one day per line, in date order:

   > **Thu, Dec 4: Harbor Lights, Day 2.** 6:30 AM general call at Pier 39,
   > revision 3, 11 of 14 confirmed.

   `generalCall` is 24-hour `HH:mm`, so `06:30` is 6:30 AM.
4. Under any day that needs it, flag: people not yet sent the latest revision
   (`needsUpdate`), anyone who declined, a sheet with nobody on it, or a sheet
   still at `draft`.
5. End with the one thing that needs the producer soonest. If nothing shoots in
   the window, say so and give the next shoot day after it.

Read only. Do not send anything. If the producer then asks to send, follow the
send-call-sheet skill: preview, name every person, wait for their yes.
