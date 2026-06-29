# 深度 AI 编程工作流专报：Plan-led 自动化与 iflow CLI 实践

## 第一部分：核心方案深度分析

该方案的核心思想是 **“脑力与体力的彻底解耦”**。用户将 90% 的精力花在 Plan（顶层设计）上，而将 100% 的执行风险和时长交给具备执行权限的低成本/高额度 Agent（如 iflow CLI）。

### 1. 具体执行步骤
1.  **极智规划 (High-Seed Planning)**: 使用网页版顶配模型（Claude 3.5 Opus / Gemini 1.5 Pro）进行对话，产出极其详尽的 `implementation_plan.md`。
2.  **上下文注入 (Context Prep)**: 将 Plan 文件同步至本地仓库，并更新 `IFLOW.md`（iflow 的记忆文件）。
3.  **无人值守执行 (Headless Execution)**: 开启 iflow CLI 的 **YOLO 模式**，利用免费的 **GLM-4.7** 模型启动长时任务。
4.  **异步审核 (Async Review)**: 任务完成后，用户通过 Git 差异（Diff）或 PR 界面进行审核。

### 2. 可行性分析
-   **技术可行性**: 现有的 `iflow CLI` 已具备读写文件、运行 Shell 和自动纠错能力。通过 `tmux` 等工具可以解决进程持久化问题。
-   **经济可行性**: iflow 目前提供的 GLM-4.7 每日 500 次限额足以覆盖中大型模块的代码编写需求，几乎实现“零成本”生产。

### 3. 风险分析与规避
| 风险项 | 表现 | 规避策略 |
| :--- | :--- | :--- |
| **执行偏离** | AI 没理解 Plan 的深层意图，写出垃圾代码 | **Plan 颗粒度必须到函数签名级别**；必须包含 `Expected Output` 和 `Verification Steps` |
| **无限循环** | AI 针对一个报错反复尝试 10 次以上 | 设置 `max-iterations` 限制；定期检查日志（利用 SSH 或查看后台输出文件） |
| **安全性风险** | YOLO 模式下误删核心数据 | **严禁在未提交 Git 的状态下运行**；配置 `.gitignore` 保护敏感配置 |

---

## 第二部分：如何实现 20h+ 后台执行与免费利用最大化

### 1. 后台长时运行方案 (Windows + Linux)
-   **Linux/WSL**: 使用 `tmux`。
    ```bash
    tmux new -s iflow_work
    iflow  # 进入后开启 YOLO 并在 Plan 执行命令前加 !
    # 按 Ctrl+B, D 脱离。AI 将一直在云端或后台跑。
    ```
-   **Windows**: 使用 `nohup` (Git Bash 内置) 或 PowerShell 任务。
    ```powershell
    Start-Process -FilePath "iflow" -ArgumentList "-y" -WindowStyle Hidden
    ```

### 2. 如何做好 Plan（成功的关键）
一份能让 AI “无痛执行”的 Plan 必须包含：
-   **目标定义**: 不是“写一个论坛”，而是“创建一个基于 FastAPI 的 `/posts` 接口，支持 Markdown 存储和 JWT 验权”。
-   **依赖关系图**: 明确修改顺序（DB -> API -> UI）。
-   **断点存续说明**: AI 报错时应该重启还是跳过。

---

## 第三部分：实战案例——AI 教学网站及论坛

### 第一步：顶层规划 (Plan Phase)
在 Claude 网页端输入：
> “我要构建一个 AI 教学网站。**技术栈**: React + Tailwind (前端), Node.js (后端), SQLite (数据库)。
> **功能 A (教学)**: 课程列表、视频嵌入、Markdown 教案展示。
> **功能 B (论坛)**: 用户发帖、回复、按标签筛选、点赞。
> **要求**: 请为我输出 `implementation_plan.md`，包含详细的文件树结构、每个文件的函数定义、以及验证命令。”

### 第二步：环境注入 (Init Phase)
1. 将产出的 Plan 存入项目根目录。
2. 执行 `iflow /init`。
3. 修改 `IFLOW.md`，在 `Instructions` 中添加：
   > “严格按照 implementation_plan.md 执行。每完成一个文件，运行 `npm run lint` 和 `npm test`。通过后直接进行下一个任务。严禁停下来询问，除非遇到 3 次以上相同报错。”

### 第三步：野兽模式 (Execution Phase)
1. 启动 `iflow`。
2. 切换至 **GLM-4.7**（免费模型）。
3. 开启 YOLO 模式 (`ctrl+y`)。
4. 输入指令：
   > “请完全按照根目录下的 implementation_plan.md 开始实施任务。完成后自动运行单元测试并将所有更改 git add 。”

### 第四步：审核 (Review Phase)
第二天早晨，您只需运行：
```bash
git diff --cached
```
或者直接在 GitHub 看着 AI 推送过来的一个个细颗粒度 Commit，点击 Approve。

---

## 免费额度利用最大化秘籍
1.  **错峰执行**: iflow 的 500 次/单模型额度是每日更新的。对于超大型项目，建议将 Plan 拆分为“前端篇”和“后端篇”，分别在两天通过不同模型（如第一天用 GLM-4.7，第二天用 Qwen3）执行。
2.  **上下文压缩**: 善用 `/compress`。后台跑合的时候，如果上下文过长（Tokens 消耗快），AI 性能会下降且易出错。定期清屏能保持其“清醒”。

---
*报告生成于: docs/iflow/ai_workflow_strategy.md*
