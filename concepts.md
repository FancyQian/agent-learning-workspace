# Agent Concepts

## Agent

An agent is a system that uses an LLM to decide or assist what to do next, usually with access to tools, state, policies, and feedback.

Short form:

```text
Agent = LLM + Tools + State + Policy + Loop
```

## Tool Calling

Tool calling lets the model request a structured operation instead of only producing text.

Example:

```json
{
  "tool": "query_wifi_metrics",
  "arguments": {
    "location_id": "home_123",
    "window": "last_15_minutes"
  }
}
```

The tool should return facts. The model should not invent facts.

## Context Engineering

Context engineering is the design of what information the model receives, in what structure, and at what time.

Prompt engineering asks:

```text
How do I phrase this instruction?
```

Context engineering asks:

```text
What evidence, history, policy, and state should the model see?
```

## Workflow vs Agent

A workflow is a reliable process.

An agent is a reasoning component inside or beside that process.

Production systems usually need both:

```text
Workflow: collect evidence -> diagnose -> approve -> execute -> validate
Agent: summarize evidence, propose hypotheses, explain next steps
```

## Human-In-The-Loop

Human-in-the-loop means the system deliberately asks a human to review or approve a step.

It is not a weakness. It is a safety and trust mechanism.

Typical risk levels:

- Low risk: auto-run.
- Medium risk: suggest and ask for confirmation.
- High risk: require explicit approval and audit.

## Evaluation

Evaluation measures whether the agent is good enough.

Useful evaluation questions:

- Did it use the right evidence?
- Did it avoid inventing facts?
- Did it choose the right next step?
- Did it follow policy?
- Did it produce a useful explanation?
- Did behavior regress after a prompt/model/tool change?
