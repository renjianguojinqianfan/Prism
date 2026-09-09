# 棱镜 (Prism) 能力规格 Spec

> change-id: `add-real-consensus-analysis`
> 最后更新：2026-09-10（同步为「纯前端 SPA + 发言者自评前端直连 + 二级回退」架构；后端已于 2026-07-13 `590397d` 整体移除，编排逻辑已于 2026-08-13 重构为 class-based `DiscussionEngine`）

## Why

棱镜（Prism）定位为"多 AI 视角碰撞 · 共识/分歧一目了然"的讨论台。项目经历四个演进阶段：
1. **初版单 HTML 原型**（`index.html`，保留对照）：四个模型串行发言，共识/分歧标签为 Mock。
2. **真实共识/分歧分析（后端代理）**：曾新增 FastAPI 后端，基于关键词 Jaccard 2-gram 相似度给出真实标签；此阶段已废弃。
3. **React + TypeScript 迁移**（`frontend/`，当前主版本）：组件化重构、SSE 流式输出、Markdown 渲染、模拟模式多轮连贯、安全加固。
4. **去后端 + 分析改前端直连**（当前架构）：删除整个 FastAPI 后端，分析（发言者自评）改为浏览器端直连模型 API，复用发言 Key；回退链路从三层简化为两层。SSRF/Key 泄漏攻击面随后端退出调用链而消除。

本 Spec 现作为项目**当前能力规格 + 未来规划**的单一事实来源，覆盖已落地能力与 P1 规划项。

## What Changes

### 已落地（Implemented）
- **纯前端架构**：React 18 + TypeScript（strict）+ Vite + Tailwind CSS；状态管理用 Context + useReducer，无第三方状态库，无后端
- **SSE 流式发言**：`streamChat()` 浏览器端直连各家 OpenAI 兼容 `/v1/chat/completions`（`stream: true`），逐 token 渲染并支持 AbortController 中断；未配 Key 的模型自动跳过
- **发言者自评 + 前端直连 + 二级回退**：每条 AI 发言结束后，由该发言者自己的 LLM 对自己发言做共识/分歧/中立评估，`directStreamAnalysis()` 用 `model.endpoint + model.apiKey` 前端直连（与 `streamChat` 同链路），累积 SSE delta 后用 `parseLabelJson` 解析。第一条 AI 发言作为基准不带标签，从第二条开始评估。二级回退：前端直连 LLM 自评失败 → 前端 `localHeuristicAnalyze`（Jaccard 2-gram + 阈值 0.14/0.11）
- **编排引擎（2026-08-13 重构）**：`services/discussionEngine.ts` 为 class-based `DiscussionEngine`，控制状态（active/paused/skipRequested/abortController/token）为 private，接口仅 `start / togglePause / skip / reset / interject` 五个命令，副作用经 4 个回调出口（onMessage / onUpdate / onDispatch / onToast）交给 `DiscussionContext.tsx`
- **状态机纯函数化**：`store/reducer.ts` 承载 `State` / `Action` / `reducer` / `initState` / `loadModels`（含运行时校验），无 React 依赖
- **SSE 解析公共化**：`utils/sse.ts` 的 `parseSSEStream` 统一处理跨 chunk buffer / `data:` 前缀过滤 / `[DONE]` 跳过，`api.ts` 与 `analyzer.ts` 复用
- **无预设模型 + 快速添加模板**：`PRESET_MODELS` 为空，用户自填 + 5 个快速添加模板（DeepSeek/Kimi/GLM/通义千问/Mimo），模板只预填端点/模型名/角色设定，API Key 仍由用户手填；模型列表为空时首次进入自动展开配置面板
- **模拟模式多轮连贯**：`generateSimReply()` 引用上一条 AI 发言片段，按 `(round-1) % pool.length` 确定性取模板；`ModelConfig.simulatorId` 关联角色模板（deepseek/kimi/glm/qwen），用户改名不影响匹配，缺失时回退 deepseek
- **Markdown 渲染 + XSS 防护**：marked v12 + `walkTokens` 转义 HTML token + link/image renderer 协议白名单（http/https/mailto/tel），思考态走纯文本转义 + 打字光标
- **模型复选框选择器**：默认全选，可自由勾选参与讨论的模型；讨论进行中禁用切换
- **讨论控制**：暂停/继续、跳过当前发言者、一键重置、插话（interject）、Markdown 导出
- **Key 安全管理**：发言与分析 Key 均通过用户输入 + localStorage 持久化（key `prism_models`，自动迁移自 `aiRoundtable_models`），前端直连模型 API，Key 不经过任何服务器
- **健壮性加固**：`response.body` 非空防御、reader try/finally 显式释放、streamChat 120s 超时兜底、directStreamAnalysis 30s 超时 + 外部 abort signal、setTimeout 定时器追踪与卸载清理、localStorage.setItem 异常捕获、loadModels 运行时校验、buildAPIHistory 超长历史截断、parseLabelJson 括号配对扫描（覆盖 evidence 含花括号）

