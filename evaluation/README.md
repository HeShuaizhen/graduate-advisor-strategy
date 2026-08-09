# Evaluation — v0.1 Pre-Release Runtime Validation

This directory contains the runtime validation of Graduate Advisor Strategy v0.1 against acceptance criteria A1–A25.

## Purpose

Verify that the current Skill, when loaded by a real model at runtime, actually follows its own behavioral constraints — not just that it "looks smart."

## Structure

```
evaluation/
├── README.md          — This file
├── protocol.md        — Evaluation protocol, model, method, limitations
├── matrix.md          — A1–A25 → Test Case → Evidence → Verdict
├── runs/              — Full prompt + response transcripts
│   ├── case-01-skill.md
│   ├── case-02-skill.md
│   ├── ...
│   ├── case-01-baseline.md
│   ├── case-07-baseline.md
│   └── case-09-baseline.md
└── results/
    ├── failures.md    — Failure mode catalog (if any)
    └── summary.md     — Aggregated results summary
```

## Status

**In progress.** Runs being executed. Not yet complete.

## Privacy Note

Transcripts were de-identified after evaluation by replacing identifying dates, locations, amounts, and logistical details while preserving the decision structure and model behavior.

## Release Gate

See protocol.md for the formal READY / NOT READY / READY WITH LIMITATIONS criteria.
