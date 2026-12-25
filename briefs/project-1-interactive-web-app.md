# Project 1: Interactive web app

| | |
| --- | --- |
| **Section** | 1: Foundations (weeks 1–6) |
| **Kickoff** | Week 6, Session 2 |
| **Demo** | Week 6, Session 3 (5 minutes) |
| **Work** | Solo |
| **Stack** | HTML, CSS, JavaScript and the DOM. No frameworks or libraries. |
| **AI mode** | Tutor: ask Claude to explain concepts, errors and your own code. Don't submit code written by AI. |

## What this project is for

You've spent six weeks learning HTML, CSS and JavaScript one topic at a time. This is the first time you plan and build a whole app on your own, from an empty folder to a live link.

## Choose one brief

### A. Quiz app: "Imtixaan"

**Client:** a secondary school teacher who wants students to practise for exams on their phones.

- A start screen, then one question at a time with 4 answers
- Show right or wrong straight away, with the correct answer
- A score at the end, and a "Play again" button
- Save the best score, so it's still there after a refresh

### B. Habit tracker: "Maalin"

**Client:** a gym coach whose members want to build daily habits (water, sleep, steps, reading).

- Add a habit with a name; delete a habit
- Tick a habit as done for today
- Show each habit's current streak (days in a row)
- All habits and ticks are still there after a refresh

### C. Budget tracker: "Kharash"

**Client:** a university student who wants to know where their money goes each month.

- Add income and expenses with an amount, a description and a category
- Show the balance, total income and total expenses
- Filter the list by category, and delete an entry
- Everything is still there after a refresh

You may suggest your own idea instead. Get it approved at kickoff, and make sure it meets every requirement below.

## Requirements

- [ ] Semantic HTML: `header`, `main`, `section`, `button`, `label` and so on, not only `div`
- [ ] Responsive: works at 375 px wide (phone) and at 1280 px wide (laptop)
- [ ] Accessible basics: every input has a label, images have alt text, it works with the keyboard
- [ ] At least 3 interactive features that change the page with JavaScript (the brief's bullets count)
- [ ] Data saved in `localStorage` and loaded again when the page opens
- [ ] No errors in the browser console
- [ ] A clean commit history: small commits with messages that say what changed
- [ ] A README with screenshots ([template](../templates/PROJECT_README_TEMPLATE.md))
- [ ] Deployed to GitHub Pages

## Stretch goals (only after every requirement is done)

- Dark mode that remembers your choice
- An empty state ("No habits yet. Add your first one.")
- Simple animations with CSS transitions

## What to hand in

1. Your repo link, with the code on `main`
2. Your live GitHub Pages link, at the top of the README
3. A README with: what it does, a screenshot, how to run it, and what you'd add next

## The demo (5 minutes)

1. **The problem** (30 seconds): who it's for and what they need
2. **Live demo** (3 minutes): show each feature, then refresh to show the data is saved
3. **The code** (1 minute): one piece of JavaScript you're proud of, and how it works
4. **Next time** (30 seconds): one thing you'd do differently

## Check before you demo

- [ ] I opened the live link on my phone, and it works
- [ ] I refreshed the page, and my data was still there
- [ ] I tabbed through the page with the keyboard
- [ ] The console has no errors
- [ ] I can explain every line of my code

## Resources

- [MDN: localStorage](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage)
- [javascript.info: Browser document](https://javascript.info/document)
- [GitHub Pages: Quickstart](https://docs.github.com/en/pages/quickstart)
- Week 6 exercises: [todo-dom](https://github.com/Telesom-Academy/todo-dom), [tip-calculator-dom](https://github.com/Telesom-Academy/tip-calculator-dom)
