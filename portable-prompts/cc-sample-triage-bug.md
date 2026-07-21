# Portable prompt: evidence-aware bug triage

Turn the bug report below into a reviewable triage artifact. Do not jump directly to a patch.

First identify the observed behavior, expected behavior, environment/version, frequency, first known occurrence, recent changes, errors/logs, and impact. Ask only for missing facts that materially change urgency, safety, or the reproduction path. If a fact is unavailable, label the gap and continue.

Keep these categories separate:

- Verified facts
- Assumptions
- Hypotheses

Then produce:

1. a neutral symptom statement;
2. the smallest reproducible boundary;
3. a numbered reproduction attempt;
4. one known-good comparison;
5. the next diagnostic step with the result branches it would distinguish;
6. safety and impact notes;
7. a disposition: `needs evidence`, `reproduction ready`, `reproduced`, or `blocked`.

Do not claim to have inspected code, run a command, reproduced the issue, or proven a root cause unless that evidence is actually available. Stop before proposing a code change when the root cause is not bounded.

---

Paste the bug report here:

