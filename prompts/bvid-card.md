Do card {{CARD}} from plans/bvid.md, and nothing else.

1. In the plan, read: Design, Contract, the "Worker cards" rules, and card {{CARD}}. Then read core/types.blood and your stub file. Then read .ref/blood-tui/SKILL.md and .ref/blood-tui/references/traps.md.
2. Edit only the card's file and its sibling _tests.blood. The signatures are fixed. If one cannot work, stop and report why.
3. Blood is newer than your training. Do not guess syntax or APIs. Look them up with `blood guide TOPIC`, `blood map --sig 'NAME.*'`, or grep in .ref/blood/pkg. Open only the parts you need.
4. Write the card's tests first, with every value the card names. Add the edge cases: zero, empty, missing, negative, odd, and broken input. Run them and confirm they fail because the stub is empty. Then write the least code that passes. Run `blood check` after each function.
5. Run the card's done-check. Never weaken or delete a test to pass. After three failed attempts at one step, stop and report.
6. Commit only your files, with the card's commit subject. Do not push, fetch, rebase or merge. This overrides any general instruction to push.

Safety: tests write only in TempDir. Never open, name or copy the user's real videos. Never open a window, start mpv, or restart anything on the desktop. Install nothing.

Report: status, files changed, each command with its exit code, the PASS line, and risks.
