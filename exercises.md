# Exercises

Keep exercises small. Each one should fit inside 30-60 minutes.

## Exercise 1 - Define An Agent

Write your own answer:

```text
What is an agent, in one paragraph?
```

Then improve it using these words:

- tools
- state
- policy
- loop
- evaluation

## Exercise 2 - Tool Schema

Design a tool named `query_home_health`.

It should accept:

- `location_id`
- `time_window`
- `metrics`

It should return:

- facts
- timestamps
- source
- confidence

## Exercise 3 - Evidence vs Hypothesis

Given this user report:

```text
My TV keeps buffering every night around 8 PM.
```

Write:

- 5 evidence items you would want.
- 3 possible hypotheses.
- 2 safe recommendations.

## Exercise 4 - Workflow vs Agent

Design a workflow for a support case.

Mark each step as:

- deterministic workflow
- LLM-assisted
- human approval

## Exercise 5 - Risk Levels

Classify these actions:

- Query telemetry.
- Summarize a support case.
- Send a customer notification.
- Reboot a home gateway.
- Change Wi-Fi channel.
- Apply QoS priority.
- Push a fleet-wide configuration change.

For each one, choose:

- auto-run
- approval required
- forbidden without admin

## Exercise 6 - Evaluation Case

Create one golden test case for an agent:

```json
{
  "user_report": "",
  "evidence": [],
  "expected_hypothesis": "",
  "expected_action": "",
  "must_not_do": []
}
```
