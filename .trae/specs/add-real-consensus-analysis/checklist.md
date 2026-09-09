# Checklist

> 标记说明：`[x]` 已验收 / `[ ]` 待验收；`(P1)` 为高优先级规划项
> 最后更新：2026-09-10（同步为纯前端架构；后端已于 2026-07-13 `590397d` 移除）

## 后端（已移除）

> 后端（FastAPI + `/api/analyze` + `/api/analyze/stream` + `PRISM_ANALYZER_API_KEYS` + CORS 白名单）已于 2026-07-13 整体删除，分析改为前端直连。原后端验收项全部作废，见 `.trae/documents/refactor-frontend-direct-analyze-plan.md`。

## 前端架构（frontend/）
- [x] `tsconfig.json` 开启 `strict` + `noUnusedLocals` + `noUnusedParameters` + `noFallthroughCasesInSwitch`
- [x] `npm run typecheck` 通过
- [x] `npm run build` 通过（tsc -b && vite build）
- [x] 状态机在 `store/reducer.ts`（`State`/`Action`/`reducer`/`initState`/`loadModels` 纯函数，无 React 依赖）
- [x] Provider 在 `store/DiscussionContext.tsx` 用 useReducer + useRef（引擎单例），无第三方状态库
- [x] 讨论编排在 `services/discussionEngine.ts`（class `DiscussionEngine`，控制状态 private，5 命令 + 4 回调出口）
- [x] 纯 dispatch 回调用 useCallback 包裹稳定引用
- [x] 组件目录约定：`components/` 放 UI、`services/` 放纯逻辑、`utils/` 放工具、`store/types.ts` 集中类型

## SSE 流式调用（services/api.ts + utils/sse.ts）
- [x] `streamChat()` 以 `stream: true` 前端直连 OpenAI 兼容端点
- [x] `parseSSEStream()` 统一处理跨 chunk buffer / `data:` 前缀过滤 / `[DONE]` 跳过（api.ts 与 analyzer.ts 复用）
- [x] `response.body` 非空检查，null 时抛 `Error('API响应无响应体')`
- [x] reader try/finally 显式释放（`reader.cancel()`）
- [x] streamChat 120s 超时兜底
- [x] 支持 `AbortSignal` 中断，`AbortError` 被上层静默处理（补全消息为已输出部分或 `[已跳过]`）
- [x] `buildAPIHistory()` 拼接 system + 历史 + 当前发言提示，超 22 条截断保头保尾

## 发言者自评前端直连与二级回退（services/analyzer.ts）
- [x] `directStreamAnalysis()` 用 `model.endpoint + model.apiKey` 前端直连自评（复用发言 Key，不经后端）
- [x] 30s 超时 + 外部 abort signal（跳过/重置可中断分析）
- [x] `buildAnalyzerPrompt()` 构造自评 prompt，`priorMessages` 超 5 条仅取最近 5 条
- [x] `parseLabelJson()` 整体解析 + 括号配对扫描（覆盖 evidence 含花括号场景）
- [x] `localHeuristicAnalyze()` Jaccard 2-gram + 阈值 HIGH=0.14 / LOW=0.11（仅前端一份）
- [x] 自评失败/模拟模式回退本地启发式，toast 提示「已使用本地分析（LLM 自评不可用或模拟模式）」
- [x] 第一条 AI 发言作为基准不带标签，从第二条起评估
- [x] 标签 `analyzer` 字段：自评成功为模型名，回退为 `本地启发式`

## 模拟模式（services/simulator.ts）
- [x] `generateSimReply()` 引用上一条 AI 发言前 60 字（去空白）
- [x] 按 `(round - 1) % pool.length` 确定性取模板，同话题可复现
- [x] 首轮首位（无 prevAi）不插入引用片段
- [x] `ModelConfig.simulatorId` 匹配角色模板（deepseek/kimi/glm/qwen），缺失回退 deepseek
- [x] 5 个快速添加模板（DeepSeek/Kimi/GLM/通义千问/Mimo），用户点击 + 按钮添加

