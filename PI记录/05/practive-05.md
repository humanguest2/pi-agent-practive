# 实践课5：Pi Agent 源码泛读与功能定位

- **姓名 / 学号**：〔填写〕
- **个人仓库**：〔填写〕
- **小组代码仓库**：`https://gitee.com/pinhaodui/pi-hunnu-2026`
- **Issue 名称**：`实践课5：Pi Agent工具调用与会话恢复 [姓名拼音]`
- **实验分支 / 提交**：`jqm` / `7781771fb`
- **启动方式**：`node .\packages\coding-agent\dist\cli.js`（本地构建产物，v1.5.2）
- **完成日期**：2026-12-13

---

## 一、A 阶段：单轮交互与工具调用

### 1. 实验文件

在项目根目录创建 `handoff.txt`（随机标识 `river-9331`）：

```
待办：补充 README 的启动说明_4
启动命令：npm run demo -- --profile river-9331
```

### 2. 实际运行

在 `D:\projects\pi-hunnu-2026` 启动本地构建的 Pi，新会话输入：

```
请用 read 工具读取当前目录的 handoff.txt，原样告诉我待办和启动命令。
```

![A 阶段：read 工具读取 handoff.txt 并返回两行内容](S1_read.png)

**观察到的事件（按发生顺序）**：

| # | 事件 | 说明 |
|---|---|---|
| 1 | 用户提交输入 | 编辑器 `onSubmit` 触发 |
| 2 | 第 1 次请求模型 | 模型决定调用 `read` |
| 3 | 工具执行 `read handoff.txt:1` | 只请求第 1 行到文件末尾 |
| 4 | 工具结果加入上下文 | 文件两行文本进入 messages |
| 5 | 第 2 次请求模型 | 带着文件内容作答 |
| 6 | 渲染回答 | 终端显示两行内容 |

> 终端底部还残留实践课4 加入的 `[P4]` 日志（`工具结果已加入上下文`、`Agent 即将请求模型`），它们恰好与本阶段的第 4、5 个事件一一对应；本实验不依赖它们，保留原样。

**回答**：

> handoff.txt 内容如下：
> 待办：补充 README 的启动说明_4
> 启动命令：npm run demo -- --profile river-9331

一次用户输入 = **一轮交互**，其中发生了 **2 次模型调用** + **1 次工具执行**。

---

## 二、图1：单轮工具调用的代码级时序图

![图1 单轮工具调用的代码级时序图](图1_时序图.png)

> 图源：[`图1_时序图.svg`](图1_时序图.svg)

**五条生命线与真实落点**：

| 生命线 | 关键函数 / 语句 | 位置 |
|---|---|---|
| 用户 | 编辑器提交回调 | `interactive-mode.ts:3325` `this.defaultEditor.onSubmit = async (text: string) => {` |
| 交互与会话层 | 把输入交给 Agent | `agent.ts:382` `async prompt(input: string \| AgentMessage \| AgentMessage[], images?)` |
| Agent 执行层 | 请求模型（第 1、2 次） | `agent-loop.ts:414` `const response = await streamFunction(config.model, llmContext, {` |
| Agent 执行层 | 工具结果回填上下文 | `agent-loop.ts:284` `currentContext.messages.push(result);` |
| 模型请求层 | 适配器 → 远端模型 | `packages/ai` 的 provider 适配层，按模型所属 provider 组装 HTTP 请求并解析流式响应 |
| read 工具 | 打开并读取文件 | `core/tools/read.ts:70` `createReadStream: readLocalFileChunks` |
| 显示回复 | 消息更新 / 结束事件 | `agent-session.ts:1394`（`message_update`）、`agent-session.ts:1214`（`message_end`） |

**跨文件调用（同一层内的自调用）**：

- Agent 层内部：`Agent.prompt()`（`agent.ts`）→ `runLoop()` / `streamAssistantResponse()`（`agent-loop.ts`）——图中 ② 之后的循环与 ③/⑦ 的两次请求都发生在这里；
- read 工具内部：`read.ts` 的默认实现先 `fsOpen` 打开文件，再 `handle.createReadStream({ end })` 分块读取，**只把要显示的行保留在内存**；`readFile`（`fs.readFile` 整块读入）是调用方未提供流式能力时的回退路径，图片也走整块读。

