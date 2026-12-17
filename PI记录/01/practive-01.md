# 实践课1：Pi Agent 安装与使用

- **姓名 / 学号**：〔填写〕
- **提交仓库**：个人 Git 仓库，Issue 名称：`实践课1：Pi Agent安装与使用 [姓名拼音]`
- **完成日期**：2026-11-23

---

## 0. 环境与安装方式

| 项目 | 值 |
|---|---|
| 系统 | Windows 11 x64 |
| Node.js | v24.18.0（便携版，`D:\nymphwhite\nodejstry1_1`） |
| npm | 11.16.0 |
| Git | 2.55.0（便携版，`D:\nymphwhite\Gittry1_1`） |
| Pi 版本 | **1.5.0** |
| 安装方式 | npm 全局安装到自定义目录（官方安装器不支持指定安装路径） |
| 安装命令 | `npm install -g --prefix D:\tools\pi --ignore-scripts @earendil-works/pi-coding-agent` |
| 命令入口 | `D:\tools\pi` 已加入用户 PATH，执行 `pi` 即可 |
| 配置目录 | 通过 `PI_CODING_AGENT_DIR` 重定向到 **`D:\pi-agent`**（默认在 C 盘用户目录） |

本次安装的是 **Pi 客户端**，没有在本地部署任何模型权重；模型通过 DeepSeek 的 API 调用。

---

## 1. 任务一：本地安装并启动

**做了什么**：用 npm 把 `@earendil-works/pi-coding-agent` 装到 `D:\tools\pi`，把该目录加入 PATH，重开终端后用 `Get-Command pi` 确认解析到 `D:\tools\pi\pi.ps1`，`pi --version` 输出 `1.5.0`。

随后在专用练习目录 `D:\projects\pi-test` 中启动：

```powershell
cd D:\projects\pi-test
pi
```

![S1 启动成功，显示版本 v1.5.0 与工作目录 pi-test](S1.png)

**说明**：画面包含版本号 `v1.5.0`、窗口标题中的工作目录 `π - pi-test`，以及 `No models available` 提示——说明客户端已正常启动，只是尚未配置模型，符合本任务的预期状态。

---

## 2. 任务二：配置模型并完成一次会话

**做了什么**：在 DeepSeek 开放平台创建 API Key，回到 Pi 执行 `/login` → `Sign in with an API key` → 选择 DeepSeek → 粘贴密钥（选择保存到本地凭据）。

配置成功后发送「你好」，收到正常回复，并显示当前模型 `deepseek-v4-pro`。

![S2 登录成功并完成第一次会话](S2.png)

**说明**：截图同时显示凭据保存位置 `D:\pi-agent\auth.json`（即 `PI_CODING_AGENT_DIR` 生效的结果）。报告与截图中均未出现完整密钥。

---

## 3. 任务三：切换模型与思考级别

**做了什么**：

1. 用 `/model` 打开模型选择器，从 `deepseek-v4-pro` 切换到 `deepseek-flash`；
2. 用 `/thinking`（或 `Shift+Tab`）把思考级别调到 `high`；
3. 每次切换后重新发送消息，确认仍能正常会话。

![S3-1 切换后模型为 deepseek-flash](S3_1.png)
![S3-2 思考级别为 high](S3_2.png)

| 状态 | 模型 | 思考级别 |
|---|---|---|
| 切换前 | `deepseek-v4-pro` | 默认（low） |
| 切换后 | `deepseek-flash` | `high` |

**选择理由**：日常问答、格式整理这类任务用 `deepseek-flash` + 低思考级别即可，快且省；需要读代码、做多步推理时切到 `deepseek-v4-pro` 或提高思考级别。思考级别是推理强度设置，不是换模型，也不等于显示/隐藏思考文本。

---

## 4. 任务四：引用代码文件并粘贴小图片

### 4.1 用 @ 引用代码文件

在 `D:\projects\pi-test` 下创建 `hello.py`：

```python
def add(a, b):
    return a + b

print(add(2, 3))
```

启动 Pi 后输入 `@`，在候选列表中选择 `hello.py`，再发送提示词：

> @hello.py 请解释 @hello.py 的功能，说明运行后输出什么。只解释，不修改文件。

![S4 引用 hello.py 并得到解释](S4.png)

**结果**：回复正确解释了 `add` 函数的作用，并指出运行后输出 `5`，且没有修改文件。

### 4.2 图片识别

准备了一张 200×200 左右的小图（蓝色方块 + 手写数字 7，见 [`实验图.png`](实验图.png)），让 Pi 描述图中的颜色、形状和数字。

![S5 图片内容识别结果](S5.png)

