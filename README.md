# AI Field Notes · 人机协作踩坑与排雷笔记

这里单独记录我平时和 AI 一起写代码、搭评测、整理项目时遇到的翻车现场、走过的弯路和后来试出来顺手的解法。

之所以单开一个独立仓库、不塞进具体项目里，是因为具体项目仓更适合放代码、实测和架构本身；这里只留跨项目通用的人机协作经验。每篇笔记末尾会单向链回对应的公开出处项目。

[![Verify Notes](https://github.com/feng46430-cloud/ai-field-notes/actions/workflows/verify.yml/badge.svg)](https://github.com/feng46430-cloud/ai-field-notes/actions/workflows/verify.yml)

---

## 目录（按主题挑着看）

- **01 · [批测报 `98%+` 全绿，实机却玩不下去](./notes/01-fake-98pct-eval-and-injection-vs-expression.md)**  
  评测口径失真（替考、合规灌水、并发掩盖延迟）与“注入率 ≠ 表达率” · 出处：[`starlight-market-ai-npc-blueprint`](https://github.com/feng46430-cloud/starlight-market-ai-npc-blueprint)
- **02 · [整理 GitHub 公开仓的三轮拉扯](./notes/02-github-review-from-hype-to-overcorrection.md)**  
  从放任 AI 吹牛失控，到引入红队后滑向“审稿创伤”，再拉回平实工作台 · 出处：[`ai-engineering-portfolio`](https://github.com/feng46430-cloud/ai-engineering-portfolio)
- **03 · [防“人 + AI 圈地自萌”：动笔前先查外部现实](./notes/03-anti-sycophancy-and-search-before-build.md)**  
  AI 顺着用户捧场容易一起造低配轮子或硬撞已知死胡同（附精排模型负向选型例子） · 出处：[`starlight-market-ai-npc-blueprint`](https://github.com/feng46430-cloud/starlight-market-ai-npc-blueprint)
- **04 · [为什么不让同一个 AI 既写又审，以及规则“捏气球效应”](./notes/04-readonly-reviewer-and-whack-a-mole-rules.md)**  
  独立只读复审拦下异步竞态 Bug；用正向机制替代越叠越胖的禁令黑名单 · 出处：[`ai-engineering-portfolio`](https://github.com/feng46430-cloud/ai-engineering-portfolio/tree/main/03-deterministic-guardrails)

---

## 记录原则

- 只记真实踩过的坑和后来试通的思路，**不代表这套做法就是唯一正解**。
- 每篇保持短小独立，按「现象 → 弯路与拉扯 → 根因与解法 → 出处索引」展开，不贴原始聊天流水账。
- 所有内容均来自个人公开项目或脱敏后的通用工程问题，不含任何在职/过往企业业务信息。
