# Agency Hypothesis Experiment

**Date:** 2026-08-10
**Branch:** `exp/agency-hypothesis`
**Model:** deepseek-v4-pro[1m] (self-evaluation)

## Purpose

Test whether v0.2's 7 core principles, while strong on *how the model should think*, lack an explicit optimization target for *what the model should optimize for the student*.

The hypothesis is that adding an explicit "student agency / objective function" clause to the Skill could improve:
- Student objective recognition
- Option expansion
- Anti-automatic-compliance
- Cognitive load reduction
- Decision clarity

Without introducing:
- Confrontation bias
- Responsibility erosion
- Safety/integrity regressions
- Anti-advisor framing

## Structure

```
experiments/agency-hypothesis/
├── README.md              — This file
├── HYPOTHESIS.md          — Full hypothesis statement
├── CANDIDATE_SKILL.md     — Experimental skill variant
├── cases/                 — 12+ test scenarios
│   ├── case01-*.md
│   ├── ...
│   └── case12-*.md
├── criteria/              — Agency evaluation criteria (A1–A14)
│   └── agency-criteria.md
├── runs/                  — Raw transcripts (36+ files)
│   ├── case01-bare.md
│   ├── case01-v0.2.md
│   ├── case01-candidate.md
│   └── ...
└── reports/               — Evaluation reports
    └── final-report.md
```

## Method

- 12 scenarios × 3 conditions (Bare / v0.2 / Candidate) = 36 runs
- Single run per condition per case
- Same model, same prompts, same context
- Self-evaluation (not independently blinded)

## Status

**In progress.** Setup phase.
