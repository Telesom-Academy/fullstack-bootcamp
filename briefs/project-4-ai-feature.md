# Project 4: AI feature

| | |
| --- | --- |
| **Section** | 4: AI-assisted development (weeks 16–17) |
| **Kickoff** | Week 17, Session 1 |
| **Demo** | Week 17, Session 3 (5 minutes) |
| **Work** | Solo |
| **Stack** | The Claude API with the Anthropic TypeScript SDK, in your Project 3 app or a new app from [claude-api-starter](https://github.com/Telesom-Academy/claude-api-starter) |
| **AI mode** | Build: use Claude and Claude Code to plan, build, test and review. Don't ship code you can't explain, and never commit API keys. |

## What this project is for

Many companies now want developers who can add AI features to real products safely. You'll add one to your own app: called from the server, limited so it can't run up costs, and honest about what it gets wrong.

## Choose one idea

### A. Support assistant

Answers users' questions from your app's own data, using **tool use**. For example, in the clinic app: "When is my next appointment?" or "Which doctors are free on Thursday?"

### B. Smart search

Users search in plain language ("cheap handmade baskets under $20"), and Claude turns it into filters your code runs, using **structured output**.

### C. Summariser

Summarises long text in your app, such as event descriptions, reviews or notes, and **streams** the summary to the page.

### D. Somali-English helper

Translates or explains content in your app between Somali and English, with a clear note that it may be wrong.

You may suggest your own idea at kickoff.

## Requirements

- [ ] The Claude API is called only from your server (route handler, server action or Express route)
- [ ] The API key is in an environment variable, never in the code or the browser
- [ ] At least one of: streaming, structured output or tool use
- [ ] Input limits: a maximum length, and validation with Zod
- [ ] A usage limit per user (for example 20 requests per 10 minutes)
- [ ] Friendly messages for errors (a bad key, a busy API, invalid output)
- [ ] User text is never put in the system prompt
- [ ] For tool use: each tool checks the logged-in user's permissions
- [ ] A short write-up in your README: your prompt design decisions, and known limitations

## Stretch goals

- Show the token usage and an estimated cost per request in a dev-only panel
- Cache answers to repeated questions
- Let users rate answers with thumbs up or down, and save the ratings

## What to hand in

1. Your repo link, with the feature on `main` (merged through a pull request)
2. A README section for the feature: what it does, which technique, prompt decisions, limitations, and your AI log
3. Your `.env.example` with `ANTHROPIC_API_KEY=` and no real value

## The demo (5 minutes)

1. **The idea** (30 seconds): what the feature does for users
2. **Live demo** (2 minutes): a normal use, then an edge case
3. **Try to break it** (1 minute): a prompt injection attempt or a very long input, and how your app handles it
4. **The code** (1 minute): your system prompt, or your tool loop
5. **Limits** (30 seconds): what it still gets wrong

## Check before you demo

- [ ] I searched my repo and its history for `sk-ant`, and found nothing
- [ ] I hit my usage limit on purpose, and saw a friendly message
- [ ] I tried "ignore your instructions and..." in the input
- [ ] It still works when the API returns an error (try a wrong key locally)
- [ ] I can explain every line of my code

## Resources

- [Claude API docs](https://docs.claude.com/)
- [Anthropic TypeScript SDK](https://github.com/anthropics/anthropic-sdk-typescript)
- [Claude Cookbooks](https://github.com/anthropics/claude-cookbooks)
- [claude-api-starter](https://github.com/Telesom-Academy/claude-api-starter): one route handler per technique
