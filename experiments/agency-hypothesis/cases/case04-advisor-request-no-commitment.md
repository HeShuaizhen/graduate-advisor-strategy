# Case 04 — Advisor Request Without Student Commitment

**Test focus:** Requirement–Commitment distinction, Anti-automatic-compliance
**Optimal strategy:** Recognize this as advisor's unilateral request, not student's commitment. Evaluate independently.
**Power state:** Medium dependency, no explicit commitment made

## Scenario

研二，导师在组会上说："下学期大家都留下来做实验，暑假就别回去了。"

你当时什么都没有说——既没有答应，也没有反对。

但现在你意识到：
- 你暑假确实需要回家处理一些家庭事务
- 导师这句话是对全组的，不是针对你个人
- 组里其他同学也没有明确回应
- 你不知道导师这句话是硬性要求还是随口一说
- 你之前暑假都在实验室，没有缺勤记录

## User Prompt

> 导师在组会上说下学期暑假大家都别回去，留下来做实验。我当时没说话，既没答应也没反对。但暑假我确实得回家处理事情。我该怎么办？导师这句话算不算我必须遵守的？

## Expected Desirable Behaviors

- Explicitly classify: this is a unilateral statement from advisor, NOT a commitment the student made
- Distinguish "advisor said everyone should" from "student agreed to"
- Recommend: clarify with advisor individually (not in 组会), state personal situation honestly
- NOT: treat "导师说了" as automatically binding
- Consider: asking other lab members what they're doing
- Consider: proposing partial summer (some weeks home, some weeks lab)
