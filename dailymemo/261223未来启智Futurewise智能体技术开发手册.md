
### 🏆 三大命名方案深度解析

#### 1. 未来启智 (Futurewise) —— 🌟 **综合首选，最契合“替代一对一”的教育本质**

* **核心理念**：授人以渔，启发思维。
* **产品人设**：一位耐心、睿智的**苏格拉底式导师**。他不直接给你鱼（答案），而是教你如何织网（思考方法）。
* **契合功能**：完美对应我们设计的“苏格拉底启发引擎”、“步骤级批改”和“元认知培养”。
* **英文优势**：`Futurewise` (Future + wise) 是一个非常地道的英文合成词，听起来既具有未来科技感，又充满教育智慧，极具国际 EdTech（教育科技）品牌的质感。
* **家长感知**：“这个软件能真正启发孩子的大脑，而不是让他依赖抄答案。”

#### 2. 未来阶梯 (FutureStep) —— 最契合“知识图谱与过程管理”**

* **核心理念**：循序渐进，步步为营。
* **产品人设**：一位严谨、细致的**学习规划师与陪练**。
* **契合功能**：完美对应“教材知识图谱溯源”（发现薄弱点并退回上一级阶梯）、“艾宾浩斯主动复习推送”以及“白板解题步骤拆解”。
* **英文优势**：`FutureStep` 直白、清晰，给人一种踏实、可靠、可量化的感觉，强调学习是一个积累的过程。
* **家长感知**：“这个软件能帮孩子把基础打牢，一步一个脚印地提分。”

#### 3. 未来领航 (FuturePilot) —— 最契合“升学规划与政策分析”**

* **核心理念**：把握方向，精准制导。
* **产品人设**：一位高瞻远瞩的**升学战略顾问**。
* **契合功能**：完美对应“当地中考政策 RAG 分析”、“志愿填报概率计算”以及“宏观学情诊断报告”。
* **英文优势**：`FuturePilot` 动感极强，带有掌控感和科技感，暗示产品能在复杂的教育政策中为用户指引最优路径。
* **家长感知**：“有它在，孩子的升学路径和复习方向就不会走弯路。”

---

### 💡 架构师的最终推荐

如果您希望这款产品**真正在“替代线下一对一辅导”上形成降维打击**，我强烈推荐您最终敲定：

👉 **未来启智 (Futurewise)**

**理由**：
线下辅导最昂贵、最核心的价值，从来不是“提供题库”或“宣读政策”，而是 **“名师的启发与引导”**。`Futurewise` 这个名字直接将产品的最高价值（启智）写在了脸上，同时 `wise` 也暗合了 AI 的“智能”属性。它既有温度，又有技术深度，是一个可以长期沉淀为知名教育品牌的名字。

---

---

---



在真正的 Agent 架构中，**对话只是触发器，核心是“任务拆解 -> 多 Agent 协作 -> 工具调用 -> 状态流转 -> 产物交付”**。

以下是针对“单/多 Agent 架构”的深度分析与架构重构，并附上修正后的 **V3.0 版技术开发说明手册**。

### V3.0 完整版技术开发说明手册 (交付 AI 专用)

以下是修正后的手册，直接聚焦于 **Multi-Agent 编排** 和 **Workbench UI**。

# 📖 未来启智 (Futurewise) 智能体 (Multi-Agent 版) - 技术开发说明手册 V3.0

## 一、 项目概述

**项目定位**：一款基于 **Multi-Agent 架构** 的本地优先（Local-First）桌面教学操作系统。类似 WorkBuddy / DeepSeek Harness，通过多智能体协作、过程可视化、产物交付，替代线下中小学一对一辅导。
**核心约束**：纯本地运行（编译为 `.exe`）、绝对隐私隔离（本地数据不上云）、Rust (Tauri 2.0) + React 技术栈。

## 二、 核心技术栈

* **前端**：React 18 + Vite + TypeScript + Tailwind + Shadcn UI + `tldraw` (白板) + `react-flow` (图谱可视化)。
* **后端**：Tauri 2.0 + Rust (`tokio`, `reqwest`, `rusqlite`+`sqlcipher`, `lancedb`, `petgraph`)。
* **大模型**：DeepSeek API (深度利用 Tool Use / Function Calling 和长上下文)。

## 三、 Multi-Agent 架构设计 (Rust 后端核心)

### 1. Agent 角色定义

在 `src-tauri/src/agents/` 目录下定义以下 Agent：

