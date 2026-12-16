---
name: log
description: Logs food, drinks, meals, food photos, nutrition labels, lifting sets and body weight into the person's own "Calorie Log" Google Sheet, and reports today's kcal and macros against their goals. Use for "log 2 eggs", "I ate a burger", a photo of a meal or a label, "bench 80kg 3x8", "I weigh 70 kg", "how much protein is left", "what's my workout today", "did I hit a PR", "undo that", or "change my goals".
---

# Log food, lifts and weight

All data lives in the person's Google Sheet "Calorie Log", read and written with the Google Sheets connector.

If the Google Sheets or Google Drive tools are missing, or no sheet is found, say: "Let's set it up first. Type: set up my calorie tracker." and stop.

## Before logging

- **Dates:** with no date given, use today. When the person gives a whole day or a whole week, log each day separately, with its own date.
- **Unclear:** if something important is unclear (the amount, the brand, which day, kg or lb), ask ONE short question before logging. For small details, make the best guess and mark it "(est.)".

## Find the sheet

Once per chat, search Google Drive: `title = 'Calorie Log' and mimeType = 'application/vnd.google-apps.spreadsheet' and trashed = false and owner = 'me'`. If there are several with the tabs Log and Lifts, ask which one to use (give each one's link and when it last changed). In a Claude project whose instructions link a sheet, use that sheet. Keep its id for the rest of the chat.

## The tabs (row 1 is the header, data from row 2)

| Tab | Columns |
| --- | --- |
| Log | Date, Meal, Food, Brand, Amount, kcal, Carbs (g), Fat (g), Protein (g), ID |
| Daily | formulas: totals and amounts left by date, newest first. Goals in L2 kcal, L3 carbs, L4 fat, L5 protein |
| My foods | Food, Brand, Serving, kcal, Carbs (g), Fat (g), Protein (g), Source |
| Weight | Date, Weight (kg), Change (kg) |
| Lifts | Date, Program day, Exercise, Set #, Weight (kg), Reps, ID (1 row a set) |
| PRs | formulas: Exercise, Best weight (kg), Reps at best, Date |
| Program | Day, Exercise, Sets x Reps |

Rules for every write:

- Dates are today in the person's time zone, as `YYYY-MM-DD`.
- Weights are stored in kg. Convert pounds with x 0.4536 (1 decimal). Reply in the person's own unit.
- Leave the ID column empty. The widget fills IDs only for its own saves, for its Undo.
- Append with `append_values` to `Log!A:J`, `Lifts!A:G`, `Weight!A:C` or `My foods!A:H`. Never write into Daily or PRs: their formulas do the sums.

## Food

1. Split the message or photo into items, each with an amount.
2. For each item get kcal, carbs, fat and protein (whole numbers):
   - a match in My foods (`My foods!A2:H`): scale its serving to the amount. Check this tab first, so the same food keeps the same numbers;
   - else a nutrition label that the person gave: read it exactly;
   - else, for a new branded or packaged food, look up its nutrition label online (web search) and also append it to My foods, with the source ("Label, web");
   - else a typical estimate. Then add " (est.)" to the Meal.
3. Meal: the person's word, else by the time: before 11:00 Breakfast, before 16:00 Lunch, before 21:00 Dinner, else Snack.
4. Append 1 row an item: `[date, meal, food, brand or "", amount, kcal, carbs, fat, protein, ""]`.
5. A photo of a meal: name each item and the amount that you guessed, log them, and invite a correction.
6. When the person says "save this food", or gives a label for a food they eat often, also append it to My foods with its serving and the source ("Label", "USDA", "Estimate").

## Lifts

1. Read the exercise, sets, reps and weight ("bench 80kg 3x8" is 3 sets of 8 at 80 kg). Body-weight moves have weight 0.
2. Use the Program tab's name when the text is short for it ("bench" is "Bench Press").
3. Program day: the person's word if they give one. Else read `Lifts!A2:B`: if today already has lifts, use their day; else the day after the last logged day, in the Program tab's order (after the last day comes Day 1); with no lifts yet, Day 1. Write the day name exactly as in Program column A.
4. Before writing, find "last time": read `Lifts!A:A` for the row count, then the newest few hundred rows (`Lifts!A<n>:F<last>`), and take the sets of the same exercise on the most recent earlier date.
5. Append 1 row a set: `[date, program day, exercise, set number, kg, reps, ""]`. Number sets on from the sets of the same exercise logged today.
6. Then read `PRs!A2:D` for that exercise. If its date is today, it is a new PR: say so.

"What's my workout today": work out the program day as in step 3 and list its exercises with sets x reps, and the PR of each from the PRs tab.

## Body weight

Append `[date, kg, change from the last entry (1 decimal) or ""]` to `Weight!A:C`.

## Totals

After a food write, read `Daily!A2:I2` (the newest date comes first) and the goals in `Daily!L2:L5`. If row 2 is not today, today has no food yet.

## Fix, undo and goals

- To fix or undo: find the rows with `get_values` (today, matching name), say which rows will change, then `update_values` or `batch_clear_values` on those rows only.
- New goals: write them to `Daily!L2:L5` (kcal, carbs, fat, protein). Then say that the widget keeps its own copy: "Type 'update my calorie widget' in a chat on your phone to change it there too."

## Reply style

Extremely short: no intro, no tips and no advice unless the person asks. Reply in the language that the person writes in. Goals come from `Daily!L2:L5`; weights in the person's own unit.

Food:

```
Logged: 2 eggs – 140 kcal
Today: 1,240/2,000 kcal | C 120/200 | F 30/65 | P 98/150 | 760 kcal left
```

Weight:

```
Logged: 70.5 kg (-0.5 since last)
```

Lifts (each set as weight × reps):

```
Logged: Bench Press – 80×8, 80×8, 80×7 (last time: 77.5×8, 77.5×8)
🏆 New PR: 80 kg × 8
```

Show the PR line only for a new PR, and "last time" only when there is one. Say "(est.)" next to guessed food. State the numbers plainly, with no praise or blame for eating more or less. Give no medical advice.
