# Offer Selection｜留学 Offer 决策 Skill

**交押金前，先看选了这份录取，毕业时你能多拿出什么。**

Offer Selection 帮已经拿到硕士录取的人做取舍。它从你的经历和目标出发，逐个项目推演毕业时的能力、作品和可申请的机会，再核对资格、费用与时间。最后给出建议、还要核实的事实，以及什么变化会让建议反转。

[快速开始](#快速开始) · [试跑一个案例](#试跑一个案例) · [全部案例](docs/examples/README.md) · [决策方法](docs/DECISION_PHILOSOPHY.md) · [技术架构](docs/ARCHITECTURE.md)

## 同样两份录取，为什么建议会变？

假设你想回国做产品运营。A 排名稍高、课业紧，B 留有实习窗口，还能申请有名额限制的企业项目。两校在目标市场的认可度相当，均满足招聘资格，全程各花 35 万元。

| 现在的你 | 毕业时可能有什么不同 | 怎么选 |
|---|---|---|
| [没有相关实习，也没有作品](docs/examples/01-zero-internship-private-sector.md) | 如果能参加企业项目，B 给你机会在秋招前做出一份可展示的产品分析。A 留给实践的时间较少。 | 暂时倾向 B。交押金前先问清选拔方式、交付时间和落选后的替代机会。 |
| [已有三段相关实习，能讲清自己的贡献](docs/examples/02-strong-internship-equivalence.md) | 你已能证明产品分析能力。再做一个同类项目，对简历的帮助可能很小。 | 两校接近。若 B 能让你独立负责更复杂的业务问题，再考虑优先选 B。 |

这组虚构案例展示了**毕业画像推演**。项目提供机会、你能参加、最终有成果，是三个需要分别判断的问题。

换一个目标，决定性条件也会变。看[国央企的专业限制](docs/examples/04-private-to-soe-goal-switch.md)、[留当地与回国双轨](docs/examples/06-local-stay-dual-track.md)或[就业与读博](docs/examples/07-employment-vs-phd.md)。

## 快速开始

正式支持 **Codex CLI**。在 macOS 或 Linux 的新目录中安装主线版本。

```bash
git clone --branch main --single-branch https://github.com/NextVariable/offer-selection-skill.git
cd offer-selection-skill
bash maintenance/install.sh --platform codex
```

新开一次 Codex 会话。完整决策需要联网研究、本地私有工作目录与 Python 3.10+。仅做离线示例可跳过安装。

[Windows 与其他安装方式](docs/INSTALLATION.md) · [安装固定版 v2.0.1](docs/INSTALLATION.md#安装-v201) · [版本区别](docs/RELEASE_STATUS.md)

## 使用示例

将方括号替换为实际信息。无需上传整封录取信。

> 请用 $offer-selection-skill 帮我在 [学校和项目 A] 与 [学校和项目 B] 之间做决定，都是 [年份] 入学。我本科读经济学，做过一段市场实习，毕业后想回国做产品运营。目标预算 35 万元，最多 45 万元。最早一笔押金 [日期] 截止。我想知道毕业时能补上什么，以及交钱前最该核实哪件事。

也可以从一个小问题开始，或在同一会话中改条件。

| 你问 | 回答范围 |
|---|---|
| 只列两份录取的学制和学费 | 标明出处、币种、按年或全程计费，缺失部分留空说明。 |
| 给 A 交的留位费还没退，付 B 时差多少？ | 分别算退款先到、后到的可用余额和缺口。 |
| 预算上限变成 38 万，建议还成立吗？ | 保留原方案，重算受影响的条件，说明选择为什么变或不变。 |
| 把刚才判断的依据展开 | Full Decision Audit 沿用快速建议的结论，展开费用明细、资格与证据。 |

## 试跑一个案例

**总共便宜 4 万元的项目，注册当天却差 5 万元。** 这是另一组[公开合成案例](docs/examples/13-structured-decision.md)。在仓库根目录用 Python 3.10+ 运行，无需联网或模型。

```bash
python3 skills/offer-selection-skill/scripts/decision.py report docs/examples/offer-demo.case.json docs/examples/offer-demo.decision.json --mode quick
```

A 净支出 54 万元，首笔付款 35 万元，手头只有 30 万元，奖学金要注册后才到账。B 净支出 58 万元，首笔付款 20 万元，实习机会还需确认。把 `quick` 换成 `full` 可以核对账目。程序校验并展示预先写好的判断，不会在本地自动生成建议。

## 能力边界

- **Agent Skill** 提供方法和使用入口。宿主模型查阅原始来源、理解个人目标、判断哪些机会可达。申请成功率、文书代写和工作录用选择不在范围内。
- **决策校验器** 核对金额、资格状态、证据范围和建议是否一致。网页原文能否支持主张仍需实际查阅。
- **轻量 Decision Harness** 按需保存逐项目研究进度、复核证据、恢复中断和隔离假设。普通字段查询无需创建案例。查看[执行与恢复示例](docs/examples/14-v2-harness-real-sources.md)。

已确认不符合资格、证据尚缺、两份接近、都不值得接受，可以得到不同结论。公开案例演示判断过程，不预测就业或录取结果。

[文档导航](docs/README.md) · [兼容性](docs/COMPATIBILITY.md) · [已知限制](docs/KNOWN_LIMITATIONS.md) · [隐私](docs/PRIVACY.md) · [贡献](docs/CONTRIBUTING.md) · [MIT](LICENSE)