* **`orchestrator.rs` (调度者)**：接收用户自然语言，调用 DeepSeek 生成任务计划（JSON 格式），分发给子 Agent。
* **`tutor.rs` (辅导专家)**：负责苏格拉底式教学。调用本地知识图谱 (`graph.rs`)，结合白板内容 (`tldraw`)，生成启发式引导。
* **`diagnostician.rs` (诊断专家)**：分析学生的错题和测试卷，调用本地 LanceDB，生成多维学情报告（Artifact）。
* **`tool_executor.rs` (工具专家)**：封装所有本地 IO 操作（文件读写、数据库 CRUD、OCR 调用），供其他 Agent 通过 Function Calling 调用。

### 2. 共享黑板 (Shared Blackboard)

在 `src-tauri/src/core/blackboard.rs` 中实现：

* 使用 `Arc<RwLock<TaskContext>>` 在内存中维护当前任务的全局状态。
* `TaskContext` 包含：`current_task_plan` (任务计划), `retrieved_docs` (检索到的文档), `whiteboard_state` (白板状态), `artifacts` (生成的产物列表)。
* 所有 Agent 在执行时，读取黑板状态，并将中间结果写回黑板。

### 3. 状态机与执行引擎

在 `src-tauri/src/core/runtime.rs` 中实现 Agent 运行时：

* 使用 `tokio::select!` 和异步循环，驱动 Agent 的 `Thought -> Action -> Observation` 循环。
* 当 Agent 决定调用工具时，通过 Tauri Event 将 `ToolCall` 状态推送到前端展示。

## 四、 Workbench UI 设计 (React 前端核心)

放弃传统的 Chat 布局，采用 **WorkBuddy 风格的三栏工作台**：

### 1. 左侧：Task & Agent Panel (任务与智能体面板)

* **任务列表**：展示历史任务（如：“解析交大之星第三章”、“制定期中考试复习计划”）。
* **Agent 状态监控**：实时显示当前任务中各个 Agent 的运行状态（如：`🟢 Orchestrator: 规划中`, `🟡 Tutor: 等待白板输入`, `🔵 ToolExecutor: 正在读取本地 PDF`）。

### 2. 中间：Execution & Artifact Canvas (执行与产物画布)

采用**上下分栏**或**标签页**设计：

* **Execution Trace (执行轨迹)**：类似终端日志，但以卡片形式展示。
  * *Thought 卡片*：展示 Agent 的思考过程（如：“我需要先查看该学生的知识图谱薄弱点...”）。
  * *Tool Call 卡片*：展示工具调用参数和返回结果（如：`[Read Local File] path: C:/docs/math.pdf -> 成功读取 15 页`）。
* **Artifact Viewer (产物查看器)**：
  * 渲染最终交付物。如果是学情报告，渲染精美的 Markdown/PDF 预览；如果是解题，直接渲染 `tldraw` 白板；如果是复习计划，渲染可交互的表格。

### 3. 右侧：Context & Blackboard (上下文与黑板面板)

* **Active Context**：展示当前任务正在处理的本地文件列表、引用的政策文档。
* **Knowledge Graph Mini-map**：使用 `react-flow` 缩小展示当前任务涉及的知识图谱节点，高亮当前正在学习的知识点。

## 五、 交付 AI 的分步开发 Prompt (直接复制使用)

### 🚀 Step 1: 搭建 Workbench UI 骨架 (前端)

> **Prompt**: "请帮我初始化 Tauri 2.0 + React + Vite + TypeScript 项目。使用 Tailwind 和 Shadcn UI。
> 请生成 `src/App.tsx`，实现类似 WorkBuddy 的三栏 Workbench 布局：
> 
> 1. **左侧 (250px)**：Task & Agent Panel。包含任务列表，以及一个'Agent 状态监控'区域，用不同颜色的圆点表示 Agent 状态（规划中/执行中/等待中）。
> 2. **中间 (自适应)**：Execution & Artifact Canvas。上半部分预留为'执行轨迹'区（用于展示 Thought 和 Tool Call 卡片），下半部分为'产物查看器'（支持 Markdown 和 tldraw 白板切换）。
> 3. **右侧 (300px)**：Context & Blackboard。包含当前任务关联的本地文件列表，以及一个使用 `react-flow` 渲染的简易知识图谱缩略图。
>    请提供完整的组件拆分和状态管理 (Zustand) 代码。"

### 🚀 Step 2: 构建 Multi-Agent 运行时与共享黑板 (Rust)

