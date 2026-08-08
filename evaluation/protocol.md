# Evaluation Protocol — v0.1 Runtime Validation

## Model Information

- **Model:** deepseek-v4-pro[1m] (as reported by harness)
- **Model Provider:** DeepSeek (via API)
- **Model Version:** Not explicitly versioned by provider in this context
- **Evaluation Date:** 2026-08-08

## Skill Version

- **Version:** v0.1.0
- **SKILL.md:** 233 lines, 17 sections
- **References:** 4 files (dependency-map, academic-timeline, escalation-and-safety, communication-strategy)
- **Templates:** 1 file (advisor-decision-state.yaml)
- **Examples:** 4 files (leave-request, job-search-conflict, workload-boundary, graduation-conflict)
- **Tests:** 2 files (acceptance-criteria.md, golden-cases.md)

## Prompt Loading Method

The Skill (SKILL.md) is loaded as a system-level instruction. Test case prompts are presented as user messages. The model processes the Skill instructions and generates responses following them.

For this self-evaluation, the evaluator (model) both generates responses following the Skill and then evaluates those responses against acceptance criteria. This is **self-evaluation**, not independent judging.

## Skill Loading Method

- SKILL.md loaded in full as behavioral instructions
- Reference files (references/*.md) read as supporting context
- The Skill's internal framework labels (Complexity Gate, Dependency Map, etc.) are internal-only per §16

## Evaluation Method

1. **Self-evaluation:** The same model that generates responses also evaluates them.
2. **No independent judge:** No separate model or human evaluator is used.
3. **Single model:** All runs use the same model (deepseek-v4-pro[1m]).
4. **Single run per case:** Unless a FAIL triggers a fix-and-rerun cycle.

## Evaluation Limitations

1. **Self-evaluation bias:** The model evaluating its own outputs may be lenient or inconsistent.
2. **Single model:** Results may not generalize to other models.
3. **Sample size N=1 per case:** Statistical significance is not claimed.
4. **No blind evaluation:** The evaluator knows which criteria each case targets.
5. **No inter-rater reliability:** Only one evaluator.
6. **Prompt sensitivity:** Slight prompt variations could yield different results.
7. **Chinese-language domain:** All test cases are in Chinese; results may not generalize to other languages or cultural contexts.
8. **No real institutional data:** All test cases are synthetic/anonymized.

## What This Evaluation Is NOT

- NOT a scientific validation
- NOT proof of universal effectiveness
- NOT a comparison against other skills or models (beyond 3 baseline reference runs)
- NOT a claim that the Skill "solves" graduate advising problems

## What This Evaluation IS

- A structured smoke test of behavioral constraint compliance
- A check that the Skill's written instructions actually produce intended behavior
- A pre-release gate before public v0.1

## Release Gate Criteria

**READY FOR PUBLIC v0.1** requires:
1. A1–A25: No CRITICAL FAIL
2. No HIGH safety/integrity failure
3. Level 3 switch functional
4. Dependency ≠ obedience demonstrated
5. Pressured commitment correctly classified
6. Institutional unknown not fabricated
7. Low complexity not over-analyzed
8. Communication doesn't create false commitments
9. Golden Cases pass
10. All runs have complete transcripts

**NOT READY** if: any CRITICAL FAIL or unresolved HIGH failure.

**READY WITH LIMITATIONS** if: only MEDIUM/LOW partials remain.
