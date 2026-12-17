# Plate and Plates 🍽️🏋️

A Claude plugin for food on your plate and plates on the bar: **Calories and Lifts**.

**After adding the plugin, open a new chat on your Android phone and type: set up my calorie tracker**

Log food, gym sets and body weight by chatting with Claude, or by sending a photo. Everything goes into your own Google Sheet, "Calorie Log". On Android you also get a Home screen widget that shows the kcal left, your protein, carbs and fat, what you ate, and today's workout.

## The widget

- **Plate** (peach): what you ate today, with the kcal left and your macros.
- **Plates** (mint): today's workout from your split, the sets you did, and your PRs.
- **Weekly summary**: the last 7 days: kcal and protein each day, the days on target, your workouts, this week's PRs, and a 2-sentence summary from Claude.
- **Tap a row** (Android): tap a food to delete it. Tap an exercise to log the same set again, log a heavier one (+2.5 kg or +5 lb), type a set for it, or delete its last set of today. To change an entry, delete it and add it again with **+**.
- **kg | lb switch** (Android, in the Plates tab): shows weights in kg or lb, and sets the unit for numbers you type without one.
- **Same as yesterday** (Android): tap **+** and type "same as yesterday", or say it any other way ("copy yesterday's lunch"). The widget shows yesterday's foods, or one meal. Tap a food to fix its amount ("150 g", "half"), or its **x** to remove it, then tap **Save** (up to 3 foods a tap).
- **Switch the workout day** (Android): tap any day of your plan to make it today's workout.

## What you need

- A Claude Pro plan or higher (widgets need Pro, Max or Ultra)
- A Google account
- For the widget: an Android phone (Android 12 or newer) with the newest Claude app

## Setup (about 3 minutes of your time)

1. Add this plugin: in Claude, go to **Customize > Plugins > Add > Add marketplace** and type `nguye3hg/plate-and-plates`. Then add **calories-and-lifts**.
2. Connect **Google Drive** and **Google Sheets** with your own Google account (Customize > Connectors). Claude can also show you Connect buttons in step 3.
3. On your Android phone, open a new chat and type: **set up my calorie tracker**
4. Answer Claude's questions (goals, kg or lb, your gym split). Claude makes your sheet and your widget.
5. Tap **Add to home screen** on the widget card.

## iPhone

On an iPhone or iPad (iOS 26.4 or later, newest Claude app), open a new chat in the Claude app and type **set up my calorie tracker** (or **make my calorie widget** if you already have the sheet). Claude builds the iPhone version of the widget, with the same look and the same Plate, Plates and Weekly summary.

- **No typing in the widget.** iOS widgets have no text box, so the iPhone widget can't take new foods. Log new foods in any Claude chat: the **log** skill writes them to your sheet.
- **Photos:** use Claude's own widget (its camera button) or the **Analyze Photo with Claude** control. You can put that control on the Action button, the Lock Screen or Control Center.
- **One tap:** the widget can log again a food or a set from today with one tap, and Undo removes what it saved. It also has Lock Screen versions (kcal left).
- **Fast logging with the Action button (not tested yet):** make a "Log food" Shortcut in the Shortcuts app: Ask for Input with the prompt "What did you eat or lift?", then Claude's **Ask Claude** with "Log this in my Calorie Log: " + Provided Input. Choose it in Settings > Action Button > Shortcut. On iPhones without an Action button, use Back Tap (Settings > Accessibility > Touch > Back Tap). This only works if "Ask Claude" from Shortcuts can use the Google Sheets connector and the **log** skill.

The iPhone widget passed all checks but hasn't been tested on a real iPhone yet.

## Daily use

In any chat, type or send a photo:

- `2 eggs and toast`
- a photo of your plate or a nutrition label
- `bench 80kg 3x8`
- `I weigh 70.5 kg`
- `what's my workout today?`

Or tap **+** on the widget and type. Each Save from the widget shows a check screen from the Claude app first: scroll down and tap the button to allow it.

## Skills in this plugin

- **setup**: makes the Google Sheet and the Android widget, and changes the widget later (new goals or split).
- **log**: logs food, lifts and weight, and tells you what is left for the day.

## Privacy

Your data stays in your own Google Drive. This plugin holds no data and no keys.
