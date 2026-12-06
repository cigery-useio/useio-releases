<div align="center">

   <img src="https://raw.githubusercontent.com/cigery-useio/assets/main/logo-200.png" width="130" height="130" alt="UseIO Logo">

# UseIO

### 住在你电脑里的 AI 搭档

一款 100% 本地运行的桌面 AI 智能体。不是 IDE 插件，不是终端工具，而是一个独立应用 —
自研 Agent Loop 引擎驱动 20+ 项原子能力、30 余种内置工具，直接接管你的文件、代码、终端、浏览器、屏幕和桌面应用。
数据零上传，模型自由配置，记忆持久沉淀，越用越懂你。

![Latest Release](https://img.shields.io/github/v/release/cigery-useio/useio-releases?style=flat-square&color=6c5ce7)
![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS-00cec9?style=flat-square)
![License](https://img.shields.io/badge/license-EULA-00b894?style=flat-square)
![Local First](https://img.shields.io/badge/100%25-Local--First-6c5ce7?style=flat-square)

[官网](https://www.useio.com) · [文档](https://www.useio.com/docs.html) · [下载](#-下载安装) · [更新日志](https://github.com/cigery-useio/useio-releases/releases) · [FAQ](#-常见问题)

</div>

---

## 📸 应用预览

<table>
  <tr>
    <td width="50%" align="center">
      <img src="https://raw.githubusercontent.com/cigery-useio/assets/main/screenshots/chat.png" alt="Agent 执行任务">
      <br><sub>对它说一句话，Agent 自动拆解任务、调用工具、逐步执行</sub>
    </td>
    <td width="50%" align="center">
      <img src="https://raw.githubusercontent.com/cigery-useio/assets/main/screenshots/editor.png" alt="三栏工作台">
      <br><sub>文件树、对话、代码编辑器三栏联动，写代码不用切窗口</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="https://raw.githubusercontent.com/cigery-useio/assets/main/screenshots/automation.png" alt="自动化开发工作流">
      <br><sub>启动服务、打开浏览器、截屏验证，一条指令全自动跑完</sub>
    </td>
    <td width="50%" align="center">
      <img src="https://raw.githubusercontent.com/cigery-useio/assets/main/screenshots/vue.png" alt="Vue 工程开发">
      <br><sub>Vue 工程开发，Agent 编写代码并在终端启动开发服务器</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="https://raw.githubusercontent.com/cigery-useio/assets/main/screenshots/computer-use.png" alt="桌面自动化">
      <br><sub>像真人一样操作桌面应用：看屏幕、点鼠标、敲键盘，错了自己纠正</sub>
    </td>
    <td width="50%" align="center">
      <img src="https://raw.githubusercontent.com/cigery-useio/assets/main/screenshots/image.png" alt="屏幕读取与视觉分析">
      <br><sub>查看电脑屏幕，视觉模型识别 UI、错误信息、图表数据</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="https://raw.githubusercontent.com/cigery-useio/assets/main/screenshots/ppt.png" alt="PPT 内容分析">
      <br><sub>解析 PPT 文档，结构化提取内容并智能分析</sub>
    </td>
    <td width="50%" align="center">
      <img src="https://raw.githubusercontent.com/cigery-useio/assets/main/screenshots/memories.png" alt="记忆视图">
      <br><sub>可视化记忆视图，3D 立体呈现，多层记忆分层协作，越用越懂你</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="https://raw.githubusercontent.com/cigery-useio/assets/main/screenshots/knowledge-base.png" alt="本地知识库">
      <br><sub>笔记与资料沉淀成本地知识库，需要时自动检索注入</sub>
    </td>
    <td width="50%" align="center">
      <img src="https://raw.githubusercontent.com/cigery-useio/assets/main/screenshots/skills.png" alt="技能系统">
      <br><sub>SKILL.md 自定义技能，支持导入导出和社区分享</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="https://raw.githubusercontent.com/cigery-useio/assets/main/screenshots/workspace.png" alt="技能工作空间">
      <br><sub>技能以文件树形态管理，看得见改得了，@ 提及即用</sub>
    </td>
    <td width="50%" align="center">
      <img src="https://raw.githubusercontent.com/cigery-useio/assets/main/screenshots/mcp.png" alt="MCP 工具集成">
      <br><sub>MCP 协议接入外部工具，服务状态与已发现工具一目了然</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="https://raw.githubusercontent.com/cigery-useio/assets/main/screenshots/models.png" alt="多模型配置">
      <br><sub>对话、任务、视觉、记忆各配各的模型，方案一键切换</sub>
    </td>
    <td width="50%" align="center">
      <img src="https://raw.githubusercontent.com/cigery-useio/assets/main/screenshots/settings.png" alt="系统设置">
      <br><sub>联网搜索、浏览器路径、截图快捷键，全部本地掌控</sub>
    </td>
  </tr>
</table>

---

## 🎯 UseIO 的定位

UseIO 住在你电脑里，接管的是你整台电脑的工作流。编程只是它能力的一部分 — 它还能解析你的 Office 文档和 PDF、读取你的屏幕帮你排查问题、像真人一样操作桌面应用（Computer Use）、管理你的文件和资料、操作浏览器采集数据，还能预设指令定时自动执行例行任务。所有数据 100% 本地处理，零上传；不绑定任何模型，自由配置；记忆持久沉淀，越用越懂你。

---

## ✨ 核心特点

### 🤖 Agent Loop 引擎 — 精准调用工具，一次做对

自研 Agent Loop 引擎采用「感知 → 决策 → 执行 → 反馈」循环架构。你提出需求，引擎自动拆解为多个步骤，每步选择合适的工具执行，根据结果决定下一步，直到任务完成。内置自纠错机制和三级递进死循环检测，确保任务始终向前推进。

**20+ 项原子能力 + 30 余种内置工具**，覆盖文件操作、代码执行、命令行、进程管理、浏览器自动化、屏幕读取、文档解析等全方位场景。原子能力可自由组合，灵活应对从简单问答到复杂多步任务的任意场景。工具按安全级别三级管理：低风险静默执行，中风险需确认，高风险始终需确认。

更重要的是，原子能力是模型无关的 — 当你切换到更强的模型时，同样的工具集会随模型能力提升而表现更好。**模型越强，能力越强，无需重新适应。**

**精准的工具调用机制**是任务质量的关键保障：

- **上下文感知** — 每次调用前，引擎将当前任务状态、文件内容、历史执行结果注入上下文，让 LLM 在充分信息下做决策
- **工具语义匹配** — 根据任务意图自动筛选最相关的工具子集，避免 LLM 在 30+ 工具中迷失方向
- **参数校验与消歧** — 工具调用前自动校验参数完整性，多匹配时主动消歧，匹配失败时返回最相似片段供参考
- **执行结果反馈** — 每次工具执行的结果都回传给 LLM，形成闭环验证，做错了能自己发现并纠正

这套机制让 LLM 每次都能选对工具、传对参数、拿到正确结果 — 最大程度减少反复修改和调试，**节约你的 API 调用次数和 Token 消耗**。

**长任务的可控性**：

- **步数上限可调** — 一次「步」= 一次模型调用 + 其后的工具执行（一次响应里并行调用多个工具仍算一步）。每个任务默认最多执行 1000 步，触达后引擎会停下来询问你「继续执行（再 N 步）」「开启新会话」还是「结束对话」，不会无限制地烧 Token。可在 **左侧菜单 → 设置 → 通用 → Agent 最大步数** 调整：有效范围 200~5000 步，低于 200 按 200 生效，填 0 或超过 5000 表示不限制；修改只对新发起的任务生效。
- **中断可恢复** — 任务因网络异常、模型限流或工具失败中断时，会弹出恢复卡片：选「从失败处继续」保留已完成的步骤接着跑（限流时提供「等待 Ns 后继续」），或选「全部重来」清空本轮消息、重新下发原始任务；鉴权失败属于配置问题，会直接引导你前往模型管理修正。
- **手动停止可续跑** — 你自己点了停止，任务也不会白跑：最后一条消息上会出现「恢复」按钮，点击即从断点接着执行，并沿用原有的并发限制、意图路由与上下文压缩基线。

> **场景举例**：输入「分析 src/components 目录，找出未使用的组件并清理」
>
> UseIO 自动 → 扫描目录 → 交叉引用分析 → 生成清理方案 → 你确认后执行删除 → 验证结果

### 🔀 多会话任务 — 任务并行，前台不被阻塞

一个任务跑起来之后，你不必干等。UseIO 支持**多会话任务**：任务执行期间可以切换到其他会话开启新任务，原任务转入**后台**继续运行，两边互不阻塞，完成后回到对应会话即可查看结果。

考虑到并发压力和电脑负荷，同时运行的任务**最多 3 个**。同时运行的任务越多，对 CPU、内存等资源的占用也越高 —— 需要集中处理复杂任务时，建议适当减少后台任务数量。

> **场景举例**：一个会话里让 Agent 跑构建，另开一个会话改文档，再开一个查资料 —— 三条线并行推进，不用排队等前一个跑完。

### ⏰ 自动化任务 — 预设指令，到点自动执行

把重复性的例行工作交给 UseIO 定时执行：提前写好**预设指令**并设定**触发时机**，到点后 UseIO 会在指定工作空间中自动执行指令，全程无需人工值守。适合每日新闻总结、定时数据整理、周期性报告生成等场景。

- **多种触发方式** — 单次 / 每天 / 每周 / 每月 / Cron 表达式，灵活覆盖各种调度需求
- **独立工作空间** — 每个任务可绑定自己的工作空间，执行时不切换你当前前台空间，互不干扰
- **任务管理** — 支持启用 / 禁用、立即运行、停止运行、编辑、删除，并保留每次触发的运行记录
- **运行状态** — 运行中 / 已完成 / 失败 / 已中止 / 已跳过，执行结果一目了然

> **场景举例**：设定一个「每天 9:00 总结昨日 AI 行业新闻」的自动化任务，到点 UseIO 自动在指定工作空间执行指令、生成 Markdown 报告，你只需早上打开看结果。

### 🧠 记忆视图 — 个人 AI 资产飞轮

可视化的 3D 多层记忆系统，不是每次对话从零开始：

- **核心信息** — 常驻对话上下文，始终可用（你的偏好、习惯、项目背景）
- **相关历史** — 按需语义召回，对话中自动匹配相关记忆
- **本地知识库** — 需要时自动注入，无需手动翻找

记忆不会随会话结束而消散。你在使用过程中创建的 Skill、积累的记忆与知识，在本地持续沉淀 — 这不是临时上下文，而是**只属于你的、可不断复用的数字能力体系**。

这是一个正向飞轮：用得越久，UseIO 越懂你的习惯与偏好，记忆越丰富，知识库越充实，技能越完善 — 每一次使用都在为下一次积累优势，工作效率获得复利增长。

### 🖥️ 屏幕读取与视觉分析 — 看得见你的屏幕

读取所有显示器的全屏画面（支持多屏），配合视觉模型精准识别 UI 结构、错误信息、图表数据。通过 `instruction` 参数引导视觉模型聚焦特定区域，大幅提升分析精度。

> **场景举例**：编译报错了？对它说「看看屏幕上这个错误」→ 它截屏、识别错误信息、定位问题、给出修复方案。

还能直接读取本地图片文件（png/jpg/jpeg/webp）并分析内容，适用于分析 UI 设计稿、图表数据、截图等场景。

### 🖱️ Computer Use 桌面自动化 — 像人一样操作你的电脑

看屏幕、点鼠标、敲键盘 — UseIO 的 Computer Use 能力让它像真人一样操作你的电脑：把执行范围从网页扩展到整个操作系统，记事本、Office、系统设置、文件资源管理器，任何桌面应用都可以操控。浏览器自动化负责网页内的操作，桌面自动化则接管浏览器之外的一切。

- **屏幕感知** — 截取屏幕画面并分析，识别界面结构、按钮位置和当前状态
- **窗口管理** — 枚举当前打开的窗口，把目标窗口带到前台
- **鼠标操作** — 单击、双击、右键、拖拽，点按屏幕上的目标位置
- **键盘输入** — 输入文本、模拟按键、组合键（如 Ctrl+C / Ctrl+V），支持中文输入
- **剪贴板** — 读取或写入系统剪贴板，配合组合键实现可靠的文本输入
- **滚动** — 在任意应用窗口内滚动页面

操作遵循「先看后动」的节奏，每一步都走完完整的四步闭环：

1. **感知** — 截屏分析当前桌面状态，确认目标应用和界面元素
2. **激活** — 将目标窗口带到前台，确保操作落在正确的应用上
3. **操作** — 点击、输入、滚动，完成界面交互
4. **验证** — 再次截屏确认操作生效，未生效则自动调整重试

> **与浏览器自动化的分工**：网页内的点击、表单填写、数据采集交给浏览器自动化（元素级定位，更精准）；记事本、Office、系统设置等桌面应用，以及没有网页界面、只能通过客户端使用的软件，交给桌面自动化。两类能力自动协同 — 网页内优先浏览器自动化，浏览器之外交给桌面自动化，无需你手动指定。

> **场景举例**：对它说「把终端里的报错复制到记事本存一份」→ 它定位记事本窗口、粘贴文本、保存文件，全程像真人在操作。

安全方面，截屏分析、窗口枚举等只读操作无需确认；点击、输入等会改变系统状态的操作，需要你确认后才会执行。连续多轮操作无进展时，UseIO 会自动停下并向你说明，避免盲目重试。

> ⚠️ 屏幕感知依赖视觉模型。使用桌面自动化前，请确保已在 **模型配置** 中配置支持视觉理解的模型。

### 🎤 语音输入 — 本地离线语音转文字，说话即输入

内置 SenseVoice 语音识别引擎，点击对话框输入区的麦克风按钮即可语音输入：录音结束自动转写为文字插入输入框，随后由 AI 结合最近对话自动润色纠错。模型下载一次即可离线使用，转写全程在本地完成，隐私零上传。

- **先插原文再润色** — 转写原文先插入输入框，润色完成后替换，不影响你正在输入的内容
- **润色纠错可关闭** — 在设置中可关闭 AI 润色，任何润色失败都会自动回退为原始转写文本
- **多源模型下载** — 支持 GitHub / GH-Proxy / HuggingFace / HF-Mirror 四种下载源，国内网络可选镜像加速
- **离线导入** — 支持从本地模型归档包导入模型，适合内网环境；还可随时删除模型释放空间、打开模型目录查看存放位置

> **场景举例**：双手离开键盘，对着麦克风说「帮我把刚才改的代码提交一下」→ 自动转写、润色、发送，一句话完成任务。

> ⚠️ 首次使用请在 **左侧菜单 → 设置 → 通用 → 语音输入** 中开启开关并下载语音识别模型，模型未下载时无法使用语音输入。

### 🧩 AI 结果可视化 — 把结论画出来

纯文字读起来费劲的结论，现在可以直接画给你看。开启后，UseIO 在**任务执行阶段**会把结果渲染成只读的展示界面：

- **表格与对比视图** — 多方案参数、版本差异、报价清单并排对照
- **键值清单与指标卡片组** — 字段型信息、关键指标一眼看清
- **分步清单与自定义布局** — 流程、检查项、任务进度按步骤展开
- **折叠面板** — 长内容按章节折叠收起，同组面板一次只展开一个
- **表格列级声明** — 按列分别设置宽度与底色，字段再多也能对齐
- **SVG 静态图表** — 折线、柱状、面积、散点、饼图 / 环形图

**只读、隔离、可控**：

- **只能看不能操作** — 不含脚本、事件属性与表单控件，不访问网络，也不改动软件设置
- **样式隔离** — 内容在独立样式中渲染，不影响应用自身界面与主题
- **本地留存** — 展示内容随对话存入本地数据库；关闭开关后，此前生成的内容仍照常显示

> ⚙️ **默认开启**：开关位于 **设置 → 通用 → AI 结果可视化**。开启时每轮执行任务的请求会额外附带该能力的说明与使用规则，约增加 2000~3000 tokens 上下文开销；关闭后这部分开销完全消失，已生成的内容仍照常显示。

> ⚠️ 内容过长时会生成失败或显示不完整，需要拆成多次呈现。另外，文件 diff、命令输出、搜索结果、计划步骤、诊断信息这类内容已有专用卡片展示，以工具返回的真实结果为准 —— 若 AI 自行绘制的内容与之不一致，请以工具结果为准。

> **场景举例**：对它说「把这三种方案的性能、成本、维护难度做成对比表，再画一张费用趋势图」→ 直接产出对比表格 + 折线图，比读三段文字快得多。

### 🔒 100% 本地运行 — 数据不出设备

- **没有云端服务** — 不依赖任何 UseIO 官方服务器
- **数据不出设备** — 所有对话、记忆、知识库均在本地处理与存储
- **模型自主可控** — 你自行配置 LLM API，UseIO 不内置任何模型
- **安全防护** — 系统目录黑名单、代码执行沙箱、启动密码保护、自动备份与恢复

```
你的输入 ──→ UseIO 本地处理 ──→ 你配置的 LLM API（仅对话内容）
                │
                ├──→ 本地记忆库（本地数据库）
                ├──→ 本地知识库（向量索引）
                └──→ 本地文件系统（工作区）
```

### 🔧 模型自由 + 无限扩展

**不绑定任何模型** — 兼容所有 OpenAI API 格式的服务：

| 类型 | 示例 |
|------|------|
| 国内模型 | DeepSeek、智谱 GLM、Kimi、通义千问、MiniMax |
| 国际模型 | OpenAI GPT 系列、Anthropic Claude（通过兼容接口） |
| 本地模型 | Ollama / LM Studio / vLLM 等本地部署 |
| 第三方服务 | 阿里百炼、火山方舟、腾讯云等 |

> 具体模型名称请查阅各服务商最新文档。支持配置多个模型，对话中随时切换。

**可扩展能力体系**：

- **SKILL.md 技能系统** — 编写 SKILL.md 定义自定义技能，打造专属工作流，支持导入 / 导出和社区分享
- **MCP 工具集成** — 通过 MCP 协议接入外部工具（数据库查询、API 调用、第三方服务），支持 OAuth 2.1 授权接入 GitHub / Notion 等要求登录授权的服务，Agent 像调用内置工具一样使用它们

---

## 📥 下载安装

### Windows

| 类型 | 说明 | 适合人群 |
|------|------|---------|
| **NSIS 安装包** (`.exe`) | 标准安装程序，支持自定义安装路径 | 大多数用户 |
| **便携版** (`.exe`) | 免安装，双击即用，不写注册表，数据保存在程序同目录的 `data` 文件夹 | 需要便携使用的用户 |

### macOS

| 格式 | 说明 |
|------|------|
| **DMG** (`.dmg`) | 标准 macOS 安装镜像，当前提供 Intel (x64) 版；Apple Silicon 机型经 Rosetta 2 运行 |

### Linux

🚧 **正在准备中，暂未提供下载。** 首个 Linux 版本（AppImage）发布后会在这里补充下载说明与系统要求。

> 📥 前往 [Releases 页面](https://github.com/cigery-useio/useio-releases/releases) 选择最新版本下载

### 系统要求

| 平台 | 最低系统版本 | 架构 | 磁盘空间 |
|------|------------|------|---------|
| Windows | Windows 10 1809+ | x64 | > 2 GB |
| macOS | macOS 13 Ventura+ | Intel x64（Apple Silicon 经 Rosetta 2） | > 2 GB |
| Linux | Ubuntu 20.04+（即将支持） | x64 | > 2 GB |

---

## 🚀 快速上手

### Step 1：安装并启动

下载对应平台的安装包，按提示完成安装后启动 UseIO。

### Step 2：配置大语言模型

UseIO 不内置任何模型，你需要配置一个 LLM API：

1. 进入左侧导航 **模型配置**，点击 **添加模型**
2. 填写 API Base URL、API Key、模型名称（接口协议固定为「兼容 OpenAI 接口协议」，无需选择）
3. 保存后即可在对话中使用

> 💡 以智谱 GLM 为例：
> - API Base URL: `https://open.bigmodel.cn/api/paas/v4`
> - Model Name: `glm-5.3`
>
> 如需使用屏幕读取 / 图片分析 / 桌面自动化功能，还需额外配置一个支持视觉的模型。

### Step 3：开始第一个任务

在对话框中直接描述你的需求：

```
帮我分析 src/components 目录，找出未使用的组件并清理
```

UseIO 会自动拆解任务、调用工具、逐步执行，你只需确认关键决策点。

> 💡 在对话框中输入 `@` 可以触发提及菜单，快速引用工作空间中的文件、目录或技能。

---

## 📋 功能全景

| 功能 | 说明 |
|------|------|
| **Agent 工具调用** | 20+ 项原子能力 + 30 余种内置工具，自动拆解任务链逐步完成 |
| **步数上限与中断恢复** | 单任务步数上限可在设置中调整（默认 1000 步，0 或超 5000 为不限制）；任务中断后可选择从失败处续跑或全部重来 |
| **多会话任务** | 支持后台并行执行任务，最多 3 个任务同时进行，前台不被阻塞 |
| **会话标题自动命名** | 新建对话按内容自动生成标题，历史列表右键可「重新生成」，手动改过的标题不会被覆盖 |
| **自动化任务** | 预设指令 + 触发时机，到点自动执行例行任务，支持单次 / 每天 / 每周 / 每月 / Cron |
| **屏幕读取与视觉分析** | 截取全屏画面，视觉模型识别 UI 结构、错误信息、图表数据 |
| **记忆视图** | 3D 可视化多层记忆分层协作，核心信息常驻、历史按需召回、知识库自动注入 |
| **知识库语义检索** | 本地向量嵌入模型驱动，自动注入相关知识，支持 Office / PDF 解析 |
| **技能系统** | 通过 SKILL.md 自定义技能，导入 / 导出 / 社区分享 |
| **MCP 工具集成** | 标准化协议接入外部工具，支持 OAuth 2.1 授权，无限扩展能力边界 |
| **浏览器自动化** | 控制 Chrome 执行多步骤网页操作、数据采集、表单填写 |
| **Computer Use 桌面自动化** | 像人一样操作任意桌面应用：屏幕感知、窗口管理、鼠标键盘输入、剪贴板与滚动 |
| **语音输入** | 本地离线语音转文字（SenseVoice），说话即输入，AI 自动润色纠错，支持多源下载与离线导入 |
| **AI 结果可视化** | 把结论渲染为表格（列宽可调）、清单、指标卡片、对比视图、折叠面板与 SVG 静态图表，只读展示、样式隔离；可在「设置 → 通用」中开关，全新安装默认开启 |
| **代码沙箱** | 内置 JavaScript / Python 执行环境，安全隔离 |
| **集成终端** | 执行 shell 命令，支持常驻进程管理和多会话 |
| **文档解析** | Word / Excel / PowerPoint / PDF 结构化提取 + OCR 图片文字识别 |
| **@提及功能** | 快速引用工作空间中的文件、目录或技能 |
| **检查点与撤销** | 敏感操作前自动创建检查点，支持撤销 / 重做 |

> 📖 详细使用指南请参阅 [官方文档](https://www.useio.com/docs.html)

---

## ❓ 常见问题

<details>
<summary><b>UseIO 是开源的吗？</b></summary>

UseIO 目前在持续快速迭代，源码暂未公开。Release 仓库提供免费的二进制安装包下载。
</details>

<details>
<summary><b>UseIO 需要联网吗？</b></summary>

UseIO 本身不需要联网即可运行。但 AI 对话功能需要你配置一个 LLM API，这部分网络请求直接从你的电脑发送至你配置的 API 服务，不经过 UseIO 的任何服务器。
</details>

<details>
<summary><b>支持哪些 LLM 模型？</b></summary>

兼容所有 OpenAI API 格式的模型服务，包括 DeepSeek、智谱 GLM、Kimi、通义千问、MiniMax、OpenAI GPT 系列、Anthropic Claude（通过兼容接口）、Ollama 本地模型等。具体模型名称请查阅各服务商最新文档。支持配置多个模型，在对话中随时切换。
</details>

<details>
<summary><b>Windows 安装时提示"SmartScreen 已阻止启动"？</b></summary>

这是因为 UseIO 的代码签名证书尚未被 Windows 识别。点击 **"更多信息"** → **"仍要运行"** 即可继续安装。
</details>

<details>
<summary><b>macOS 打开时提示"无法验证开发者"？</b></summary>

前往 **系统设置 → 隐私与安全性**，在底部找到提示信息，点击 **"仍要打开"** 即可。或通过终端执行：
```bash
xattr -cr /Applications/UseIO.app
```
</details>

<details>
<summary><b>数据存储在哪里？如何备份？</b></summary>

所有数据存储在本地用户目录下：
- **Windows**: `%APPDATA%/useio/`
- **macOS**: `~/Library/Application Support/useio/`
- **Linux**: `~/.config/useio/`

可在 **设置 → 通用 → 数据备份** 中导出完整数据备份。
</details>

<details>
<summary><b>如何卸载？</b></summary>

- **Windows**: 通过控制面板或设置中的"应用"卸载
- **macOS**: 将应用拖入废纸篓
- **Linux**: 删除 AppImage 文件即可

卸载不会自动删除用户数据，如需彻底清除请手动删除上述数据目录。
</details>

---

## 🤝 社区与支持

| 渠道 | 地址 |
|------|------|
| 🌐 官方网站 | [www.useio.com](https://www.useio.com) |
| 📖 使用文档 | [docs.useio.com](https://www.useio.com/docs.html) |
| 📧 联系邮箱 | cy@useio.com |
| 🐛 问题反馈 | [GitHub Issues](https://github.com/cigery-useio/useio-releases/issues) |

> 在使用中遇到任何问题，欢迎通过 GitHub Issues 或邮箱反馈。

---

## 📄 许可证

UseIO 是一款免费软件，采用自定义的 [最终用户许可协议（EULA）](LICENSE.md)。

**核心要点：**
- ✅ 个人和企业均可免费使用
- ✅ 数据完全本地化，你拥有全部控制权
- ✅ 可自由配置任意模型，不受厂商锁定
- ✅ 支持自定义技能和 MCP 工具扩展能力边界

**AI 功能特别免责条款：**
- AI 输出基于概率算法生成，具有不确定性
- 用户应自行验证 AI 输出的准确性和安全性
- 因使用或依赖 AI 功能造成的任何损失和风险由用户自行承担

完整协议请参见 [LICENSE.md](LICENSE.md) 文件。

---

<div align="center">

© 2026 UseIO.com All rights reserved.

**用输入输出重新定义人机协作**

</div>
