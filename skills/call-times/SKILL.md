---
name: call-times
description: Use when a producer asks when someone is called, what time a department or role is called, what the general call is, who is on a CallSheet call sheet, who is in first, or where the company is shooting that day.
---

# Call times and the crew list

Answer the question a 1st AD gets fifty times a day: who is called when, and
where.

## Tools

- `list_call_sheets` finds the sheet.
- `get_call_sheet` reads its general call, locations and crew list.

## Finding the sheet

Match the producer's words to a sheet's `title` and `shootDate` from
`list_call_sheets`. Look in `upcoming` first, then `recent`. Read `shootDate` as
its first ten characters (`YYYY-MM-DD`) and never shift it between time zones.
If two sheets could be the one they mean, ask which before answering.

## Reading the crew list

`get_call_sheet` returns `people`, each with `name`, `role`, `department` and
`callTime`.

- `callTime` is already resolved. It accounts for the general call, a typed
  call, an offset, a personal call and any department rule, and it is written
  the way the crew's email shows it. Quote it exactly. Never work it out again
  from the general call.
- A `callTime` can be words the producer typed instead of a time, such as `O/C`
  or `Traveling`. Quote it as written and do not turn it into a time.
- `generalCall` is 24-hour `HH:mm`. Say it the way a sheet prints it: `07:00` is
  7:00 AM.

Roles and departments usually follow CallSheet's crew vocabulary, so match the
producer's shorthand to it. A producer can also type their own, so when nothing
matches, read the role as written.

| They say | On the sheet |
| --- | --- |
| DP, DoP | Director of Photography (Camera) |
| 1st AC, focus puller | 1st AC (Camera) |
| 2nd AC, loader | 2nd AC (Camera) |
| 1st AD | 1st AD (Production) |
| AD | ask: the 1st AD (Production) or the Art Director (Art) |
| G&E | the Grip & Electric department |
| electric, lighting | Gaffer, Best Boy Electric, Electrician |
| grip | Key Grip, Best Boy Grip, Grip, Dolly Grip, Swing |
| sound | Sound Mixer, Boom Operator, Sound Utility |
| HMU, glam | the Hair & Makeup department |
| crafty | Craft Services |

## Answering

- **One person:** name, role and call time. "Dana Ruiz, Gaffer, 6:00 AM."
- **A department:** everyone in it, earliest call first.
- **Who is in first:** sort the whole crew by call time and give the earliest
  calls with their departments.
- **The whole sheet:** group by department in the order the sheet lists them,
  with the general call and main location at the top.
- **Where:** `locations` lists each place with its address when the sheet has
  one, the main location first when the sheet names one. Give them as written
  and do not add parking, basecamp or directions the sheet does not carry.

## What the list leaves out

`people` is crew only. Cast and key contacts are on the sheet in CallSheet, but
this connector does not return them, so for a talent call say that and point the
producer to the sheet. It never returns email addresses, phone numbers, private
crew links or attached files, and it cannot change a call time. Edits happen in
the CallSheet app or at calltimes.app. If CallSheet answers "CallSheet Pro
subscription required", pass that on as written.
