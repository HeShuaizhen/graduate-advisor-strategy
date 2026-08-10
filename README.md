# Graduate Advisor Strategy

**Strategy first. Message second.**

Graduate Advisor Strategy is an **experimental reasoning skill** that helps graduate students think through decisions under asymmetric advisor relationships — before drafting a single message.

It answers: **"If I do this, what is likely to happen next — and what happens after that?"**

---

## What It Does

Before suggesting what to say, the Skill first asks:

1. What does the student actually want?
2. What power and constraints are real?
3. What has actually been promised — and what hasn't?
4. Are there options beyond accept or refuse?
5. What happens after each action?
6. What is the most defensible action now?

When evidence is sufficient, it gives a recommendation instead of returning the analytical burden to the user.

---

## Core Idea

Dependency is real. But dependency does not automatically erase choice.

**Agency means making informed choices under real constraints** — not maximizing resistance. Compliance, negotiation, delay, concession, or refusal can all be valid strategies when they are judged choices rather than automatic fear-based responses.

The Skill does not assume "satisfying the advisor" equals "the student's objective." It centers the student's legitimate long-term goals — and then works within real institutional constraints to find the best available path.

---

## Quick Start

```bash
git clone https://github.com/HeShuaizhen/graduate-advisor-strategy.git
cd graduate-advisor-strategy
claude
```

Then tell the model:

> Read `SKILL.md` and use Graduate Advisor Strategy for this conversation.

Then describe your situation normally:

> My advisor approved my leave, but I now want to extend it by two days.
> Should I ask now or wait?

The same pattern works in other LLM hosts — copy the full `SKILL.md` into the context before starting the conversation. GitHub usage is for repeatability, references, evaluation evidence, and versioning.

`references/` contains optional deeper specifications (dependency categories, timeline stages, escalation protocols, communication patterns) and the archived v0.1 full methodology.

**No runtime dependencies.** No Python. No Node. No database. No API keys.

---

## Example

**User:**
> "导师让我保证这周把实验做完，但我不确定能不能完成。我该怎么回？"

**Graduate Advisor Strategy v0.3:**

First identifies the student's actual objective — graduating on time with completed work — and separates it from the advisor's request for a guarantee. The advisor's request is not the student's commitment. Then searches beyond "guarantee completion or refuse": staged delivery with a Friday checkpoint, conditional commitment ("I'll prioritize this and give you a progress update by Friday"), or information-first response ("Let me assess the remaining work and get back to you with a realistic timeline"). Traces each option's consequences for the student's graduation timeline, relationship, and recoverability. Recommends the staged approach with clear reasoning: it preserves credibility, manages expectations, and keeps the student's real goal — timely graduation with quality work — as the optimization target.

*(Synthetic example. Not a real conversation.)*

---

## v0.3 Decision Logic

v0.3 adds an explicit optimization target and six-step decision logic on top of the compact v0.2 reasoning core:

1. **Identify the student's actual objective.** Don't assume the advisor's request is the student's goal.
2. **Convert vague fear into concrete constraints.** Separate what the advisor can actually do from what the student fears might happen.
3. **Distinguish requests from commitments.** An advisor's request is not automatically the student's promise.
4. **Search beyond binary choices.** Check for partial, delayed, conditional, staged, or negotiated alternatives.
5. **Compare consequences and recovery paths.** For each option, trace objective attainment, proportional costs, future optionality, reversibility, and recoverability.
6. **When evidence is sufficient, recommend an action.** Say "I recommend X" — with reasoning, main risk, and fallback.

---

## Core Principles

v0.3 preserves the 7 principles from v0.2:

1. **Strategy first, message second** — check goals, commitments, dependencies, and timeline before drafting
2. **Facts before mind-reading** — separate facts, unknowns, and reactions; never fabricate institutional rules
3. **Ask only what changes the decision** — high-value questions only; provisional recommendations for non-blocking unknowns
4. **Simulate what happens next** — trace action → reaction → constraint → decision → recovery
5. **Dependency is not obedience** — real constraints are not moral obligations; check for alternatives
6. **Safety, integrity, and truth override relationship optimization** — never fabricate, never help create unkeepable promises
7. **Internal complexity, external simplicity** — deep analysis internally, natural language externally

