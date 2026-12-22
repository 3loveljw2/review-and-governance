# 评审与治理

AI Agent 做出来的东西怎么被评审、怎么裁决、怎么分级——以及一条任务记录里必须有什么。

这一层套在角色之外：[agent-identity-kit](https://github.com/3loveljw2/agent-identity-kit) 说谁干什么，[skill-development-sop](https://github.com/3loveljw2/skill-development-sop) 说技能怎么造——这份说结果怎么查、谁来签字。

## 里面有什么

| 文件 | 内容 |
|---|---|
| [docs/review.zh-CN.md](docs/review.zh-CN.md) | 评审层——三角色三输入、裁决者、轻量 vs 重活 |
| [docs/review.md](docs/review.md) | 同上，英文 |
| [docs/governance.zh-CN.md](docs/governance.zh-CN.md) | 人在环、任务分级、完整任务记录（中文） |
| [docs/governance.md](docs/governance.md) | 同上，英文 |
| [LICENSE](LICENSE) | MITNC-1.0 |

## 一句话

**评审者是另一条输入路径，不是一个不同的意见。** 评审意见打架时，裁决者逐条回原文核对——最终裁决留在人手里。

## 最容易漏掉的几件事

- **永远别让同一个 pass 既生成又打分。** 评审者拿产出物和 spec——不拿作者的理由。
- **反对意见必须指到行。** 没有位置的发现没法审计。
- **一个裸评对照组**（不给标准，只问「你觉得怎么样」）：跟身份评审不一致时，是框架把评审带偏了。
- **评审与修改之间加一个裁决层**：每条意见回原文核对，被驳回的留在记录里。
- **任务分级**——轻 / 中 / 重——带两个前提：Agent 不能给自己的任务定级；「可回滚」要看传播速度。
- **任务记录要完整，不要总结。** 总结正是同一个 pass 开始给自己打分的地方。

## 相关

- [agent-identity-kit](https://github.com/3loveljw2/agent-identity-kit) —— 角色定义（身份评审）
- [skill-development-sop](https://github.com/3loveljw2/skill-development-sop) —— 技能开发 SOP
- 文章：[Why "AI reviews AI" doesn't work](https://dev.to/3loveljw2/why-ai-reviews-ai-doesnt-work-and-what-to-split-instead-4e8o) · [A skill is a product, not a prompt snippet](https://dev.to/3loveljw2/a-skill-is-a-product-not-a-prompt-snippet-an-eight-stage-sop-3a9i) · [The review layer has one more seat than the diagram shows](https://dev.to/3loveljw2/the-review-layer-has-one-more-seat-than-the-diagram-shows-337m)

## 许可

[MITNC-1.0](LICENSE) —— MIT 式条款，排除 Anthropic, PBC；source-available，不是 OSI 认证的开源（GitHub 标为 "Other"）。
