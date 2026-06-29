# Superpowers 0成本安全最佳实践工作流 (实战指南)

> **目标**: 在 Antigravity 环境中，利用 `obra/superpowers` 的先进方法论（Brainstorming/Planning），结合 0 成本的免费模型（Gemini/iFlow），并在**物理隔离**的环境下开发一个 Android 日记 App，彻底规避 Git Worktree 带来的风险。

---

## 核心哲学：混合动力 (Hybrid Engine)
*   **大脑 (Brain)**: 使用 Superpowers 的思维工具 (Brainstorming Skill) 来提升设计质量。
*   **手脚 (Hands)**: 使用 Antigravity 的原生执行能力 (Execution) 来写代码，**替代** Superpowers 那个危险的自动 Git 工作流。
*   **燃料 (Fuel)**: 全程使用免费模型 (Google Gemini Flash/Pro)。

---

## 第一阶段：建立“安全沙盒” (Isolation Phase)

为了防止 Superpowers 的自动脚本污染您现有的 `agent-dev-assets` 仓库，我们**必须**创建一个全新的、完全隔离的项目环境。

### 1.1 创建物理隔离文件夹
不要在现有工作区建子文件夹！直接在磁盘根目录或专门的 Workspace 根目录下新建。
```powershell
# 推荐操作
mkdir E:\workspace_antigravity\playground\AndroidDiary
cd E:\workspace_antigravity\playground\AndroidDiary
```

### 1.2 初始化独立的 Git 仓库
这是为了满足 Superpowers 对 git 的依赖，同时将其风险限制在这个文件夹内。
```powershell
git init
echo "# Android Diary App" > README.md
git add .
git commit -m "Initial commit"
# 此时创建一个 GitHub 远程仓库并关联（可选，推荐后期做）
```

### 1.3 配置 0 成本“燃料” (关键配置)
在项目根目录创建或配置 Agent 的模型设置 (假设 Antigravity 支持项目级配置或通过 Environment Variable)：

*   **配置目标**:
    *   **默认模型 (Default)**: `Gemini 2.5 Flash` (处理大量文件读取，免费 1500次/天)。
    *   **强推理模型 (Planner)**: `Gemini 2.5 Pro` 或调用 `iFlow CLI` (用于 Brainstorming，免费额度较少但够用)。

---

## 第二阶段：注入能力 (Skill Injection)

我们只安装**安全的** Skills，坚决不运行 `using-git-worktrees` 和 `finishing-a-development-branch`。

### 2.1 局部安装 Skills
在项目根目录创建 `.agents/skills` 文件夹，手动复制以下两个核心 Skill 的 `SKILL.md`：
1.  **Brainstorming** (负责设计)
2.  **Writing-Plans** (负责拆解任务)
*可以直接从 `obra/superpowers` 仓库复制这两个文件内容到本地，无需安装整个插件包。*

---

## 第三阶段：设计与蓝图 (Brainstorming & Design)

**实例场景**: 开发一个本地存储的 Markdown 格式 Android 日记 App。

### 3.1 启动 Brainstorming
在对话框中输入：
> "启动 brainstorming skill，我想做一个Android日记应用。"

**Agent 交互演示**:
*   **Agent**: "好的，我们要确定技术栈。是 Kotlin/Compose 还是 Flutter？"
*   **User**: "Kotlin + Jetpack Compose。"
*   **Agent**: "数据存储格式呢？"
*   **User**: "本地纯 Markdown 文件，不加密，方便我用 Obsidian 同步查看。"

### 3.2 UI 设计 (Visual Design Loop)
Superpowers 原生不包含 UI 画图，我们需要**外挂**这个流程：

1.  **寻找灵感 (外部)**:
    *   去 Dribbble 或 Mobbin 找一个喜欢的日记 App 截图。
    *   或者使用 **v0.dev / Stitch** 生成一个网页版的 UI 原型，截图保存。
2.  **视觉注入 (Visual Injection)**:
    *   将截图拖入 Antigravity 对话框。
    *   **Prompt**: *"这是我期望的 UI 风格（见附件）。请基于这个视觉风格，在 Brainstorming 文档中补充 `Theme.kt` 和 `Color.kt` 的设计规范。"*
3.  **Agent 动作**:
    *   利用 Gemini Flash 的识图能力，提取颜色代码 (HEX)、圆角大小、字体风格。
    *   将这些参数写入设计文档。

### 3.3 逻辑设计 (Logical Design)
在 Brainstorming 结束时，要求 Agent 生成一份核心数据结构文档：
```markdown
## Data Structure
- File Path: `/Documents/MyDiary/2026-02-01.md`
- Library: `flexmark-java` (for parsing MD)
```

---

## 第四阶段：生成微操计划 (Micro-Plans)

这是 Superpowers 的精髓：将大任务切碎。

### 4.1 运行 Writing-Plans
> "基于刚刚的设计，运行 writing-plans skill。"

