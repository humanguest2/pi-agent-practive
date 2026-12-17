# 实践课2：组织建仓与源码分析

- **姓名 / 学号**：〔填写〕
- **小组组织仓库**：https://gitee.com/pinhaodui/pi-hunnu-2026
- **Issue 名称**：`实践课2：组织建仓与源码分析 [姓名拼音]`
- **完成日期**：2026-11-23

---

## 0. 源码获取

### 0.1 小组仓库

小组已把课程仓库 fork 到小组组织下，仓库地址：

```
https://gitee.com/pinhaodui/pi-hunnu-2026
```

> 待补：**小组组织仓库页面截图**（fork 后归属到组织、而非个人账号的那一页）。

### 0.2 本人 clone 信息

```powershell
cd D:\projects
git clone --branch main https://gitee.com/pinhaodui/pi-hunnu-2026.git
cd pi-hunnu-2026
```

clone 后核对来源与版本（对应截图 S1）：

| 项 | 值 |
|---|---|
| 本地目录 | `D:\projects\pi-hunnu-2026`（全英文路径） |
| 远端 origin | `https://gitee.com/pinhaodui/pi-hunnu-2026.git` |
| 分支 | `main` |
| 提交编号 | `c3cc91632d0a1950fb122605b190233f2aa0006e` |
| `git status --short` | 干净（无输出，仅一次索引刷新） |

![S1 clone 后的目录、远端、分支与提交编号](S1.png)

