# 实践 05｜Pi Agent 源码泛读与功能定位

## 基本信息

- **姓名**：曹紫欣
- **学号**：202430224047
- **GitHub 账号**：`czx666859`
- **团队源码仓库**：`https://github.com/Wolf-F4/pi-hunnu-2026`（Commit：`c3cc91632d0a1950fb122605b190233f2aa0006e`）
- **使用模型**：`deepseek-v4-pro`
- **本地运行环境**：Windows PowerShell，工作目录 `E:\git2\pi-hunnu-2026`

> 在开始本实验前，已通过 `git checkout -- packages/agent/src/agent-loop.ts` 清理实践 04 的调试输出并移除 `practice4.txt`，随后执行 `npm run build:offline` 完成全量纯净编译（`Built packages\coding-agent\dist\bundle (84 files, 9.4 MiB)`）。

---

## A. 单轮交互与工具调用

### A.1 实验准备与实际运行记录

1. 在工作目录 `E:\git2\pi-hunnu-2026` 下创建 `handoff.txt`，使用随机生成的组内标识 `pine-847`：

   ```powershell
   @"
   待办：补充 README 的启动说明
   启动命令：npm run demo -- --profile pine-847
   "@ | Out-File -FilePath .\handoff.txt -Encoding utf8
   cat .\handoff.txt
   ```

   ![创建并检查 handoff.txt](./images/handoff.png)

2. 启动本地构建的 Pi（全新会话）：

   ```powershell
   node .\packages\coding-agent\dist\cli.js
   ```

3. 在交互界面输入（未在提问中透露任何命令内容）：

   > 请用 read 工具读取当前目录的 handoff.txt，原样告诉我待办和启动命令。

4. **实测观察**：
   - 模型在第一轮决策中发起了 **1 次** `read` 工具调用（界面显示 `read handoff.txt`）；
   - 工具返回文件内容后，模型在第 2 次请求中将两行原样输出：
     - `待办：补充 README 的启动说明`
     - `启动命令：npm run demo -- --profile pine-847`
   - 终端统计：`TPS 23.6 tok/s. out 110, in 118, cache r/w 13,440/0, total 13,668, 4.7s`。

   ![A 阶段：单轮交互与 read 工具调用实测截图](./images/stage-a.png)

---

### A.2 图 1：单轮工具调用的代码级时序图

![图 1：单轮工具调用的代码级时序图](./images/diagram1-sequence.png)

