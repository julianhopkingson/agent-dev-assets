# AI 编程工作流专报：Antigravity 适配版实践指南

## 第一部分：Antigravity 方案优势深度解析

如果说 iflow CLI 是一个由指令驱动的强力“工具箱”，那么 **Antigravity** 则是一个具备原生 **“项目管理意识”** 的 AI 协同专家。将 “Plan-led” 策略迁移至 Antigravity，能实现更丝滑的自动化体验。

### 1. 核心能力对比

| 环节 | iflow CLI (YOLO 模式) | Antigravity (Agentic 模式) |
| :--- | :--- | :--- |
| **规划阶段** | 依赖外部 (如 Claude 网页端) 生成文本 | **原生支持 `implementation_plan.md`**，具备架构师思维 |
| **审批机制** | 用户口头确认或直接 YOLO | **强制审批制**。用户不输入“执行”，AI 绝不动核心代码 |
| **状态跟踪** | 依赖终端日志，较黑盒 | **原生 `task.md` 任务快照**，每一小步进度清晰可见 |
| **自动化深度** | 执行 Shell 命令，编辑文件 | 同时具备 **生成图片、操作浏览器、执行命令、读写文件** 矩阵能力 |
| **执行持久化** | 需要手动配置 `tmux` 或 `nohup` | **系统级任务挂起**。用户断开连接，后台任务逻辑依然在服务器侧存续 |

### 2. Antigravity 的高阶“Plan-led”实践手顺
1.  **意图对齐**: 您只需用中文说出模糊目标（如：构建教学网站）。
2.  **生成方案**: Antigravity 会自动进入 `PLANNING` 模式，分析全库后输出 `implementation_plan.md`。
3.  **精确审批**: 您审查 Plan 中的文件修改、函数定义及验证方式。如有不满，直接让其修改 Plan。
4.  **离线执行**: 一旦点击“执行”，Antigravity 会进入 `EXECUTION` 模式。此时您可以关闭 IDE，AI 会根据 `task.md` 自动步进。
5.  **自动化验证**: 每一阶段完成后，Antigravity 会自动切换至 `VERIFICATION` 模式，运行测试并输出 `walkthrough.md` 总结。

---

## 第二部分：Antigravity 20h+ 自动化与成本最大化

### 1. 如何实现“本人只审核”？
Antigravity 的 **“自动任务闭环”** 是关键：
-   **自愈能力**: 如果运行 `npm test` 失败，Antigravity 会自动读取错误信息并自我修复，直到测试通过。这大大减少了因为“半途中断”需要人工接入的情况。
-   **阶段性报告**: 每一阶段完成后生成的 `walkthrough.md` 让您在第二天早晨只需花费 5 分钟阅读总结，而非深入代码细节。

### 2. 最大化利用 Antigravity 资源
-   **并行思考**: Antigravity 在处理大型任务时，会自动拆解为多个子任务并串联执行。
-   **语境常驻**: 不需要重复注入 `IFLOW.md`。Antigravity 原生缓存了项目的代码索引和开发历史。

---

## 第三部分：实战案例——使用 Antigravity 构建 AI 教学网站

### 1. 启动规划 (The Plan)
用户输入：
> “使用 React + Tailwind 构建 AI 教学网站的前端框架，要求包含课程卡片流和论坛列表页。请先输出 implementation_plan.md。”

### 2. 自动化执行 (The Execution)
在您输入“执行”后，Antigravity 的动作为：
-   **Step 1**: 自动调用 `run_command` 初始化 Vite 项目。
-   **Step 2**: 批量生成 CSS 变量与 Design Tokens。
-   **Step 3**: 创建 `CourseCard.jsx`, `ForumPost.jsx` 等核心组件。
-   **Step 4**: 自动生成演示用的 Mock 数据。
-   **Step 5**: 调用 `browser_subagent` 自动打开本地 5173 端口，截图给您看当前的视觉效果。

### 3. 一键同步 (The Sync)
完成后，Antigravity 会主动询问：
> “项目已完成并验证通过，是否为您直接推送到 GitHub PR？”

---

## 避坑与进阶技巧
-   **利用 Artifacts**: 务必检查 `task.md`。如果您发现任务卡在某一步，可以随时发送指令矫正方向。
-   **环境依赖**: Antigravity 可以为您安装依赖（如 `npm install`），它比通用 CLI 更了解您的 OS 环境（Windows/PowerShell）。

---
*报告生成于: docs/iflow/ai_workflow_strategy_antigravity.md*
