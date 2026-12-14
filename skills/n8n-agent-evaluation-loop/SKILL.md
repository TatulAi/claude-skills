---
name: n8n-agent-evaluation-loop
description: Use when testing or improving an n8n AI Agent/RAG workflow with a dataset and n8n Evaluations instead of manual chat tests, or before handing a bot to a client.
---

# n8n Agent Evaluation Loop

Procedure for measuring an n8n AI Agent with numbers and improving it safely. Based on a practitioner tutorial (FuturMinds, Aug 2025). Node labels below are as spoken in the video; the n8n UI may label them slightly differently, so check in the editor.

## When to apply
- An agent/chatbot works in a few manual chats but you need evidence it works across cases.
- You changed the system prompt, model, temperature or tools and need to know if it got better or worse.
- Before delivery to a client, and every time a new tool or scenario is added.

## Step 1: Build the dataset (Google Sheet)
Pre-filled columns: Input Question, Expected Answer, Expected Tools, Category.
Columns the workflow fills: Actual Answer, Actual Tools, Response Quality Score, Tool Correctness Score, Reasoning Summary (Tokens Used optional; see mistakes).
Generate ~25 rows with Claude/ChatGPT using a prompt that includes: the company knowledge doc, every tool's purpose with examples, tool-usage rules, and the exact output format. Mix used in the source: 15 knowledge questions, 6 account-specific, 3 multi-step, 1 edge case. Review the rows by hand.

## Step 2: Wire the evaluation path
1. Add the **Evaluation Trigger** pointing to the sheet; it runs the workflow once per row.
2. Add a **Set** node that maps the sheet question to the same field the chat trigger produces (e.g. chat input), so both triggers feed the agent identically.
3. In the **AI Agent** node, enable **return intermediate steps** so tool calls and token usage are visible.
4. After the agent, add **Check if Evaluating**: the production path continues as normal; the evaluation path goes to scoring. Production users must never hit eval nodes.
5. On the evaluation path:
   - an LLM node that scores the answer 1-5 against Expected Answer and returns a short reasoning;
   - **Set Outputs** to write Actual Answer, Actual Tools, scores and reasoning back to the sheet;
   - **Set Metrics** to publish numeric metrics to the Evaluations tab.

## Step 3: Pick metrics
- Correctness (AI-judged, 1-5) vs expected answer.
- Helpfulness (1-5): does it address the query.
- Tools used (0/1): expected tools vs intermediate steps.
- String similarity, Categorization (exact match) for deterministic outputs.
- Custom: any value, must be a number.

Use at least one answer-quality metric and one tool metric for agents with tools.

## Step 4: Run, change one thing, compare
1. Run the test in the Evaluations tab; record the baseline (source example: tool correctness ~0.68, correctness 3.84/5, ~1,659 tokens/question).
2. Change one thing at a time. The source added a tool-selection decision tree, a response structure, quality standards, and temperature 0.2.
3. Rerun and compare runs in the chart (source result: tools used 88%, correctness 3.96, but ~2,800 tokens).
4. Weigh quality gains against token cost; a longer prompt is paid on every request.
5. Keep the dataset growing: add rows whenever a tool or scenario is added; rerun to catch regressions.

## Common mistakes
- Testing only by chatting manually.
- Forgetting return intermediate steps, so tool metrics cannot be computed.
- Letting eval nodes run in production (no Check if Evaluating branch).
- Trusting the sheet's token column: the source hit a bug there; read tokens from the Evaluations tab.
- The built-in AI correctness metric errored for the author ("set metrics node is not configured"); a separate LLM scoring node was the workaround.
- Plan limits: on the community plan the author could evaluate only one workflow at a time; check your plan before relying on it.
- Claiming temperature changes reduce hallucinations without measuring them.

## Deliverable for a client
Share the dataset, the metric table per run, and the final scores as proof the bot was tested.

Source: https://www.youtube.com/watch?v=tn0C1VlkkQ4 (FuturMinds). Transcript/notes: https://readray.ai/ko/notes/n8n-tutorial-20251109/evaluate-n8n-ai-agents-rag-tutorial