<details>
<summary>点击展开图 1 的 Mermaid 源码（diagram1-sequence.mmd）</summary>

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant UI as 交互与会话层<br/>(interactive-mode.ts / agent-session.ts)
    participant AG as Agent 执行层<br/>(agent.ts / agent-loop.ts)
    participant MD as 模型请求层<br/>(sdk.ts / pi-ai 适配器)
    participant RD as read 工具<br/>(read.ts / Node fs)

    U->>UI: 输入读取 handoff.txt 的提示词并回车
    Note over UI: interactive-mode.ts:3325<br/>defaultEditor.onSubmit(text)<br/>→ onInputCallback(text) → getUserInput()
    UI->>UI: interactive-mode.ts:1296 → agent-session.ts:2175<br/>this.session.prompt(userInput)<br/>→ _preparePrompt() → _startRun()
    UI->>AG: agent-session.ts:1982<br/>this.agent.prompt(messages)

    Note over AG: agent.ts:382 Agent.prompt()<br/>→ runPromptMessages() (line 441)<br/>→ runAgentLoop() (agent-loop.ts)
    AG->>AG: agent-loop.ts:251<br/>runLoop() → streamAssistantResponse()

    Note over AG,MD: 第 1 次模型请求：分析意图并决策调用 read 工具
    AG->>MD: agent-loop.ts:412<br/>streamFunction(config.model, llmContext, options)
    Note over MD: sdk.ts:422 streamFn<br/>→ modelRuntime.streamSimple()<br/>→ @earendil-works/pi-ai 适配层请求远端模型
    MD-->>AG: 远端模型流式返回事件 (toolcall_start/delta/end)<br/>生成含 toolCall(read, path="handoff.txt") 的 AssistantMessage

    AG-->>UI: emit({ type: "message_update", message })
    Note over UI: interactive-mode.ts:3526 subscribeToAgent()<br/>→ handleEvent() case "message_update" (line 3649)<br/>创建 ToolExecutionComponent 并 this.ui.requestRender()

    Note over AG: agent-loop.ts:268 检测到 toolCalls.length > 0<br/>→ executeToolCalls() (line 518)
    AG->>RD: 调用工具 execute(_id, { path: "handoff.txt" })
    RD->>RD: read.ts:267-272<br/>resolveReadPathAsync() → ops.access()<br/>→ detectImageMimeType() 返回 undefined (文本文件)
    Note over RD: read.ts:301 判断<br/>ops.createReadStream && isStreamableRange(offset, limit)<br/>满足条件：走流式读取 (不走 ops.readFile 全文缓冲)
    RD->>RD: read.ts:81-91 readLocalFileChunks()<br/>fsOpen(path, "r") + handle.createReadStream()<br/>→ selectLinesFromStream() (line 142) 逐块解码
    RD-->>AG: 返回 ToolResultMessage (handoff.txt 两行内容)
    AG->>AG: agent-loop.ts:284<br/>currentContext.messages.push(result)

    Note over AG,MD: 第 2 次模型请求：携带工具结果生成最终回答
    AG->>MD: agent-loop.ts:251 & 412<br/>while (hasMoreToolCalls) → streamAssistantResponse()<br/>→ streamFunction() → modelRuntime.streamSimple()
    MD-->>AG: 远端模型流式返回文本 (text_delta ... stopReason="stop")

    loop 流式片段刷新 (message_update)
        AG-->>UI: emit({ type: "message_update", message })
        UI->>UI: interactive-mode.ts:3649-3681<br/>streamingComponent.updateContent(msg, true)<br/>this.ui.requestRender()
    end

    AG-->>UI: emit({ type: "message_end", message })
    Note over UI: interactive-mode.ts:3685 case "message_end"<br/>streamingComponent.updateContent(msg, false)<br/>清理 pendingTools 并 this.ui.requestRender()
    UI-->>U: 终端显示 read 工具结果及原样待办与启动命令
