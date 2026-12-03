---
name: shoot-schedule
description: Use when a producer asks what is shooting, what is on the books this week or next, when a shoot day is, what just wrapped, or which CallSheet call sheets need attention before they shoot. Covers shoot dates, general call, revisions, locations and crew status at a glance.
---

# What is shooting

Read the producer's shoot days from CallSheet and lay them out the way a
production office reads a schedule: date, show, general call, and what still
needs doing before the company walks on set.

## Tools

- `list_call_sheets` lists call sheets with each sheet's shoot date, general
  call, status, revision and recipient counts.
- `get_call_sheet` reads one sheet in full, including its locations.

## Reading the schedule

1. Call `list_call_sheets`.
   - `range: "upcoming"` returns shoot days from today on, soonest first.
   - `range: "recent"` returns shoot days before today, most recent first.
   - `range: "all"` returns everything, most recent first.
   - `limit` defaults to 10 and goes up to 25. Raise it when the producer asks
     about a longer stretch.
2. Today starts at midnight UTC. In the evening across the US and Canada,
   today's shoot has already moved into `recent`, so for a question about today,
   check both ranges.
3. Read `shootDate` as a calendar date: its first ten characters, `YYYY-MM-DD`.
   Do not convert it between time zones. That turns Thursday's shoot into
   Wednesday's.
4. `generalCall` is 24-hour `HH:mm`. Say it the way a call sheet prints it:
   `06:30` is 6:30 AM, `14:00` is 2:00 PM.
5. The list carries no locations. For where the company is shooting, call
   `get_call_sheet` for that sheet. Its `locations` put the main location first
   when the sheet names one. It returns `timeZone` only when CallSheet has looked
   up the sun path for the location.

## Laying it out

One line per shoot day, in date order:

> **Thu, Dec 4: Harbor Lights, Day 2.** General call 6:30 AM, revision 3.

Under each day, flag only what needs the producer, from its `recipients` counts:

- `needsUpdate` above zero: that many people have not been sent the latest
  revision.
- `declined` above zero: someone has turned the day down.
- `confirmed` well below `total` the day before the shoot.
- `total` at zero: nobody is on the sheet yet.
- `status` still `draft` a day or two out.

Leave out a day that has nothing to flag beyond its one line. When several days
need attention, end with the one that needs it soonest.

## What this connector cannot do

It never returns crew email addresses, phone numbers, private crew links or
attached files, and it cannot create, edit or delete a call sheet. Edits happen in
the CallSheet app or at calltimes.app. If CallSheet answers "CallSheet Pro
subscription required", pass that on as written.
