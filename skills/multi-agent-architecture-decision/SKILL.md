---
name: "multi-agent-architecture-decision"
description: "Use when deciding whether an AI system (n8n agents, Claude Code subagents, agent teams) should be one agent or several, and how to orchestrate, connect and coordinate them."
---

# Multi-Agent Architecture Decision

A decision guide for choosing between a single agent and a multi-agent system (MAS), then picking the orchestration, communication and coordination pattern. Based on Stanford CS329Z Lecture 8 (Multi-Agent Systems). Apply it before building any agent "team": n8n AI Agent workflows that call sub-agents, Claude Code subagents, or a personal agent HQ with a lead agent and specialists.

## Core rule

Start with a strong single-agent baseline. Add agents only for a specific purpose, and measure whether the benefit outweighs the coordination cost. Research cited in the lecture (Kim et al., "Towards a Science of Scaling Agent Systems"; CooperBench) shows single agents sometimes outperform multi-agent setups, especially with strong models, and that one agent solving two coupled tasks often beats two agents coordinating.

## Step 1 - Single or multi?

Prefer a SINGLE agent when:
- Steps depend heavily on each other.
- The work is tightly coupled to shared state (lots of overlap).
- One agent already meets your quality, cost and latency goals.

Try MULTIPLE agents when:
- Subtasks can progress with limited synchronization.
- Information can be split into focused contexts.
- Each agent can own a separate contribution that gets integrated later.
- Parallel work, specialization, or a separate reviewer fixes a bottleneck you have actually measured.

Benefits you are buying: parallel execution, specialization (own prompt/model/tools per agent), focused context (e.g. separate implementer and reviewer contexts), broader exploration of hypotheses.
Costs you are paying: coordination overhead (time and tokens), information loss at handoffs, conflicting actions (duplicate work, overwritten changes), error propagation, more prompts and interfaces to debug.

If you cannot name the measured bottleneck MAS solves, stay single-agent.

## Step 2 - Pick an orchestration pattern

- Independent: agents work in parallel without talking; an aggregator combines or selects outputs. Cheap and parallel, but no agent learns from another's intermediate findings.
- Centralized (orchestrator): one orchestrator splits the task, assigns workers, decides next steps. Simplest to control; orchestrator can become a bottleneck. Default choice for most client automations.
- Decentralized (swarm): agents pull work from shared state and talk all-to-all. Good for large exploration; hardest to track.
- Hybrid: orchestrator plus limited direct worker-to-worker exchange. Flexible but needs clear rules on responsibility and sharing.

Cost order from the lecture: single agent < orchestrated < swarms. The best architecture is task-dependent (decentralized helped on synthesis-heavy finance tasks; single agent did better on planning/execution tasks).

## Step 3 - Pick the communication channel

- Agent-as-tool: the caller keeps control, sends a bounded request with selected context, gets a result back. Use when one agent must integrate specialist outputs into a final answer (most n8n "agent calls sub-workflow tool" setups).
- Handoff: control and relevant history transfer to the receiving agent, which continues the interaction. Use when a specialist should talk directly to the user and own next steps (e.g. support bot routing to a booking agent).
- Shared conversation / group chat (AutoGen style) or message board (MetaGPT style): for swarms; define a structured message format.
- Protocol: Google's A2A for agents across systems (agent cards describe capabilities; traceable tasks; push notifications).

## Step 4 - Add coordination infrastructure

- Task ledger: an explicit, updated record of objective, plan, open questions, assignments, dependencies, progress and blockers. The orchestrator reads it to pick what runs next and to recover when something stalls. In n8n this can be a data table, Google Sheet or Notion database; issue trackers can serve as orchestrators (OpenAI's Symphony example).
- Shared memory: a store of past experience the whole system can recall.
- Workspace isolation: give each agent its own copy/branch (git worktrees for coding agents), then integrate, resolve conflicts and test the combined result.
- Explicit patterns: role division (who does which part), resource division (who owns which files/records), negotiation (converge on one plan when approaches conflict).

## Step 5 - Design against known failures

Check the design against the lecture's failure taxonomy:
- System design: agents disobey role spec, repeat steps, don't know when to finish -> write precise roles and stop conditions.
- Inter-agent misalignment: one agent acts as if another made no progress (expectation), fails to do what it promised (commitment), or doesn't share intent/status (communication) -> require status updates in the ledger.
- Verification: verifier stops early or approves wrong work -> give the verifier concrete checks/tests.
- Behavioral: conformity (agents converge on the same idea) and incompatible goals resolved by force -> assign distinct, complementary goals; never give agents conflicting objectives.

## Lessons from the case study (agent swarm building a C compiler)

Strong tests guide autonomous work; design for parallelism by exposing separable subtasks; make coordination explicit (claim tasks, separate clones, integrate via git); keep shared progress notes and records of failed approaches; give concise error summaries and fast test subsets; give agents distinct responsibilities.

## Output when applying this skill

Return: (1) single vs multi decision with the named bottleneck, (2) orchestration pattern, (3) communication method per link, (4) ledger/memory/isolation choices, (5) top 3 failure risks and the guard for each, (6) how you will measure that MAS beats the single-agent baseline.

Note: built from official slides plus a section-by-section digest of the lecture video; on-screen charts and exact benchmark numbers were not available in text.

Source: https://www.youtube.com/watch?v=TlX_ft_PQIM
Slides: https://web.stanford.edu/class/cs329z/slides/lecture08.pdf