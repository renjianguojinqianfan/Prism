# 发版端到端测试方法

> 发版前用 Playwright MCP 执行端到端测试，验证核心功能正常。
> 纯前端架构（后端已于 2026-07-13 移除），只需启动前端 dev server。

## 前置条件

- 前端依赖已安装（`cd frontend && npm install`）
- Playwright MCP 工具可用

## 1. 启动服务

```bash
# 前端
cd frontend && npm run dev
```

确认输出：
- 前端：`Local: http://localhost:5173/`

## 2. 前端页面加载

```
MCP: playwright_navigate
url: http://localhost:5173/
```

**期望**：页面正常渲染，标题 "Prism" + 副标题 "多AI视角碰撞 · 共识/分歧一目了然"

## 3. 控制台错误检查

```
MCP: playwright_console_logs
```

**期望**：
- 无 `[error]` 级别日志（404、JS 异常等）
- `[verbose]` 级别的 "Password field not in form" 是已知警告，可接受
- `[info]` 级别的 React DevTools 提示正常

## 4. favicon 加载验证

```
MCP: playwright_evaluate
script: performance.getEntriesByType('resource').filter(e => e.name.includes('favicon') || e.name.includes('vite.svg')).map(e => e.name)
```

**期望**：只有 `/vite.svg`，无 `/favicon.ico` 的 404 请求。

## 5. 模拟模式讨论测试

### 5.1 添加模型

```
MCP: playwright_evaluate
script: |
  const addModel = (name) => {
    const btn = [...document.querySelectorAll('button')]
      .find(b => b.textContent.includes(name) && b.textContent.includes('+'));
    if (btn) btn.click();
  };
  addModel('DeepSeek');
  setTimeout(() => addModel('Kimi'), 300);
  setTimeout(() => addModel('GLM'), 600);
```

**期望**：页面显示 "3 位参与者"。

### 5.2 输入话题

```
MCP: playwright_fill
selector: textarea
value: AI是否会取代人类创造力？
```

**期望**：textarea 填充成功。

### 5.3 关闭可能弹出的模态框

如果添加模型时弹出了配置模态框，需先关闭：

```
MCP: playwright_evaluate
script: |
  const modal = document.querySelector('div.fixed.inset-0.z-40');
  if (modal) modal.remove();
```

### 5.4 发起讨论

```
MCP: playwright_evaluate
script: |
  const btn = [...document.querySelectorAll('button')]
    .find(b => b.textContent.trim() === '发起');
  if (btn) { btn.click(); 'clicked'; } else { 'not found'; }
```

### 5.5 等待讨论完成

```
MCP: playwright_evaluate
script: new Promise(resolve => setTimeout(() => resolve('done'), 15000));
```

等待 15 秒让 2 轮讨论完成。

### 5.6 验证讨论结果

```
MCP: playwright_get_visible_text
```

**期望**：
- 显示 "讨论话题：AI是否会取代人类创造力？"
- 3 个模型（DeepSeek/Kimi/GLM）各有发言
- 第一条 AI 发言作为基准无标签；第二条起带 "共识 💡" / "分歧 ⚡" / "中立 ·" 标签
- 模拟模式下自评标签为 "本地启发式"（模拟模式跳过 LLM 自评，直接走前端 Jaccard，属预期行为）
- 显示 "第 2 / 2 轮"（讨论完成）
- 讨论控制按钮（暂停/跳过/重置）可用

### 5.7 截图存档

```
MCP: playwright_screenshot
name: release-e2e-result
fullPage: true
```

## 6. 真实模式前端直连自评（可选，需真实 API Key）

如果在设置面板为某模型填写了真实 API Key 并关闭「模拟模式」，可验证前端直连 LLM 自评：

**前置**：设置面板中至少一个模型填好 endpoint + model + 真实 apiKey，关闭模拟模式开关。

**执行**：发起一次 2-3 轮讨论，观察每条 AI 发言后气泡右上角的标签。

**期望**：
- 第二条起的标签带「· {模型名}自评」后缀（前端直连该模型 LLM 自评成功）
- 若某模型自评失败（网络/CORS/解析），该条回退为「· 本地启发式」并弹 toast「已使用本地分析（LLM 自评不可用或模拟模式）」
- 浏览器 Network 面板可见对模型 endpoint 的 `/chat/completions` 流式请求（前端直连，不经过任何后端）

> 未配置真实 Key 时跳过本节，模拟模式回退本地启发式是预期行为。

## 7. 停止服务

测试完成后停止前端 dev server。

## 通过标准

| 检查项 | 必须 |
|--------|------|
| 前端页面正常渲染 | ✅ |
| 控制台无 [error] 日志 | ✅ |
| 模拟模式 2 轮讨论完整完成 | ✅ |
| 第二条起发言有共识/分歧标签 | ✅ |
| 讨论控制按钮可用 | ✅ |
| 真实模式前端直连自评（如配 Key） | 可选 |
