# 实践课3：Pi Agent 源码获取、依赖安装与本地编译

- **姓名 / 学号**：〔填写〕
- **个人仓库**：〔填写〕
- **Issue 名称**：`实践课3：Pi Agent源码安装与编译 [姓名拼音]`
- **完成日期**：2026-12-13

---

## 0. 环境与仓库

| 项 | 值 |
|---|---|
| 系统 | Windows 11 x64 |
| Node.js | **v24.18.0**（满足根 `package.json` 的 `>=22.19.0`，且为 24.x） |
| npm | **11.16.0**（随 Node.js 附带） |
| Git | **2.55.0.windows.2** |
| 编辑器 | VS Code（便携版） |
| 小组组织仓库 | `https://gitee.com/pinhaodui/pi-hunnu-2026` |
| 本地目录 | `D:\projects\pi-hunnu-2026`（全英文路径） |
| clone 时版本 | `main` / `c3cc91632d0a1950fb122605b190233f2aa0006e` |
| 当前实验分支 | `jqm` / `7781771fb`（在小组仓库上新建，含本次实验改动） |

---

## 任务一 实验准备：检查和安装开发工具

在 PowerShell 中逐条确认环境（不再假设“能跑 Pi 就有 Node”）：

```powershell
node --version
npm --version
git --version
```

![S1 三个工具的版本](S1.png)

**结果**：`v24.18.0` / `11.16.0` / `2.55.0.windows.2`。

**理解**：Node.js 提供运行时与 npm；npm 负责按 `package-lock.json` 还原依赖树；Git 既用于取源码，也提供 Pi 在 Windows 上执行 bash 工具所需的 Git Bash。本次没有重新安装 Node.js——24.18.0 已满足根项目 `engines.node: ">=22.19.0"` 的声明，也高于教师提到的“gondolin 需要 >=23.6.0”的门槛。

---

## 任务二 下载课程仓库源码

课程仓库已由组长 fork 到小组组织，成员直接 clone 该地址：

```powershell
cd D:\projects
git clone --branch main https://gitee.com/pinhaodui/pi-hunnu-2026.git
cd pi-hunnu-2026
```

核对来源与版本：

```powershell
Get-Location
git remote -v
git branch --show-current
git rev-parse HEAD
git status --short
```

![S2 clone 后的目录、远端、分支与提交编号](S2.png)

**结果**：`origin` 指向小组组织仓库，分支 `main`，提交 `c3cc91632d0a1950fb122605b190233f2aa0006e`，工作区干净。

> 后续为做源码实验，在小组仓库新建了分支 `jqm` 并在其上编译；本次报告中的编译与运行证据均来自 `jqm`（`7781771fb`），源码相对 `main` 只多了实践课4 的两行日志。

---

## 任务三 阅读配置，确认安装与编译的依据

打开仓库根 `package.json`，定位两处关键配置。

**1）`engines.node`（第 70 行）**

```json
"engines": {
  "node": ">=22.19.0"
}
```

![S3-1 engines.node 定义](S3_1.png)

**2）`scripts.build`（第 15 行）**

```json
"build": "cd packages/telemetry && npm run build && cd ../schema && npm run build && ... && cd ../coding-agent && npm run build"
```

![S3-2 scripts.build 定义](S3_2.png)

**报告回答：**

- **Node.js 版本要求在哪里？**
  在根 `package.json` 的 `engines.node` 字段（第 70 行），声明 `>=22.19.0`。它由 npm 读取：安装时若当前 Node 不满足会打印 `EBADENGINE` 警告（默认不中断安装，但可能导致后续构建异常）。所以这是“声明”，不是安装器强制门槛；本机 v24.18.0 满足它。

- **`npm run build` 实际从哪里读取命令？**
  从根 `package.json` 的 `scripts.build`（第 15 行）读取。npm 本身不负责编译，它只做两件事：在 `scripts` 表里查到 `build` 键，把对应的字符串交给 shell（Windows 上是 `cmd.exe`）执行。这段字符串是一串 `cd ... && npm run build`，依次进入 11 个子包执行各自的 `build`；`&&` 表示前一条成功才继续，因此任一子包失败，整条链立即中断。

**补充理解**：仓库用 npm workspaces 管理多包，依赖统一在**根目录**安装，子包之间通过 `node_modules` 里的链接互相引用；因此不要进入子包单独 `npm install`，也不要给子包另建锁文件。

---

## 任务四 安装项目依赖

在仓库根目录（确认存在 `package.json`）执行：

```powershell
npm install --ignore-scripts
```

![S4 安装结束的输出](S4.png)

**输出解读（区分“警告”和“错误”）：**

| 输出 | 性质 | 说明 |
|---|---|---|
| `npm warn Unknown project config "min-release-age-exclude"` | 警告 | 仓库 `.npmrc` 里的较新配置项，当前 npm 不识别，不影响安装 |
| `npm warn deprecated prebuild-install@7.1.3` | 警告 | 传递依赖已不再维护，不等于安装失败 |
| `npm warn deprecated node-domexception@1.0.0` | 警告 | 同上 |
| `added 333 packages ... in 50s` | 结果 | 依赖安装完成 |
| `6 vulnerabilities (5 high, 1 critical)` | 审计结果 | 依赖树的已知漏洞统计，**不是安装失败** |

**理解**：`--ignore-scripts` 跳过 `postinstall`/`prepare` 等安装期自动脚本（这类脚本会执行第三方代码），但不影响之后主动执行 `npm run build`。命令没有 `-g`，装的是项目依赖，不会覆盖第一次实践时装在 `D:\tools\pi` 的全局 `pi`。

