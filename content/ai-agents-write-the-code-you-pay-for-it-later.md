Title: AI agents write the code. You pay for it later.
Slug: ai-agents-write-the-code-you-pay-for-it-later
Date: 2026-12-13 09:00
Tags: ai, ai-agents, software-engineering, technical-debt, ownership
Category: Software, Design
Summary: AI agents write code fast, document it, and keep the docs up to date. Small mistakes still pile up, review becomes the job, and the bill arrives months later, usually at 3 AM. Why agent-written code doesn't remove work, it only postpones it.
Status: published
Header_Cover: images/posts/ai-agents-write-the-code-you-pay-for-it-later/cover.jpg

![An AI agent terminal session from month 1 to month 12, next to an invoice for technical debt marked "Amount due: later, payable by: you"]({static}/images/posts/ai-agents-write-the-code-you-pay-for-it-later/cover.jpg "Amount due: later")

I recently read a LinkedIn post claiming that AI agents write better and more reliable code than human developers. They document everything, they keep that documentation up to date (something humans "almost never do"), and they make onboarding a breeze.

The comments were a lot less enthusiastic than the post. Some engineers called it a blanket statement. Others said reviewing agent output had become the most exhausting part of their day. And a few simply asked: *based on what, exactly?*

I use AI agents every day, and I'm with the comments.

Not because agents write bad code. Often they write perfectly decent code. The problem is that they write it fast, confidently, and in large amounts, and every bit of it becomes something somebody has to understand, maintain, and answer for. That cost doesn't show up on the day the code is merged. It shows up later.

### The first 80% is free. The rest is not.

Getting a working feature out of an agent feels like magic. You describe it, it appears, the demo works. Somebody posts a screenshot in Slack.

But a working feature was never the expensive part of software. The expensive part is everything that comes after:

- the edge case nobody described in the prompt,
- the change six months later that needs to understand *why* it was built this way,
- the incident at 3 AM where somebody has to read the code under pressure,
- the security patch that has to be applied in all seven places where the same logic was generated, slightly differently, seven times.

Agents make the cheap part much cheaper. The expensive part stays the same, or gets bigger.

### Small mistakes stack up

One comment described something I see all the time. The agent writes code that is *often* correct. It writes documentation that is *often* correct, but not quite what was needed. Then, in the next session, it reads that documentation and treats it as the truth.

A small mistake becomes the starting point for the next change.

Human developers make mistakes too, obviously. But a human usually remembers that they were unsure, left a `TODO`, or asks a colleague. An agent has no memory of being unsure. Whatever is in the repository *is* its reality. A wrong comment, a misleading function name, or an "updated" README that describes what the code was meant to do rather than what it does: all of it becomes context for the next round.

"The documentation is always up to date" sounds great. Up to date is not the same as correct. Documentation that is confidently wrong is worse than no documentation at all, because nobody thinks to question it.

### Review becomes the job

Generating a 1,500-line pull request takes an agent a few minutes. Reviewing it properly takes a human hours.

So one of two things happens:

1. **Somebody actually reviews it.** The team's bottleneck moves from writing code to reading code, and your senior engineers now spend their days checking a very fast, very confident junior's work. It's tiring, and it doesn't feel like engineering.
2. **Nobody really reviews it.** The PR gets a quick scroll and an "LGTM". The work hasn't disappeared. It's been postponed, and it will come back with interest. (I wrote about what happens next in [Nobody reads the code. What could possibly go wrong?]({filename}nobody-reads-the-code-what-could-possibly-go-wrong.md))

A popular suggestion is to make the agent do TDD and then "read every single test". It's good advice. But look at what it says: the fix for agent code is *more human reading*. The work didn't go away. It moved.

### Maintainable to whom?

Another comment made a sharp point: code that's maintainable *for an agent* is not the same as code that's maintainable *for a human*.

Agents are happy to duplicate logic instead of finding the right abstraction. They add defensive checks everywhere "just in case". They wrap simple things in layers, generate helpers nobody asked for, and pull in a new dependency where three lines would do. For the next agent session this is fine, because it will just regenerate whatever it needs.

For the human who has to debug it during an outage, it's a maze. And in that moment the human is the one who matters.

Then there's the code that works but isn't efficient: allocations everywhere, N+1 queries, chatty network calls, retries inside retries. It passes the tests. It also quietly doubles your cloud bill, and that's one more thing somebody has to track down later.

### Tests that agree with the code

When the same agent writes the code and the tests, the tests mostly confirm that the code does what the code does. That's not the same as confirming it does what the *business* needs.

A green pipeline built that way tells you very little. It's like letting a student write their own exam and then mark it. The results look excellent.

### "Own your code" is easy to say

The original post ended with good advice: the AI vendor won't be held liable for a bug in the code its agent wrote. You will. So make sure you own your code.

I agree. But think about what that means in practice.

You can't own code you don't understand. And the faster agents produce code, the more of it nobody on the team fully understands. "Ownership" without understanding isn't ownership. As one commenter put it, it's being the scapegoat.

The stakes are also going up. In the EU, the new Product Liability Directive explicitly treats software as a product, and its rules apply from December 2026. "An agent wrote that part" won't be a defence. Neither will "we didn't really look at it".

### The bill, on a timeline

This is how it usually plays out, in my experience:

- **Month 1.** Everything is faster. Features ship in days. The team is thrilled, and so is management.
- **Month 3.** PRs keep getting bigger. Reviews get shorter. A couple of odd bugs, quickly fixed by the agent.
- **Month 6.** Nobody is quite sure how the billing module works. The docs say one thing, the code does another. Fixing one bug introduces two new ones, because the same logic exists in several slightly different copies.
- **Month 9.** A production incident. The on-call engineer spends hours reading code nobody on the team wrote, guided by comments that turn out to be wrong.
- **Month 12.** Someone proposes a rewrite. Probably with an agent.

Sooner or later, the time you saved comes back as extra work, usually at a worse moment and usually for someone else.

### So what do you do?

I'm not suggesting you stop using agents. I'm not going to either. But treat their output for what it is: a fast, confident first draft from someone who won't be around when it breaks.

- **Keep changes small.** If a PR is too big to review properly, it's too big to merge. That rule matters more now that writing code costs almost nothing.
- **Humans own the intent.** Requirements, invariants, architecture decisions, and the tests that encode *what the business needs* should come from people. Let the agent fill in the implementation, not the definition of "correct".
- **Distrust generated documentation.** Review docs and comments as carefully as the code. They're the context for the next round, and the next round will believe them.
- **Measure rework, not output.** Lines of code and PRs merged will look amazing. Watch change failure rate, time to restore, and how often the same area gets "fixed" again. That's where the bill shows up.
- **Make someone accountable for every module.** Not "the team", and certainly not "the agent". A person who can explain how it works at the incident review.

### Final thoughts

AI agents don't remove work from software engineering. They move it from writing to reviewing, from today to six months from now, and from the person who typed the prompt to the person who gets paged.

Sometimes that's a good trade. Often it isn't, and nobody notices until the bill arrives.

Write code faster, by all means. Just don't confuse "it was easy to write" with "it will be easy to own".

---

*I help teams put guardrails around fast-moving codebases: CI/CD pipelines with real quality gates, platforms with sensible access controls, and observability that shows what's actually running in production, whoever (or whatever) wrote it. If your team is shipping agent-written code faster than it can own it, take a look at [devops-consulting.link](https://www.devops-consulting.link).*
