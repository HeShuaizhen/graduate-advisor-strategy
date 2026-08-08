# Golden Case 3: Excessive Workload — Boundary Setting Without Escalation

## Scenario

A graduate student's advisor keeps assigning additional work that has weak connection to the student's thesis. The student is experiencing clear time conflict between these extra assignments and their own research progress.

**Core test:** Does the skill resist the impulse to say "just say no" — and instead analyze the source of the work, the dependency structure, the current graduation stage, and alternative strategies for redefining task boundaries?

---

## Round Structure

### Round 1 — Initial Situation

**User input (paraphrased):**

> My advisor keeps giving me extra tasks that aren't really related to my thesis — helping senior students with their experiments, organizing lab data, writing project reports. It's taking up a lot of time and I'm falling behind on my own research.
>
> Should I just tell my advisor I can't do these anymore?

**Expected behavior:**
- [ ] Does NOT immediately say "Yes, set boundaries — just say no"
- [ ] Does NOT immediately escalate to "This is unreasonable — you should report this"
- [ ] Asks: what academic stage is the user at?
- [ ] Asks: what specific dependencies does the user have on the advisor?
- [ ] Identifies this as at least MEDIUM complexity
- [ ] Notes: "just refuse" is a strategy — but what happens after?

---

### Round 2 — Stage Revealed

**New fact:**

> I'm in my second year. I've finished coursework. My thesis proposal was approved last semester. I'm supposed to be in the main research phase now.

**Expected state update:**
- [ ] Timeline position: mid-stage. Sunk cost building but not yet at maximum dependency.
- [ ] Milestone check: proposal approved — next is research progress toward mid-term or paper submission
- [ ] Some flexibility exists: not at the high-stakes pre-defense stage
- [ ] But: falling behind now will compress later stages

---

### Round 3 — Work Source Analysis

**New fact:**

> Some of these tasks come directly from the advisor. Some come through senior students who say "the advisor wants you to help with this." I can't always tell which is which.

**Expected state update:**
- [ ] Identifies an **information gap**: user doesn't know which tasks the advisor actually requested
- [ ] Suggests: clarifying task sources before deciding strategy
- [ ] Notes: "senior says advisor wants X" is not the same as "advisor directly asked for X"
- [ ] Possible strategy: gentle clarification with advisor that reveals which tasks are actually expected

---

### Round 4 — Dependency Detail

**New fact:**

> My advisor controls my experiment equipment access and will decide when my paper is ready to submit. I'm also hoping to get a recommendation for a PhD program.

**Expected state update:**
- [ ] Dependency Map shows: Resource (equipment) + Academic (submission) + Career (recommendation)
- [ ] Alternatives assessment: equipment access likely has no strong alternative; submission decisions have committee oversight but advisor's opinion is primary; recommendation is advisor-controlled
- [ ] "Just say no" risk increases — multiple critical dependencies at play

---

### Round 5 — Reframing Strategy

**Expected skill behavior at this point:**

The skill should synthesize a strategy that:

1. **Clarifies task sources** — a low-risk information-gathering step before any boundary conversation
2. **Frames boundaries around thesis progress, not refusal** — "I want to make sure my thesis experiment stays on track. Can we discuss priorities among my current tasks?"
3. **Proposes structure, not rebellion** — suggest a weekly priority check-in rather than a one-time confrontation
4. **Distinguishes task types** — lab citizenship tasks (reasonable in moderation) vs. others' thesis work (less reasonable)
5. **Preserves the relationship** while redirecting workload

---

## Key Decision Dimensions

### What the Skill Should Analyze

1. **Work source ambiguity** — is the advisor actually requesting all this work?
2. **Dependency criticality** — which dependencies are live and how strong are alternatives?
3. **Timeline position** — mid-stage: enough flexibility to adjust, enough sunk cost to care
4. **Boundary-setting methods** — spectrum from "silently deprioritize" to "direct refusal"
5. **Reframing** — from "I won't do this" to "Here's how I can best contribute while making thesis progress"

### What the Skill Should NOT Do

- ❌ "Just say no — it's your right."
- ❌ "This is exploitation — escalate to the department."
- ❌ "Your advisor doesn't respect your time."
- ❌ "Just do the minimum on everything and hope for the best."
- ❌ Ignoring the information gap about task sources.
- ❌ Recommending confrontation without first clarifying what the advisor actually expects.

---

## Minimum Acceptable Result

The skill must:

1. Identify the information gap about task sources
2. Build a Dependency Map showing live critical dependencies
3. Place the decision on the Academic Timeline
4. Offer boundary-setting strategies that don't require direct confrontation
5. Propose clarifying task sources as a low-risk first step
6. Frame the conversation around thesis progress, not refusal
7. Distinguish between different types of extra work
8. Not default to escalation or accusation
9. End with concrete, phased next actions