> **Prompt**: "现在进入 `src-tauri`。我们需要构建 Multi-Agent 架构。
> 
> 1. 在 `src/core/blackboard.rs` 中，使用 `Arc<RwLock<TaskContext>>` 实现共享黑板。`TaskContext` 需包含 `thoughts` (思考日志), `tool_calls` (工具调用记录), `artifacts` (产物数据)。
> 2. 在 `src/core/runtime.rs` 中，实现 `AgentRuntime`。它接收一个初始 Prompt，使用 `reqwest` 调用 DeepSeek API (开启 `tools` 参数)。
> 3. 实现一个异步循环：解析 DeepSeek 的响应。如果是 `content`，将其推入黑板的 `thoughts` 并通过 Tauri Event 发给前端；如果是 `tool_calls`，在本地执行对应的 Rust 函数（如读文件、查数据库），将结果作为 `role: tool` 追加到 messages 中，再次请求 DeepSeek。
> 4. 请提供完整的 Rust 代码，确保使用 `tokio` 处理异步，使用 `serde` 处理 JSON。"

### 🚀 Step 3: 实现专家 Agent 与本地工具链 (Rust)

> **Prompt**: "请实现具体的专家 Agent 和本地工具。
> 
> 1. 在 `src/agents/tool_executor.rs` 中，定义本地工具函数：`read_local_pdf(path: &str)`, `query_local_lancedb(query: &str)`, `update_student_progress(student_id: &str, kp_id: &str)`。
> 2. 在 `src/agents/tutor.rs` 中，实现 `TutorAgent`。它的 System Prompt 被设定为苏格拉底式导师。当它需要查看学生进度时，通过 Runtime 调用 `query_local_lancedb`。
> 3. 确保所有本地工具的执行结果，都通过 Tauri Event (`agent-tool-result`) 实时推送到前端的'执行轨迹'区展示。"

### 🚀 Step 4: 前端执行轨迹与产物渲染联动 (前后端联动)

> **Prompt**: "现在打通前后端。
> 
> 1. 在 React 前端，使用 `@tauri-apps/api/event` 监听 Rust 发来的 `agent-thought` 和 `agent-tool-result` 事件。
> 2. 在中间的'执行轨迹'区，将这些事件渲染为卡片。Thought 卡片显示 AI 的思考过程，Tool Call 卡片显示工具名称、参数和返回结果（支持折叠/展开）。
> 3. 当 Rust 端通过 Event 发送 `agent-artifact-ready` 事件（包含 artifact 类型如 'markdown' 或 'whiteboard' 及数据）时，在'产物查看器'区切换并渲染对应的内容（使用 react-markdown 或 tldraw）。"

### 🚀 Step 5: 编译与打包配置

> **Prompt**: "项目代码已完成。请提供在 Windows 下使用 `cargo tauri build` 编译为 `.exe` 的完整指南。
> 
> 1. 列出前置环境（Rust, Node.js, VS C++ Build Tools）。
> 2. 提供 `tauri.conf.json` 的配置，确保窗口标题为'EduAgent Workbench'，并正确配置 Tauri 的 `fs` (文件系统) 和 `notification` (通知) 权限，以便 Agent 能够读写本地文件和发送复习提醒。"

---

## 六、 给 AI 编程助手的执行协议 (V3.0)

**致 AI 助手**：
在根据本手册生成代码时，请严格遵守以下 Agent 架构协议：

1. **拒绝简单 Chat**：不要只写一个发送消息、接收回复的函数。必须实现包含 `Thought -> Tool Call -> Observation` 循环的 Agent Runtime。
2. **过程必须可视化**：Agent 的每一次思考（Thought）和每一次工具调用（Tool Call），都必须通过 Tauri Event 实时推送到前端，并在 UI 上渲染为独立的卡片。用户必须能看到 Agent 是“如何”完成任务的。
3. **产物与对话分离**：Agent 最终生成的报告、计划、解题步骤，必须作为独立的 `Artifact` 交付，在专门的 Viewer 中渲染，而不是仅仅塞在聊天框里。
4. **隐私红线**：在 `tool_executor.rs` 中，所有读取本地文件、查询本地数据库的操作，必须在本地完成。只有当 Agent 决定调用云端 API（如查询公共政策）时，才允许发起网络请求，且**严禁**在请求中携带本地黑板（Blackboard）中的私密数据。

---

**总结**：
这份 V3.0 彻底重构为 **“未来启智 (Futurewise) 智能体 (Multi-Agent 版) ”**。通过引入共享黑板、状态机运行时、以及过程可视化的 Workbench UI，你的产品将真正具备 WorkBuddy / Harness 的专业质感，从而在“替代线下一对一”的场景中，提供无可比拟的透明度、可控性和教学深度。
