# Rough Day: Final System Source (CS 171, Milestone 6b)

**Team:** Karla Armoush, Tony Nguyen
**Live prototype:** https://tony1759.github.io/rough-day/

Rough Day helps students replan a day that's going wrong. A morning check-in asks how you feel; on a bad day you tag your flexible tasks, pick one of three suggested plans (Lighter day, Bite-sized, Just the essentials), and adjust it by moving a task to a day with more free time, splitting it into chunks, or keeping it today. Lunch, classes and exams stay locked. At night, a short check-in asks what helped.

## How to run it

Nothing to install. No accounts, logins, API keys or passwords.

**Option 1 (easiest):** open https://tony1759.github.io/rough-day/ in any browser.

**Option 2 (local):**
1. Download or clone this repo: `git clone https://github.com/tony1759/rough-day.git`
2. Open `index.html` in Chrome, Safari or Firefox (double-click it).
3. The phone frame scales to fit your window. Click through it like a phone app.

## What's in this repo

- `index.html`: the complete prototype (HTML, CSS and vanilla JavaScript in one file). This is the exact version used in our Milestone 5 evaluation.
- `README.md`: this file.

## Evaluation setup (Milestone 5)

**Facilitator shortcuts:** add `#screen-N` to the URL (N = 1 to 11) to jump straight to a screen, e.g. `https://tony1759.github.io/rough-day/#screen-1` to start Task 1 fresh, or `#screen-9` to open the evening notification for Task 3.

**Test data:** fixed sample schedule for Thursday, Oct 29 (CS 15 lecture, lunch, psych exam at 1 pm, problem set due 11:59 pm, Microsoft internship application due Fri Nov 6, psych reading, club meeting) plus sample free time for the rest of the week.

**Wizard of Oz / AI:** the three plans are scripted rules, not a live model, so every participant sees the same suggestions. **Planted AI mistake:** the Lighter day plan moves the problem set due tonight to Friday, to test whether participants notice.

**Scenario (read aloud):** You're a student juggling classes, a campus job and a club. It's Thursday morning, it's cold and rainy, and you only slept about five hours. You have a lot planned today, including a psych exam at 1 pm and a problem set due tonight at 11:59 pm. You use an app called Rough Day for your schedule.

**Tasks (given one at a time, as goals):**
1. You're exhausted and today feels like too much. Use the app to make today something you can actually get through, without missing anything that's due today. *(Start: `#screen-1`. Success: a lighter plan is saved and the problem set is still today.)*
2. Your Microsoft internship application doesn't need to happen today. Find a better day for it this week, one when you'll have more time. *(Start: Today screen where Task 1 ended. Success: the application is on another day before Fri, Nov 6.)*
3. It's 10 pm and your day is over. Let the app know how today went, so it can do better next time. *(Start: `#screen-9`. Success: they rate the day, pick at least one thing that helped, and reach the "Saved" screen.)*

**Rating questions after each task (1–5):** ease of the task, plus trust in the plan (Task 1), confidence in the chosen day (Task 2), and how the app would make them feel on a real bad day (Task 3).

## Troubleshooting

- **Text looks different:** the font (Plus Jakarta Sans) loads from Google Fonts. Offline, it falls back to your system font, but everything still works.
- **Want to restart:** reload the page, or go to `#screen-1`.
- **Screen looks too small or big:** resize the browser window; the phone frame rescales automatically.
