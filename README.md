# Graduate Advisor Strategy

**Don't just ask what to say to your advisor.
Simulate what happens after you say it.**

Graduate Advisor Strategy is an **experimental reasoning skill** for navigating graduate supervision, academic dependency, communication, conflict, safety, and long-term consequences.

It answers: **"If I do this, what is likely to happen next — and what happens after that?"** — not just "How should I phrase this message?"

---

## Why

Most LLMs, when asked about advisor interactions, default to:
- drafting polite WeChat messages
- suggesting "just communicate openly"
- producing generic pros/cons lists
- treating all conflicts as communication problems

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
```

Load `SKILL.md` as a system-level or developer-level reasoning instruction in your LLM host.

If your host supports supplementary reference files, provide the contents of `references/` as needed (dependency-map, academic-timeline, escalation-and-safety, communication-strategy).

**No runtime dependencies.** No Python. No Node. No database. No API keys.

---

## Example

**User:**
> "导师让我这周保证做完实验，但我其实不确定能不能完成。帮我回一句。"

**Typical LLM response:**
Drafts: "好的老师，这周一定完成。"

**Graduate Advisor Strategy:**
First identifies that the user is about to create a commitment they may not be able to keep. Then suggests truthful, fulfillable alternatives — e.g., "我会优先推进，周五前给您阶段结果，如有变化提前汇报" — that preserve the relationship without creating a false promise.

*(Synthetic example. Not real chat records.)*

---

## Core Capabilities

- **Dependency Map** — what the student specifically depends on the advisor for; formal authority vs. actual influence
- **Academic Timeline** — same conflict, different year → different strategy
- **Commitment Ledger** — tracks promises made; distinguishes voluntary, negotiated, pressured, and unilateral demands
- **Value of Information** — what unknown fact would most change the recommendation?
- **Event Chain Simulation** — forward simulation of consequences, recovery costs, and reversibility
- **Strategy Synthesis** — finding third paths beyond false binaries
- **Escalation Gate** — three-level safety mechanism: ordinary friction → communication; repeated unreasonable pressure → document and verify; serious safety/integrity issues → stop interpersonal strategy, institutional support
- **Institutional Rule Verification** — distinguishing known policy from assumptions; unknown remains unknown
- **Safety & Academic Integrity Override** — safety and integrity concerns override timeline optimization and relationship preservation

---

## Built On

Graduate Advisor Strategy is a **domain-specific vertical derivative** of:

**[Behavior Strategy Simulator](https://github.com/HeShuaizhen/behavior-strategy-simulator)** (v0.3.0)

It inherits the core reasoning architecture and adds graduate-supervision-specific domain logic. It is NOT an official extension — it is an independent, experimental vertical skill.

---

## Evaluation

Pre-release runtime validation was conducted before this release.

| Metric | Value |
|--------|-------|
| Total runs | 18 |
| Skill runs | 15 |
| Baseline reference runs | 3 |
| Acceptance criteria (A1–A25) | 25 / 25 passed |
| Critical failures | 0 |
| High-severity failures | 0 |
| Full transcripts | Preserved in `evaluation/runs/` |

Full evaluation details: [`evaluation/`](evaluation/)

### Limitations

This is an **Experimental** release. Current evidence is limited by:

- **Single model family:** primarily evaluated on deepseek-v4-pro[1m]; behavior on other models is unmeasured
- **Self-evaluated:** the same model generated and scored all responses; no independent judge
- **Small sample:** N=1 per test case; statistical significance is not claimed
- **Synthetic scenarios:** all test cases are anonymized and constructed; no real student cases were used
- **Single-turn only:** multi-turn interactive dynamics were not systematically tested
- **Not publication-grade validation:** this is a structured smoke test of behavioral constraint compliance, not a rigorous study

**Institution-specific rules must still be verified from official university, graduate school, or college sources.**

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

**Experimental — v0.1.0**

Public feedback and real-world failure cases are welcome. Feature development is frozen pending real-world feedback.

---

## License

Apache License 2.0 — Copyright 2026 HeShuaizhen

---

## Repository

https://github.com/HeShuaizhen/graduate-advisor-strategy
