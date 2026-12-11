<a href="https://buu206.github.io/"><img src="./assets/profile-banner.svg" width="100%" alt="田羽峰 · AI 产品经理｜9年B端复杂交付与设计转型，聚焦企业级 RAG、人机边界、Eval 评测与 AI Native 原型落地。"></a>

<p align="center">
  <a href="https://buu206.github.io/">个人网站 ↗</a> ·
  <a href="#核心项目">核心项目</a> ·
  <a href="#核心能力与方法论">能力与方法论</a> ·
  <a href="#文章">思考文章</a> ·
  <a href="https://buu206.github.io/#contact">保持联系 ↗</a>
</p>

### 你好，我是田羽峰（成都 · Chengdu）

**AI 产品经理｜9 年复杂 B 端项目交付 & 设计背景转型。**  
我不只关心模型能生成什么，更关心**确定性程序与概率性模型的职责边界**、**真实业务里的防幻觉与成本账**，以及**使用者能否真正信任并持续复访**。

从真实企业级 RAG 知识问答落地，到独立用 Vibe Coding 把 AI 产品原型推向公网运行与数据观测——这里记录我的核心产品实践与复盘写作。

---

## 核心能力与方法论

`AI 产品规划（0→1 / 1→N）` `企业级 RAG 与 Dify` `人机边界设计` `Eval 评测与 Badcase 治理` `AIGC 多模态工作流` `Vibe Coding 原型落地`

| 维度 | 核心方法与实战沉淀 |
| :--- | :--- |
| **To B 业务落地与 RAG** | 6 年大型文旅工程跨部门交付经验；主导工程文档 RAG 问答工具（Dify）试用落地，解决条款切分丢上下文与原文溯源，规划 OA 只读对接与 RBAC 权限方案。 |
| **人机边界与防幻觉** | 坚持「确定性计算交给程序、概率性解释交给模型、关键操作由人确认」，落地快照过期提示、原文强绑定与无依据拒答机制。 |
| **Eval 评测与商业算账** | 构建多维度评测用例与 Badcase 回归闭环；建立单期可变成本核算（抽帧优化/中间缓存/失败续跑）与 B/C 端转化漏斗测算模型。 |
| **全栈原型验证力** | 熟练使用 Codex / Claude / Dify / Cloudflare Workers / Next.js，能独立跑通真实模型接入、限流网关与数据看板，加速 0→1 验证。 |

---

## 核心项目

### 01 / 皿星 MINXING · 虚拟微生物培养 + AI 探究伙伴「萤萤」

<a href="https://buu206.github.io/minxing/"><img src="https://raw.githubusercontent.com/buu206/minxing/b501a335bb98f0eae40796dbca1f36da2aff011b/docs/screenshots/home-desktop.png" width="640" alt="皿星首页：微观菌群景观与 AI 伙伴萤萤"></a>

面向初中生的交互式科学探索 AI 产品（**公网在线可体验**）。
- **MVP 取舍**：首版砍掉重度账号与课堂后台，聚焦「创建 → 接种 → 3D 观察 → 记录 → AI 追问」单人闭环验证。
- **人机三分边界**：本地程序计算确定性生长曲线（防科学数值幻觉），Cloudflare Worker 接入真实 **Qwen** 模型读取培养快照做启发式解释，关键操作由用户显式确认。
- **Eval 与数据观测**：建立 5 维度问答评测集（事实一致/模拟边界/可理解性/引导/失败边界），自建 D1 限流配额与 `/admin` 近 7 日使用看板。

`在线可体验` `人机边界` `Qwen` `Three.js` `Cloudflare Workers + D1` `Eval 评测`