**关于 6 个漏洞**：没有执行 `npm audit fix --force`。它会按自身算法升降依赖版本，破坏课程锁定的依赖树，导致后续构建结果与教师环境不一致；本次仅记录，不做修复。

---

## 任务五 本地编译与构建产物验证

### 1. 首次构建（成功）

```powershell
npm run build
```

首次构建到 `packages/ai` 时会联网拉取模型目录数据：

```
Fetching models.dev catalog...
Fetching NVIDIA NIM models...
Fetching OpenRouter models...
...
Model Statistics:
  Total tool-capable models: 1698
```

这一步生成的是**模型目录/能力配置**（`src/models.generated.ts` 与 `src/providers/data/`），**不是下载模型权重**；模型推理仍发生在远程服务端。

### 2. 构建失败与处理（本次重点困难）

在 12 月 13 日再次构建时，`generate-models` 阶段失败：

```
Fetching models.dev catalog...
Failed to fetch models.dev catalog: TypeError: terminated
  [cause]: BodyTimeoutError: Body Timeout Error
npm error code 1
```

**判断过程**：

1. 报错发生在 `Fetching models.dev catalog` 之后，属于网络请求超时，不是代码错误；
2. 检查 `git status` 干净，`src/models.generated.ts`（18.4 KB）与 `src/providers/data`（44 个文件）仍是上次成功生成的内容，说明失败发生在写文件之前，仓库没有被写坏；
3. 因此不需要回滚、重装或清缓存。

> 当时的完整终端输出（含堆栈与 `npm error` 块）见附录 [`构建失败日志.txt`](构建失败日志.txt)。

**处理**：改用离线构建，跳过联网生成、复用已有模型目录，编译与打包流程完全不变：

```powershell
npm run build:offline
"EXIT=$LASTEXITCODE"
```

**结果**：构建成功，`EXIT=0`。

### 3. 产物验证

```powershell
Test-Path .\packages\coding-agent\dist\bundle\cli.js
node .\packages\coding-agent\dist\bundle\cli.js --version
```

![S5 构建结尾、退出码、入口存在与版本号](S5.png)

**结果**：

- 构建结尾：`Built packages\coding-agent\dist\bundle (84 files, 9.4 MiB)`
- `EXIT=0`
- `Test-Path` → `True`
- `--version` → **1.5.2**

**理解**：`dist/bundle` 是 esbuild 打出的单文件分发形态（84 个文件、9.4 MiB，入口 `cli.js`，对应 `bin.pi`）；版本号 `1.5.2` 与 `package.json` 一致，说明产物来自本次源码构建，而不是第一次实践课全局安装的 `1.5.0`。

另外，构建日志里反复出现的 `npm warn Unknown project config "min-release-age-exclude"` 属 npm 版本差异导致的无害提示，不影响构建结果。

---

## 任务六 启动本地源码版本并完成一次会话

```powershell
.\pi-test.bat --version
.\pi-test.bat
```

![S6-1 源码入口 `.\pi-test.bat --version` 输出 1.5.2，并启动本地源码版](S6_1.png)
![S6-2 本地源码版界面（v1.5.2，已加载仓库自带的 Skills/Extensions）](S6_2.png)

发送问题：

> 请用一句话说明源码和编译产物的区别。只回答问题，不修改文件。

![S6-3 本地源码版的模型回复](S6_3.png)

**结果**：本地源码版正常启动并收到模型回复：

> 源码是人编写和维护的、可读的原始程序文本；编译产物是由编译器/构建工具根据源码生成的可执行文件或库（如机器码、字节码、打包后的 JS 等），通常不可读且不应手工编辑。

**报告说明：本次如何确保运行的是本地源码？**

1. 入口不同：`.\pi-test.bat` 不启动全局 `pi`，它调用 `pi-test.ps1`，用 `node --import <source-resolver> packages/coding-agent/src/cli.ts` **直接加载 `src` 下的源码**；而全局命令走的是 `D:\tools\pi` 里 npm 安装的版本。
2. 版本可对照：源码版 `--version` 为 **1.5.2**，全局安装的是 **1.5.0**，两者能明确区分。
3. 配置复用不等于版本复用：本地源码版与全局版共用 `~/.pi/agent`（本机通过 `PI_CODING_AGENT_DIR` 指向 `D:\pi-agent`），所以无需重新登录——这只能说明**凭据共用**，不能说明“跑的是全局版”。

**源码入口与 `dist/bundle/cli.js` 分别适合什么场景？**

| 入口 | 特点 | 适用场景 |
|---|---|---|
| `pi-test.bat`（跑 `src/cli.ts`） | 无需构建，改完源码立即生效；启动时要做 TS 解析，稍慢 | 开发调试、加日志做实验（如实践课4） |
| `dist/bundle/cli.js` | 构建后的单文件产物，启动快、依赖已打包 | 分发、安装、验证“构建是否成功” |

---

## 交付清单

| 截图 | 文件 | 对应要求 |
|---|---|---|
| S1 | `S1.png` | node / npm / git 版本 |
| S2 | `S2.png` | 目录、远端、分支、提交编号 |
| S3 | `S3_1.png`、`S3_2.png` | `engines.node` 与 `scripts.build` 定义 |
| S4 | `S4.png` | 安装结束输出 |
| S5 | `S5.png` | 构建结尾 + 退出码 0 + 入口存在 + 版本号 |
| S6 | `S6_1.png`、`S6_2.png`、`S6_3.png` | 源码入口启动 + 界面 + 提示词与回复 |
