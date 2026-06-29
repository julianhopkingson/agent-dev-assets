# Skill: Nancy 项目专属 PayPal 订阅逻辑封装

## 简介
这是针对 Nancy 教学网站量身定制的 PayPal 支付集成 Skill。它不仅包含代码模板，还包含了防止“支付漏洞”的核心 Know-how。

## 🛠 沉淀知识 (Know-how)

### 1. 订阅分级逻辑 (Logic Layers)
- **Explorer ($6.9)**: HSK 1-6 视频/文档访问权。
- **Insider ($9.9)**: Explorer + 音频播客定期更新权。

### 2. 差价补偿算法 (Pro-rated Upgrade)
当用户从中级升级到高级时，本 Skill 规定必须计算“剩余天数折算系数”，以抵扣下一周期的款项。

## 🚀 关键实现模板

### Webhook 处理 (防止漏单)
```typescript
// 伪代码：处理 PayPal 订阅变更
async function handleSubscriptionUpdate(data: any) {
  // 1. 验证签名 (安全第一)
  // 2. 更新数据库中 user_level
  // 3. 异步触发“感谢订阅”邮件并包含欢迎文档
}
```

## ⚠️ 避坑指南
- **不要存明文 Token**：必须使用 `.env` 管理 Client ID。
- **自定义首期价 (Custom First Cycle)**：专门处理 Nancy 提出的“首期差价 $45.61，后续 $89.99/年”的复杂 PayPal 配置。
