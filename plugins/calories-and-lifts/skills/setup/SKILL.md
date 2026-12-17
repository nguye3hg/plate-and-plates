---
name: setup
description: Sets up the Calories and Lifts tracker for a new person - makes a "Calorie Log" Google Sheet in their own Drive with their goals and gym split, then builds the matching Android or iPhone Home screen widget. Use for "set up my calorie tracker", "set up calories and lifts", "make my calorie widget", "rebuild my calorie widget", or "update my calorie widget" (new goals or a new split).
---

# Set up Calories and Lifts

Give the person 2 things: a Google Sheet called "Calorie Log" in their own Drive, and (on Android or iPhone) a Home screen widget linked to it. Talk in short, plain sentences. Do the steps in order. All files named below are in this skill's own folder.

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

## 5. Build the widget (Android or iPhone)

Pick the phone first:

- **Android**: this chat runs in the Claude Android app (a tool, loaded or deferred, has `alarm_create_v0` in its name) and the `anthropic-skills:android-widget-builder` skill is listed. Follow "On Android" below.
- **iPhone or iPad**: no tool has `alarm_create_v0` in its name, the `anthropic-skills:iphone-widget-builder` skill is listed, and the chat runs in the Claude iPhone or iPad app (a tool has `claude-device__reminder_create` or `device_marker` in its name) or the person says they use an iPhone or iPad. Follow "On iPhone" below.
- Otherwise skip this step and say: "To get the Home screen widget, open a new chat in the Claude app on your Android phone or iPhone and type: make my calorie widget." Widget building needs a Pro, Max or Ultra plan.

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
     - The code is close to the widget's 64 KB limit. Give each row 3 names at most, leave out a name that is the start of another name in the same row ("Bench" beside "Bench Press"), and add no comments. If the check says that the code is over 64 KB, shorten `PLAN` first.
   - In `replies.json` (made-up answers for the checks only, never published): replace every `PASTE_SHEET_ID_HERE` with SHEET_ID and every `2026-12-16` with today's date (YYYY-MM-DD). Rename the sample lifts to exercises of the person's Day 1, and "Day 1 – Push" to their Day 1 name.
   - Keep `widget.json` as it is (but for the name in step 0). Its connector is Google Sheets with get_values, append_values and batch_clear_values.
   - Follow the widget guide's Connector step and all its checks.
2. When it is published, tell the person to tap "Add to home screen" on the widget card.

To change an existing widget (new goals or split), only after the person's yes: find the artifact "Calories and Lifts" of type Android widget, follow the widget guide's "To change a widget", and change only the SETUP BLOCK.

On iPhone:

0. First list the person's artifacts and look for an iPhone widget titled "Calories and Lifts" (its files have `widget.js` and `widget.json`, and its type is not the Android widget). If one exists, ask: "You already have a Calories and Lifts iPhone widget. Update that one, or make a new one?" Never change an existing widget without their yes, and never change an Android widget from here. For a new one while another artifact already has the title "Calories and Lifts", set `"name"` in `widget.json` to "Calories and Lifts iPhone".
1. Load `anthropic-skills:iphone-widget-builder` with the Skill tool. Follow it as for a NEW widget, with these changes:
   - Start from the 4 files in `references/widget-ios/`: write `widget.js`, `widget.json`, `look.json` and `replies.json` into the new widget folder with the file tools, copying their text. The look and the code come from these files, not from a new design: run the guide's `--look` step on the copied `look.json` as it says, but keep the template's look ("Fill to goal") whatever idea it picks, and keep `look` in `widget.json`.
   - In `widget.js` change ONLY the lines between `SETUP BLOCK` and `END OF SETUP BLOCK`, as on Android: `SHEET`, `GOAL`, `SPLIT`, `SHORT`, `DAYS` and `PLAN`. `SHORT` and a PLAN row's optional 5th item (a short name, 14 letters at most, e.g. "Lunge" for "Lunge / sissy / split squat") are shown where the full name does not fit; give the 5th item to every exercise name over about 20 letters. Names without one are shortened to their first whole words, never cut.
   - In `replies.json` (made-up answers for the checks only, never published): replace every `PASTE_SHEET_ID_HERE` with SHEET_ID, every `2026-12-16` with today's date (YYYY-MM-DD), and every `46372` with today's sheet day number (days since 1899-12-30; 46372 is 2026-12-16). Rename the sample lifts to exercises of the person's Day 1, and "Day 1 – Push" to their Day 1 name.
   - Keep `widget.json` as it is (but for the name in step 0). Its connector is Google Sheets with get_values, append_values and batch_clear_values. Add no Control Center control.
   - Follow the widget guide's Connector step (its 1 question, unless the person already said yes to reading their sheet for this widget), all its checks, and its publish steps. The artifact stays private.
2. Tell the person what the guide's step 7 says (how to add it to the Home Screen and the Lock Screen), and that an iPhone widget has no text box: new foods and lifts are logged in any Claude chat with the `log` skill, and the widget logs again a food or set from today with one tap.

To change an existing iPhone widget (new goals or split), only after the person's yes: find that artifact, follow the iPhone widget guide's "To change a widget", and change only the SETUP BLOCK.

## 6. Finish

Reply in a few short lines:

- The sheet link (and the widget, if made).
- How to log: in any chat, type or send a photo - "2 eggs", "bench 80 kg 3x8", "I weigh 70.5 kg". In the Android widget, tap + and type. The iPhone widget has no typing: it logs again a food or set from today.
- Android widget: tap a food in its details to delete it; tap an exercise to log the same or a heavier set, type a set for it, or delete its last set. The kg | lb switch is at the end of the Plates tab. Type "same as yesterday" (in any words) to copy yesterday's foods or one meal: tap a food there to fix its amount or its x to remove it, then Save (3 foods a tap). Tap a day of the plan to make it today's workout.
- Each Save from the Android widget shows a check screen from the Claude app first. Scroll down and tap the button to allow it. On iPhone a Save can ask for a second tap ("Tap again").

For iPhone users only, add these short tips (a few lines, no more):

1. **Photos:** put "Analyze Photo with Claude" on the Action button, the Lock Screen or Control Center (Settings > Action Button > Controls).
2. **Fast typing** (not tested yet): make a "Log food" Shortcut: Ask for Input, then Ask Claude with "Log this in my Calorie Log: " + Provided Input. Choose it in Settings > Action Button > Shortcut. On an iPhone without an Action button, use Back Tap (Settings > Accessibility > Touch > Back Tap).

Shortcut link: none yet. When this line holds an iCloud link (https://www.icloud.com/shortcuts/...), give that link in tip 2 instead of the steps.
