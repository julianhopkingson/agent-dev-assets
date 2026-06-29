# Git Worktree 原理与风险控制深度解析

## 1. 什么是 Git Worktree？

### 1.1 核心概念
通常情况下，一个 Git 仓库对应文件系统中的一个文件夹（Work Directory）。如果你想同时开发两个分支（比如 `feature-A` 和 `bugfix-B`），传统的做法是：
*   **切换分支 (`git checkout`)**: 文件内容会瞬间改变。这导致你无法同时在编辑器里打开两个分支的代码进行对比，或者在跑测试时不能切分支。
*   **重新 Clone**: 克隆两份仓库。但这会占用双倍磁盘空间，且两个仓库的 `.git` 元数据不共享，fetch/pull 需要做两遍。

**Git Worktree** 允许你从同一个 `.git` 仓库中，检出多个**平行存在的工作目录（Working Trees）**。

### 1.2 结构示例
假设你的仓库在 `D:/project/repo`。
使用 Worktree 后，你的目录结构可能变成：

```text
D:/project/repo/           (主目录, branch: main)
D:/project/repo-feature-A/ (通过 worktree 创建, branch: feature-A)
D:/project/repo-hotfix-B/  (通过 worktree 创建, branch: hotfix-B)
```

**关键点**：这三个目录**共享**同一个 `.git` 文件夹（位于主目录）。它们都是“真”的文件，可以同时打开、同时编译、同时运行，互不干扰。

## 2. 为什么 `obra/superpowers` 要用它？

`superpowers` 追求极致的**环境隔离**和**原子性**。

1.  **沙盒保护**: 它不希望 Agent 直接修改用户当前正在看的主目录。它在后台创建一个临时的 Worktree（例如 `tmp-task-123`），在这个隔离环境里乱改代码、跑测试。
2.  **安全回滚**: 只有当测试全部通过（Green），它才会把代码合并回主分支。如果失败，直接删除这个临时文件夹即可，主目录毫发无损。
3.  **并发执行**: 它理论上可以启动 3 个子 Agent，分别在 3 个不同的 Worktree 里修 3 个不同的 Bug，互不冲突。

## 3. 风险控制与 Antigravity 环境的冲突

尽管 Worktree 技术很强大，但在 Antigravity 或 VSCode 环境中自动使用它存在巨大风险。

### 3.1 路径混淆 (The "Where am I?" Problem)

*   **现象**: 用户在 VSCode 里打开的是 `E:/workspace/APP`。Agent 悄悄创建了 `E:/workspace/APP-worktree-1` 并在里面修改了代码。
*   **风险**: 用户盯着屏幕等了半天，发现文件没变。其实 Agent 改的是隔壁文件夹的文件。这会导致严重的**认知错位**。

### 3.2 资源锁定与进程冲突
*   **现象**: Antigravity 或其他工具（如 Webpack dev server, Python http server）正在占用端口或锁定文件。
*   **风险**: 两个工作目录是完全独立的，但它们运行起来可能**争抢同一个端口**（如 `localhost:3000`）或数据库文件。Agent 在 Worktree 里启动服务，直接把主目录的服务挤掉，或者因为端口占用而报错崩溃。

### 3.3 幽灵分支与磁盘垃圾
*   **现象**: Agent 创建了 Worktree，但在清理前崩溃了。
*   **风险**: 磁盘上会残留大量 `tmp-xxxx` 文件夹。更糟糕的是，Git 认为这些分支通过 Worktree 被“检出”了 (`checked out`)。当你试图在主目录切换到该分支时，Git 会报错：`fatal: 'feature-A' is already checked out at ...`。新手用户很难理解如何修复（需要 `git worktree prune`）。

### 3.4 破坏 User Rules（关键）
*   **规则**: 用户的核心规则是“严禁擅自 Commit”。
*   **冲突**: Worktree 的核心逻辑就是“在隔离环境改代码 -> **Commit** -> Merge 回主分支”。如果不 Commit，Worktree 里的改动就带不回主目录。因此，使用 Worktree 几乎**强制要求** Agent 拥有自动 Commit 的权限，这与您的安全规则背道而驰。

## 4. 实例演示

假设 Agent 试图修复一个 Bug：

1.  **Agent 操作**: `git worktree add ../repo-fix-bug fix-bug-branch`
2.  **文件系统**: 你的项目旁边突然多了一个文件夹。
3.  **Agent 修改**: 在 `../repo-fix-bug/src/App.py` 里写入代码。
4.  **用户视角**: 你看着 `repo/src/App.py`，没有任何变化。你以为 Agent 卡住了。
5.  **Agent 提交**: Agent 在隔离目录执行 `git commit -m "fix bug"`。
6.  **合并**: Agent 回到主目录，执行 `git merge fix-bug-branch`。
7.  **用户视角**: **直到这一刻**，你眼前的代码才突然改变。

**风险点**: 如果第 5 步被 User Rules 拦截（禁止 Commit），整个流程瞬间卡死。代码留在了隔离目录里，既没法保存，也没法合并，用户还得手动去那个奇怪的文件夹里找代码。

## 5. 结论

**Git Worktree 是给高级人类工程师用的手术刀，不适合作为 AI Agent 的自动锤子**（尤其是在有严格权限控制的环境下）。在 Antigravity 中，应坚持在**当前工作区**进行透明化的修改，让用户实时看到每一个字符的变化。

## 附件：结构化总结 (Summary)

```markdown
📌 Git Worktree 原理与风险深度解析 (Worktree Analysis)
├── 📚 核心原理 (Mechanics)
│   ├── 📂 平行目录 (Parallel Directories)
│   ├── 🔗 共享.git (Shared Metadata)
│   └── 🔄 实时隔离 (Real-time Isolation)
├── 🎯 Superpowers 意图 (Intention)
│   ├── 🛡️ 沙盒保护 (Sandbox)
│   ├── ♻️ 安全回滚 (Safe Rollback)
│   └── ⚡ 并发执行 (Concurrency)
├── ⚠️ 致命风险 (Critical Risks)
│   ├── 😵 路径混淆 (Cognitive Dissonance)
│   ├── 🔒 资源锁定 (Resource Locking)
│   ├── 🧟 幽灵分支 (Zombie Branches/Files)
│   └── 🚫 规则冲突 (Requires Auto-Commit)
└── 🚀 结论 (Conclusion)
    └── ❌ 勿让Agent自动操作 (Human Only)
```
