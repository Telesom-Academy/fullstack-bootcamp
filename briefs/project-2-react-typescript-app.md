# Project 2: Multi-page React app in TypeScript

| | |
| --- | --- |
| **Section** | 2: Frontend (weeks 7–10) |
| **Kickoff** | Week 10, Session 2 |
| **Demo** | Week 10, Session 3 (5 minutes) |
| **Work** | Solo |
| **Stack** | React, TypeScript, React Router, Tailwind CSS. Start from [react-ts-starter](https://github.com/Telesom-Academy/react-ts-starter). |
| **AI mode** | Pair: ask for hints, debugging help and review after your own first attempt. Keep an AI log. |

## What this project is for

You can now build React components, manage state, fetch data and write TypeScript. This project puts it all together in an app with several pages that loads real data from a public API.

## Choose one brief

### A. Recipe finder: "Cunto"

**Client:** a cooking channel that wants a site where viewers find recipes by name or ingredient.
**API:** [TheMealDB](https://www.themealdb.com/api.php) (free, no key)

- Search recipes by name, and browse by category
- A recipe page with the photo, ingredients and steps
- Save favourite recipes; a Favourites page lists them

### B. News reader: "Wargeys"

**Client:** a student union that wants one place to read tech news.
**API:** [Hacker News API](https://github.com/HackerNews/API) (free, no key)

- A list of top stories, with the title, score and number of comments
- A story page with the link and the first comments
- Save stories to read later

### C. Book finder: "Buug"

**Client:** the Hargeisa Community Library, which wants readers to find books and plan what to read next.
**API:** [Open Library](https://openlibrary.org/developers/api) (free, no key)

- Search books by title or author
- A book page with the cover, author, first published year and subjects
- Save books to a reading list

You may use another free public API. Check at kickoff that it works from the browser (no CORS errors) and needs no paid key.

## Requirements

- [ ] Written in TypeScript, with no `any`; `npm run build` passes with no type errors
- [ ] Types for every API response you use, in `src/types.ts`
- [ ] At least 3 routes, including one dynamic route (for example `/recipes/:id`)
- [ ] A loading state and an error state for every request
- [ ] At least one form (search, filter or add), as a controlled input
- [ ] Responsive styling with Tailwind: works at 375 px and 1280 px wide
- [ ] Saved items (favourites, read later, reading list) kept in `localStorage`
- [ ] A 404 page for unknown URLs
- [ ] Deployed to Vercel
- [ ] A README with a screenshot and an AI log: what you asked AI, what you kept and what you changed

## Stretch goals

- Search results that update the URL (`?q=pasta`), so a search can be shared
- Pagination or "Load more"
- A typed Context for the saved items

## What to hand in

1. Your repo link, with the code on `main`
2. Your live Vercel link, at the top of the README
3. A README with: what it does, a screenshot, the API you used, how to run it, and your AI log

## The demo (5 minutes)

1. **The problem** (30 seconds): who it's for and which API you used
2. **Live demo** (3 minutes): search, open a detail page, save an item, show the error state (turn off Wi-Fi or use a bad URL)
3. **The code** (1 minute): one type you wrote and how it caught a bug, or your data-fetching code
4. **AI log** (30 seconds): one thing you asked Claude, and what you changed in its answer

## Check before you demo

- [ ] `npm run build` passes, and I searched the code for `any`
- [ ] I opened a detail page directly from its URL, and refreshed it
- [ ] I checked the loading and error states
- [ ] The live site works on my phone
- [ ] I can explain every line of my code

## Resources

- [react.dev: Using TypeScript](https://react.dev/learn/typescript)
- [React TypeScript cheatsheet](https://react-typescript-cheatsheet.netlify.app/)
- [React Router docs](https://reactrouter.com/)
- [Vercel: Deploying a Vite app](https://vercel.com/docs/frameworks/frontend/vite)