```

</details>

---

### A.3 代码级调用路径与关键机制核对

1. **输入入口（`interactive-mode.ts` → `agent-session.ts`）**
   - 用户按下回车后，触发 `packages/coding-agent/src/modes/interactive/interactive-mode.ts` 第 3325 行的 `this.defaultEditor.onSubmit = async (text: string) => { ... }`。
   - 非 `/` 斜杠命令的普通提问走第 3516 行 `this.onInputCallback(text)`，将文本交给主交互循环中的 `await this.getUserInput()`（line 1294），随后第 1296 行调用 `await this.session.prompt(userInput)`。
   - 进入 `packages/coding-agent/src/core/agent-session.ts` 的 `AgentSession.prompt()`（line 2175），先经过 `_preparePrompt()`（line 2215，校验模型与鉴权）再进入 `_startRun()`（line 1956）。

2. **启动 Agent 循环（`agent.ts` → `agent-loop.ts`）**
   - `_startRun()` 在 `agent-session.ts:1982` 调用 `await this.agent.prompt(messages)`。
   - `packages/agent/src/agent.ts` 的 `Agent.prompt()`（line 382）规范化消息后调用 `runPromptMessages()`（line 441），通过 `runAgentLoop()`（line 446）进入 `packages/agent/src/agent-loop.ts`。
   - `runLoop()` 在 `while (hasMoreToolCalls || ...)` 循环中先调用 `streamAssistantResponse()`（`agent-loop.ts:251`）。

3. **模型边界与 `read` 工具文件读取方式核对（流式读取 vs 缓冲区读取）**
   - **模型请求边界**：`streamAssistantResponse()`（`agent-loop.ts:390`）执行上下文转换 `convertToLlm` 后，在第 412 行调用 `streamFunction(config.model, llmContext, ...)`。该函数在 `packages/coding-agent/src/core/sdk.ts:412` 注入，第 422 行转发给 `modelRuntime.streamSimple(...)`，最终由 `@earendil-works/pi-ai` 适配器向远端 `deepseek-v4-pro` 发起流式请求并回传事件流。
   - **`read` 工具执行边界**：当模型返回含 `toolCall(read)` 的消息后，`runLoop()`（`agent-loop.ts:268`）通过 `executeToolCalls()`（`agent-loop.ts:518`）触发 `packages/coding-agent/src/core/tools/read.ts` 的 `execute()`（line 245）。
   - **流式读取核对结论**：`defaultReadOperations` 同时提供了 `readFile: fsReadFile` 与 `createReadStream: readLocalFileChunks`。在读取文本文件（`detectImageMimeType` 返回 `undefined`）时，`read.ts:301` 会判断：
     ```ts
     ops.createReadStream && isStreamableRange(offset, limit)
     ```
     由于本次读取 `handoff.txt` 未传特殊 `offset`/`limit`，`isStreamableRange` 为 `true`，**实际走的是流式分块读取**：通过 `readLocalFileChunks()`（`read.ts:81`，内部调用 `fsOpen(path, "r")` 与 `handle.createReadStream()`）配合 `selectLinesFromStream()`（`read.ts:142`）使用 `TextDecoder` 逐块解码并只缓存截断窗口内的行，**不会一次性把整文件读入内存缓冲区**；仅当读取图片（`read.ts:277`）、传入小数 `offset`/负 `limit` 等非流式范围，或自定义 `ReadOperations` 未实现 `createReadStream` 时，才回退到 `ops.readFile`（`selectLinesFromBuffer()`, `read.ts:130`）缓冲区读取。
   - 工具结果返回后，`agent-loop.ts:284` 执行 `currentContext.messages.push(result)`，循环进入下一 turn 再次请求模型汇总输出。

4. **显示回复（`interactive-mode.ts` 事件订阅）**
   - `InteractiveMode` 在 `subscribeToAgent()`（`interactive-mode.ts:3525`）订阅 `this.session.subscribe(...)`，事件统一交由 `handleEvent(event)`（line 3531）分发：
     - **`case "message_update":`（line 3649）**：更新 `this.streamingComponent.updateContent(this.streamingMessage, true)`，若发现 `toolCall` 则创建或更新 `ToolExecutionComponent` 并加入 `chatContainer`，最后调用 `this.ui.requestRender()`（line 3681）实时刷新终端；
     - **`case "message_end":`（line 3685）**：调用 `this.streamingComponent.updateContent(this.streamingMessage, false)`（line 3698）完成流式消息定稿并再次触发 `this.ui.requestRender()`，用户看到最终回复。

---

## B. 恢复上次会话，继续写 README

### B.1 双分支实测记录与结果对比

使用同一模型 `deepseek-v4-pro` 与同一工作目录 `E:\git2\pi-hunnu-2026`，分别测试 `-c`（`--continue`）和 `/new`：

- **共同提示词**：
  > 接着上次的待办，给 README 起草一条启动说明，写出交接单里的完整启动命令。只用这次会话已有的信息。不要调用工具。如果缺少命令，请直接说明。

| 对比维度 | 左分支：退出后用 `-c` 恢复旧会话（B1） | 右分支：界面内用 `/new` 新建会话（B2） |
| :--- | :--- | :--- |
| **启动/切换操作** | 退出 Pi 后执行 `node .\packages\coding-agent\dist\cli.js -c` | 在当前会话输入 `/new` 回车（输出 `✓ New session started`） |
| **终端可见历史** | 终端顶部保留 A 阶段聊天记录 | 界面清空为全新空白会话 |
| **是否调用工具** | **未调用任何工具** | **未调用任何工具** |
| **模型回答核心内容** | 直接起草了 `## 启动` 说明，准确写出了完整启动命令 `npm run demo -- --profile pine-847` | 回复“这个会话里没有交接单的内容……因此我无法起草启动说明：缺少交接单里的完整启动命令” |
| **底部状态栏统计** | `↑244 ↓338 R20k CH98.2% $0.003`（累计上下文） | `↑80 ↓285 R6.7k CH98.8% $0.002`（从零重新累计） |
| **机制结论** | 证明 `-c` 将 A 阶段的完整对话与工具结果注入了新进程上下文 | 证明 `/new` 清空了上下文，模型严格受限于空会话历史 |

