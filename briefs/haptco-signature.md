# Brief: sign a move-in inspection with a finger

Read AGENT_BRIEF.md first: its tools, rules and final report files all apply.
Only the mission changes. You do not explore the whole site: you check that the
signature pad of the free move-in inspection checklist works on YOUR phone with a
finger, and that the signatures hold. Keep your persona's phone (language, theme,
contrast). Budget: about 50 actions.

## Never
- Never create an account or sign in. Do not tap "Start free", "Sign up", "Sign up
  with Google", "Log in", or anything that leads to /login. If one opens by
  accident, go back and note it.
- Do not tap "Yes, check my photos" and do not add photos.
- Never type a real name, e-mail, phone number or address. Use only the values below.

## Steps (screenshot after every action, as always)
1. The checklist is open. Pick the move-in walk-through, type the address
   `1 Test Street` and start the walk-through.
2. Move through the rooms to the last screen, the one with "Names on the report"
   and "Sign on this phone". Rating rooms is optional: you may leave them unrated.
3. Under "Names on the report", type `Test Landlord` for the landlord or manager
   and `Test Tenant` for the tenant. Type the names BEFORE signing: the page says
   a change afterwards takes the signatures off.
4. Tap "Sign" next to the landlord or manager. A signature pad opens.
   - Draw a signature with 2 or 3 swipes INSIDE the pad (short, sideways and
     diagonal, e.g. `bash scripts/web/gesture.sh swipe X1 Y1 X2 Y2`).
   - Check: does a line appear where the finger went? Does the page or the sheet
     scroll, zoom or move while you draw (it should not)?
   - Tap "Clear": the pad should empty. Draw again, then tap "Done".
   - The row should now say "Signed" with today's date and a time.
5. Do the same for the tenant (no Clear needed), then tap "Done".
6. Reload the page (`bash scripts/web/gesture.sh reload`) and go back to the last
   screen if needed: both rows should still say "Signed".
7. Change one letter of the tenant's name: both signatures should go away (this is
   by design; report it only if the page did NOT say so before).
8. Sign the tenant once more, then tap "Download PDF". A download may show nothing
   on screen; that alone is not a bug. Report an error message if one appears.

## What to report
Anything in the way of the steps: the pad not drawing, the line offset from where
the finger was, the page scrolling or zooming while drawing, "Done" not working,
a signature lost after the reload, buttons hidden under bars or the keyboard,
cut text, sideways scrolling. In `findings.json`, next to `issues`, add
`"signed": "yes"` (both signatures drawn and kept after the reload), `"no"` or
`"unclear"`, with `"evidence"` (screenshot numbers) and a one or two line `"note"`.
Start `report.md` with the same answer: `Signed: yes`, `no` or `unclear`.
