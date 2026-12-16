---
name: setup
description: Sets up the Calories and Lifts tracker for a new person - makes a "Calorie Log" Google Sheet in their own Drive with their goals and gym split, then builds the matching Android Home screen widget. Use for "set up my calorie tracker", "set up calories and lifts", "make my calorie widget", "rebuild my calorie widget", or "update my calorie widget" (new goals or a new split).
---

# Set up Calories and Lifts

Give the person 2 things: a Google Sheet called "Calorie Log" in their own Drive, and (on Android) a Home screen widget linked to it. Talk in short, plain sentences. Do the steps in order. All files named below are in this skill's own folder.

If the person only asks for the widget ("make my calorie widget"), or to change it, skip to step 5 and find the sheet as the `log` skill of this plugin does.

## 1. Check the Google connectors

The tracker needs **Google Drive** (to make and find the sheet) and **Google Sheets** (to read and write it). Look for their tools, loaded or deferred (use ToolSearch). If either is missing:

1. Call SearchMcpRegistry with `["google sheets", "google drive"]`.
2. Call SuggestConnectors with the directoryUuid of each one that is missing.
3. Ask the person to connect it with their own Google account, then stop until they say it is done.

## 2. Look for an old sheet

Search Drive: `title = 'Calorie Log' and mimeType = 'application/vnd.google-apps.spreadsheet' and trashed = false`. If one exists and has the tabs Log and Lifts, ask whether to use it (keeps its data) or make a new one. Use the old one only on their yes; then skip step 4 and read its goals (`Daily!L2:L5`) and program (`Program!A2:C`) instead of asking.

## 3. Ask for goals and the split

Ask in 1 round, with AskUserQuestion when it is available (else in plain text):

- Daily kcal goal (a number; default 2,000).
- Protein, carbs and fat goals in grams, like "150 / 200 / 65" (default 150 / 200 / 65).
- Kilograms or pounds for showing weights (the sheet always stores kg).
- Their gym split, day by day: exercises with sets x reps. They can type it or send a photo. If they have none, use the default Push / Pull / Legs in `references/widget/widget.js`.

Take the numbers that they give. If they ask what their goals should be, give general ranges only and suggest a doctor or dietitian for personal targets. Never push a goal lower than they asked for.

## 4. Build the sheet

If the `anthropic-skills:google-workspace` skill is listed, load it first.

1. Google Drive `create_file`: `title` "Calorie Log", `contentMimeType` "application/vnd.google-apps.spreadsheet". Keep its id as SHEET_ID.
2. Google Sheets `get_spreadsheet` with `fields` `["sheets.properties"]`. Note the first tab's `sheetId`. If it is not 0, change `"sheetId": 0` to that id in the requests of the next step.
3. Google Sheets `update_spreadsheet` with SHEET_ID and the whole array in `references/sheet-requests.json` as `requests`, unchanged. It makes the 7 tabs (Log, Daily, My foods, Weight, Lifts, PRs, Program), their headers, the Daily totals and the PR formulas, and date formats.
4. `update_values` on `Daily!L2:L5` with `[[kcal], [carbs], [fat], [protein]]` (in that order: the labels in K2:K5 are kcal, Carbs, Fat, Protein).
5. `update_values` on `Program!A2:C<last row>`: 1 row per exercise, like `["Day 1 – Push", "Bench Press", "3x6-10"]`. Day names are "Day N – Name" with an en dash. Exercise names in Title Case, as gyms name them.
6. Give the person the link: `https://docs.google.com/spreadsheets/d/SHEET_ID/edit`.

If a call fails, read the error, fix only that request and try again once. Then tell the person what is missing.

## 5. Build the widget (Android only)

Only when this chat runs in the Claude Android app (a tool, loaded or deferred, has `alarm_create_v0` in its name) and the `anthropic-skills:android-widget-builder` skill is listed. Otherwise skip this step and say: "To get the Home screen widget, open a new chat in the Claude app on your Android phone and type: make my calorie widget." Widget building needs a Pro, Max or Ultra plan.

On Android:

0. First list the person's artifacts and look for an Android widget titled "Calories and Lifts". If one exists, ask: "You already have a Calories and Lifts widget. Update that one, or make a new one?" Never change an existing widget without their yes. For a new one, set `"name"` in `widget.json` to "Calories and Lifts 2" and do not touch the old artifact. For an update, follow "To change an existing widget" below.
1. Load `anthropic-skills:android-widget-builder` with the Skill tool. Follow it as for a NEW widget made like an existing one (its `texts/make.md` pattern; skip its first point about changing an artifact with the same title, since step 0 settled that), with these changes:
   - Start from the 4 files in `references/widget/`: write `widget.js`, `widget.json`, `look.json` and `replies.json` into the new widget folder with the file tools, copying their text. The look and the code come from these files, not from a new design.
   - In `widget.js` change ONLY the lines between `SETUP BLOCK` and `END OF SETUP BLOCK`:
     - `SHEET` = SHEET_ID.
     - `GOAL` = `{ k: kcal, p: protein, c: carbs, f: fat }`.
     - `SPLIT`: 1 short name a day, in order ("Chest & triceps"). `SHORT`: the same, 10 letters at most ("Chest/tris").
     - `DAYS`: exactly the Day names of the Program tab.
     - `PLAN`: 1 list a day; for each exercise `[name shown in sentence case, sets as a number, reps as text with an en dash like "8–10", [the Program tab's name, then short names people type]]`. A row whose name starts with "Or" is the other choice of the row above.
   - In `replies.json` (made-up answers for the checks only, never published): replace every `PASTE_SHEET_ID_HERE` with SHEET_ID and every `2026-12-16` with today's date (YYYY-MM-DD). Rename the sample lifts to exercises of the person's Day 1, and "Day 1 – Push" to their Day 1 name.
   - Keep `widget.json` as it is (but for the name in step 0). Its connector is Google Sheets with get_values, append_values and batch_clear_values.
   - Follow the widget guide's Connector step and all its checks.
2. When it is published, tell the person to tap "Add to home screen" on the widget card.

To change an existing widget (new goals or split), only after the person's yes: find the artifact "Calories and Lifts" of type Android widget, follow the widget guide's "To change a widget", and change only the SETUP BLOCK.

## 6. Finish

Reply in a few short lines:

- The sheet link (and the widget, if made).
- How to log: in any chat, type or send a photo - "2 eggs", "bench 80 kg 3x8", "I weigh 70.5 kg". In the widget, tap + and type.
- Each Save from the widget shows a check screen from the Claude app first. Scroll down and tap the button to allow it.
