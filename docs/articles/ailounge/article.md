<!--
AI Lounge metadata (new take on the Copilot capacity articles)
Type: Article
Title: Out of AI credits? Hand over a spec, not your login
Spaces (max 4): AI Adoption, AI Engineering, Agents
Tags: Spec-driven development, GitHub Copilot, Developer productivity
Cover: banner.jpg (first image, 1600x900); second image: diagrams/spec-handoff.png
Live: https://ai.lounge.ai/p/out-of-ai-credits-hand-over-a-spec-not-your-login-dec-30-2026
Published: 2026-12-30
-->

# Out of AI credits? Hand over a spec, not your login

**TL;DR:** AI budgets inside a team are rarely even: one person runs out while another has plenty left. Don't share the account. Write the task as a spec, let the colleague with capacity run the agent, and check the result yourself.

If your team pays for AI tools per seat, you may know this situation. One developer spends a few days on a big refactor with an agent and has used up the month by the second week. Someone at the next desk was in meetings and has most of it left. A third person has no seat at all.

It got more visible in 2026. GitHub moved Copilot to [usage-based billing on June 1](https://github.blog/news-insights/company-news/github-copilot-is-moving-to-usage-based-billing/), so long agent sessions draw credits based on the tokens they use. Small teams with a tight budget feel that quickly.

Sooner or later someone says "just use my login". That's a hard no for me: a seat belongs to one person, and afterwards nobody can tell who did what. But the unused capacity is real, and there's a decent way to use it.

## Move the work, not the account

The idea is simple. The person without credits writes the task down. The person with credits gives that file to their agent. The result goes back to the first person, who checks it and opens the pull request.

I call the first one the owner and the second one the delegate. The owner never hands over responsibility, only the typing.

What makes it work is an observation about cost. Writing a clear task uses no AI credits. Neither does checking the result against a list. Only the middle part does, and that's the part agents are good at. (If your plan pools credits across the company with no limit per person, you have less of a problem, but the colleague without a seat still does.)

## The file that travels

A chat message like "can you run this through your agent? It's the order report, should be quick" is a bad handoff. The delegate's agent has to guess, and guessing burns the credits you were trying to save.

So the task goes in a file, in the repo. Here's a trimmed version of my example:

```markdown
# TASK-042: Generate order summary report

## Objective
Generate the order summary report from normalized order records.

## Acceptance criteria
- [ ] The report is generated for all eligible orders.
- [ ] The job can be restarted after a failure.
- [ ] A failed run is recorded.

## Out of scope
- File transport
- Customer notification

## Implementation notes
Filled in by the delegate at handback.
```

"Out of scope" saves the most, I think. An agent likes to be helpful, and helpful means also building the email nobody asked for, on your colleague's credits.

"Implementation notes" is for the way back. The delegate writes what changed, which decisions the agent made and what's still open. Without it, all of that stays in a chat session on someone else's laptop.

## One check before anyone spends a credit

Between writing and running, a third person takes a quick look. They don't review code, since there isn't any yet. They ask three things: is the goal clear in two sentences, can every criterion be checked, and is it small enough for one session?

If the answer is no, the file goes back to the owner, and the mistake has cost nothing so far. The same mistake found after the agent has run costs a full session.

Here's the whole loop (the drawn version is at the end of the post):

```text
owner writes TASK.md -> quick review -> delegate runs the agent -> owner checks
        ^                    |                                        |
        +---- not clear -----+                                        |
        +---- wrong result: fix the file first -----------------------+
                                                                      |
                                               good: owner opens the PR
```

![Flow: the owner writes a task file, a reviewer checks that it is clear, the delegate runs the agent, the owner checks the result and opens the pull request. An unclear task or a wrong result goes back to the task file](diagrams/spec-handoff.png)

When the result is wrong, change the file before you run the agent again. "Try again" with the same text usually means paying twice for the same misunderstanding.

## What the owner gets out of it

At first sight, the person without a seat has the worse job. I see it differently. They decide what should be built, where it stops and whether the result is acceptable. The agent does the part in the middle.

Those are the skills I'd want to practice anyway, with or without a budget. A spec that a colleague's agent can follow without questions is also a good spec for your own, next month, when the credits are back.

## Tasks I'd keep

- **Small fixes:** writing, reviewing and handing over a one-line change takes longer than making it.
- **Open questions:** if you don't know yet what you want, you can't write it down for someone else. Explore first.
- **Emergencies:** an incident needs the person who's on it, not a queue.
- **One delegate:** if the same colleague always has the free capacity, they become the bottleneck. Let people say on the board how much they can take, and treat a growing queue as a reason to buy more.
- **Company rules:** the task file goes into a model, so keep secrets and customer data out, and stay within the tools your company allows.

This is a proposal I wrote down, with a full example. I have no results from a team to show you, and I won't invent any.

## Try it with one task

1. Pick a well-defined task that would take an agent one session.
2. Write the file: goal, criteria, out of scope.
3. Ask someone to read it for two minutes and tell you what's unclear.
4. Hand it to a colleague with capacity, and count how many questions come back.

The count in step 4 tells you how good the file was. Zero is rare the first time.

## Wrapping up

Uneven AI budgets will be around for a while, especially in small teams. You can move work to where the capacity is without sharing anything you shouldn't. It takes one file, one quick check and an owner who stays the owner.

How do you handle it when someone on your team runs out? More budget, a cheaper model, or a favor from a colleague? Let me know in the comments.

**Examples repository:** the full task file, the process, the team guides and the prompt for the delegate are in [github.com/wallaceespindola/share-tokens-using-spec-driven-dev](https://github.com/wallaceespindola/share-tokens-using-spec-driven-dev).

---

Need more tech insights?

Check out my [GitHub](https://github.com/wallaceespindola/), [LinkedIn](https://www.linkedin.com/in/wallaceespindola/), and [Speaker Deck](https://speakerdeck.com/wallacese).

Happy coding!

Wallace Espindola, Solution Architect
