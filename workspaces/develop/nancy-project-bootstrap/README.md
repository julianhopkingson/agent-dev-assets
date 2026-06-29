# Nancy 中文教学网站：从零启动示例包

这个示例包展示了如何利用 **Workflow** 和 **Skills** 快速搭建一个具备 PayPal 订阅、Vercel 部署、R2 存储的高质量 Web 应用。

## 📁 目录说明

- **`agent/workflows/`**: 存放自动化剧本。
    - [`site-bootstrap.md`](./agent/workflows/site-bootstrap.md): 一键初始化项目剧本。
    - [`content-delivery.md`](./agent/workflows/content-delivery.md): 发布课程/播客内容的标准流程。
- **`agent/skills/`**: 存放特定领域的沉淀知识（Nancy 专属）。
    - [`paypal-nancy-integration/`](./agent/skills/paypal-nancy-integration/SKILL.md): PayPal 订阅制的逻辑封装。
    - [`seo-pro-nancy/`](./agent/skills/seo-pro-nancy/SKILL.md): 针对中英双语教育网站的 SEO 策略。

## 🚀 如何使用？
1. 将 `agent` 文件夹复制到你的项目根目录。
2. 告诉 Agent：“阅读 `agent/workflows/site-bootstrap.md` 并开始初始化项目。”
3. 你负责做决策，Agent 负责处理琐碎的配置和代码。