### 4.2 审查生成的 Task List (关键风控点)
Agent 会生成以 2-5 分钟为单位的任务列表。**请仔细检查**：
*   [ ] 初始化 Android 项目结构
*   [ ] 创建 `Note` 数据类
*   [ ] 实现 `MarkdownRepository` 读取功能
*   ...

**注意**: 如果 Agent 试图生成 "Create Git Worktree" 这种任务，**直接手动删除**。我们就在主分支开发。

---

## 第五阶段：执行与验证 (Execution & Safety)

### 5.1 手动驾驶模式
不要让 Agent 自动跑完所有 50 个步骤。
*   **User**: "执行任务 1: 初始化项目结构。"
*   **Agent**: 修改文件...
*   **User**: "执行任务 2..."

### 5.2 验证与提交 (The Human Firewall)
每完成一个小模块（如完成了“数据读取层”）：
1.  **运行 App**: 在模拟器中跑起来，确保不闪退。
2.  **Review Diff**: 也就是在这里，你发挥 Antigravity 的 `View Changes` 功能。
3.  **Manual Commit**:
    > **User**: "功能正常，手动执行 git commit。"
    ```powershell
    git add .
    git commit -m "Feat: Implement Markdown parsing logic"
    ```
    *这完全符合您的“严禁 Agent 擅自 Commit”的规则。*
---

## 第六阶段：可行性与风险分析 (Feasibility & Risk Matrix)

### 6.1 可行性分析 (Why it works)
*   **技术兼容性**: Antigravity 本质上兼容绝大多数 CLI 工具链。只要能运行 `git` 和 `echo`，就能跑通这套流程。
*   **模型能力**: Gemini 1.5/2.5 Pro 的推理能力足以支撑 Brainstorming 的复杂逻辑，Flash 模型足以处理普通代码生成。
*   **人类介入**: 通过移除自动执行脚本，将“不可控的 Agent 循环”变成了“可控的对话回合”，技术上没有阻塞点。

### 6.2 剩余风险与对策 (Risk Mitigation)
| 风险点 | 严重级 | 应对策略 |
| :--- | :--- | :--- |
| **Skill 幻觉** | 中 | Agent 可能会幻想出不存在的 `Writing-Plans` 参数。对策：一旦报错，立即切换到普通对话模式，手动粘贴计划。 |
| **Token 溢出** | 低 | 免费层有 RPM 限制。对策：Brainstorming 包含大量文字，建议分段进行，或遇到 Rate Limit 时喝杯咖啡。 |
| **环境污染** | 低 | Agent 可能会在当前目录下乱建 `.gitXXX` 文件。对策：这就是为什么要建立 `playground` 文件夹的原因，随时可以全删重来。 |

---

## 总结：收益表

| 维度 | 传统 Superpowers 模式 | 本工作流 (0成本安全版) |
| :--- | :--- | :--- |
| **金钱成本** | $20+ (Zen Service) | **$0** (Gemini Free Tier) |
| **Git 风险** | 高 (自动 Worktree/Commit) | **零** (手动 Commit，单分支) |
| **UI 质量** | 纯盲写，效果随机 | **高** (基于截图/Stitch 视觉锚定) |
| **可控性** | Agent 容易失控 | **人机协同，步步为营** |

这份工作流将 Superpowers 的**思维优势**（把大象装进冰箱分几步）提取出来，扔掉了它昂贵且危险的**执行外壳**，是目前最适合 Antigravity 环境的实践方案。

## 附件：结构化总结 (Summary)

```markdown
📌 Superpowers 0成本安全最佳实践工作流 (0-Cost Safety Workflow)
├── 🧠 核心哲学 (Core Philosophy)
│   ├── 🤖 混合动力 (Hybrid Engine)
│   │   ├── 🧠 Brain: Superpowers Planning
│   │   └── ✋ Hands: Antigravity Execution
│   └── ⛽ 0成本燃料 (Free Fuel: Gemini/iFlow)
├── 🛡️ 安全沙盒搭建 (Isolation Setup)
│   ├── 📂 物理隔离 (Physical Isolation: /playground)
│   └── 🚫 规避嵌套 (No Nested Git)
├── ⚡ 能力注入 (Skill Injection)
│   ├── ✅ Brainstorming (Design)
│   ├── ✅ Writing-Plans (Task Breakdown)
│   └── ❌ 禁止 Worktrees (No Auto-Git)
├── 🎨 设计闭环 (Design Loop)
│   ├── 🖼️ 视觉注入 (Visual Injection: Screenshots)
│   └── 📝 逻辑设计 (Logical Data Structure)
├── 🏗️ 执行与风控 (Execution & Control)
│   ├── 📋 生成微操计划 (Micro-Plans)
│   ├── 🚦 手动驾驶 (Manual Execution)
│   └── 🧱 人肉防火墙 (Human Firewall: Manual Commit)
└── 🚀 结论 (Conclusion)
    └── ✅ 极低风险，极高掌控 (Low Risk, High Control)
```
