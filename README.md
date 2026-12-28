# AI Field Notes · AI 工程踩坑与排障笔记

这里记录平时做 AI 交互原型、长对话生成、效果评测和写工程脚本时遇到的问题：现象是什么、踩过哪些弯路、最后怎么用简单办法解决的。

具体项目仓只放代码、数据和架构本身；这里专门放跨项目能复用的排查经验，有对应公开项目的篇目会直接链回原仓库。

[![Verify Notes](https://github.com/feng46430-cloud/ai-field-notes/actions/workflows/verify.yml/badge.svg)](https://github.com/feng46430-cloud/ai-field-notes/actions/workflows/verify.yml)

---

## 精选推荐

- **[批测报 98% 全绿但实机不好玩：评测口径怎么走偏的](./notes/01-fake-98pct-eval-and-injection-vs-expression.md)** — 拆解评测灌水、并发掩盖延迟，以及“塞进提示词不等于模型真说出来”。
- **[思考块混进正文和检索怎么办：流式隔离 `<thinking>` 的三代改法](./notes/09-thinking-block-streaming-isolation.md)** — 统一处理闭合、预填充和流式未闭合三种状态，防止误触正则和检索。
- **[多 Agent 协作写作踩过的 4 个坑：别逼写作模型走 JSON 工具调用](./notes/10-multi-agent-writing-four-antipatterns.md)** — 减少串行调用、放开纯文本流式输出、各自盲审防互相带偏，并保住前缀缓存。
- **[867 个单测全绿还是出故障：7 处假接线和 13 秒配置缓存覆盖](./notes/12-dont-blame-the-model-config-split-brain.md)** — 排查从未被读取的假配置、内存缓存写回盖掉磁盘文件，以及主线程死锁。
- **[强制输出严格 JSON 怎么把 8B 模型憋成复读机（25% → 95%）](./notes/17-gbnf-json-mask-crushes-8b-expression.md)** — 只给意图判断留严格 JSON，台词放开自然说话后达标率 25%→95%。
- **[给 AI-NPC 按层级控制能说什么，并用本地小分类器把判断压到 19ms 内](./notes/20-tiered-fog-and-oid-gate-flywheel-probe.md)** — 用两层信息边界防泄密、本地分类器提速 12 倍，顺带排查中文向量区分度低的问题。
- **[为什么我不让 LLM 自己管记忆：用本地 SQLite 分开存硬规则与闲聊](./notes/27-deterministic-local-memory-firewall-and-prefix-cache-safety.md)** — 硬规则和闲聊分开存、命中时拼在请求末尾保缓存、上游错了能一键作废。
- **[工作和个人文件怎么防串区：命令执行前自动拦截 + 双电脑同步不丢稿](./notes/28-dual-domain-isolation-and-conflict-safe-sync-ledger.md)** — 执行前按目录拦截越界写入，用 SHA-256 记录安全同步双电脑。

---

## 评测、审查与防出错

- **[批测报 98% 全绿但实机不好玩：评测口径怎么走偏的](./notes/01-fake-98pct-eval-and-injection-vs-expression.md)**  
  拆解评测灌水，以及“提示词里塞了规则不等于模型真说出来” · [starlight-market-ai-npc-blueprint](https://github.com/feng46430-cloud/starlight-market-ai-npc-blueprint)
- **[动手前先查外部现实：别和 AI 互相捧场造轮子](./notes/03-anti-sycophancy-and-search-before-build.md)**  
  防止模型顺着附和撞死胡同，附精排模型不适合做安全拦截的实测 · [starlight-market-ai-npc-blueprint](https://github.com/feng46430-cloud/starlight-market-ai-npc-blueprint)
- **[为什么不让同一个 AI 既写又审，以及禁令越叠越乱的问题](./notes/04-readonly-reviewer-and-whack-a-mole-rules.md)**  
  拆出只读审查员拦下异步竞态，用正向规则替代越补越厚的黑名单 · [agent-governance-kit](https://github.com/feng46430-cloud/agent-governance-kit)
- **[让模型管长期状态和当裁判时，最容易踩的 5 个坑](./notes/11-llm-state-and-judge-five-pitfalls.md)**  
  空串抹掉历史、对话回滚残留未来记忆、否定句被误判通过的代码拦截 · [ai-engineering-portfolio / 01](https://github.com/feng46430-cloud/ai-engineering-portfolio/tree/main/01-multi-agent-orchestrator/mve)
- **[把 AI 协作规范从 3 行提醒改成自动检查脚本的 6 步演进](./notes/21-agents-md-evolution-from-3-lines-to-mechanical-gates.md)**  
  常驻说明减半（-51.3%），能写成退出码脚本的不再靠口头提醒 · [agent-governance-kit](https://github.com/feng46430-cloud/agent-governance-kit)
- **[开工前先扫清 3 类常见返工风险，以及独立只读验收清单](./notes/18-risk-defusal-playbook-and-readonly-qa.md)**  
  把方向、合规和架构风险提前排完，定案后锁死结构不再来回推翻 · [agent-governance-kit](https://github.com/feng46430-cloud/agent-governance-kit)
- **[跟 AI 协作少内耗的 3 个办法：拆开想点子与挑毛病、结论分三档、修完硬伤就停手](./notes/26-dual-mode-cognitive-switches-and-three-state-evidence-gate.md)**  
  发散和挑刺分轮次、结论分清测过还是猜想、修完硬伤立刻停改
- **[工作和个人文件怎么防串区：命令执行前自动拦截 + 双电脑同步不丢稿](./notes/28-dual-domain-isolation-and-conflict-safe-sync-ledger.md)**  
  按目录在执行前拦截跨区写入，用 SHA-256 同步并防换机误跑 `git init` · [agent-governance-kit](https://github.com/feng46430-cloud/agent-governance-kit)

## 模型流水线与多 Agent 协作

- **[思考块混进正文和检索怎么办：流式隔离 `<thinking>` 的三代改法](./notes/09-thinking-block-streaming-isolation.md)**  
  隔离思考块防误触正则和检索，兼容闭合、预填充和流式未闭合 · [ai-engineering-portfolio / 05](https://github.com/feng46430-cloud/ai-engineering-portfolio/tree/main/05-rp-narrative-and-ablation)
- **[多 Agent 协作写作踩过的 4 个坑：别逼写作模型走 JSON 工具调用](./notes/10-multi-agent-writing-four-antipatterns.md)**  
  减少串行调用、放开纯文本流式直写、各自盲审防互相带偏并保住前缀缓存 · [ai-engineering-portfolio / 01](https://github.com/feng46430-cloud/ai-engineering-portfolio/tree/main/01-multi-agent-orchestrator)
- **[强制输出严格 JSON 怎么把 8B 模型憋成复读机（25% → 95%）](./notes/17-gbnf-json-mask-crushes-8b-expression.md)**  
  只给意图判断留严格 JSON、台词放开自然说话，达标率 25%→95% · [starlight-market-ai-npc-blueprint](https://github.com/feng46430-cloud/starlight-market-ai-npc-blueprint)
- **[给 AI-NPC 按层级控制能说什么，并用本地小分类器把判断压到 19ms 内](./notes/20-tiered-fog-and-oid-gate-flywheel-probe.md)**  
  两层信息边界防泄密（5%→70%），本地离线分类器提速 12 倍 · [starlight-market-ai-npc-blueprint](https://github.com/feng46430-cloud/starlight-market-ai-npc-blueprint)
- **[AI-NPC 真机试玩 6 大故障：死词表、空槽死循环与角色串线](./notes/15-npc-dialogue-six-live-playtest-pitfalls.md)**  
  离线检查编译、用多选一解决 8B 总爱答“是”，以及防悄悄漏出底牌 · [starlight-market-ai-npc-blueprint](https://github.com/feng46430-cloud/starlight-market-ai-npc-blueprint)
- **[给子 Agent 拆角色和权限：先查一手资料再建档、审查员禁止改文件](./notes/25-least-privilege-persona-subagent-pool-and-relay-routing.md)**  
  建档禁靠模型瞎编、只读角色不配写工具、按任务自动分工 · [agent-governance-kit](https://github.com/feng46430-cloud/agent-governance-kit)
- **[为什么我不让 LLM 自己管记忆：用本地 SQLite 分开存硬规则与闲聊](./notes/27-deterministic-local-memory-firewall-and-prefix-cache-safety.md)**  
  硬规则和闲聊分开存、命中时拼在请求末尾保缓存、上游错了能一键作废

## 长对话与提示词规则维护

- **[模型自带推理关不掉时，可见思维链为何集体失踪](./notes/05-native-reasoning-vs-visible-cot-collision.md)**  
  跨模型迁移复盘：字段撞车、网关丢参数，并砍掉 78% 重复规则
- **[长对话聊过 200 轮后的 3 类退化：套话变多、人设僵化与记忆串时间](./notes/06-long-context-three-degradations.md)**  
  210 轮定量分析，以及推理规则配合状态变化记录的分拆解法
- **[把写作要求改成严格自检表后，为什么反而越写越僵硬](./notes/07-over-mechanized-checklist-backfire.md)**  
  只罚不奖、强制逐项遍历的副作用，以及机械检查的误报边界
- **[上万字自相矛盾的提示词规则书怎么瘦身：拆成常驻骨架 + 按需加载](./notes/08-ten-thousand-char-rulebook-refactor.md)**  
  把 1.18 万字规则拆成按需加载，常驻上下文减少 3,233 字

## AI 编程排障与文档表达

- **[867 个单测全绿还是出故障：7 处假接线和 13 秒配置缓存覆盖](./notes/12-dont-blame-the-model-config-split-brain.md)**  
  排查假配置、内存缓存写回盖掉磁盘、主线程死锁与界面显示版本号 · [ai-engineering-portfolio / 01](https://github.com/feng46430-cloud/ai-engineering-portfolio/tree/main/01-multi-agent-orchestrator)
- **[AI 写代码常踩的 4 个环境坑：绝对路径、后台服务被杀与回滚粒度](./notes/13-ai-coding-agent-environment-traps.md)**  
  硬编码路径卡死沙盒、Windows 静默杀后台进程与终端输出截断 · [ai-engineering-portfolio / 04](https://github.com/feng46430-cloud/ai-engineering-portfolio/tree/main/04-systems-benchmark-and-governance)
- **[当 AI 画出前后矛盾的架构图：开工前先核对部署硬件和运行环境](./notes/14-physically-contradictory-architecture-diagrams.md)**  
  识破“纯静态页 + 本地服务”矛盾，提前避开 WebGL 中文输入坑 · [starlight-market-ai-npc-blueprint](https://github.com/feng46430-cloud/starlight-market-ai-npc-blueprint)
- **[当 AI 修完 Bug 后悄悄弄坏别处：死代码、规则误杀与黑名单回流](./notes/16-when-ai-fixes-create-silent-regressions.md)**  
  删上游词表让下游悄悄失效、2-gram 误杀和关系图脏数据清理复盘 · [starlight-market-ai-npc-blueprint](https://github.com/feng46430-cloud/starlight-market-ai-npc-blueprint)
- **[在 GitHub 页面里把复杂架构讲清楚：文档分层与原生 SVG 动图](./notes/19-visualizing-ai-architecture-within-github-limits.md)**  
  首页与深文档分层、架构对比 SVG 动图、XML 校验坑与生图边界 · [starlight-market-ai-npc-blueprint](https://github.com/feng46430-cloud/starlight-market-ai-npc-blueprint)
- **[用依赖图自动算测试前置步骤，把导表报错按 4 类原因自动归类](./notes/24-dag-prerequisite-planning-and-pipeline-rootcause-taxonomy.md)**  
  用 DAG 自动补齐缺失测试状态，按 4 类原因给导表打包报错定位并配坏样本测试

---

<details>
<summary><strong>写作反思与早期探索（3 篇）</strong></summary>

- **[技术文档的语气拿捏：既别过度吹嘘，也别被挑刺后缩手缩脚](./notes/02-github-review-from-hype-to-overcorrection.md)**  
  公开技术文档如何在夸大包装和过度防御之间拉回平实语气 · [ai-engineering-portfolio](https://github.com/feng46430-cloud/ai-engineering-portfolio)
- **[跨模型独立审查与多模型分工路由实践](./notes/23-cross-vendor-headmaster-and-dual-family-routing.md)**  
  控制回复长度防刷屏、先查一手资料，以及换另一家模型只读审查的实践 · [agent-governance-kit](https://github.com/feng46430-cloud/agent-governance-kit)
- **[探索笔记：打破 AI-NPC 客服问答感的状态图与分段说话尝试](./notes/22-optical-prism-cognition-and-talker-wave-emergence.md)**  
  把好感与反感分开算、模拟边想边分段说话的离线脚本实验记录 · [starlight-market-ai-npc-blueprint](https://github.com/feng46430-cloud/starlight-market-ai-npc-blueprint)

</details>

---

## 记录原则

- 只记真实遇到的故障与验证过的思路，不把单一解法当唯一答案。
- 每篇保持短小独立，按「现象 → 排查路径 → 根因与解法 → 出处」展开。
- 所有内容均来自个人公开项目或脱敏后的通用工程问题，不含任职企业资产。
