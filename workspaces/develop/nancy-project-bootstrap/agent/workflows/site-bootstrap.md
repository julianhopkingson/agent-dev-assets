---
description: [初始化] 从零启动 Nancy 教学网站项目 (技术栈：Next.js + Turso + R2)
---

# 🚀 网站一键初始化剧本

本剧本用于在几分钟内搭建起项目的钢骨架，消除重复配置的痛苦。

### 第一步：基础环境与框架注入
// turbo
1. 初始化 Web 框架：执行 `npx create-next-app@latest ./ --typescript --tailwind --eslint`。
2. 建立 Nancy 专属目录结构：
   - `src/components/nancy-ui/`: 毛玻璃风格核心组件。
   - `src/lib/paypal/`: 支付逻辑。
   - `src/assets/hsk/`: 离线静态资源。

### 第二步：设计系统注入
// turbo
1. 注入 Nancy 专属 HSK 调色盘与全局 CSS：修改 `src/app/globals.css`，加入毛玻璃效果基类。
2. 生成第一批核心原子组件：Button, Card, GlassContainer。

### 第三步：数据库与存储预配置
1. 编写配置文件 `lib/db.ts`（支持 Turso）与 `lib/s3.ts`（支持 R2）。
2. 在 `.env.example` 中列出所有必要的环境变量。

---
> [!TIP]
> **新人贴士**：跑完这个剧本后，你就有了一个可以立即 `npm run dev` 运行的漂亮壳子。
