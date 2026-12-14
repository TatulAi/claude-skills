---
name: "spec-first-vibe-build"
description: "Use before vibe-coding a new site, app or feature with a coding agent: write a reviewed spec, generate in a fresh session, review with a separate critic, then plan monitoring."
---

# Spec-First Vibe Build (Elephant & Goldfish)

A three-step process for building with coding agents (Claude Code, Codex) so the result matches what was asked and stays safe after launch. Based on Stanford CS193T Lecture 6 "Control Your AI" (Cynthia Bailey) and the elephant-goldfish method it uses. Apply it to client websites, Next.js + Supabase apps, booking systems, dashboards, and any feature bigger than a one-line fix.

## Key idea

- Elephant = the session that holds the full context (the brainstorm with the client). It remembers everything.
- Goldfish = a fresh session with no memory of that conversation. It only knows what is written down.
A self-reviewing session tends to rationalize its own choices; a goldfish judges only the document, so gaps in the spec become visible. Every handoff goes through a written file, never through chat memory.

## Step 1 - Prepare (elephant)

1. Discuss the feature in plain language; let the agent ask clarifying questions about scope and edge cases.
2. Distill it into a saved concept brief: goal, in scope, out of scope, key decisions.
3. Expand to a detailed scope/design document saved in the repo (e.g. `docs/spec.md`). Include:
   - goals and non-goals
   - architecture and staging (what ships first)
   - data model and who may read/write what
   - relevant documentation and API references the builder will need
   - acceptance criteria and unit tests to write
4. Goldfish review of the spec: open one or more fresh sessions, give them ONLY the spec, and ask: Is it simple enough? Could a stranger build from it? What is missing, ambiguous or wrong? Does it contain everything needed to start? Save findings to a report file. Fix the spec, repeat until approved.
Do not let anything write code before the spec is approved. Design bugs (e.g. a formula dividing by 4 instead of 0.04) are cheapest to catch here.

## Step 2 - Generate (goldfish builder)

1. Start a new coding-agent session and give it the approved spec as the task.
2. The builder knows software practice but not the project; a detailed spec minimizes its questions. Answer any it still asks, and add the answer back into the spec.
3. Stay in the loop: ask your own follow-up questions about what it did and why until you understand the result.
4. Have it write the unit tests from the spec alongside the code.

## Step 3 - Review (goldfish critic)

1. Open another fresh session acting as a critical senior engineering manager.
2. Give it the spec and the code. Ask it to check adherence to the spec, code quality, and missing tests, and to list concrete issues.
3. Fix, re-run tests, repeat until the critic has no blocking issues.
This makes review possible even for code you do not read line by line.

## Step 4 - After launch (monitor)

Pre-launch testing does not cover post-launch reality. The lecture's example: an AI grading tool that worked on historical data broke once students knew AI graded them and added prompt-injection comments. Users change behavior in response to the tool itself (distribution drift).
- Plan monitoring before launch: logs, error alerts, periodic checks of outputs.
- Use the NIST AI RMF loop at small scale: Plan (what's the worst that can happen? map data sources, deployment context), Measure (find ways to quantify risk and quality, e.g. an LLM-as-judge for hallucination or tone), Manage (act on what you measured).
- Separate model evals (is the AI output good?) from product metrics (do users/clients get value?).
- Watch for survivor bias: you only see outcomes of what the tool let through.
- Golden rule for data: don't put data about others into AI that you wouldn't want put in about you.

## Rules

- Never build a complex feature from a short one-line prompt.
- Every artifact (brief, spec, review reports) is a file in the project, not chat history.
- Same session never reviews its own work.
- Prefer building a simple tool once over asking an LLM the same thing every day.
- Don't wait until launch to think about risk.

## Worked example (a barber booking site)

Elephant: talk through booking rules, staff, opening hours, cancellations -> `docs/brief.md` -> `docs/spec.md` with Supabase tables, who can see which bookings, acceptance tests ("a client cannot see another client's booking"). Goldfish reviewer flags missing timezone handling and double-booking rule -> fix spec. Fresh Claude Code session builds from spec with tests. Separate critic session reviews against spec. After launch: weekly check of failed bookings and error logs.

Note: built from the official lecture page and a section-by-section digest of the video; slide-level details and the earlier lecture that first introduced the elephant-goldfish method were not available as text, so method details are supplemented from a written explainer of the same method.

Source: https://www.youtube.com/watch?v=0Uk4uLjuEeY
Lecture page: https://web.stanford.edu/class/archive/cs/cs193t/cs193t.1272/lectures/06-control-ai/
Method explainer: https://www.mindstudio.ai/blog/egm-design-first-coding-workflow-explained