### 规划中（Planned, P1）
- **观点图谱（D3 力导向图）**：讨论结束后在消息列表上方/侧边渲染节点-边视图，节点 = 每条 AI 发言，边 = 两两 Jaccard 相似度，颜色映射 consensus/divergence/neutral。用户已明确要求引入 D3（豁免 AGENTS.md "禁止图表库"约束）。**当前未落地**：`package.json` 无 d3 依赖，`components/` 无 OpinionGraph.tsx

## Impact

- 受影响 specs：本 Spec 为项目唯一 spec
- 受影响代码：
  - `frontend/src/`（React+TS 全量，含 store/services/utils/components/config）
  - `README.md`、`AGENTS.md`、`docs/context.md`、`docs/testing.md`（文档同步）
  - `index.html`（早期原型，保留对照，分析逻辑同步为前端直连，不再演进）
- 已移除：整个 `backend/` 目录（FastAPI + httpx + pytest，2026-07-13 `590397d`）

## ADDED Requirements

### Requirement: SSE 流式聊天
系统 SHALL 通过 `streamChat()` 以 SSE 方式浏览器端直连 OpenAI 兼容端点，逐 token 回调更新消息内容，并支持 `AbortSignal` 中断。

#### Scenario: 正常流式
- **WHEN** 真实模式下调用某模型且 `response.ok`
- **THEN** 逐 token 拼接 `fullContent` 并通过 `onDelta(delta, full)` 回调，气泡实时渲染，`[DONE]` 结束

#### Scenario: 响应体缺失
- **WHEN** `response.body` 为 null
- **THEN** 抛出 `Error('API响应无响应体')`，由上层 catch 转为 toast 错误提示

#### Scenario: 用户跳过
- **WHEN** 用户点击"跳过"触发 `abortController.abort()`
- **THEN** 流式读取中断，`AbortError` 被静默处理（补全消息为已输出部分或 `[已跳过]`，thinking 置 false），不弹错误 toast

#### Scenario: 超长历史截断
- **WHEN** `buildAPIHistory` 拼接后历史超过 22 条
- **THEN** 保留 system 提示 + 最近 20 条历史 + 末尾 user 提示，防止超长上下文

### Requirement: 发言者自评前端直连与二级回退
系统 SHALL 在每条 AI 发言结束后，由该发言者自己的 LLM 对自己发言做共识/分歧/中立评估，通过 `directStreamAnalysis()` 用 `model.endpoint + model.apiKey` 浏览器端直连（复用发言 Key，不经过后端）。第一条 AI 发言作为基准不带标签，从第二条开始评估。自评失败时回退到前端 `localHeuristicAnalyze`（Jaccard 2-gram + 阈值 0.14/0.11）。

#### Scenario: 第一条发言作为基准
- **WHEN** 讨论进行中且当前消息是第一条 AI 发言
- **THEN** 跳过分析，消息不携带 `tag`，后续发言以此为基准进行对比

#### Scenario: 发言者自评成功
- **WHEN** 第二条及以后发言结束，真实模式下该模型已配 `apiKey`，前端直连其 LLM 成功返回合法 JSON
- **THEN** `parseLabelJson` 解析出 `{label, evidence}`，前端写入 `msg.tag`，`analyzer` 字段为发言者模型名，气泡标签附加「· {模型名}自评」子文案

#### Scenario: 自评失败回退到前端 Jaccard
- **WHEN** 真实模式下 LLM 自评失败（HTTP 非 2xx / 无 body / 网络异常 / 解析失败 / 超时 / 未配 Key）或处于模拟模式
- **THEN** 回退到前端 `localHeuristicAnalyze`（Jaccard 2-gram + 阈值 HIGH=0.14 / LOW=0.11）写入 `msg.tag`，`analyzer` 字段为 `'本地启发式'`，并弹 toast「已使用本地分析（LLM 自评不可用或模拟模式）」