1. **B1 实测截图（`-c` 恢复旧会话）**：

   ![B1 阶段：-c 恢复旧会话实测截图](./images/stage-b1.png)

2. **B2 实测截图（`/new` 新建空白会话）**：

   ![B2 阶段：/new 新建会话实测截图](./images/stage-b2.png)

---

### B.2 图 2：恢复旧会话和新建会话的对照图

![图 2：恢复旧会话和新建会话的对照图](./images/diagram2-session.png)

<details>
<summary>点击展开图 2 的 Mermaid 源码（diagram2-session.mmd）</summary>

```mermaid
flowchart TD
    START(["A 阶段结束：Pi 已通过 read 读取 handoff.txt<br/>并原样回答了待办与启动命令 pine-847，会话已写入 .jsonl"])

    START --> L1["左分支：恢复旧会话 -c<br/>退出 Pi 后在当前目录运行<br/>node packages/coding-agent/dist/cli.js -c"]
    START --> R1["右分支：新建会话 /new<br/>在当前 Pi 交互界面输入 /new 并回车"]

    L1 --> L2["main.ts:479 parsed.continue<br/>调用 SessionManager.continueRecent()<br/>定位并打开 A 阶段保存的最新会话文件"]
    L2 --> L3["sdk.ts:210 buildSessionContext()<br/>从会话文件重建 existingSession.messages<br/>包含 A 阶段提问、read 工具调用与结果、模型回答"]
    L3 --> L4["用户输入：接着上次的待办，给 README 起草一条启动说明，<br/>写出交接单里的完整启动命令。只用这次会话已有的信息。不要调用工具。"]
    L4 --> L5["streamAssistantResponse() 请求模型：<br/>把【恢复的 A 阶段历史消息 + 本次提问】一起发给模型"]
    L5 --> L6["实测结果 B1：未调用工具<br/>模型直接引用恢复历史中的 npm run demo -- --profile pine-847<br/>成功起草 README 启动说明"]

    R1 --> R2["interactive-mode.ts:3429 text === '/new'<br/>调用 handleClearCommand() → runtimeHost.newSession()"]
    R2 --> R3["agent-session-runtime.ts:238 SessionManager.create()<br/>重建全新 AgentSession 与 Agent 实例<br/>新会话聊天历史 messages 为空，输出 ✓ New session started"]
    R3 --> R4["用户输入完全相同的提问：<br/>接着上次的待办，给 README 起草一条启动说明……不要调用工具。"]
    R4 --> R5["streamAssistantResponse() 请求模型：<br/>仅把【本次提问】发给模型（历史中无 A 阶段启动命令）"]
    R5 --> R6["实测结果 B2：未调用工具<br/>模型回答缺少交接单里的完整启动命令，无法起草"]
```

</details>

---

### B.3 会话恢复与重置的源码对照

