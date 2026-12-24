# TAGE MAGE Trainer

A free practice app for the TAGE MAGE, the admission test for French business schools. I built it to prepare for my
own test. It has 900 original questions, with the questions in French and the explanations in English.

**[Open the app](https://sbahgatt.github.io/tagemage-trainer/)**. There's no account to create. It works offline, and
your progress stays in your browser.

<img src="docs/question.jpg" alt="A practice question in French, answered wrong: the right answer in green, why it is right, and the trap behind each wrong option" width="100%">

## What's inside

- **Mock exams**: six full tests of 90 questions, with real timing and a score out of 600.
- **Drills**: 5 to 15 questions on the sub-test and question type you choose.
- **Mistakes**: every wrong or skipped question is saved so you can redo it.
- **Explanations**: why the answer is right, and the trap behind each wrong option.
- **Study plan**: what to do next, session by session, up to your test date.

<img src="docs/screenshot.jpg" alt="The Today page: a countdown to the test date, the next study session with its steps, and cards for drills, mock exams and mistakes to redo" width="100%">

## How it's built

Plain HTML, CSS and JavaScript, with no framework and no build step to run it. A service worker caches the app for
offline use, and progress is saved in `localStorage`. To run it yourself, download this folder and open `index.html`.

---

Made by [Seif Bahgat](https://github.com/sbahgatt) in Lyon. Not affiliated with the TAGE MAGE or its organisers.
