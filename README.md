# TAGE MAGE Trainer

A practice app for the TAGE MAGE, the admission test for French business schools. I built it to prepare for my own
test: six full mock exams, drills by sub-test, an error log and a study plan that runs up to test day. Every question is original.

**[Open the app](https://sbahgatt.github.io/tagemage-trainer/)**, or download this folder and open `index.html`.
It works offline, and your progress stays in your browser.

<img src="docs/screenshot.jpg" alt="The Today page: a countdown to the test date, the next study session with its steps, and cards for drills, mock exams and mistakes to redo" width="100%">

## What's inside

- **Today**: the next study session, a countdown to your test date and how far you are from your target score.
- **Plan**: a study plan up to the test, session by session.
- **Mock exam**: six full tests with real timing and scoring out of 600.
- **Drill**: pick a sub-test and a question type, 5 to 15 questions.
- **Mistakes**: every wrong or skipped question is saved so you can redo it.
- **Progress** and a five-minute **exam briefing** on how the test works.

## How it's built

Plain HTML, CSS and JavaScript, no framework and no build step. A service worker caches it for offline use, and
progress is saved in `localStorage`, so nothing leaves your device.
