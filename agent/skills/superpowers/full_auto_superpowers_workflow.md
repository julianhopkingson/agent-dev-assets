# Superpowers 全自动开发工作流 (极客实验版)

> **目标**: 在严格隔离的沙盒环境中，解锁 `obra/superpowers` 的**完全体形态**。利用 **Git Worktrees** 进行环境隔离，通过 **TDD (测试驱动开发)** 闭环实现“红-绿-重构”的自动化，并利用 **Subagent** 实现多任务并行开发。

> [!CAUTION]
> **高风险预警**：此工作流包含**自动创建 Git 分支**、**自动提交代码 (Auto-Commit)** 和**文件系统大规模操作**。
> 请务必在 `playground` 或**非生产环境**中运行！严禁在主项目仓库直接尝试。

---

## 核心哲学：全自动精加工 (Full Automation)
与“0成本安全版”的人机协同不同，本模式旨在构建流水线：
*   **大脑 (Brain)**: Brainstorming + Writing Plans (制定蓝图)
*   **躯干 (Trunk)**: Git Worktrees (并行隔离环境)
*   **手脚 (Hands)**: Subagents + TDD Loop (自动写代码、自动跑测试、自动修 Bug)

---

## 第一阶段：建立“绝对隔离”沙盒 (Environment Setup) 💪

为了容纳 Superpowers 的“破坏性创新”，我们必须构建一个完全独立的世界。

### 1.1 创建物理隔离文件夹 (The Playground) 💪
不要在现有工作区建子文件夹！直接在 `playground` 目录下新建项目。
```powershell
# 1. 切换到实验田
cd E:\workspace_antigravity\playground

# 2. 创建全新的项目目录
mkdir AutoApp
cd AutoApp
```

### 1.2 初始化独立的 Git 仓库 (The Repo) 💪
Superpowers 必须依赖 Git 来管理 Worktree。
```powershell
# 1. 初始化 Git
git init
echo "# AutoApp - Superpowers Experiment" > README.md
git add .
git commit -m "Initial commit"

# 2. (必选) 关联 GitHub 远程仓库
# 推荐使用 gh cli 或手动去网页新建仓库
# gh repo create AutoApp --public --source=. --remote=origin
```

### 1.3 注入全套能力 (Skill Injection) 💪
在项目根目录创建 `.agents/skills` 文件夹，并放入以下 5 个核心 Skill (缺一不可)：
1.  `brainstorming` (构思)
2.  `writing-plans` (规划)
3.  **`using-git-worktrees`** (环境隔离核心)
4.  **`test-driven-development`** (TDD 循环核心)
5.  **`finishing-a-development-branch`** (合并与清理)


