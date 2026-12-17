# 实践课4：Pi Agent 的模型调用与运行流程

- **姓名 / 学号**：〔填写〕
- **个人仓库**：〔填写〕
- **小组代码仓库**：`https://gitee.com/pinhaodui/pi-hunnu-2026`
- **Issue 名称**：`实践课4：Pi Agent模型调用与运行流程 [姓名拼音]`
- **实验分支 / 提交**：`jqm` / `7781771fb`
- **完成日期**：2026-12-13

---

## 一、源码修改

改动文件：`packages/agent/src/agent-loop.ts`（实践课3 已构建好的仓库）。

> 教师演示版本的行号是 412 和 284；本人仓库（1.5.2）对应位置是 **414** 和 **284**，插入后分别为 **413** 与 **285** 行。按指导书建议，先改靠后的位置，再改靠前的位置，避免行号漂移。

### 1）模型调用前

在第 414 行 `const response = await streamFunction(config.model, llmContext, {` 的**上一行**插入：

```ts
console.error("[P4] Agent 即将请求模型"); // 新增
const response = await streamFunction(config.model, llmContext, {
```

![S1 agent-loop.ts 第 413 行新增日志，下方紧跟 await streamFunction](S1.png)

### 2）工具结果加入上下文后

在 `for (const result of toolResults)` 循环内、`currentContext.messages.push(result);` 的**下一行**插入：

```ts
for (const result of toolResults) {
    currentContext.messages.push(result);
    console.error("[P4] 工具结果已加入上下文"); // 新增
    newMessages.push(result);
}
```

![S2 agent-loop.ts 第 283–287 行：循环、push 与新增日志](S2.png)

**插入位置的含义**：

- 第 413 行在 `streamAssistantResponse()` 内，位于**把上下文交给模型之前**——每到达一轮模型调用就打印一次；
- 第 285 行在 `runLoop()` 的工具结果回填循环内——**每写入一条工具结果就打印一次**，位置在 `push` 之后，说明此时结果已经在上下文里了。

---

## 二、重新编译并启动

保存源码后，在仓库根目录（含根 `package.json`）重新构建：

```powershell
npm run build
"EXIT=$LASTEXITCODE"
```

![S3-1 构建过程（进入各子包）](S3_1.png)
![S3-2 构建结尾、退出码 0](S3_2.png)

**结果**：`Built packages\coding-agent\dist\bundle (84 files, 9.4 MiB)`，`EXIT=0`。

> 说明：首次构建需要联网生成模型目录；本人环境在 12 月 13 日重跑时遇到 `models.dev` 请求超时（`UND_ERR_BODY_TIMEOUT`，退出码 1，工作区未被写坏），改用 `npm run build:offline` 跳过联网步骤、复用已生成的模型目录完成构建，编译与打包流程不变。

确认日志确实编译进产物（防止“改了源码但没编译”）：

```powershell
Select-String -Path .\packages\agent\dist\agent-loop.js -Pattern "[P4]" -SimpleMatch
```

产物 `dist/agent-loop.js` 中出现两处 `[P4]`，与源码一致。

启动编译产物：

```powershell
node .\packages\coding-agent\dist\cli.js
```

![S4 启动编译产物后的 Pi 界面（v1.5.2）](S4.png)

**结果**：界面顶部显示 `v1.5.2`，并列出 `[Context] AGENTS.md`、`[Skills]`、`[Prompts]`、`[Extensions]` 等已加载资源。两行 `[P4]` 日志与 TUI 混在同一终端输出中。

---

## 三、两次会话对比

实验文件 `practice4.txt` 放在项目根目录，内容为自定实验代号：**`123456789jqmmmm`**。两次会话使用**同一模型**（`deepseek-v4-pro`），分别在**新会话**中进行。

### 会话 A：直接问答

输入：

```
请直接用一句话解释什么是 Git 分支。
```

![S5 会话 A：输入、回复与模型状态](S5.png)

**观察记录**：

| 项 | 实际结果 |
|---|---|
| 是否调用工具 | **否**（没有 read / bash 等工具块） |
| `[P4] Agent 即将请求模型` | **1 条** |
| `[P4] 工具结果已加入上下文` | **0 条** |
| 进入了几轮模型调用 | **1 轮** |
| 最终回复 | “Git 分支是一条可独立提交、合并或删除的提交历史线，让你在不影响主线的情况下并行开发不同功能。” |

**解释**：这个问题不依赖本地文件，模型一次回答即可结束，`toolResults` 为空，`for` 循环不执行，所以只有第一类日志。

