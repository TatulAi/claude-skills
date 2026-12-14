---
name: agent-tool-calling-review
description: Use when designing, reviewing or debugging the tools of an AI agent (n8n AI Agent tools, MCP servers, function calling) to catch tool-selection, argument and reliability failures.
---

# Agent Tool-Calling Review

A checklist for building and debugging the tool layer of an LLM agent. Derived from the slides of Stanford CS329Z Lecture 4 "Tool Use". The slides give concepts and a failure taxonomy; they do not give concrete schema-writing rules or retry designs, so this skill does not invent those.

## When to apply
- Adding tools to an agent (an n8n AI Agent node, a Claude/MCP setup, an API with function calling).
- An agent picks the wrong tool, invents arguments, loops on a failing call, or works once and fails the next time.
- Deciding whether to expose an existing REST API to an agent.

## Key concepts
- A tool is a function interface to a program that runs outside the model. The model generates the call and arguments; the harness validates and dispatches.
- Use tools for what LLMs cannot do: exact computation, facts after the cutoff or private data, live state (time, prices, databases, APIs).
- Three interface generations: REST (human docs, no machine-readable contract), function calling (one JSON schema per tool in your code), MCP (one protocol; servers expose tools, resources, prompts; clients discover them at runtime via tools/list and run them via tools/call).
- A tool call has four steps: select a tool from the schemas in context; fill typed arguments; validate (schema check); execute and return the result to the context.

## Procedure
1. **Justify each tool.** For each one, name which LLM limitation it covers (compute, knowledge, reach). Remove tools that do not cover one.
2. **Write a schema per tool:** name, description, typed inputs, required fields. Use enums where values are fixed (the slides show units as an enum of metric/imperial).
3. **Validate before executing.** Reject calls that fail the schema instead of passing them on.
4. **When wrapping a REST API as MCP**, map endpoints to verb-style tools (the slide example: GET /assignments to list_assignments, POST /grade to post_grade). Keep inbound auth (agent to MCP server) separate from outbound auth (MCP server to the service).
5. **Test the three single-call patterns:** multiple functions (picks the right one), parallel calls (two independent sub-questions produce two calls), relevance detection (when no tool fits, the agent says so instead of misusing one).
6. **Run the failure-mode audit** below on real transcripts or n8n execution logs.
7. **Measure reliability with pass^k:** run the same task k times; it passes only if all k runs succeed. A single green run proves little.

## Failure-mode audit
Single call:
- Selection: wrong tool, or a tool used when none is needed.
- Arguments: made-up fields, wrong types or units.
- Hallucinated tool: calls an API that does not exist.

Multi-step chain:
- Sequencing: skips a prerequisite or wrong order.
- Recovery: retries the same failing call instead of changing approach.

Conversation:
- Policy: acts where the rules say not to.
- Interaction: assumes instead of asking the user.
- Non-determinism: passes once, fails on retry.

For each failure found, name the category and fix the closest cause (tool description, schema, system prompt rule, or a workflow step that removes the decision from the model).

## Retrieval tools: extra risks
If a tool retrieves documents (RAG), also check: stale index, permission leaks, too many documents (lost in the middle), conflicting evidence, no stopping rule, and prompt injection, where retrieved text steers the agent.

## Example from the slides
Functions add(a, b) and mult(a, b). "What is 2+3?" should give add(a=2, b=3). "What is (2+3) and (4+5)?" should give two parallel add calls. With only add available, "What is 2*3?" should return a message that only add exists, not a wrong call.

Source: https://youtu.be/s0S38lz6O7M (Stanford CS329Z, Lecture 4). Slides: https://web.stanford.edu/class/cs329z/slides/lecture04.pdf