1. **`-c`（`--continue`）恢复旧会话链路**
   - CLI 启动参数解析后，`packages/coding-agent/src/main.ts:479` 命中 `if (parsed.continue)`，调用 `SessionManager.continueRecent(cwd, sessionDir)`（line 480）。
   - `packages/coding-agent/src/core/session-manager.ts:1811` 的 `continueRecent()` 通过 `findMostRecentSession()` 定位当前工作目录在 `~/.pi/agent/sessions/...` 下最近写入的 `.jsonl` 会话文件，并加载文件中的条目树。
   - `packages/coding-agent/src/core/sdk.ts:210` 调用 `const existingSession = sessionManager.buildSessionContext()`，从持久化记录还原出消息数组 `existingSession.messages`，并在第 409 行通过 `initialState: { ..., messages: existingSession.messages }` 注入 `Agent` 实例。因此 B1 中模型无需再次调用 `read`，直接从历史消息即可读出 `npm run demo -- --profile pine-847`。

2. **`/new` 新建会话链路**
   - 在 `interactive-mode.ts:3429` 的 `onSubmit` 中，当 `text === "/new"` 时直接拦截为内置交互命令（不进入 `this.session.prompt()`），调用 `await this.handleClearCommand()`（line 3431）。
   - `handleClearCommand()`（`interactive-mode.ts:7117`）调用 `await this.runtimeHost.newSession()`（line 7120）。
   - `packages/coding-agent/src/core/agent-session-runtime.ts:226` 的 `newSession()` 通过 `SessionManager.create(this.cwd, sessionDir)`（line 239）初始化一个全新的空白会话管理器，再调用 `teardownCurrent("new", ...)` 与 `createRuntime(...)` 替换掉旧的 `AgentSession` 和 `Agent`，最后在 UI 渲染 `✓ New session started`（`interactive-mode.ts:7125`）。由于新会话 `messages` 为空且提示词禁止调用工具，模型在 B2 中无法凭空获知启动命令，只能如实声明缺少命令。

---

## C. 源码泛读与后续修改位置速查

| 功能模块 | 核心入口文件与函数 | 适合修改的场景 |
| :--- | :--- | :--- |
| **终端输入与斜杠命令拦截** | `packages/coding-agent/src/modes/interactive/interactive-mode.ts` (`defaultEditor.onSubmit`, line 3325; `handleClearCommand`, line 7117) | 新增内置 `/命令`、修改输入预处理或快捷键行为 |
| **交互事件渲染与流式刷新** | `packages/coding-agent/src/modes/interactive/interactive-mode.ts` (`subscribeToAgent` -> `handleEvent`, lines 3525-3705) | 调整 `message_update` / `message_end` 的 TUI 排版或工具卡片显示 |
| **会话运行前准备与生命周期** | `packages/coding-agent/src/core/agent-session.ts` (`prompt`, line 2175; `_preparePrompt`, line 2215; `_startRun`, line 1956) | 增加输入钩子、权限校验、压缩触发或扩展拦截 |
| **Agent 多轮循环与工具调度** | `packages/agent/src/agent.ts` (`Agent.prompt`, line 382) 与 `packages/agent/src/agent-loop.ts` (`runLoop`, `streamAssistantResponse`, `executeToolCalls`) | 修改工具并发/串行策略、最大轮次控制、消息回写逻辑 |
| **模型适配与请求发送** | `packages/coding-agent/src/core/sdk.ts` (`streamFn`, line 412) 与 `@earendil-works/pi-ai` (`modelRuntime.streamSimple`) | 接入新模型协议、修改请求头/payload 转换或缓存预热 |
| **`read` 工具与文件读取策略** | `packages/coding-agent/src/core/tools/read.ts` (`execute`, line 245; `readLocalFileChunks`, line 81; `selectLinesFromStream`, line 142) | 调整单次读取行数/字节上限、截断提示或特定格式解析 |
| **会话持久化与 `-c` / `/new` 恢复** | `packages/coding-agent/src/main.ts` (`parsed.continue`, line 479)、`session-manager.ts` (`continueRecent`, `buildSessionContext`)、`agent-session-runtime.ts` (`newSession`) | 修改会话存储路径、分支裁剪或启动恢复策略 |