> 这一点正是作业要求“按源码核对实际走的是流式读取还是缓冲区读取”的结论：**默认是流式读取**（`read.ts:70/81-91`），不是整块缓冲。

**显示回复的落点**：模型返回后，交互层通过会话事件拿到增量与最终消息，`agent-session.ts:1394` 处理 `message_update`（流式增量刷新），`agent-session.ts:1214` 处理 `message_end`（消息定稿），最终由 `interactive-mode.ts` 渲染到终端——即图中 ⑨、⑩。

---

## 三、B 阶段：恢复旧会话 vs 新建会话

同一目录、同一模型（`deepseek-v4-pro`），同一句话：

```
接着上次的待办，给 README 起草一条启动说明，写出交接单里的完整启动命令。
只用这次会话已有的信息。不要调用工具。如果缺少命令，请直接说明。
```

### 1. 恢复原会话（`-c`）

```powershell
node .\packages\coding-agent\dist\cli.js -c
```

退出后重启，终端里仍能看到 A 阶段的聊天记录（`handoff.txt` 的两行内容），随后提问。

![恢复会话：未调用工具，直接写出 river-9331](S2_continue.png)

**结果**：

| 项 | 实际 |
|---|---|
| 是否调用工具 | **否**（全程没有 read / bash 工具块） |
| 是否答出命令 | **是**：`npm run demo -- --profile river-9331` |
| 结论 | 未读文件却知道内容 → 使用的是**恢复出来的会话历史** |

### 2. 新建会话（`/new`）

在 Pi 内输入 `/new`，看到 `√ New session started`，再输入**完全相同**的提问。

![新会话：回答缺少交接单信息](S3_new.png)

**结果**：

| 项 | 实际 |
|---|---|
| 是否调用工具 | 否 |
| 是否答出命令 | **否**：明确回答“这次会话里没有交接单的内容，也没有任何启动命令” |
| 结论 | 新会话的 messages 为空，A 阶段的信息不在其中 |

### 3. 两次对照

| 对比项 | 恢复（`-c`） | 新建（`/new`） |
|---|---|---|
| 会话来源 | 磁盘上的会话文件（按工作目录分组） | 内存中新建的空会话 |
| 请求里带的 messages | A 阶段历史 + 本次提问 | 仅本次提问 |
| 是否调用工具 | 否 | 否 |
| 能否写出 `river-9331` | 能 | 不能 |
| 说明什么 | 历史被打包进了请求 | 模型只能看到本次提问 |

---

## 四、图2：恢复旧会话与新建会话的对照

![图2 恢复旧会话与新建会话的对照](图2_会话对照.png)

> 图源：[`图2_会话对照.svg`](图2_会话对照.svg)

**两条分支的关键差异**：

- **左侧（`-c`）**：CLI 解析到 `-c`（`--continue`）后，从**当前工作目录对应的会话文件**恢复历史消息；随后这次提问与恢复出的历史一起组成请求，所以模型不需要读文件也能答出命令。
- **右侧（`/new`）**：不退出进程，只创建一个 `messages` 为空的新会话；磁盘上的旧会话不参与本次请求，模型只能依据这一句话作答。

**对应源码**：

- 会话按**工作目录**分组持久化在 `~/.pi/agent/sessions`（本机通过 `PI_CODING_AGENT_DIR` 指向 `D:\pi-agent`），这也是“必须在同一目录启动 `-c` 才能恢复”的原因；
- `-c` 由 CLI 参数解析后加载**该目录最近一次**会话；`/new` 走新建会话分支，历史为空。

---

## 五、材料清单

| 文件 | 内容 |
|---|---|
| `S1_read.png` | A 阶段：提问、`read handoff.txt:1`、返回两行内容 |
| `S2_continue.png` | 恢复会话：历史可见、无工具调用、答出 `river-9331` |
| `S3_new.png` | 新会话：回答“没有交接单内容” |
| `图1_时序图.png` / `.svg` | 单轮工具调用的代码级时序图（五条生命线） |
| `图2_会话对照.png` / `.svg` | 恢复旧会话与新建会话的对照流程 |

> 截图中未包含 API Key、`auth.json` 或授权回调地址。