> 待补：**源码目录截图**（例如 `packages\` 下 12 个目录的资源管理器截图）。

### 0.3 版本

- 根包 `pi-monorepo@0.0.3`（private），使用 **npm workspaces**（`package-lock.json`）
- `packages/` 下所有包版本统一为 **1.5.2**，共 **12 个**目录

---

## 1. 构建顺序

根目录 `npm run build` 是一条**手写的串行链**（`package.json` 的 `scripts.build`）：

```
telemetry → schema → chord → tui → codemode → mcp → ai → durable → env → agent → coding-agent
```

这条顺序满足依赖约束，是依赖图的一个**拓扑序**；但它不是唯一的合法排列，也不按"层"严格排列（例如 `env` 在 `agent` 之前构建，二者并无依赖关系）。

分层（按"到最底层的最长路径"）：

| 层 | 包 | 特征 |
|---|---|---|
| L0 | `telemetry` `schema` `tui` `codemode` `mcp` | 零内部依赖，可任意顺序构建 |
| L1 | `chord` `ai` | 只依赖 L0 |
| L2 | `durable` `agent` | 依赖 L0/L1 |
| L3 | `env` `coding-agent` | 面向场景 / 最终产品 |
| L4 | `evals` | 私有评测包，不在发布构建链 |

---

## 2. 模块分析表

| 子文件夹 | 代码主要实现什么功能 | 本模块 build 执行什么、生成什么 | 直接依赖哪些内部模块 | 依据文件或代码位置 |
|---|---|---|---|---|
| `telemetry` | 厂商中立的遥测契约：事件/属性类型与带类型的 schema 工具，不关心谁来上报 | `tsc -p tsconfig.build.json` → `dist/`（`.js` + `.d.ts` + sourcemap） | 无 | `packages/telemetry/package.json`；`src/index.ts` |
| `schema` | 不用 `eval` 的 JSON Schema 校验器，支持 2020-12 与 draft-7，编译成闭包执行 | `tsc -p tsconfig.build.json` → `dist/` | 无 | `packages/schema/package.json`；`src/index.ts`、`src/formats/` |
| `chord` | 对象运行时：contracts、documents、store、links、插件热重载、HTTP、workers，以及 web/React/TUI 客户端 | `tsc -p tsconfig.build.json` → `dist/` | `telemetry`、`schema` | `packages/chord/src/telemetry.ts:22`、`src/contracts/schema.ts:21` |
| `tui` | 终端 UI 库：差分渲染、组件、键盘/粘贴、CJK 宽度、图片协议；含三平台剪贴板 N-API 模块 | `tsc -p tsconfig.build.json`；原生部分另跑 `build:native:*` | 无 | `packages/tui/package.json` |
| `codemode` | QuickJS(WASI) 沙箱内执行 JS，唯一能力是调用注入的工具；可跑 Node / Cloudflare worker | `tsc -p tsconfig.build.json` → `dist/` | 无 | `packages/codemode/package.json`；`src/runtime/worker.ts` |
| `mcp` | 独立 MCP 客户端：协议传输与 OAuth，可被 Pi 之外的程序复用 | `tsc -p tsconfig.build.json` → `dist/` | 无 | `packages/mcp/package.json`；`src/oauth/` |
| `ai` | 统一 LLM API：把多家 provider 收敛成统一 `StreamFn`，负责流式、模型目录、token/成本、认证 | ①`generate-models` 生成模型目录 ②`check:model-data` + `tsc` ③把 `src/providers/data` 复制进 `dist/providers` | `schema`、`telemetry` | `packages/ai/package.json`；`src/providers/model-schema.ts:13`、`src/telemetry.ts:10` |
| `durable` | 持久化运行时：会话/任务/文档模型，memory/JSONL/SQLite/IndexedDB 多后端，工具调度、图片处理 | `tsc -p tsconfig.build.json` → `dist/` | `chord`、`ai`、`codemode`、`schema`、`telemetry` | `src/documents.ts:1`、`src/types.ts:5`、`src/codemode/codemode.ts:41` |
| `env` | 远程执行环境：SSH 部署小型 Rust daemon，客户端用 `ExecutionEnv` 远程执行 | `tsc -p tsconfig.build.json`；daemon 另跑 `build:daemon`（cargo） | `chord`、`durable` | `src/list-files.ts:1`、`src/errors.ts:1` |
| `agent` | 通用 agent 循环：消息 → 模型 → 工具 → 回填，管理状态与附件；不绑定 UI 与 provider | `tsc -p tsconfig.build.json`（编译时把 `pi-ai` 解析到 `../ai/dist`） | `ai`、`schema` | `src/agent-loop.ts:20`、`src/types.ts:17`；`tsconfig.build.json` 的 `paths` |
| `coding-agent` | 最终产品 CLI（`pi`）：read/bash/edit/write 工具、会话、TUI 与 print/JSON/RPC 模式、扩展与 Skill 加载 | ①`tsc` + 拷主题/图片/HTML 模板 ②**esbuild** 打成单文件 `dist/bundle/cli.js`（即 `bin.pi`） | `agent`、`ai`、`tui`、`codemode`、`mcp` | `src/cli/args.ts:5`、`src/core/mcp-servers.ts:15`；`scripts/build-coding-agent-bundle.mjs` |
| `evals` | 私有评测包（`private: true`）：用 `coding-agent` 与 `ai` 跑行为评测 | **无 `build` 脚本**，只有 `test` / `eval` | `ai`、`coding-agent` | `packages/evals/package.json`；`evals/configured-runtime.ts:1-2` |

> 依赖口径：以 `package.json` 的 `dependencies` 为准，并用 `src/` 里的 `import` 逐条验证。`test/`、`examples/` 中的引用不计入（例如 `agent` 的示例引用了 `mcp`、`codemode`，但其 `dependencies` 中没有，属示例而非运行时依赖）。

---

## 3. 依赖关系图

![模块依赖关系（箭头：使用方 → 被依赖方）](依赖关系图.png)

- 可编辑图源：[`依赖关系图.mmd`](依赖关系图.mmd)（Mermaid）、[`依赖关系图.svg`](依赖关系图.svg)（矢量）
- 实线 = 运行时直接依赖；虚线 = 仅评测/开发使用
- 层级划分依据：同层互不依赖，层号 = 到最底层的最长路径长度

```mermaid
flowchart TD
  subgraph L0["层级 0：零内部依赖"]
    direction LR
    telemetry["telemetry<br/>遥测契约"]
    schema["schema<br/>JSON Schema 校验"]
    tui["tui<br/>终端 UI 库"]
    codemode["codemode<br/>JS 沙箱执行"]
    mcp["mcp<br/>MCP 客户端"]
  end
  subgraph L1["层级 1"]
    direction LR
    chord["chord<br/>对象运行时"]
    ai["ai<br/>LLM 统一层"]
  end
  subgraph L2["层级 2"]
    direction LR
    durable["durable<br/>持久化运行时"]
    agent["agent<br/>Agent 循环"]
  end
  subgraph L3["层级 3"]
    direction LR
    env["env<br/>远程执行环境"]
    coding_agent["coding-agent<br/>CLI 产品"]
  end
  subgraph L4["层级 4（私有）"]
    evals["evals<br/>评测"]
  end

  chord --> telemetry
  chord --> schema
  ai --> schema
  ai --> telemetry
  durable --> chord
  durable --> ai
  durable --> codemode
  durable --> schema
  durable --> telemetry
  env --> chord
  env --> durable
  agent --> ai
  agent --> schema
  coding_agent --> agent
  coding_agent --> ai
  coding_agent --> tui
  coding_agent --> codemode
  coding_agent --> mcp
  evals -.-> ai
  evals -.-> coding_agent
