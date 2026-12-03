---
name: send-update
description: Sends the latest revision of a CallSheet call sheet to everyone who needs it, after showing every name and waiting for the producer's yes.
argument-hint: "[call sheet title or shoot date]"
disable-model-invocation: true
---

# Send the update

Sheet: $ARGUMENTS. If that is blank, use the next shoot day.

A send emails real crew and cannot be taken back. Follow these steps in order and
do not skip one.

1. **Find the sheet** with `list_call_sheets`, `upcoming` first, then `recent`.
   Match on `title` and on `shootDate` read as its first ten characters. If more
   than one sheet fits, ask which.
2. **Read it.** Call `get_recipient_status` and note the `revision`.
3. **Preview.** Call `preview_send` with `callSheetId`, `expectedRevision` set to
   that revision, and `audience: "needs_update"`. It sends nothing.
4. **Ask.** Give the sheet, its shoot date and revision, and name every person
   the preview returned, with their roles from step 2 where the sheet has them.
   Say how many active people it leaves
   out because they already have this revision. Then stop and wait for a clear
   yes. Do not send in this reply.
5. **Send.** After the yes, call `send_call_sheet` with the same `callSheetId`,
   `expectedRevision` and audience, and the preview's `confirmationToken`.
6. **Report** who it was sent to, who failed and why, and how many were skipped.

If the preview answers "Everyone already has the latest version. Nothing to
send." and its `skipped` is above zero, the crew is current: say so, and offer to
resend to everyone with `audience: "all"` through the same preview and yes. If
`skipped` is 0, nobody is on the sheet yet. Crew are added in the CallSheet app
or at calltimes.app.

If CallSheet answers that the sheet changed, that the revision moved, or that the
send has no valid approval, read the sheet again, preview again and ask again.
The approval lasts thirty minutes and covers only the people the producer saw. If
it answers "This connection can only read call sheets.", the producer disconnects
CallSheet and connects it again with sending allowed. Pass any other refusal on
as written.

People marked `link_only` get no email from a send. Remind the producer to text
them their link.
