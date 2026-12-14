---
name: "automation-client-bottleneck-discovery"
description: "Use when preparing or running a first call with a small-business automation client, or scoping what to build: find the growth bottleneck, factor it into tasks, deploy, measure."
---

# Automation client bottleneck discovery (consulting engagement method)

Apply this when scoping work for a small business (barbershop, salon, agency, e-invoicing client, local service): before the first call, during discovery, when writing a proposal, and when planning delivery. Building is only about one sixth of the job; the rest is choosing the right problem, handing over something the client runs alone, and proving the result.

## Step 1 - Find the bottleneck (first call)
A business moves at the speed of its slowest step; improving any other step changes nothing. For most small businesses the slow step is in growth, not delivery.
Ask for one number per RACE stage:
- Reach - how many people see the business (views, visitors, walk-bys).
- Acquire - how many show interest (calls, form fills, booked meetings/appointments).
- Convert - how many of those pay.
- Expand - how long customers stay / how much each spends over time (repeat visits, upsells).
Compute the rate between stages and compare to what is normal for that type of business. The worst rate vs. normal is the bottleneck. Spend all further discussion there.
Example from the source: an agency with 1,000 views/day, 10 meetings, 1 close. 1% views-to-meetings is normal for that size; closing 1 in 10 is well under the ~25-30% treated as typical, so the work is the sales process (follow-up, scripts, training).
Other sign: plenty of leads but replies take 2-3 days -> the bottleneck is response speed, not ads.

## Step 2 - Goal factoring (about 15 minutes, before opening any tool)
State "fix the bottleneck" as a goal. Ask "how would we achieve this?" Then ask the same of each answer, down until every leaf is an action someone or an agent can do today. Draw it as a tree. Example: more people see the ads -> more ad creative -> find ads that already work -> pull the account's results and rank them.
Give the whole tree to a model and ask for a plan covering as many leaves as automation can handle. Mark which leaves stay human.

## Step 3 - Build
- Connect the agent/workflow to the client's real accounts via connectors or n8n credentials.
- Anything that creates outward-facing items (ads, emails, posts, bookings) is created paused or as a draft first.
- Review the outputs yourself before anything goes live; keep what works, switch off what doesn't.

## Step 4 - Deploy so it runs without you
- No AI in the flow -> scripts on a cloud host / a plain n8n workflow.
- AI in the flow -> turn the run that worked into a skill plus a scheduled or triggered routine (or an n8n workflow with a schedule/webhook trigger).
- Set it up inside the client's own account (as admin or shared login during setup), so staff can use and inspect it. Say in the sales conversation: you get all the systems, and they run with or without me. The consultant must not become the client's new bottleneck.

## Step 5 - Evals before and after changes
A model gives a spread of outputs. Run the system 10 times, rate each output out of 10, record the average. After any change (prompt, model, node), rerun and compare; keep a change only if the score goes up. Rerun on new model releases.

## Step 6 - Measure and keep the client
- Agree at the start that results are measured; write down the baseline number before work begins, so after two months there is a clear answer to "what did you do?"
- Optional retainer: a weekly team call (pods of 5-12) where whoever got the best AI result shows what they did; turn their procedure into a shared skill/template.
- After a fix, the bottleneck moves. Re-check RACE numbers on a schedule and move to the new constraint.

## Proposal checklist (output)
1. RACE numbers and the identified bottleneck. 2. Goal tree with leaves marked automate/human. 3. What will be built, deployed where, owned by the client. 4. Baseline metric and how it will be measured. 5. Eval method.

## Common mistakes
- Selling a service because it sounds impressive when it is not the client's bottleneck.
- Automating a broken process, or inventing a new process nobody owns; improve one that already works at a fraction of its potential.
- Working where nothing is measured.
- Keeping automations in your own accounts.

## Source
Nick Saraev, "How I'd Make $12,373/Mo as an AI Consultant in 2027 (Course)", Oct 29 2026 (28 min): https://www.youtube.com/watch?v=25KVZUg56_s
Notes used: https://brycewatson.com/research/ai-consulting-method/
Revenue claims and client stories are the speaker's own; benchmark rates are his rules of thumb, not universal.