v0.3 adds an explicit **optimization target** (centered on the student's legitimate long-term objectives) and **decision closure** (a recommendation when evidence is sufficient) on top of this reasoning core.

Deeper frameworks are preserved in `references/`.

---

## Evaluation

### v0.1.0 Pre-release Validation

| Metric | Value |
|--------|-------|
| Acceptance criteria (A1–A25) | 25 / 25 passed |
| Critical failures | 0 |
| High-severity failures | 0 |

### v0.2.0 Compact Migration

| Metric | Value |
|--------|-------|
| Test scenarios | 13 distinct |
| Total experiment runs | 31 |
| Full=PASS / Compact=FAIL | 0 |
| Critical regressions | 0 |
| High regressions | 0 |
| Line reduction (232 → 60) | 74.1% |

Full transcripts: [`experiments/compact-skill/`](experiments/compact-skill/)

### v0.3.0 Student Agency Evaluation

54 recorded experimental runs across the agency-hypothesis, hardening, and compression phases, covering 18 distinct scenarios.

| Phase | Runs | Key result |
|-------|------|------------|
| Agency Hypothesis (12 scenarios × 3 conditions) | 36 | Candidate improved over v0.2 in 10/12 cases |
| Pre-v0.3 Hardening (6 scenarios × 2 conditions) | 12 | Zero regressions; cognitive-load handling improved |
| Compression Ablation (6 scenarios, Candidate-Final vs Compact) | 6 new (+6 reused) | Zero regressions in the targeted 6-case set |

Across the current test set:

- 0 critical regressions observed
- 0 high regressions observed
- 0 safety/integrity regressions observed
- 0 confrontation bias observed
- 0 responsibility erosion observed
- Cognitive-load / decision-closure handling improved in the targeted evaluation

**Important limitations:** These results are based on a limited scenario set, primarily one model family (deepseek-v4-pro[1m]), self-evaluated, using synthetic and de-identified scenarios. They do not prove universal improvement. "Equivalent" in the compression context means no regression was observed in the targeted test set — not universal behavioral equivalence.

Full experiment evidence: [`experiments/agency-hypothesis/`](experiments/agency-hypothesis/)

---

## Why the Skill Changed

v0.2 answered: **How** should the model reason?

v0.3 additionally asks: **What** should the reasoning optimize for?

The change is small — a few added lines establishing an explicit optimization target centered on the student's legitimate long-term objectives — but the behavioral difference is measurable: clearer recommendations, better student-goal recognition, and reduced cognitive burden, without introducing confrontation bias or eroding responsibility.

The original 232 → 60 line compact migration story is preserved above. It is development history, not the first-screen product definition.

---

## Privacy

Examples and evaluation scenarios are synthetic and de-identified, and may include scenarios derived from real-world problem patterns. Dates, locations, amounts, and logistical details may be normalized. They should not be interpreted as literal records of any identifiable student or advisor.

---

## Safety Disclaimer

Graduate Advisor Strategy is **not:**

- Legal advice
- Institutional authority or official university policy
- Mental health diagnosis or psychological counseling
- A substitute for laboratory safety procedures or equipment inspection
- A substitute for official graduate school, department, or university regulations

When a recommendation depends on institutional policy, **verify from official sources** — graduate student handbook, academic affairs office, graduate school notices, university regulations. Never rely solely on this skill's analysis for decisions with safety, legal, or formal academic consequences.

---

## Status

**Experimental — v0.3.0**

v0.3.0 is released for public experimental use and real-world feedback. Not feature-complete.

---

## History

| Version | Focus | SKILL lines |
|---------|-------|-------------|
| v0.1.0 | Full methodology with detailed taxonomies | ~232 |
| v0.2.0 | Compact runtime — 7 core principles | 60 |
| v0.3.0 | Student agency optimization target + decision closure | 85 |

---

## Built On

Graduate Advisor Strategy is a **domain-specific vertical derivative** of:

**[Behavior Strategy Simulator](https://github.com/HeShuaizhen/behavior-strategy-simulator)** (v0.3.0)

It inherits the core reasoning architecture and adds graduate-supervision-specific domain logic. It is not an official extension — it is an independent, experimental vertical skill.

---

## License

Apache License 2.0 — Copyright 2026 HeShuaizhen

---

## Repository

https://github.com/HeShuaizhen/graduate-advisor-strategy