**官方仓库地址**: [obra/superpowers](https://github.com/obra/superpowers)
> **📂 技能路径**: 该仓库下的 `skills/` 目录。

#### 🧪 Prompt Engineering 实验室
> **原则**: 授权 Agent 执行 **Infrastructure-as-Prompt (指令即基础设施)**。无需手动下载，直接让 Agent 去拉取。

| ❌ 糟糕的手动操作 (Manual) | ✅ 优秀的自动化指令 (Fully Auto) |
| :--- | :--- |
| 手动打开 GitHub，下载 Zip，解压，复制文件到目录。 | "运行 `run_command`。克隆 `https://github.com/obra/superpowers` 到临时目录，将其中的 `skills/` 下的 `brainstorming`, `writing-plans`, `using-git-worktrees`, `test-driven-development`, `finishing-a-development-branch` 这 5 个文件夹注入到我当前项目的 `.agents/skills` 中，然后清理临时文件。" |

*   **实战操作**:
    您可以将上面的“优秀的自动化指令”直接粘贴给 Antigravity，它会一键为您搭建好整套“超能力”运行环境。

---

## 第二阶段：宏观规划与设计 (Macro-Planning & Design) 💪➕🧠

在本阶段，我们不仅要“想清楚”，还要将想法编译成 Subagent 能无脑执行的**机器指令**。

### 2.1 视觉注入与 UI 设计 (Visual Design Injection) 💪➕🧠
> **🛠️ 调用技能**: `brainstorming` (配合 Gemini 识图能力)
Subagent 没有审美，我们必须在 Brainstorming 阶段注入视觉标准。

1.  **寻找灵感 (外部)**:
    *   使用 **v0.dev / Stitch** 生成一个网页版的 UI 原型，截图保存。
    *   或者去 Dribbble 找类似的 App 设计图。
2.  **视觉锚定 (Visual Anchor)**:
    *   将截图拖入 Antigravity 对话框。
    *   **Prompt**:
        > "运行 brainstorming skill。我想做一个 Android 日记 App。
        > **附件是期望的 UI 风格**。请提取其中的：
        > 1. 主题色 (Primary Color HEX)
        > 2. 圆角半径 (Corner Radius)
        > 3. 字体层级 (Typography)
        > 并将其写入设计文档的 `Theme.kt` 规范中。"

#### 🧪 Prompt Engineering 实验室
> **原则**: 强制 Agent 提取 **Token (硬参数)**，而非提供文学性描述。

| ❌ 糟糕的 Prompt (BAD) | ✅ 优秀的 Prompt (GOOD) |
| :--- | :--- |
| "参考这张图，做一个差不多的日记 UI。" | "运行 `brainstorming`。请分析附件图并提取其色彩系统 (Hex)、圆角 (dp) 和主要外边距。将这些 **Design Tokens** 定义为一份接口规范。" |

### 2.2 启动深度头脑风暴 (Deep Brainstorming) 💪➕🧠
> **🛠️ 调用技能**: `brainstorming`
在视觉确定的基础上，锁定技术栈。

*   **关键决策点**:
    1.  **技术栈锁定**: "使用 Jetpack Compose, Room Database 2.6.1, Hilt。"
    2.  **Schema 定义**: "Table: `DiaryEntry`, Fields: `id`, `content`, `mood`。"

#### 🧪 Prompt Engineering 实验室
> **原则**: 锁死 **Constraint (技术锚点)**。如果不锁死版本，AI 可能会引入与你环境不兼容的代码。

| ❌ 糟糕的 Prompt (BAD) | ✅ 优秀的 Prompt (GOOD) |
| :--- | :--- |
| "帮我设计一下日记 App 的架构。" | "运行 `brainstorming`。设计架构：必须使用 **Room 2.6.1**, 必须支持 **KSP**, 必须包含 `DiaryDao`。表结构须符合附件 Schema。" |

### 2.3 生成机器级蓝图 (Writing Machine-Readable Plans) 💪➕🧠
> **🛠️ 调用技能**: `writing-plans`
这是全自动流程成败的关键。我们需要运行 `writing-plans` skill 将设计文档转化为**原子化任务列表**。

*   **操作指令**:
    > "设计已确认。现在运行 writing-plans skill，请生成详细的 TDD 任务列表。"

#### 🧪 Prompt Engineering 实验室
> **原则**: 强制要求 **Atomic (原子化)** 和 **Verification (可验证性)**。

| ❌ 糟糕的 Prompt (BAD) | ✅ 优秀的 Prompt (GOOD) |
| :--- | :--- |
| "基于刚才的设计，写个开发计划。" | "运行 `writing-plans`。任务要求：1. 针对每一个功能先写测试；2. 必须包含具体的 **Shell 验证命令**；3. 一个任务只改一个类。" |

*   **什么是“机器可读”的计划？**
    Subagent 没有人类的直觉，计划必须包含**文件路径**、**代码签名**和**验证命令**。

    | ❌ 模糊的人类计划 | ✅ 精确的机器计划 |
    | :--- | :--- |
    | "创建数据库类" | "在 `app/src/.../db/` 下创建 `AppDatabase.kt`，继承 `RoomDatabase`。" |
    | "写个测试测一下" | "创建 `androidTest/.../db/DatabaseTest.kt`，测试 `insert()` 方法，断言插入后 count 为 1。" |

*   **Plan 样本 (Expectation)**:
    Agent 应该生成类似以下的 JSON/Markdown 结构：
    ```markdown
    [ ] **Task 1: Infrastructure Setup**
        - Action: Modify `build.gradle.kts` to add Room dependencies.
        - Verification: Run `./gradlew clean build` to ensure no dependency conflicts.
    [ ] **Task 2: Entity Definition**
        - Action: Create `DiaryEntry.kt` with `@Entity` annotation.
        - Verification: N/A (compile check only).
    [ ] **Task 3: DAO Implementation (TDD)**
        - Action: Create `DiaryDaoTest.kt` (Red state).
        - Action: Implement `DiaryDao` interface.
        - Verification: Run `./gradlew connectedAndroidTest -P...Arguments.class=...DiaryDaoTest`
    ```

---

## 第三阶段：全自动循环 (The Automation Loop) 🧠

这是本工作流的核心。Agent 将接管控制权，进入 `Loop` 状态。

### 3.1 自动创建 Worktree (Multiverse) 🧠
> **🛠️ 调用技能**: `using-git-worktrees`
Agent 读取计划后的第一个动作：
> "为了不影响主分支，我正在创建临时工作区..."
*   **指令**: `git worktree add ../AutoApp-task-01 task/implement-database`
*   **结果**: 你的磁盘上会出现一个平行的文件夹 `AutoApp-task-01`。
*   **优势**: 主目录代码保持干净，你甚至可以在主目录继续做别的事。

#### 🧪 Prompt Engineering 实验室
> **原则**: 明确 **Scope (隔离范围)**。AI 需要知道它被授权在哪个特定“位面”进行破坏性尝试。

| ❌ 糟糕的 Prompt (BAD) | ✅ 优秀的 Prompt (GOOD) |
| :--- | :--- |
| "去执行第一个任务吧。" | "运行 `using-git-worktrees`。为 `Task 1` 创建独立位面 `feat-db-setup` 并切换到该目录开始开发。" |

### 3.2 TDD 闭环 (Red-Green-Refactor) 🧠
> **🛠️ 调用技能**: `test-driven-development`
Agent 进入 `AutoApp-task-01` 目录，开始 TDD 循环：

1.  **Red (写测试)**:
    *   Agent 先写 `DiaryDatabaseTest.kt`。
    *   运行测试 -> **失败** (因为功能还没写)。
    *   *Agent 确认*: "很好，测试失败了，符合预期。"
2.  **Green (写实现)**:
    *   Agent 编写 `DiaryDatabase.kt`。
    *   运行测试 -> **失败** (可能有 Bug)。
    *   *Agent 自修正*: "发现空指针异常，正在通过 `ripgrep` 定位并修复..."
    *   再次运行 -> **成功**。
3.  **Refactor (重构)**:
    *   Agent 检查代码风格。
    *   **自动提交**: `git commit -m "Feat: Implement Diary Database"` (无需人类审批)。

#### 🧪 Prompt Engineering 实验室
> **原则**: 授予 **Self-Healing (自修复)** 权限。这是实现全自动循环的关键。

| ❌ 糟糕的 Prompt (BAD) | ✅ 优秀的 Prompt (GOOD) |
| :--- | :--- |
| "根据计划开始写代码吧。" | "模式：`test-driven-development`。针对 `DiaryDao` 跑红-绿循环。**允许 5 次自动 Debug 循环**。测试全绿后自动 Commit。" |

### 3.3 Subagent 并行 (高级玩法) 🧠
如果任务列表有两项不冲突的任务（如“数据库层”和“UI图标绘制”）：
*   Agent 可以启动 **Subagent A** 去 `worktree-db` 目录写数据库。
*   同时启动 **Subagent B** 去 `worktree-ui` 目录画 UI。
*   两个 Agent 互不干扰，独自进行 TDD 循环。

---

## 第四阶段：收敛与合并 (Convergence) 🧠

当 Subagent 报告 "Mission Completed" 后：

### 4.1 自动化验收 🧠
> **🛠️ 调用技能**: `finishing-a-development-branch`
Agent 会运行 `finishing-a-development-branch` skill：
1.  **Lint Check**: 全局代码风格检查。
2.  **Integration Test**: 运行全量测试套件。
3.  **Cleanup**: 删除 `AutoApp-task-01` 文件夹（物理删除）。
4.  **Prune**: `git worktree prune`。

#### 🧪 Prompt Engineering 实验室
> **原则**: 强调 **Cleanup (收敛与清理)**。确保物理隔离环境被彻底销毁，防止资源泄露。

| ❌ 糟糕的 Prompt (BAD) | ✅ 优秀的 Prompt (GOOD) |
| :--- | :--- |
| "活干完了，清理一下吧。" | "运行 `finishing-a-development-branch`。执行全量测试审计、Lint 检查。确认主分支同步后，物理销毁 `AutoApp-task-01` 工作区。" |

### 4.2 最终合并 🧠
代码被 Merge 回主分支 (Main)。此时你才会在主目录看到新生成的代码。

---

## 总结：模式与收益

### 交互模式图例 (Legend)
*   💪 **Manual (纯手工)**: 需要人类完全主导的操作。
*   💪➕🧠 **Collaborative (人机协作)**: 人类提供意图，AI 执行生成，人类审批。
*   🧠 **Fully Auto (全自动)**: AI 接管控制权，自动执行、反馈、修正。

### 阶段模式汇总表 (Phase Summary)

| 阶段 (Phase) | 步骤 (Step) | 模式 (Mode) | 核心技能 (Skill) |
| :--- | :--- | :--- | :--- |
| **P1. 环境搭建** | 1.1 创建目录 | 💪 Manual | N/A |
| | 1.2 Git初始化 | 💪 Manual | N/A |
| | 1.3 注入Skills | 💪 Manual | N/A |
| **P2. 规划设计** | 2.1 视觉注入 | 💪➕🧠 Collab | `brainstorming` |
| | 2.2 头脑风暴 | 💪➕🧠 Collab | `brainstorming` |
| | 2.3 生成蓝图 | 💪➕🧠 Collab | `writing-plans` |
| **P3. 自动循环** | 3.1 创建 Worktree | 🧠 Auto | `using-git-worktrees` |
| | 3.2 TDD 循环 | 🧠 Auto | `test-driven-development` |
| | 3.3 并行开发 | 🧠 Auto | (Subagent Dispatch) |
| **P4. 收敛合并** | 4.1 验收清理 | 🧠 Auto | `finishing-a-development-branch` |
| | 4.2 最终合并 | 🧠 Auto | (Git Merge) |

### 风险与收益矩阵

| 维度 | 0成本安全版 (Safe Mode) | 全自动极客版 (Full Auto Mode) |
| :--- | :--- | :--- |
| **人类角色** | 驾驶员 (Driver) | 监工 (Overseer) |
| **代码提交** | **手动 (Manual)** | **自动 (Auto-Commit)** |
| **开发环境** | 单一目录 | **多目录 (Multiverse)** |
| **适合场景** | 生产环境、核心业务 | **黑客松、原型验证、独立模块** |
| **快感来源** | 掌控感 | **观赏性 (看AI自己干活)** |

此工作流是 AI 辅助编程的终极形态之一，它要求使用者对 Git 原理有极深的理解，能够处理可能出现的“Worktree 幽灵残留”等复杂情况。

## 附件：结构化总结 (Summary)

```markdown
📌 Superpowers 全自动开发工作流 (Full-Auto Experimental Workflow)
├── ⚙️ 核心引擎 (Core Engine)
│   ├── 🌿 Git Worktrees (Multiverse)
│   ├── 🔄 TDD Loop (Red-Green-Refactor)
│   └── 🤖 Subagents (Parallel Workers)
├── 🛠️ 技能全解 (Skills Unleashed)
│   ├── ✅ Brainstorming + Writing-Plans
│   ├── ⚡ using-git-worktrees (Isolation)
│   └── 🧪 test-driven-development (Auto-Test)
├── 🛡️ 绝对隔离 (Isolation Setup)
│   ├── 📂 Playground: /playground/AutoApp
│   ├── 🐙 GitHub Repo: Dedicated Repository
│   └── ⚡ Skill Injection: All 5 Core Skills
├── 🎨 设计与规划 (Design & Plan)
│   ├── 🖼️ 视觉注入 (Visual Injection: Stitch/v0)
│   ├── 🧠 Deep Brainstorming (Stack/Schema)
│   ├── 📝 Machine-Readable Plans (Atomic Tasks)
│   └── 🧪 **Prompt Engineering** (BAD vs GOOD Guides)
├── 🎢 自动化闭环 (The Loop)
│   ├── 1️⃣ Plan: 生成机器可读任务
│   ├── 2️⃣ Isolate: 创建平行宇宙 (Worktree)
│   ├── 3️⃣ Code: 自动写测试 -> 自动修 Bug
│   ├── 4️⃣ Commit: 自动提交代码 (Auto-Commit)
│   ├── 5️⃣ Merge: 合并回主宇宙并销毁副本
│   └── 🛡️ **Self-Healing** (Authorized via Prompt)
└── ⚠️ 极客警示 (Geek Warning)
    ├── 🔴 必须在 Playground 运行
    └── 🔴 必须接受 Auto-Commit 风险
```