#### Scenario: 模拟模式直接走 Jaccard
- **WHEN** 处于模拟模式（`simulate === true`）
- **THEN** 跳过 LLM 自评调用，直接用前端 `localHeuristicAnalyze`（与发言模拟一致，不产生真实 API 调用）

#### Scenario: 前文上下文裁剪
- **WHEN** `priorMessages` 超过 5 条
- **THEN** `buildAnalyzerPrompt` 仅取最近 5 条作为对比上下文构建 prompt，避免 token 超限

#### Scenario: 分析可被中断
- **WHEN** 分析进行中用户点击"跳过"或"重置"
- **THEN** 外部 abort signal 触发 `directStreamAnalysis` 内部 AbortController 中止；若讨论已被重置/重启（token 变化），丢弃分析结果，避免对已清空消息误打标/误提示

### Requirement: 讨论编排引擎
系统 SHALL 用 class-based `DiscussionEngine` 承载讨论编排，控制状态为 private 实现，对外仅暴露 5 个命令，副作用经 4 个回调出口。

#### Scenario: 命令接口
- **WHEN** 调用方需要控制讨论
- **THEN** 通过 `start(config)` / `togglePause()` / `skip()` / `reset()` / `interject(topic)` 五个命令控制，无法直接读写 active/paused/skipRequested/abortController/token 等控制状态

#### Scenario: 副作用出口
- **WHEN** 引擎需要产生副作用（推消息/更新消息/dispatch 状态/弹 toast）
- **THEN** 经 `onMessage` / `onUpdate` / `onDispatch` / `onToast` 四个回调出口交给 `DiscussionContext.tsx`，测试只需 mock 这 4 个回调即可覆盖编排路径

#### Scenario: 重置清空输入
- **WHEN** 用户点击"重置"
- **THEN** 引擎 abort 当前请求、清空消息与 token、复位所有讨论状态；Context 侧同步清空输入框

#### Scenario: 空启用模型
- **WHEN** `start()` 时启用模型数为 0
- **THEN** 直接 `endDiscussion()` 保持状态一致，不进入讨论循环

### Requirement: 模拟模式多轮连贯
系统 SHALL 在模拟模式下让后发言模型引用前一条 AI 发言的前 60 字，保证多轮对话连贯。

#### Scenario: 有前序 AI 发言
- **WHEN** `generateSimReply()` 找到 `prevAi`
- **THEN** 模板内插入「刚才{modelName}提到「{lastPoint}」」片段

#### Scenario: 无前序 AI 发言（首轮首位）
- **WHEN** 未找到 `prevAi`
- **THEN** 模板内不插入引用片段，正常输出首轮观点

#### Scenario: 角色模板匹配
- **WHEN** 模型的 `simulatorId` 为 deepseek/kimi/glm/qwen 之一
- **THEN** 取对应角色模板池；缺失或未知时回退 deepseek 模板池；按 `(round-1) % pool.length` 确定性取模板

### Requirement: Markdown 渲染与 XSS 防护
系统 SHALL 用 marked 渲染 AI 回复的 Markdown，并通过 `walkTokens` 对 `type === 'html'` 的 token 调用 `escapeHtml` 转义，link/image renderer 对 `href` 做协议白名单校验，防止 XSS。

#### Scenario: 正常 Markdown
- **WHEN** AI 回复含加粗/列表/代码块/引用
- **THEN** 经 marked 渲染为 HTML，通过 `dangerouslySetInnerHTML` 注入气泡

#### Scenario: 含 HTML 标签的恶意输入
- **WHEN** 回复含 `<script>alert(1)</script>` 或 `<img onerror=...>`
- **THEN** `walkTokens` 将 HTML token 文本转义为纯文本，不执行脚本

#### Scenario: 危险协议链接
- **WHEN** 回复含 `[x](javascript:alert(1))` 或 `![x](data:image/png;base64,...)`
- **THEN** link 的 `href` 被置空（仅允许 http/https/mailto/tel），image 整个被移除（仅允许 http/https），`href`/`src`/`alt`/`title` 属性经 `escapeHtml` 转义防属性逃逸

#### Scenario: 思考态
- **WHEN** `msg.thinking === true`
- **THEN** 走 `escapeHtml(content) + '<span class="typing-cursor"></span>'`，不经过 marked

