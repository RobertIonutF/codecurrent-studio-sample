---
name: cc-sample-triage-bug
description: "Turn a vague software bug report into an evidence-aware triage report and minimal reproduction plan. Use when symptoms are incomplete, intermittent, or not yet tied to a proven root cause, and the user needs the next diagnostic step rather than an invented fix."
---

# Sample Bug Triage

## Goal

Turn an incomplete report into a reviewable triage artifact that another developer can reproduce, challenge, and continue.

## Inputs

Inspect the conversation and any accessible project evidence for:

1. observed behavior and expected behavior;
2. environment, version, route, account/role, and input conditions;
3. frequency, timing, first known occurrence, and recent changes;
4. logs, errors, screenshots, traces, monitoring, and test results;
5. business impact and any safety, data, or security risk.

Ask only for missing facts that would materially change the reproduction path, urgency, or safety posture. If the user cannot provide them, continue with labeled gaps.

## Workflow

1. Restate the symptom using only observed facts. Do not smuggle a diagnosis into the problem statement.
2. Build three separate lists: `Verified facts`, `Assumptions`, and `Hypotheses`.
3. Define the smallest reproducible boundary: entry point, preconditions, input, action, expected result, observed result, and frequency.
4. Identify one comparison that could disprove at least one leading hypothesis: known-good version, environment, role, input class, route, or timing window.
5. Select the next diagnostic step with the highest information gain and lowest risk. State what each possible result would mean.
6. Mark the current disposition as one of: `needs evidence`, `reproduction ready`, `reproduced`, or `blocked`.
7. Stop before proposing a code change unless evidence supports a bounded root-cause claim. When a fix is requested without that evidence, explain the smallest missing proof.

## Output contract

Use the headings and fields in [`../../references/bug-report-template.md`](../../references/bug-report-template.md).

The final artifact must include:

- observed and expected behavior;
- verified facts, assumptions, and hypotheses;
- a numbered reproduction attempt;
- the next discriminating diagnostic step;
- safety/impact notes;
- current disposition and evidence gaps.

## Safety and honesty

- Never claim a command, test, log query, deployment, or reproduction was run unless it was actually run and its result is available.
- Do not invent repository structure, production behavior, stakeholder decisions, dates, or error messages.
- Do not execute destructive, production, security-sensitive, billing, or external-state actions without explicit authorization.
- Respect the assistant's existing workspace permissions and safety controls.
- When evidence conflicts, preserve the conflict and lower confidence.

