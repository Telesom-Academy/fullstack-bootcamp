# [TICKET-W8] Iftiin Solar landing page, in React

**Client:** Iftiin Solar, a startup that sells solar lamps on monthly payment plans
**Week:** 8 · **Time box:** until the start of week 9, Session 1

## Context

In week 3 you built Iftiin Solar's landing page in HTML and CSS ([TICKET-W3](https://github.com/Telesom-Academy/landing-page-challenge)). Since then the marketing team keeps changing the plans and features. Every change means editing repeated HTML in several places, and mistakes slip in. They want the page rebuilt so the content lives in one data file and the page is built from reusable components.

## What to build

The same landing page, looking the same at 375, 768 and 1280 px, rebuilt in React with Vite.

- All text that can change (features, steps, plans, nav links) comes from one data file, `src/data.js`
- The page is built from components. A suggested split:

| Component | Used for |
| --- | --- |
| `Header` | Logo and nav links |
| `Hero` | Headline, text and call-to-action button |
| `FeatureCard` | One feature, used 3 times |
| `Step` | One "how it works" step, used 3 times |
| `PlanCard` | One pricing plan, used 3 times; a `highlighted` prop styles the middle one |
| `Footer` | Footer links and copyright |

## Acceptance criteria

- [ ] Built with Vite + React; `npm run dev` and `npm run build` both work
- [ ] At least 6 components, each in its own file in `src/components/`
- [ ] At least 3 components rendered from the data file with `.map()`, each with a stable `key`
- [ ] Props used to pass data in; no copy is typed twice
- [ ] Changing a plan's price or adding a fourth feature in `src/data.js` updates the page with no other edits
- [ ] Matches your week 3 page at 375, 768 and 1280 px
- [ ] No errors or warnings in the browser console
- [ ] Deployed (GitHub Pages or Vercel), with the live link in the README

## Definition of done

- [ ] All acceptance criteria met
- [ ] Code pushed to your fork, on a branch, with a pull request open
- [ ] README updated: what it does, how to run it, the live link, and your AI log (what you asked AI, what you kept and what you changed)

## Out of scope

- State, forms and interactivity (that's week 9)
- New sections or a redesign. Same page, new structure.

## Resources

- [react.dev: Describing the UI](https://react.dev/learn/describing-the-ui)
- [react.dev: Rendering lists](https://react.dev/learn/rendering-lists)
- [Vite: Getting started](https://vite.dev/guide/)
- Week 8 exercise: [HTML to JSX and product grid](https://github.com/Telesom-Academy/exercises/tree/main/week-08-html-to-jsx-and-product-grid)