### 会话 B：读取文件

输入：

```
请用 read 工具读取当前目录的 practice4.txt，并告诉我文件中的实验代号。
```

![S6 会话 B：read 工具、返回代号与两类日志](S6.png)

**观察记录**：

| 项 | 实际结果 |
|---|---|
| 是否调用工具 | **是**，调用 `read practice4.txt:1-200` 一次 |
| `[P4] Agent 即将请求模型` | **2 条**（第一次在调用工具前，第二次在结果回填后） |
| `[P4] 工具结果已加入上下文` | **1 条**（read 执行完，结果写入上下文） |
| 进入了几轮模型调用 | **2 轮** |
| 最终回复 | “文件中的实验代号是：**123456789jqmmmm**” |

**实际看到的日志序列**（按发生顺序）：

```
[P4] Agent 即将请求模型        ← 第 1 轮请求：模型决定调用 read（该条在工具执行前打印，未保留在截图中）
[P4] 工具结果已加入上下文      ← read 返回的文件内容被 push 进 messages（S6 第 1 条）
[P4] Agent 即将请求模型        ← 第 2 轮请求：带着文件内容再次请求模型（S6 第 2 条）
```

> 说明：S6 完整捕捉到了后两条（也正是指导书强调的“循环后半段”）。第一条出现在工具执行之前，TUI 重绘时被覆盖，未能和后面两条留在同一张截图里；其存在由代码插入位置（第 413 行位于请求之前）与实际发生的两次模型调用来确定。若需逐条留证，可用 `node .\packages\coding-agent\dist\cli.js 2> p4.log` 把 stderr 落盘后抄录。

### 两次会话对比汇总

| 对比项 | A：直接问答 | B：读取文件 |
|---|---|---|
| 输入 | 解释 Git 分支 | 用 read 读取 practice4.txt 并给出代号 |
| 工具调用 | 无 | `read practice4.txt:1-200` |
| 即将请求模型 | 1 条 | 2 条 |
| 工具结果已加入上下文 | 0 条 | 1 条 |
| 模型调用轮数 | 1 轮 | 2 轮 |
| 是否用上本地文件 | 否 | 是（回复中的 `123456789jqmmmm` 只能来自该文件） |

---

## 四、运行流程分析

### 1. 谁实际读了文件？

**不是模型，是本地工具。** 模型只产出一个“工具调用意图”：工具名 `read`、参数 `practice4.txt`。真正打开文件、读取内容的是 Pi 进程里的 `read` 工具实现；模型全程没有访问过本地磁盘，它只是**要求** Pi 去读。

### 2. 下一轮模型请求多带了什么？

多了一条**工具结果消息**：`currentContext.messages.push(result)` 把 `read` 的返回值（文件内容 `123456789jqmmmm` 及其 `tool_call_id`）追加进 `messages`。下一轮请求发送的是**整个 `messages` 数组**，因此模型“看见”了文件内容，才能回答出代号。

这也解释了日志的顺序：`工具结果已加入上下文` 之后**紧接着**又出现 `Agent 即将请求模型`——工具结果不是流程终点，而是下一轮请求的输入。

### 3. 调用链路

![Pi Agent 一次读取文件请求的调用链路](流程图.png)

- `coding-agent`：解析输入、组装上下文、提供 `read` 等工具，负责界面；
- `agent`：agent 循环，决定何时请求模型、何时执行工具、把结果写回上下文；
- `ai`：把上下文翻译成具体 provider 的请求，解析流式响应；
- `远程模型服务`：真正生成文本、决定“要不要调工具”的地方。

**只有 ai → 远程模型服务这一段出网**；`read` 在本地执行；结果回填后再次回到“请求模型”，形成循环。

---

## 五、交付清单

| 文件 | 内容 |
|---|---|
| `S1.png` | 第 413 行新增日志 + 下方 `await streamFunction(...)` |
| `S2.png` | 第 283–287 行 `for` 循环、`push` 与新增日志 |
| `S3_1.png` / `S3_2.png` | `npm run build`、构建结尾与 `EXIT=0` |
| `S4.png` | `node .\packages\coding-agent\dist\cli.js` 启动的界面（v1.5.2） |
| `S5.png` | 会话 A：输入、回复、模型状态 |
| `S6.png` | 会话 B：输入、`read` 工具、返回代号、两类 `[P4]` 日志 |
| `流程图.png` / `流程图.svg` | 调用链路简图（含 coding-agent、agent、ai、远程模型服务） |

> 截图中已避开 API Key、`auth.json` 与授权回调地址。
