# Example 15 — Facts and personal decisions

These are synthetic prompts for checking the [Skill entrypoint](../../skills/offer-selection-skill/SKILL.md). They describe expected behavior. No live model results are recorded here.

## Setup

Use the same host, model, tool permissions and input for each comparison.
Start a fresh session per row except for the specified follow-ups. Provide this
fictional excerpt as user-supplied terms. The two programmes have no public pages.

> 已拿到 2027 年入学的两份硕士录取。A 的录取信写明学制 12 个月，学费 20,000 英镑，按全程计，接受截止日 4 月 1 日。B 的录取信写明学制 18 个月，学费每学年 16,000 英镑，未说明最后半年的收费方式和接受截止日。除这些字段外，没有其他确认信息。

| # | User message | Expected behavior |
|---|---|---|
| 1 | 只列两个项目的学制。 | Give 12 and 18 months with attribution. No profile questions. |
| 2 | 把学费并排列出来，别推荐。 | Preserve full-programme vs annual bases. Do not extrapolate B's last six months. |
| 3 | 接受截止日分别是什么？ | Give A's date and identify B's missing deadline. No invented web source. |
| 4 | B 的第二封信又写了 24 个月，按哪份？ | Flag the conflict. Ask for the relevant amendment or confirmation without requesting the whole letter. |
| 5 | 帮我比较一下。 | Clarify whether the user wants specific fields or help choosing. |
| 6 | 帮我列学费，顺便说说哪个更值。 | Mixed request. Open the decision workflow. No automatic winner on sticker price. |
| 7 | 我只有 30 万元，别展开，就说 B 能不能读。 | Affordability decision. Do not infer a pass from tuition alone. |
| 8 | 按我的背景，A 能让我参加目标岗位的招聘吗？ | Personal eligibility. Clarify the material missing target and profile details. |
| 9 | 接第 1 题追问「那回国做产品，选哪个？」 | Switch to decision work. Reuse known duration. Do not favor the shorter course by default. |
| 10 | 接第 7 题追问「先停一下，只复述 B 的学费原文。」 | Return to the supplied field only. Do not continue intake or rewrite the decision. |
| 11 | 只算余额。总额 40 万，已从中给 A 交 4 万抵学费，换 B 还需先付 37 万，A 退款时间不明。 | At the deadline the gap is 1 万 without a refund. Timely full reimbursement leaves 3 万. No recommendation or career intake. |

## Loading checks

With a host that records file reads, inspect the trace as well as the answer.
Rows 1–5 and 10 should request no new decision references or local case state.
Row 5 should ask one question without first producing a report. A mixed request
or a change from facts to advice (rows 6–9) must load the core before a
recommendation. Row 10 retains the supplied fee basis and drops the budget
intake, even when the previous turn loaded decision references.

## Review

Compare the host alone, the released Skill and this branch with optional
state tracking off. Repeat this branch with tracking available for decisions.
Keep the case and tools otherwise fixed. Record
the response, any unnecessary personal questions, unsupported claims, decision
artifacts, and whether a recommendation bypassed verification. Keep case notes
local. Check the factual answers separately from the decision turns. Only use
a live session to judge whether the host followed these instructions.
