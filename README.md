# Agent Dev Assets 🚀

> A collection of rules, workflows, skills, and workspaces for advanced AI agent development.
> 一套用于高级 AI Agent 开发的规则、工作流、技能与场景工作空间集合。

本项目旨在沉淀在 AI Agent 开发过程中的核心规则（Rules）、标准化工作流（Workflows）、增强型专用技能（Skills）以及实操落地工作空间（Workspaces），通过结构化的文档与配置，提升 Agent 的响应质量与协作效率。

---

## 📂 目录结构

| 目录 | 说明 |
| :--- | :--- |
| [`agent/rules/`](./agent/rules/) | **系统与元规则**：定义 Agent 的思考逻辑、行为约束与交互规范（包含 `discovery-to-asset.md` 元规则）。 |
| [`agent/workflows/`](./agent/workflows/) | **标准化剧本集**：针对复杂任务（如架构探索、代码重构）的 SOP 自动化执行剧本。 |
| [`agent/skills/`](./agent/skills/) | **通用专用技能**：赋予 Agent 处理特定领域问题（如 `superpowers`、`question-led-thinking`）的专家级指令集。 |
| [`workspaces/docs/`](./workspaces/docs/) | **文档与纯文本工作空间**：包含童子军勋章库（[`scouts/`](./workspaces/docs/scouts/)）与平台环境指南（[`guides/`](./workspaces/docs/guides/)）。 |
| [`workspaces/develop/`](./workspaces/develop/) | **软件与应用开发工作空间**：包含 Web 与 App 开发实战工程落地区（如 [`nancy-project-bootstrap/`](./workspaces/develop/nancy-project-bootstrap/)）。 |

---

## 🛠️ 如何使用

1. **载入全局规则**：将 `agent/rules/` 下的配置引入你的 Agent 系统提示词（System Prompt）中。
2. **执行标准剧本**：在处理复杂任务时，要求 Agent 遵循 `agent/workflows/` 中的 SOP。
3. **扩展专用技能**：通过加载 `agent/skills/` 模组，即时增强 Agent 的工具调用与专业能力。
4. **探索实操工作空间**：在 `workspaces/` 下查阅各领域的真实案例、知识库或启动模板。

---

## 📜 开源协议

本项目采用 [MIT License](./LICENSE) 开源。

---

## 🤝 贡献与反馈

欢迎提交 PR 或 Issue 来丰富这套资产库。每一条规则与技能的改进都是在为更智能的未来铺路。