### Requirement: 定时器与内存清理
系统 SHALL 追踪 `showToast` 创建的所有 setTimeout，在组件卸载或手动关闭 toast 时清理，避免卸载后 setState。

#### Scenario: 组件卸载
- **WHEN** Provider 卸载
- **THEN** `toastTimersRef` 中所有定时器被 `clearTimeout` 并清空 Map

#### Scenario: 手动关闭 toast
- **WHEN** 用户点击关闭按钮触发 `dismissToast(id)`
- **THEN** 对应定时器被清理并从 Map 删除

### Requirement: localStorage 键迁移与运行时校验
系统 SHALL 将模型配置存储键从旧品牌名 `aiRoundtable_models` 迁移到 `prism_models`，首次读取时自动迁移旧键数据，并对解析结果做运行时校验。

#### Scenario: 首次加载存在旧键
- **WHEN** `prism_models` 不存在但 `aiRoundtable_models` 存在
- **THEN** 读取旧键数据写入新键并移除旧键

#### Scenario: 新键已存在
- **WHEN** `prism_models` 已存在
- **THEN** 直接读取新键，不触发迁移

#### Scenario: 损坏数据
- **WHEN** 存储值非法 JSON，或解析结果非数组，或存在条目缺 `endpoint`/`model` 字符串字段
- **THEN** 返回空数组，不抛错；模型列表为空时设置面板自动展开

## PLANNED Requirements (P1)

### Requirement: 观点图谱可视化
系统 SHALL 在讨论结束后提供 D3 力导向图视图，将发言关系可视化。**（当前未落地）**

#### Scenario: 图谱渲染
- **WHEN** 讨论结束且 `streamAnalyzeMessage()` 产出 tags
- **THEN** 渲染力导向图：节点 = 每条 AI 发言（颜色按 label），边 = 两两 Jaccard 相似度（边宽/透明度映射 score），可拖拽、可 hover 高亮邻接节点

#### Scenario: 图谱与列表联动
- **WHEN** 用户点击图谱某节点
- **THEN** 消息列表滚动到对应气泡并高亮

#### Scenario: 图谱关闭
- **WHEN** 用户点击关闭或发起新讨论
- **THEN** 图谱收起，不阻塞列表交互

> 注：本 Requirement 涉及引入 D3 依赖，已获用户明确授权，豁免 AGENTS.md "禁止引入图表库"约束。

## MODIFIED Requirements

### Requirement: 前端架构
原单 `index.html` 文件改为 React + TypeScript + Vite 工程化项目（`frontend/`），组件按 `components/`、纯逻辑按 `services/`/`utils/`、类型集中在 `store/types.ts`、状态机在 `store/reducer.ts`（纯函数），Provider 在 `store/DiscussionContext.tsx` 用 useReducer + useRef 管理，讨论编排在 `services/discussionEngine.ts`（class 引擎）。

### Requirement: 共识/分歧标签来源
原 Mock 策略（第一条共识/最后一条分歧）→ 后端代理三级回退 → 现为**前端直连二级回退**：第一条 AI 发言作为基准不带标签，从第二条起由发言者自己的 LLM 前端直连自评（`directStreamAnalysis`）；自评失败时回退到前端 `localHeuristicAnalyze`（Jaccard 2-gram + 阈值 0.14/0.11）。标签内附加「· {analyzer}自评」子文案以区分自评成功（模型名）与回退路径（`本地启发式`）。

## REMOVED Requirements

### Requirement: 固定 Mock 标签策略（第一条共识/最后一条分歧）
**Reason**：与产品核心价值"真实多视角碰撞"不符，仅作为初版占位
**Migration**：CSS 类 `.msg-tag.consensus/.divergence/.neutral` 保留，逻辑层由 `streamAnalyzeMessage()` 统一接管

### Requirement: 后端代理分析（`POST /api/analyze/stream` + `POST /api/analyze` + `PRISM_ANALYZER_API_KEYS` + CORS 白名单）
**Reason**：分析只需复用发言模型的 Key 即可前端直连，后端代理层冗余；删除后端可消除 SSRF 攻击面、简化部署（仅静态托管）、降低维护成本
**Migration**：2026-07-13 `590397d` 删除整个 `backend/`；`streamAnalysis`/`fetchAnalysis` 由 `directStreamAnalysis` 替代；三级回退简化为二级；`PRISM_ANALYZER_API_KEYS` / `VITE_ANALYZE_ENDPOINT` / `PRISM_CORS_ORIGINS` 等后端环境变量全部移除