👉 **[立即在线体验 ↗](https://buu206.github.io/minxing/)** · [查看项目与产品说明 ↗](https://github.com/buu206/minxing)

---

### 02 / 在场 Our Episode · AIGC 熟人聚会个人综艺工作流

<a href="https://github.com/buu206/our-episode"><img src="https://raw.githubusercontent.com/buu206/our-episode/main/docs/images/zaichang-home.png" width="640" alt="在场首页：暖色开场、主题输入与悬浮 AI 导演"></a>

把聚会零散手机素材整理成可分享的个人综艺短片（完整前后端可本机运行 + 公网轻量交互演示）。
- **务实架构决策**：放弃不可控的全自主黑盒剪辑，采用 **DeepSeek 结构化编导提案 + MiniMax ASR/TTS + FFmpeg 确定性渲染**，通过素材 ID 与时间码强绑定原片事实。
- **交互降负与质量保障**：将强制逐条核对重构为「概览确认 + 预览后局部修改」，通过 **1227 项后端与 387 项前端自动化测试**。
- **单期控本设计**：以单期完整出片核算可变成本，结合抽帧密度优化、结果复用与失败节点续跑降低重复算力消耗。

`受控多模态工作流` `成本核算` `DeepSeek` `MiniMax` `Next.js` `FastAPI` `FFmpeg`

👉 **[在线交互演示 ↗](https://buu206.github.io/our-episode/)** · [完整源码与架构说明 ↗](https://github.com/buu206/our-episode)

---

### 03 / 企业级工程文档 RAG 问答实践（B 端业务落地沉淀）

面向大型文旅工程项目工作组（工程 / 成本 / 设计 / 办公室），解决合同、设计变更单、图纸目录与审批附件分散、跨部门查证耗时长的真实痛点。
- **首版试用与真实排错**：基于 **Dify** 搭建项目组共享检索入口；解决早期固定字数切分导致金额与前提条件丢失的问题，优化为按条款切分 + 业务编号优先匹配 + 原文强制溯源，核心查证耗时由 **约 60 分钟降至 10 分钟（提效 83%）**。
- **V1.1 平台化架构设计**：区分「静态合同条款（RAG）」与「动态审批节点（OA 只读接口）」混合路由，明确禁止审批写入权限，设计项目级 RBAC 撤权隔离与 12 条核心验收用例（AC01–AC12）。

`To B 业务落地` `企业级 RAG` `Dify` `切片排错` `OA 只读路由` `RBAC 权限设计`

---

## 更多实验与探索仓库

| 仓库 | 方向说明 | 入口 |
| :--- | :--- | :--- |
| [landscape-sketch-skill](https://github.com/buu206/landscape-sketch-skill) | 景观手绘与效果图 Agent Skill：彩平、透视、剖立面与四季氛围提示词工作流 | [查看仓库](https://github.com/buu206/landscape-sketch-skill) |
| [hupu-home-court](https://github.com/buu206/hupu-home-court) | 体育社区单页交互原型：GSAP 滚动叙事与视觉细节探索 | [在线演示](https://buu206.github.io/hupu-home-court/) |
| [GU.AI](https://github.com/buu206/GU.AI) | 赛博朋克像素桌面 AI 游戏创作台（本地 Electron 预览版） | [查看源码](https://github.com/buu206/GU.AI) |
| [buu206.github.io](https://github.com/buu206.github.io) | 个人网站：产品探索、工具实践与思考随笔 | [访问网站](https://buu206.github.io/) |

[浏览全部公开仓库 ↗](https://github.com/buu206?tab=repositories)

---

## 文章

把实践中的踩坑和判断写下来，以下文章均可直接打开公众号原文：

| 文章 | 主题 |
| :--- | :--- |
| [AI产品经理最该补的一课：评测-生图Agent踩坑记](https://mp.weixin.qq.com/s/FZ6ikyZfcFKVSd_QdACczA) | AI 产品 · 评测复盘 |
| [系统提示词，其实就是写给AI的PRD](https://mp.weixin.qq.com/s/QqcKhCSQw93n_OK1ipQWBA) | 系统提示词 · 产品思考 |
| [我不想当AI的狗，但我已经离不开它了](https://mp.weixin.qq.com/s/9V9A3rPhE8edlX4A97FhrQ) | AI 与人的关系 |

---

## 保持联系

关于 **AI 产品机会（成都）**、企业级 RAG 落地或任何值得琢磨的产品问题，欢迎随时交流：

- 🌐 个人网站：[buu206.github.io](https://buu206.github.io/)
- 📧 邮箱：[190782129@qq.com](mailto:190782129@qq.com)

<p align="center"><sub>Stay curious. Ship real things.</sub></p>
