---
name: status
description: Shows where the crew stands on one CallSheet call sheet, who has it, who has opened it, who confirmed or declined, and who still needs the latest revision.
argument-hint: "[call sheet title or shoot date]"
disable-model-invocation: true
---

# Crew status

Sheet: $ARGUMENTS. If that is blank, use the next shoot day.

1. Find the sheet with `list_call_sheets`, `upcoming` first, then `recent`. Match
   on `title` and on `shootDate` read as its first ten characters. If more than
   one sheet fits, ask which.
2. Call `get_recipient_status`.
3. Open with one line: title, shoot date, revision, and how many of the total are
   confirmed, declined and pending.
4. Then only the groups that have someone in them, each person once, by name and
   role, in this order:
   - **Declined.**
   - **Never received it** (`failed` or `bounced`): the address needs fixing in
     CallSheet before a resend can reach them.
   - **Needs the latest revision** (`needsUpdate`).
   - **Waiting on a text** (`link_only`): the producer sends their link.
   - **Pending:** no answer on this revision. A confirmation counts only for the
     newest revision that changed that person's part of the sheet.
   - **Has not opened the latest** (`seenLatest` false).

Read only. Do not send anything. If people need the update, offer
`/callsheet-crew-calls:send-update` for this sheet.
