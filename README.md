# AI Field Notes · 人机协作踩坑与排雷笔记

这里单独记录我平时和 AI 一起写代码、做长程文本生成、搭评测、整理项目时遇到的翻车现场、走过的弯路和后来试出来顺手的解法。

之所以单开一个独立仓库、不塞进具体项目里，是因为具体项目仓更适合放代码、实测和架构本身；这里只留跨项目通用的人机协作经验。有对应公开项目的篇目，文末会单向链回出处仓。

[![Verify Notes](https://github.com/feng46430-cloud/ai-field-notes/actions/workflows/verify.yml/badge.svg)](https://github.com/feng46430-cloud/ai-field-notes/actions/workflows/verify.yml)

---

## 一、AI 写作与长上下文深水区

- **05 · [原生推理不可关闭时，可见思维链为何集体失踪？](./notes/05-native-reasoning-vs-visible-cot-collision.md)**  
  跨模型迁移 13 版适配复盘：语义撞车、网关静默丢参数，以及砍掉单轮 `78%`（`45,306` 字）的规则复读税
- **06 · [写到第 200 轮之后：2.7 倍套话回音室、静态雕塑与记忆“时间态诈尸”](./notes/06-long-context-three-degradations.md)**  
  210 轮 / 36 万字长程生成定量体检出的 3 大底层退化，与 70% 推理规则 + 30% 演化账本的分治解法
- **07 · [把写作约束改成“严格自检表”后：反谄媚变杠精，防跳过变塑料微动作](./notes/07-over-mechanized-checklist-backfire.md)**  
  非对称考核、`for_each` 强遍历陷阱（解法：`none |` 首选项）、4 层叠写偏置，以及 38 命中 / 33 误报的机械化边界
- **08 · [上万字情绪化写作规则书瘦身：上下文位阶分层与“按需激活”](./notes/08-ten-thousand-char-rulebook-refactor.md)**  
  把 `11,864` 字自相矛盾的规则书重构为契约骨架，撤回劫持日常的 `Depth 0` 数值规则，常驻瘦身 `-3,233` 字

---

## 二、评测、审稿与协作工作流

- **01 · [批测报 `98%+` 全绿，实机却玩不下去](./notes/01-fake-98pct-eval-and-injection-vs-expression.md)**  
  评测口径失真（替考、合规灌水、并发掩盖延迟）与“注入率 ≠ 表达率” · 出处：[`starlight-market-ai-npc-blueprint`](https://github.com/feng46430-cloud/starlight-market-ai-npc-blueprint)
- **02 · [整理 GitHub 公开仓的三轮拉扯](./notes/02-github-review-from-hype-to-overcorrection.md)**  
  从放任 AI 吹牛失控，到引入红队后滑向“审稿创伤”，再拉回平实工作台 · 出处：[`ai-engineering-portfolio`](https://github.com/feng46430-cloud/ai-engineering-portfolio)
- **03 · [防“人 + AI 圈地自萌”：动笔前先查外部现实](./notes/03-anti-sycophancy-and-search-before-build.md)**  
  AI 顺着用户捧场容易一起造低配轮子或硬撞已知死胡同（附精排模型负向选型实测） · 出处：[`starlight-market-ai-npc-blueprint`](https://github.com/feng46430-cloud/starlight-market-ai-npc-blueprint)
- **04 · [为什么不让同一个 AI 既写又审，以及规则“捏气球效应”](./notes/04-readonly-reviewer-and-whack-a-mole-rules.md)**  
  独立只读复审拦下异步竞态 Bug；用正向机制替代越叠越胖的禁令黑名单 · 出处：[`ai-engineering-portfolio`](https://github.com/feng46430-cloud/ai-engineering-portfolio/tree/main/03-deterministic-guardrails)
- **21 · [把 `AGENTS.md` 从 3 行软口号调成双层薄宪法与机械门禁](./notes/21-agents-md-evolution-from-3-lines-to-mechanical-gates.md)**  
  项目仓累计 12 次提交与 6 阶段演进：含实测打脸自废旧规、常驻规则 `52.8 KB → 25.7 KB (-51.3%)` 保真脱水、否定“全拆 Skill”权衡、规则准入 4 重滤网与 `G15` 现场拦截 `trigger: always_on` 漏写案 · 出处：[`ai-engineering-portfolio / 03`](https://github.com/feng46430-cloud/ai-engineering-portfolio/tree/main/03-deterministic-guardrails)
- **23 · [从“替身自嗨”到跨厂商“铁面班主任”：AI 协作宪法的二次进化与双系协同路由](./notes/23-cross-vendor-headmaster-and-dual-family-routing.md)**  
  真机 8B 打假后暴露的软口号与单系盲区复盘：不新增常驻文件原地升级 `G12` ELI5 反过载硬限、新增 `/search` 提示词级拒答补全查证、Gemini × Codex 双系分工与周账本，以及 `--mode whip` 跨厂商只读验尸签字票受控红实录 · 出处：[`ai-engineering-portfolio / 03`](https://github.com/feng46430-cloud/ai-engineering-portfolio/tree/main/03-deterministic-guardrails)

---

## 三、LLM 应用管线与多 Agent 架构

- **09 · [思考块草稿击穿渲染管线与 RAG：`O(N)`“留壳藏芯”物理隔离](./notes/09-thinking-block-streaming-isolation.md)**  
  `<thinking>` 误触业务正则和知识库检索的 3 代演进，统一覆盖闭合 / Prefill / 流式未闭合三态 · 出处：[`ai-engineering-portfolio / 05`](https://github.com/feng46430-cloud/ai-engineering-portfolio/tree/main/05-rp-narrative-and-ablation)
- **10 · [多 Agent 写作 4 大反模式：JSON 工具笼、弱指挥强、5 次递归吞正文与串行从众](./notes/10-multi-agent-writing-four-antipatterns.md)**  
  12 次串行压到 4–5 次、解笼恢复纯文本流式直写、隔音室盲投防从众与 Prefix KV Cache 锚定 · 出处：[`ai-engineering-portfolio / 01`](https://github.com/feng46430-cloud/ai-engineering-portfolio/tree/main/01-multi-agent-orchestrator)
- **11 · [让 LLM 管长期状态与当审稿裁判的 5 个反直觉翻车点](./notes/11-llm-state-and-judge-five-pitfalls.md)**  
  空串抹历史、回退楼层留“未来记忆”、裁判解析器把否定句误判为通过的确定性代码锁 · 出处：[`ai-engineering-portfolio / 01`](https://github.com/feng46430-cloud/ai-engineering-portfolio/tree/main/01-multi-agent-orchestrator/mve)
- **20 · [从 3 桶硬开关到 L0/L1 分层迷雾，再到 `<19ms` 离线飞轮门禁实机探针](./notes/20-tiered-fog-and-oid-gate-flywheel-probe.md)**  
  4 桶互斥门禁与 `L0/L1` 分层雾度（`5% → 70%`），固定权限底盘 × 离线数据飞轮实机探针（提速 12 倍、`0` 泄密），及中文口语嵌入扎堆 `0.804` 等 3 个真坑 · 出处：[`starlight-market-ai-npc-blueprint`](https://github.com/feng46430-cloud/starlight-market-ai-npc-blueprint)
- **22 · [掀掉 AI-NPC 的“问答客服壳”：从光棱镜退化复盘到颜料吞噬凝核与快嘴分波涌现](./notes/22-optical-prism-cognition-and-talker-wave-emergence.md)**  
  共享客观动态拓扑灯阵 × 双光源干涉 × 二维 `(P, N)` 与 4 条非对称颜料法则 × Talker 快嘴分波吐字推演实录，附 `10/10` 确定性光学 CI 探针与 9 组跨题材天台抽烟盲盒演变对照 · 出处：[`starlight-market-ai-npc-blueprint`](https://github.com/feng46430-cloud/starlight-market-ai-npc-blueprint)

---

## 四、AI Coding 与跨工具排障暗雷

- **12 · [别急着怪模型不听话：867 绿测里的 7 处假接线与 13 秒配置缓存脑裂](./notes/12-dont-blame-the-model-config-split-brain.md)**  
  零读取假配置、内存快照 13 秒静默覆写磁盘、主线程异步死锁与版本指纹上屏 · 出处：[`ai-engineering-portfolio / 01`](https://github.com/feng46430-cloud/ai-engineering-portfolio/tree/main/01-multi-agent-orchestrator)
- **13 · [AI 编程代理的环境暗雷：硬编码路径规范、后台进程被杀与回滚粒度争议](./notes/13-ai-coding-agent-environment-traps.md)**  
  外源绝对路径卡死沙盒、Windows Job Object 静默杀后台推理服务、CLI 静默截断与拒绝伪造事后分刀回滚 · 出处：[`ai-engineering-portfolio / 04`](https://github.com/feng46430-cloud/ai-engineering-portfolio/tree/main/04-systems-benchmark-and-governance)
- **14 · [当 AI 画出“完美架构图”：一面承诺纯静态网页秒开，一面画了本地 HTTP 服务](./notes/14-physically-contradictory-architecture-diagrams.md)**  
  立项前部署物理审计：砍掉自相矛盾的本地桥接层，提前规避 WebGL 中文输入法、字体体积与穿墙感知死穴 · 出处：[`starlight-market-ai-npc-blueprint`](https://github.com/feng46430-cloud/starlight-market-ai-npc-blueprint)
- **15 · [AI-NPC 真机试玩 6 大翻车点：死词表、空槽死循环、实体串人与反向教演法](./notes/15-npc-dialogue-six-live-playtest-pitfalls.md)**  
  无锁离线 Roslyn 编译、互斥三桶法破 8B 布尔 Yes-Bias、动态 2-gram 防偷漏、玩家实名隔离与双向禁教演法门禁 · 出处：[`starlight-market-ai-npc-blueprint`](https://github.com/feng46430-cloud/starlight-market-ai-npc-blueprint)
- **16 · [当 AI 帮你“修完 Bug”之后：静默瘫痪的死代码、2-gram 误杀与回流的症状黑名单](./notes/16-when-ai-fixes-create-silent-regressions.md)**  
  删上游词表致下游传话/警觉静默失活、3 个 2-gram 高频误杀、门禁回流症状黑名单与全连接脏拓扑底图清理 · 出处：[`starlight-market-ai-npc-blueprint`](https://github.com/feng46430-cloud/starlight-market-ai-npc-blueprint)
- **17 · [GBNF 严格 JSON 掩码把 8B 小模型憋成“25% 破壁复读机”：原生多轮对齐与台词端解笼（25% → 95%）](./notes/17-gbnf-json-mask-crushes-8b-expression.md)**  
  历史拼接诱发复读、S5 去严格 JSON 掩码将破壁率从 `25%` 拉至 `95%`（仅在 S3 16-token 门禁保留严 JSON），以及底座金融 RLHF 边界取舍 · 出处：[`starlight-market-ai-npc-blueprint`](https://github.com/feng46430-cloud/starlight-market-ai-npc-blueprint)
- **18 · [实战排雷手册与跨轮“防翻烧饼”：从 3 类致命雷到独立只读安检](./notes/18-risk-defusal-playbook-and-readonly-qa.md)**  
  方向/合规/架构返工三类致命雷一轮扫雷、Decision Lock 防翻案、独立只读安检拦下 4 类 P0 穿帮与双机同步删档陷阱 · 出处：[`starlight-market-ai-npc-blueprint`](https://github.com/feng46430-cloud/starlight-market-ai-npc-blueprint)
- **19 · [让非技术读者 10 秒看懂复杂 AI 架构：从术语墙到 GitHub 原生矢量动图](./notes/19-visualizing-ai-architecture-within-github-limits.md)**  
  策划首页与白皮书分层、三幕记忆灯阵与三轨水坑赛动图编舞、SVG XML/SMIL 校验坑，以及矢量动图与生图模型的分工边界 · 出处：[`starlight-market-ai-npc-blueprint`](https://github.com/feng46430-cloud/starlight-market-ai-npc-blueprint)

---

## 记录原则

- 只记真实踩过的坑和后来试通的思路，**不代表这套做法就是唯一正解**。
- 每篇保持短小独立，按「现象 → 弯路与拉扯 → 根因与解法 → 出处索引」展开，不贴原始聊天流水账。
- 所有内容均来自个人公开项目或脱敏后的通用工程问题，不含任何在职/过往企业业务信息。
