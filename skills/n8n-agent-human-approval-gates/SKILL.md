---
name: "n8n-agent-human-approval-gates"
description: "Use when building or reviewing an n8n AI agent whose tools can send email, create events or take other actions that leave the system and need human approval first."
---

# n8n agent: human approval gates on risky tools

Use this when an n8n AI Agent has tools that act on the outside world (send/reply email, create calendar events, message clients, post content). Goal: the agent proposes, a human approves, and the model controls only the arguments you deliberately hand it.

## 1. Build and verify the skeleton first
1. Put the workflow and its credentials in the right project; a credential can look selected in a node yet be unusable if it is not shared with the workflow's project (Home → Credentials → share with project).
2. Start with a Chat Trigger. Send a message before any AI is attached and confirm it appears in Executions. This tests the entry point separately from model behaviour.
3. Add the AI Agent; attach a chat model, then memory. Without memory the agent cannot recall earlier turns. Simple Memory is fine to start; use Postgres when another app must read the chat history. Raise the context-window setting only as far as needed, because past tokens cost money. The Chat Trigger supplies the session ID.

## 2. Attach actions as tools, and restrict arguments
- Put Gmail / Calendar actions as tools under the agent, not as fixed steps after it.
- Delegate only the fields the model really needs. A field is model-filled only if it uses `{{ $fromAI('name') }}`; everything else stays fixed. Example: let the model choose `To` while Subject/Message are fixed.
- Mix fixed text and model text inside one field when needed, e.g. an AI disclosure line + the original request + `{{ $fromAI('message') }}`.
- Configure one authenticated tool, then copy it, to reuse the credential.

## 3. Put instructions where they apply
- Rename tools to clear verbs (e.g. "Send an Email"); the node name is the tool name. Put tool-specific rules (writing style etc.) in the tool description so they travel with the tool.
- System message: identity, purpose, general rules. Start small and add rules only after observed failures. Include: ask for missing information instead of inventing it; never send unresolved placeholders.
- Add `The current date and time is {{ $now }}.` (expression mode) so date-based searches are correct.
- Use field descriptions for ambiguous IDs (thread ID vs message ID). Rename confusing model-facing keys (Calendar `summary` → expose as `title`, describe it as the event title).

## 4. Add the human review gate
1. Decide per tool by consequence: gate sending, replying, event creation; low-risk actions (e.g. archive) may stay ungated by explicit choice.
2. Click the connection between agent and tool → plus button → add human review. Choose the channel (n8n chat, Slack, etc.).
3. Rename the approve button (e.g. "Send"), enable a decline option. Leave "Block User Input" off if the reviewer should be able to reply with corrections (a typed reply denies the call so the agent can retry).
4. On the Chat Trigger set Options → Response Mode = "Using Response Nodes" (streaming fails with review). Then add an explicit final chat "Send a Message" node mapped to `{{ $json.output }}` (the agent returns `output`, not `message`; check test data rather than guessing).
5. Make the review message show the actual proposal, not just the tool name. Inspect with `{{ $tool.parameters.toJSONString() }}`, then write a labelled message using `$tool.parameters.to`, `.subject`, `.message`. One review node per tool type, because argument names differ.
6. Tell the model in the tool description that calls are reviewed before execution, so it stops asking for conversational permission. Only add this after the gate exists.
7. Format dates in previews with `toDateTime()` + `format()` (Luxon). Use Executions → "Copy to editor" to fix previews against real recorded data.

## 5. Operate it
- Set "Limit Wait Time" (e.g. auto-deny after 10 minutes) so pending approvals do not pile up. Whether waiting executions count against the concurrency limit was not confirmed in the source; check the n8n concurrency docs for your setup.
- Route approvals to the right person (a manager/channel), not always back to the requester.
- Scheduled triggers can coexist with gates: the agent runs on its own, sensitive actions still wait for approval.
- No button available (e.g. phone agent)? A model interpreting "yes" becomes part of authorization. Alternative: an Execute Sub-workflow tool "Confirm" that returns true/false into an If node; its safety depends on how the answer is collected.
- Keep action approval separate from workflow-change approval (copy-and-merge or Git environments).
- When the agent grows, split domains into sub-agent tools (email/calendar specialist, GitHub specialist) instead of one crowded agent.

## Common mistakes
- Trusting the chat answer without opening the execution log.
- Delegating every field to the model by default.
- Generic approval text ("agent wants to call tool") that a reviewer cannot judge.
- Forgetting the response node after switching response mode.

Note: exact UI labels come from the talk's edited transcript; on-screen details may differ by n8n version.

Source: Liam McGarrigle (n8n), AI Engineer Europe 2026 — https://www.youtube.com/watch?v=tDArkCqjA-c ; transcript: https://ai.engineer/talks/tDArkCqjA-c-building-your-own-secure-ai-workflows-human