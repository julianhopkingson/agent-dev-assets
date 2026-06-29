# 从零开发网站的工作流建议

针对从零开始的 Web 项目，建议将工作流拆分为四个核心动力阶段：**初始化与规划**、**设计系统与基础**、**功能开发与集成**、以及**上线与优化**。

---

## 阶段一：项目初始化与架构设计
此阶段的目标是确立项目的技术栈和组织结构。

```markdown
---
description: 初始化 Web 项目架构
---

1. 环境调研与框架选型（如 Next.js, Vite 等）
2. 运行框架初始化命令（如 `npx create-next-app@latest ./`）
3. 建立基础目录结构 (src/components, src/styles, src/lib)
4. 配置基础 `rules.md`，定义代码风格与组件规范
```

---

## 阶段二：设计系统先行 (Design System First)
在编写业务逻辑前，先定义视觉语言，这是确保 UI 高质量的关键。

```markdown
---
description: 建立设计系统与全局样式
---

1. 规划全局调色盘、字体与间距令牌 (tokens)
// turbo
2. 创建 `index.css` 或 `globals.css` 注入核心变量
3. 实现基础排版组件 (Button, Input, Layout)
4. 使用 `generate_image` 生成页面原型图作为参考
```

---

## 阶段三：功能迭代与组件化开发
遵循“小步快跑”原则，每个功能点独立闭环。

```markdown
---
description: 核心功能开发工作流
---

1. [PLANNING] 针对具体页面/功能模块编写 implementation_plan.md
2. [EXECUTION] 编写 React/Vue 组件逻辑
// turbo
3. [VERIFICATION] 运行单元测试或启动本地开发服务器验证 UI
4. 更新 `walkthrough.md` 记录功能点实现情况
```

---

## 阶段四：验证、打包与部署
确保产物在生产环境下的稳定性。

// turbo-all
```markdown
---
description: 自动化构建与发布流程
---

1. 执行全量静态分析 (Linting)
2. 运行构建脚本 (如 `npm run build`)
3. 验证构建产物在 `dist` 或 `.next` 目录的正确性
4. 部署至 Vercel, Netlify 或服务器
```

---

## 💡 开发建议 (Antigravity's Tips)
- **过度沟通优于盲目猜测**：在开始大规模编码前，确保 `implementation_plan.md` 得到了你的确认。
- **重利用与原子化**：尽量将 UI 拆分为微小的原子组件，这会让后续的布局调整变得极其高效。
- **保持 Turbo 的克制**：对于环境初始化等确定性高的任务，使用 `// turbo`，而对于复杂的逻辑重构，保持手动控制。