## Markdown 渲染与 XSS 防护（utils/markdown.ts + utils/escape.ts + MessageBubble.tsx）
- [x] marked v12 封装，`walkTokens` 对 `type === 'html'` 的 token 调用 `escapeHtml`
- [x] link/image renderer 协议白名单（link: http/https/mailto/tel；image: http/https）
- [x] `href`/`src`/`alt`/`title` 属性经 `escapeHtml` 转义防属性逃逸
- [x] `<script>` / `<img onerror>` / `javascript:` / `data:` 等恶意输入被转义或移除
- [x] `escapeHtml` 纯字符串映射实现（`&`/`<`/`>`/`"`/`'`）
- [x] 思考态（`msg.thinking === true`）走 `escapeHtml` + 打字光标，不经过 marked
- [x] 标签文案：consensus → 「共识 💡」、divergence → 「分歧 ⚡」、neutral → 「中立 ·」

## 安全加固
- [x] 无硬编码 API Key（Key 通过用户输入 + localStorage 持久化，前端直连，不经服务器）
- [x] `response.body` 非空防御检查
- [x] `showToast` 的 setTimeout 用 `toastTimersRef` 追踪，卸载时全部清理
- [x] `dismissToast` 清理对应定时器并从 Map 删除
- [x] `localStorage.setItem` 异常捕获（存储空间满时 toast 提示）
- [x] `loadModels` 运行时校验（非数组/缺 endpoint/model 字段 → 返回空数组）
- [x] localStorage 键从 `aiRoundtable_models` 迁移到 `prism_models`，旧键数据迁移后**移除旧键**

## 编排引擎健壮性（services/discussionEngine.ts）
- [x] 控制状态（active/paused/skipRequested/abortController/token）为 private，不暴露在接口
- [x] 讨论 token 防并发：reset/重启后旧 token 失效，丢弃过期分析与消息
- [x] `reset()` 清空消息 + abort 请求 + 复位状态；Context 侧同步清空输入框
- [x] 分析中 reset：token 变化时丢弃分析结果，避免对已清空消息误打标/误 toast
- [x] 空启用模型：`start()` 后直接 `endDiscussion()` 保持状态一致
- [x] RoleBar 讨论进行中禁用模型切换
- [x] `interject(topic)` 向进行中讨论追加 user 观点

## 文档（README.md / AGENTS.md / docs/）
- [x] `README.md` 功能列表反映纯前端 + 前端直连自评现状
- [x] `README.md` 命令参考表与 `package.json` scripts 一致
- [x] `AGENTS.md` 技术栈/目录/约定为纯前端架构
- [x] `docs/context.md` 架构说明含前端直连分析链路 + 二级回退 + 编排引擎重构
- [x] `docs/testing.md` 测试体系为纯前端（131 用例 / 10 文件）

## 端到端
- [x] 模拟模式发起讨论，第二条起标签由本地启发式产生且无报错
- [x] 真实模式下流式输出逐 token 渲染，可被"跳过"中断
- [x] 真实模式下自评成功标签带「· {模型名}自评」后缀
- [x] 模拟模式多轮讨论连贯（后发言者引用前发言片段）
- [x] Markdown 回复正确渲染（加粗/列表/代码块/引用）
- [x] 含 HTML 标签/危险协议链接的回复被转义或移除，不执行脚本
- [x] 讨论结束后已落定标签不被覆盖

## 观点图谱可视化（P1 规划，待验收）
- [ ] (P1) `d3` 与 `@types/d3` 已安装并出现在 `package.json` dependencies
- [ ] (P1) `components/OpinionGraph.tsx` 已创建，props 接收 messages + tags
- [ ] (P1) 讨论结束后图谱在消息列表上方/侧边渲染
- [ ] (P1) 节点颜色按 label（consensus 绿/divergence 橙/neutral 灰）
- [ ] (P1) 边宽与透明度映射两两 Jaccard 相似度
- [ ] (P1) 节点可拖拽，hover 高亮邻接节点与边
- [ ] (P1) 点击节点 → 消息列表滚动到对应气泡并高亮
- [ ] (P1) 关闭按钮 / 发起新讨论时图谱收起
- [ ] (P1) 窄屏折叠为可展开抽屉
- [ ] (P1) `npm run typecheck` + `npm run build` 通过
- [ ] (P1) `README.md` 功能列表与 `docs/context.md` 已同步图谱组件
