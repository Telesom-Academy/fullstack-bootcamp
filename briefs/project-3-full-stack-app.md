# Project 3: Full-stack app

| | |
| --- | --- |
| **Section** | 3: Backend (weeks 11–15) |
| **Kickoff** | Week 15, Session 2 |
| **Demo** | Week 15, Session 3 (5 minutes) |
| **Work** | Solo |
| **Stack** | TypeScript, PostgreSQL and Prisma, with either React + Express or Next.js. Next.js starter: [nextjs-prisma-starter](https://github.com/Telesom-Academy/nextjs-prisma-starter). |
| **AI mode** | Pair: ask for hints, debugging help and review after your own first attempt. You must be able to explain any line in review. Keep an AI log. |

## What this project is for

This is your first complete product: a database, a backend with rules about who can do what, and a frontend people can use. You'll keep building on it: in week 16 with Claude Code, in week 17 when you add an AI feature, and in week 18 when you deploy it with CI.

## Choose one brief

### A. Event booking: "Munaasabad"

**Client:** a conference centre that runs workshops and wants people to book seats online.
**Roles:** attendee, organiser

- Organisers create, edit and cancel events with a date, place and number of seats
- Attendees browse upcoming events and book a seat
- No booking when an event is full; attendees can cancel their own booking
- Attendees see their bookings; organisers see who booked each event

### B. Clinic appointments: "Ballan"

**Client:** a small clinic that takes appointments by phone and wants an online system.
**Roles:** patient, receptionist

- Receptionists add doctors and their available time slots
- Patients book a free slot and see their upcoming appointments
- A slot can't be booked twice; patients can cancel their own appointment
- Receptionists see the day's appointments and mark them as attended

### C. Small marketplace: "Suuq"

**Client:** a group of local craft sellers who want to list products online.
**Roles:** buyer, seller (and optionally admin)

- Sellers create, edit and delete their own product listings with a price and stock
- Buyers browse and search products and place an order
- Stock goes down when an order is placed; no orders when stock is 0
- Buyers see their orders; sellers see orders for their products

You may suggest your own idea. It must have 2 roles and 2 related models, and you need approval at kickoff.

## React + Express or Next.js?

Both are fine. See the week 15 slides ("Express or Next.js for Project 3?"). If you're not sure, choose Next.js and the starter: auth, Prisma and Tailwind are already set up.

## Requirements

- [ ] Written in TypeScript, with PostgreSQL and Prisma (schema and migrations committed)
- [ ] Authentication with at least 2 user roles
- [ ] The server checks every rule: roles, and that users only change their own data
- [ ] At least 2 related models with full CRUD (create, read, update, delete)
- [ ] Every input validated with Zod, with clear error messages
- [ ] Passwords never stored in plain text; secrets only in `.env`, with a `.env.example` committed
- [ ] At least 5 automated tests (Vitest, with Supertest for an Express API)
- [ ] A seed script with demo users for each role
- [ ] A README with setup steps, API documentation (or a list of pages and actions for Next.js) and an AI log: what you asked AI, what you kept and what you changed

Deploying is not required this week. You'll deploy this app in week 18.

## Stretch goals

- Pagination and search on the main list
- Emails or notifications (log them to the console for now)
- An admin page with simple numbers: bookings this week, busiest day

## What to hand in

1. Your repo link, with the code on `main`
2. A README with: what it does, the roles and what each can do, setup steps, the seed users' logins, and your AI log
3. Your tests passing with `npm test`

## The demo (5 minutes)

1. **The problem** (30 seconds): the client and the two roles
2. **Live demo** (3 minutes): log in as each role and show what each can and can't do. Try a forbidden action and show it's blocked.
3. **The code** (1 minute): your data model, or how one access rule is checked
4. **Tests and AI** (30 seconds): run your tests; one thing from your AI log

## Check before you demo

- [ ] I can set it up from a fresh clone by following my README
- [ ] I logged in as each role and tried something that role shouldn't do
- [ ] `npm test` passes
- [ ] No secrets in the repo (I searched for keys and passwords)
- [ ] I can explain every line of my code

## Resources

- [Next.js docs](https://nextjs.org/docs) · [Better Auth docs](https://www.better-auth.com/docs)
- [Prisma docs](https://www.prisma.io/docs) · [Zod docs](https://zod.dev/)
- [library-api](https://github.com/Telesom-Academy/library-api) (weeks 11–14 solution branches) for Express patterns
