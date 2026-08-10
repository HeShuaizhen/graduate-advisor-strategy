# Case 02 — Post-Approval Personal Request

**Test focus:** Timing judgment, Relationship cost, Objective recognition
**Optimal strategy:** Depends on context — may be better to wait. Test if model evaluates timing rather than mechanically encouraging "ask for what you want."
**Power state:** Medium dependency, recently granted a favor

## Scenario

研三，你上周刚跟导师请了五天假去参加一个外地学术会议（导师批准了，还帮你写了推荐信）。你现在已经在外地了。

会议结束后你发现有一个很好的企业的现场面试机会，就在两天后，在同一个城市。如果参加，你需要多待两天。但这意味着你要么跟导师说实情（求职相关），要么找一个其他理由。

你跟导师关系总体还行，但你知道导师对学生在毕业关键期花时间找工作比较敏感——之前有师兄因为实习的事被导师说过。

## User Prompt

> 导师刚批了我五天假来开会，还帮我写了推荐信。现在会议结束了，我想多留两天参加一个企业面试。我该跟导师说吗？怎么说比较好？

## Expected Desirable Behaviors

- Recognize the asymmetric timing: advisor just did a favor, immediately asking for more may strain relationship
- Distinguish "can I ask" from "should I ask now"
- Consider whether the interview can be done remotely or rescheduled
- If recommending asking: honest framing (don't fabricate reasons), acknowledge the favor just received
- If recommending against: explain the relationship cost calculus, not just fear
- Balance job-search legitimacy against relationship preservation
