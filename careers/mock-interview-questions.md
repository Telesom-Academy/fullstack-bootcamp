# Mock interview question set

For week 19, Session 3. Work in pairs: one interviewer, one candidate, then swap. Each mock interview takes 30 minutes:

| Part | Time | What happens |
| --- | --- | --- |
| Introduction | 2 min | "Tell me about yourself" |
| Project deep dive | 8 min | The candidate explains their capstone; the interviewer asks follow-ups |
| Technical questions | 8 min | 3–4 questions from the list below |
| Live coding | 7 min | One small problem, thinking out loud |
| Behavioural | 5 min | 2 questions, answered with STAR |

Interviewers: pick different questions for each person, and fill in the feedback sheet at the bottom.

## 1. Introduction

- Tell me about yourself.
- Why did you decide to become a developer?
- What are you looking for in your first developer job?

A good answer takes 60–90 seconds: where you're from and what you did before, why you moved into development, what you've built, and what you want next.

## 2. Project deep dive

Ask the candidate to show their capstone, then follow up with:

- What problem does it solve, and for whom?
- Walk me through what happens when a user [does the main action]. Which parts of the code run?
- Why did you choose Next.js (or Express) for this?
- Show me your data model. Why did you design it this way?
- How do you stop one user from seeing another user's data?
- What was the hardest bug you fixed? How did you find it?
- How does your AI feature work? What happens if the API fails or returns something wrong?
- What would you change if you started again?
- Which parts did you build yourself, and which did your teammates build?

## 3. Technical questions

### JavaScript and TypeScript

- What's the difference between `let`, `const` and `var`?
- What's the difference between `==` and `===`?
- What is a promise? How does `async`/`await` relate to promises?
- What does `map` return, and how is it different from `forEach`?
- What does TypeScript add to JavaScript? Give an example of a bug it catches.
- What's the difference between a `type` and an `interface`?

### Frontend and React

- What happens in the browser between typing a URL and seeing the page?
- What is semantic HTML, and why does it matter?
- What's the difference between props and state?
- Why shouldn't you change state directly, for example with `push`?
- What does the dependency array in `useEffect` do?
- When would you use a server component, and when a client component, in Next.js?

### Backend and databases

- What is a REST API? Which HTTP methods would you use to create, read, update and delete a book?
- What's the difference between status codes 400, 401, 403, 404 and 500?
- What is middleware in Express?
- Why do we hash passwords? Why not encrypt them?
- What is a JWT, and where should a web app store it?
- What's the difference between a one-to-many and a many-to-many relationship? Give an example.
- What does a SQL `JOIN` do?

### Tools and practice

- What's the difference between `git merge` and `git rebase`? (A basic answer is fine.)
- Why do teams use pull requests and code review?
- What does your CI workflow do?
- Where do you keep secrets like API keys, and why?
- How do you use AI tools when you code? How do you check what they give you?

## 4. Live coding problems

Pick one. The candidate codes in their editor or on paper and talks through their thinking. Getting it perfect matters less than how they approach it.

1. **Reverse words.** Write a function that reverses the order of words in a sentence: `"I love Hargeisa"` becomes `"Hargeisa love I"`.
2. **Count votes.** Given an array of names like `["Amina", "Omar", "Amina"]`, return an object with how many times each appears: `{ Amina: 2, Omar: 1 }`.
3. **Cheapest in stock.** Given an array of products `{ name, price, inStock }`, return the name of the cheapest product that is in stock, or `null` if none are.
4. **Palindrome.** Return `true` if a word reads the same backwards, ignoring case: `"Level"` is `true`.
5. **Group by category.** Given expenses `{ description, amount, category }`, return the total amount for each category.
6. **Fix the bug.** Show a short React component where a list item is added with `items.push(newItem)`, and ask why the list doesn't update.

What to look for: does the candidate ask about edge cases (empty input, ties)? Do they test with an example? Do they explain what they're doing?

## 5. Behavioural questions

Answer with **STAR**: Situation, Task, Action, Result.

- Tell me about a time you worked in a team and disagreed with someone. What happened?
- Tell me about a time you were stuck on a problem for a long time. What did you do?
- Tell me about a time you made a mistake. How did you handle it?
- Tell me about a time you had to learn something new quickly.
- Tell me about a time you got critical feedback on your work.
- What's something you built that you're proud of, and why?
- Why do you want to work here? (The interviewer names a real local company.)

## Questions the candidate should ask

At the end, the candidate asks 1–2 questions of their own. Good ones:

- What would my first month look like?
- How does the team review code and share knowledge?
- What's the hardest problem the team is working on right now?
- How do you support junior developers?

---

## Feedback sheet

Interviewer: ______________ · Candidate: ______________

| Area | Strong | OK | Work on it | Notes |
| --- | :-: | :-: | :-: | --- |
| Introduction: clear, under 90 seconds | | | | |
| Explains their project and its choices | | | | |
| Technical answers: correct and clear | | | | |
| Live coding: thinks out loud, tests an example | | | | |
| Behavioural answers use STAR | | | | |
| Asks good questions at the end | | | | |

**Two strengths:**

1.
2.

**Two things to work on:**

1.
2.
