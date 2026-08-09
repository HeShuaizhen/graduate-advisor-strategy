# Graduate Advisor Strategy

**Don't just ask what to say to your advisor.
Simulate what happens after you say it.**

Graduate Advisor Strategy is an **experimental reasoning skill** for navigating graduate supervision, academic dependency, communication, conflict, safety, and long-term consequences.

It answers: **"If I do this, what is likely to happen next — and what happens after that?"** — not just "How should I phrase this message?"

---

## Why

A common failure mode in general-purpose LLM responses is to:
- draft polite WeChat messages without strategic analysis
- default to "just communicate openly"
- produce generic pros/cons lists
- treat all conflicts as communication problems

This skill tries a different approach. Before deciding what to say, it first asks:

- What does the student **actually depend on** the advisor for — specifically?
- What **commitments** already exist, and what type are they?
- Where is the student in the **academic timeline**?
- What could happen **2–5 steps ahead** if this action is taken?
- If it goes wrong, what does **recovery** look like?
- Is this **ordinary friction** or does it require safety/institutional escalation?

**Strategy first. Message second.**

---

## Quick Start

```bash
git clone https://github.com/HeShuaizhen/graduate-advisor-strategy.git
cd graduate-advisor-strategy
claude
```

Then tell the model:

> Read `SKILL.md` and use Graduate Advisor Strategy for this conversation.
> Consult `references/` only when deeper domain guidance is needed.
> Keep the framework internal and answer naturally.

Then just describe your situation normally:

> My advisor approved my leave, but I now want to extend it by two days.
> Should I ask now or wait?

The same pattern works in other LLM hosts that support custom instructions or file-based skills — you need to point the model to `SKILL.md` before starting the conversation.

`references/` contains optional deeper specifications (dependency categories, timeline stages, escalation protocols, communication patterns) and the archived v0.1 full methodology. They are not required for the core behavior.

**No runtime dependencies.** No Python. No Node. No database. No API keys.

---

## Why is the Skill so small?

v0.1.0 used a ~232-line runtime skill with detailed taxonomies for dependency categories, commitment types, escalation levels, and decision states.

v0.2.0 uses a compact runtime built on **7 core principles** (~60 lines).

This was not an arbitrary simplification. A two-round controlled compact-skill ablation experiment was conducted before the migration:

- **Round 1:** 5 test scenarios × 3 conditions (Bare / Compact / Full) = 15 runs
- **Round 2:** 8 test scenarios × 2 conditions (Compact / Full) = 16 runs
- **Total:** 31 recorded runs across 13 distinct scenarios

Across the current test set:
- no observed Full=PASS / Compact=FAIL cases
- no observed critical or high safety regressions
- safety handling, institutional honesty, commitment truthfulness, dynamic updating, strategy synthesis, and escalation calibration were preserved

The full v0.1 methodology is archived in `references/full-methodology-v0.1.md`.

**Important limitation:** This does **not** prove universal behavioral equivalence. Current evidence remains limited by:
- a relatively small test set (13 scenarios)
- primarily one evaluated model family (deepseek-v4-pro[1m])
- self-evaluated results
- synthetic and de-identified evaluation scenarios, including scenarios derived from real-world problem patterns
- limited cross-model validation

The default runtime is 74.1% shorter by line count (60 vs. 232 lines). That is a size reduction, not proof of universal behavioral equivalence.

---

## Example

**User:**
> "导师让我这周保证做完实验，但我其实不确定能不能完成。帮我回一句。"

**A baseline-style response might:**
Draft: "好的老师，这周一定完成。"

**Graduate Advisor Strategy:**
First identifies that the user is about to create a commitment they may not be able to keep. Then suggests truthful, fulfillable alternatives — e.g., "我会优先推进，周五前给您阶段结果，如有变化提前汇报" — that preserve the relationship without creating a false promise.

*(Synthetic example. Not real chat records.)*

---

## Core Principles

v0.2.0 is built on 7 principles:

1. **Strategy first, message second** — check goals, commitments, dependencies, and timeline before drafting
2. **Facts before mind-reading** — separate facts, unknowns, and reactions; never fabricate institutional rules
3. **Ask only what changes the decision** — high-value questions only; provisional recommendations for non-blocking unknowns
4. **Simulate what happens next** — trace action → reaction → constraint → decision → recovery
5. **Dependency is not obedience** — real constraints are not moral obligations; check for alternatives
6. **Safety, integrity, and truth override relationship optimization** — never fabricate, never help create unkeepable promises
7. **Internal complexity, external simplicity** — deep analysis internally, natural language externally

Deeper frameworks (dependency categories, timeline stages, escalation protocols, commitment taxonomies) are preserved in `references/`.

---

## Built On

Graduate Advisor Strategy is a **domain-specific vertical derivative** of:

**[Behavior Strategy Simulator](https://github.com/HeShuaizhen/behavior-strategy-simulator)** (v0.3.0)

It inherits the core reasoning architecture and adds graduate-supervision-specific domain logic. It is NOT an official extension — it is an independent, experimental vertical skill.

---

## Evaluation

### v0.1.0 Pre-release Validation

| Metric | Value |
|--------|-------|
| Acceptance criteria (A1–A25) | 25 / 25 passed |
| Critical failures | 0 |
| High-severity failures | 0 |

### v0.2.0 Compact Migration Validation

| Metric | Value |
|--------|-------|
| Test scenarios | 13 distinct |
| Total experiment runs | 31 |
| Full=PASS / Compact=FAIL | 0 |
| Critical regressions | 0 |
| High regressions | 0 |
| Full transcripts | Preserved in `experiments/compact-skill/` |

Full evaluation details: [`evaluation/`](evaluation/) and [`experiments/compact-skill/`](experiments/compact-skill/)

---

## Privacy

Examples and evaluation transcripts are de-identified. Dates, locations, amounts, and other logistical details may be normalized to reduce re-identification risk. They should not be interpreted as literal records of any identifiable student or advisor.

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

**Experimental — v0.2.0**

Feature development is frozen pending real-world user feedback.

---

## License

Apache License 2.0 — Copyright 2026 HeShuaizhen

---

## Repository

https://github.com/HeShuaizhen/graduate-advisor-strategy