**结果**：模型识别出「亮蓝色实心正方形 + 黑色手写数字 7」，与图片实际内容一致；原图同时附在 [`实验图.png`](实验图.png) 便于核对。

> 备注：本次是把图片文件路径插入输入框、由 `read` 工具读入图片的（截图中可见 `read ...\实验图.png`）。若要求严格对应「Alt+V 粘贴」的操作形式，可再补一张粘贴后的附件提示截图。

---

## 5. 任务五：安装并使用一个插件

**选择**：`npm:pi-web-access`（来自 https://pi.dev/packages，作用是给 Pi 增加网页抓取能力，通过 `fetch_content` 等工具调用）。

**安装**（个人级安装，在普通 PowerShell 中执行）：

```powershell
pi install npm:pi-web-access
```

![S6-1 安装成功输出](S6_1.png)

**加载验证**：完全退出原会话，重新在 `D:\projects\pi-test` 启动 `pi`，启动画面的 `[Extensions]` 区域出现插件名：

![S6-2 重启后已加载 pi-web-access](S6_2.png)

**功能试用**：发送「读取 https://www.educoder.net/ 的标题」，观察到 `fetch_content` 工具调用：

![S6-3-1 插件工具被调用](S6_3_1.png)
![S6-3-2 返回页面标题](S6_3_2.png)

**结果**：插件加载成功，且联网功能可用（返回标题「头歌实践教学平台」）。**加载成功**与**联网可用**是两件事，分别用 S6-2 和 S6-3 证明。

---

## 6. 任务六（选做）：让 AI 安装 PPT Skill

**做了什么**：在 `D:\projects\study` 启动 Pi，让 AI 从 `anthropics/skills` 仓库把 `skills/pptx` 完整目录下载到当前项目的 `.pi/skills/pptx`（保留 `SKILL.md`、`LICENSE.txt`、`scripts` 等支持文件），完成后列出目录结构。

![S7-1 Skill 目录结构](S7_1.png)
![S7-2 实际文件夹内容](S7_2.png)

**启动发现**：完全退出原会话后重新启动，启动帮助中的 `[Skills]` 区域显示：

```
[Skills]
  project
    D:\projects\study\.pi\skills\pptx\SKILL.md
```

![S8-1 重启后 Skill 被自动发现](S8_1.png)

**实际调用**：执行 `/skill:pptx 请说明这个 Skill 的名称、用途和所在目录`，回复给出了名称、目录和三类用途：

![S8-2 /skill:pptx 调用与回复](S8_2.png)

**四个层次的自评**：安装成功 ✔ / 发现成功 ✔ / 调用成功 ✔ / 生成 PPT ✘（本次未做两页 PPT，属选做范围之外的可选验证）。

---

## 7. 遇到的问题及处理（记录，供参考）

| 问题 | 现象 | 处理 |
|---|---|---|
| 安装位置 | 官方安装器不支持指定目录，会落到 C 盘用户目录 | 改用 npm 的 `--prefix` 装到 `D:\tools\pi`，并手动加入 PATH |
| 配置目录在 C 盘 | 默认 `~/.pi/agent` 占用 C 盘，且换机不好迁移 | 设 `PI_CODING_AGENT_DIR=D:\pi-agent`，先迁移旧目录再设变量 |
| bash 工具不可用 | 报 `execve(/bin/bash) failed`（S4 截图中可见），原因是 PATH 上的 `bash.exe` 指向 WSL 的启动器，而本机 Git Bash 不在 `Program Files` 下 | 在 `settings.json` 中设置 `"shellPath": "D:\\nymphwhite\\Gittry1_1\\Git\\bin\\bash.exe"`，重启后 `!printf 'Bash is working\n'` 验证通过 |
| Skill 下载不完整 | 在一次会话中仅有 52/56 个文件，缺 7 个较大的 XSD | 修复 bash 后重新按整目录拉取，现为完整目录 |

---

## 8. 截图清单

| 编号 | 文件 | 对应要求 |
|---|---|---|
| S1 | `S1.png` | 已启动 + 版本 + 当前目录 |
| S2 | `S2.png` | 提示词 + 模型回复 + 当前模型 |
| S3 | `S3_1.png`、`S3_2.png` | 模型切换前后、思考级别切换前后 |
| S4 | `S4.png` | @ 引用的文件名 + 问题 + 回复 |
| S5 | `S5.png`、`实验图.png` | 图片识别回复 + 原始小图 |
| S6 | `S6_1.png`、`S6_2.png`、`S6_3_1.png`、`S6_3_2.png` | 安装输出 + 加载信息 + 功能调用 |
| S7 | `S7_1.png`、`S7_2.png` | Skill 目录结构 |
| S8 | `S8_1.png`、`S8_2.png` | 启动发现 + `/skill:pptx` 调用 |
