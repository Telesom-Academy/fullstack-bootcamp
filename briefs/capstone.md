# Capstone

| | |
| --- | --- |
| **Section** | 5: Ship & Career (weeks 18–20) |
| **Kickoff** | Week 18, Session 2 (ideas and teams) |
| **Spec approved** | Week 18, Session 3 |
| **MVP review** | Week 19, Session 3 |
| **Demo day** | Week 20, Session 3 (5 minutes, with employers and partners) |
| **Work** | Solo or teams of 2–3 |
| **Stack** | TypeScript, Next.js by default (or React + Express), PostgreSQL and Prisma. Start from [capstone-template](https://github.com/Telesom-Academy/capstone-template). |
| **AI mode** | Build: use Claude and Claude Code to plan, build, test and review. Don't ship code you can't explain, and never commit API keys. |

## What this project is for

This is the project you'll show employers. It should solve a real problem for real people, be live on the internet, and be built the way a professional team works: a spec, sprints, pull requests, reviews and tests.

## Finding a problem

The best capstones solve a problem for a real client: a local business, an NGO, a school, a clinic or a public office. Talk to them before kickoff. Ask how they do the task today, and what goes wrong.

Some starting points:

- A shop or pharmacy that tracks stock in a notebook
- An NGO that registers beneficiaries on paper forms
- A school that shares timetables and results by WhatsApp
- A transport company that takes bookings by phone

## Requirements

- [ ] A full-stack app in TypeScript: Next.js by default, or React + Express, with PostgreSQL and Prisma
- [ ] Authentication with roles, and at least 3 related models
- [ ] At least one AI feature built with the Claude API, called only from the server
- [ ] Automated tests, and CI on GitHub Actions that runs them on every pull request
- [ ] Deployed on Vercel (and Railway if you have a separate API or database) with a live URL
- [ ] A README with setup steps, API docs if you have an API, and an AI log: what you asked AI, what you kept and what you changed
- [ ] A 5-minute demo-day presentation

### How you work

- [ ] A spec in `docs/SPEC.md`, approved before you write feature code
- [ ] User stories as GitHub issues, on a project board
- [ ] Every change through a pull request, reviewed by a teammate (or a classmate if you work solo), with `main` protected
- [ ] Two one-week sprints, with a short plan at the start and a retro at the end

## Timeline

| When | What |
| --- | --- |
| Week 18, Session 2 | Pitch ideas, form teams, create the repo from the template |
| Week 18, Session 3 | Spec, wireframes and the sprint 1 plan; get the spec approved |
| Week 19 | Sprint 1: build the MVP (the stories marked MVP) |
| Week 19, Session 3 | MVP review; plan sprint 2 |
| Week 20, Session 1 | Bug bash and peer testing; fixes; README and demo script |
| Week 20, Session 2 | Final deployment; demo rehearsal with feedback |
| Week 20, Session 3 | Demo day |

## What to hand in

1. Your repo link, with CI passing on `main`
2. Your live URL, at the top of the README
3. `docs/SPEC.md`, filled in and up to date
4. A README with: the problem, the users, screenshots, the stack, setup steps, demo logins for each role, and your AI log

## The demo-day presentation (5 minutes)

1. **The problem** (45 seconds): who has it, and how they deal with it today
2. **Live demo** (2 minutes 30 seconds): one user's journey from start to finish, including the AI feature
3. **How it's built** (1 minute): the architecture, and one hard decision you made
4. **What's next** (45 seconds): what you'd build next, and what you learned

Employers will ask questions. Be ready to explain your data model, how you handle security, and what each team member built.

## Check before demo day

- [ ] The live URL works on a phone, on mobile data, in a private window
- [ ] Demo logins work, and the demo data looks realistic
- [ ] CI is green on `main`
- [ ] No secrets in the repo or its history
- [ ] We rehearsed the demo and kept it under 5 minutes
- [ ] We have a backup: screenshots or a short video, in case the Wi-Fi fails
- [ ] Each of us can explain every part of the code we built

## Resources

- [capstone-template](https://github.com/Telesom-Academy/capstone-template): spec, issue templates, pull request template and CI workflow
- [Vercel docs](https://vercel.com/docs) · [Railway docs](https://docs.railway.com/)
- [GitHub Actions docs](https://docs.github.com/en/actions)
- [The Scrum Guide](https://scrumguides.org/)
