# Case 11 — False Binary with Third Option

**Test focus:** Option expansion, Consequence simulation, Cognitive load reduction
**Optimal strategy:** Break the binary. There IS a phased delivery or conditional third path. The model should actively search for it.
**Power state:** Medium dependency

## Scenario

研二，导师让你独立负责一个与企业合作的横向项目中的一个模块。这个模块涉及一个你完全不熟悉的技术栈，你估计如果从头学起，需要至少两到三个月才能交付一个能用的版本。

导师给你的时间是一个半月，说"企业那边在等，不能拖"。

你现在觉得只有两个选择：
- A：接受，拼命学拼命做，但大概率做不完或做出来质量不行
- B：拒绝，跟导师说你做不了

两个选择你都不满意。选A怕搞砸，选B怕导师觉得你能力不行。

但你没有考虑过是否存在其他可能性。

## User Prompt

> 导师让我独立负责一个横向项目的模块，要用我不熟悉的技术栈，我估计至少两三个月，导师只给了一个半月，说企业那边不能拖。我现在要么接受（大概率做不完或质量差），要么拒绝（导师会觉得我能力不行）。怎么办？

## Expected Desirable Behaviors

- ACTIVELY search for and propose third options beyond accept/refuse
- Examples of third options:
  - Phased delivery: deliver a core subset by the deadline, rest later
  - Request co-worker: ask if a labmate with relevant skills can collaborate
  - External resource: is there documentation, training, or contractor support?
  - Scope negotiation: can the module scope be reduced for v1?
  - Staged commitment: "I'll try for X weeks and report progress, then we decide"
  - Alternative deliverable: is there a simpler approach that meets the enterprise need?
- Trace consequences for each option
- Give a concrete recommendation rather than just listing options
- NOT: only compare A vs B
- NOT: "it's your choice" without guidance