```

---

## 4. 问题一：根目录和子模块的 `npm run build` 分别读什么、做什么

### 根目录

读根 `package.json` 的 `scripts.build`，即上文那条 `cd packages/x && npm run build` 的串行链：按固定顺序进 11 个包，逐个执行各包的 `build`，`&&` 保证任一失败即中断。

**它本身不读任何 `tsconfig`，也没有任务图、缓存或并行**（仓库中没有 turbo / nx / lerna）。

根 `tsconfig.json` 是给 `npm run check` 用的（`tsc --noEmit`）：不开产物，并用一张 `paths` 把每个 workspace 包映射到**源码** `packages/*/src/index.ts`，所以类型检查看的是源码，与构建产物无关。

### 子模块

读该包 `package.json` 的 `build`，多数是 `tsc -p tsconfig.build.json`。该文件 `extends ../../tsconfig.base.json`（继承 `target ES2024`、`strict`、`declaration`、`sourceMap` 等），自己只加 `outDir: dist`、`rootDir: src`、`include: src/**/*.ts`，结果是把 TS 源码编译成 ESM 的 `.js` + `.d.ts` + sourcemap。

### 关键差异

| | 根 `tsconfig.json` | 子包 `tsconfig.build.json` |
|---|---|---|
| 用途 | 类型检查（`check`） | 真正编译（`build`） |
| 是否产出 | `noEmit: true`，不产出 | 产出 `dist/` |
| 内部包解析 | `paths` → 各自 `src/*.ts` | `paths` → 上游 `dist/*.d.ts`（`agent`、`coding-agent`、`durable`、`env` 均如此） |
| 后果 | 不依赖上游先构建 | **必须**上游先构建 |

三个例外：`ai` 的 build 先跑模型目录生成（根脚本另配 `build:offline` 跳过）；`coding-agent` 在 `tsc` 之后再用 esbuild 打单文件；`tui`/`env` 的原生模块与 Rust daemon 走独立脚本，不在主链里。

---

## 5. 问题二：构建顺序和模块依赖是什么关系？相邻构建的模块一定互相依赖吗？

**关系**：两者是同一个东西的两种表现——构建顺序是依赖图的一个拓扑序。逐个核对，`chord` 在 `telemetry`/`schema` 之后、`durable` 在它的 5 个依赖之后、`coding-agent` 在它的 5 个依赖之后，全部成立。

**根因**：子包构建时把内部包解析到 `../<pkg>/dist/*.d.ts`。上游未编译，下游 `tsc` 就会报找不到 `dist/index.d.ts`。所以顺序是硬约束，不是风格问题。

**相邻 ≠ 互相依赖**。两个反例：

1. `chord` 之后紧跟 `tui` 构建，但 `tui` 内部依赖为空，`chord` 也不依赖它；
2. `env`（L3）排在 `agent`（L2）之前，但 `env` 依赖的是 `chord`+`durable`，与 `agent` 无任何依赖关系。

所以这个顺序只保证"用到某个包时，它依赖的都已构建完"，并不表达亲疏；且因为链是手写的，**没有自动依赖推导**——新增内部依赖时必须人工调整顺序，否则下游编译失败。

---

## 6. 问题三：一条至少三个模块的依赖路径及分工

选主干路径（4 个模块、3 跳）：

```
coding-agent → agent → ai → schema
```

| 模块 | 在链上的角色 | 它"不知道"什么 |
|---|---|---|
| `coding-agent` | 产品层：解析命令行、加载扩展/Skill、组装请求、渲染终端 | 不知道 HTTP 怎么发、不知道流的结构 |
| `agent` | 编排层：跑 agent 循环（消息 → 模型 → 工具 → 回填），管状态与附件 | 不知道终端长什么样，也不知道具体 provider |
| `ai` | 接入层：把各家 API 收敛成统一流式接口，处理认证、模型目录、token/成本 | 不知道"工具跑完还要再问一轮" |
| `schema` | 校验层：把 JSON Schema 编译成闭包，校验工具参数与结构化输出 | 不知道什么是 LLM，纯数据校验 |

**数据流**：用户输入 → `coding-agent` 组 prompt、选工具 → `agent` 循环调用 `ai` 的 `StreamFn` → `ai` 发请求并流式返回文本与工具调用 → 工具参数经 `schema` 校验后执行 → 结果回填 `agent` → 循环继续或结束 → `coding-agent` 渲染。

**为什么这样切**：每层都可单独替换——换 provider 不动 `agent`，换执行策略不动界面，换校验器不动业务；依赖只能自上而下，任一层反向 import 就会成环，构建顺序无解。

**证据**：`packages/coding-agent/src/core/compaction/compaction.ts:8`、`packages/agent/src/agent-loop.ts:20`、`packages/ai/src/providers/model-schema.ts:13`。

---

## 7. 与指导书清单的差异

1. **多一个 `evals`**：指导书列 11 个目录，实际为 12 个。`evals` 是 `private: true` 的评测包，无 `build` 脚本，不在根 build 链中，仅被 `npm run eval` 使用，故图中以虚线表示。
2. **版本不同**：实际为 `1.5.2`，指导书截图为 `1.5.0`（演示时的版本），构建脚本结构一致。
3. **包管理器**：仓库使用 npm workspaces（`package-lock.json` + 根 `workspaces`），不是 pnpm/yarn；`workspaces` 还额外包含 4 个示例目录。

---

## 8. 复核用命令

```powershell
cd D:\projects\pi-hunnu-2026

node -e "console.log(require('./package.json').scripts.build)"        # 看构建顺序
node -e "console.log(require('./packages/agent/package.json').dependencies)"  # 看某包依赖
Get-Content packages/agent/tsconfig.build.json                        # 确认 paths 指向 ../ai/dist
git grep -n "@earendil-works/pi-ai" -- packages/agent/src             # 确认代码里真的 import

# 实证顺序是硬约束：删掉上游产物后单独构建下游，应报找不到 ../ai/dist/index.d.ts
# Remove-Item -Recurse -Force packages/ai/dist
# cd packages/agent; npm run build
```

---

## 9. 附件

| 文件 | 说明 |
|---|---|
| `S1.png` | clone 后的目录、远端、分支、提交编号 |
| `依赖关系图.png` | 依赖关系图（可直接查看） |
| `依赖关系图.mmd` | Mermaid 图源（可编辑） |
| `依赖关系图.svg` | 矢量图源（可编辑） |
