# 🛡️ GitHub 双重身份验证 (2FA) 全攻略 (2026 版)

> 背景： 2026 年，GitHub 已全面强制执行 2FA 政策。本文档总结了从网页配置、无手机方案到 IDE 适配的全过程。

---

## 📅 1. 为什么会提示开启 2FA？
* 强制策略 (Mandatory Policy)： GitHub 为了代码安全，要求所有活跃开发者必须开启双重验证。
* 2026 现状： 此时强制化进程已完成，若账号未开启，登录或操作时会触发拦截页面。

---

## 💻 2. 无手机配置方案：浏览器扩展
如果您不想使用手机，可以使用浏览器插件替代手机 App。

### 🛠️ 推荐工具
* 插件名称： Authenticator (身份验证器)
* 安装地址： Chrome 网上应用店 (authenticator.cc)

### 🔑 设置步骤
1. 获取密钥： 在 GitHub 2FA 设置页点击二维码下方的 setup key (设置密钥)。
2. 手动录入： 打开插件 -> 点击铅笔图标 -> 点击加号 -> 选择 Manual Entry -> 输入 GitHub 提供的密钥。
3. 验证绑定： 将插件生成的 6 位动态数字填回 GitHub 页面。
4. 🛑 重要： 设置完成后，务必下载并妥善保存 Recovery Codes (恢复代码)。如果电脑损坏且无代码，账号将永久无法找回。

---

## 🔄 3. 登录流程的变化
* 网页端： 输入密码后，需额外输入浏览器插件生成的 6 位动态码。
* Git 推送 (HTTPS)： 账号密码将失效。必须使用 PAT (个人访问令牌)。

---

## 🎫 4. IDE 适配 (VS Code / IntelliJ)
由于 2FA 开启，您的 IDE 需要从“密码模式”切换为“令牌模式”。

### 🛠️ 生成个人访问令牌 (PAT)
1. 路径： `Settings` > `Developer settings` > `Tokens (classic)`。
2. 选择： Generate new token (classic)。
3. 关键权限 (Scopes)： * 必选勾选 `repo` (仓库完全控制)。
    * 建议勾选 `workflow`、`gist` 和 `user`。
4. 保存： 生成后立即复制 `ghp_` 开头的令牌（只显示一次）。

### 🖥️ IDE 替换操作
* VS Code： 进行 Push 时，在弹出的顶部输入框中直接粘贴令牌作为“Password”。
* IntelliJ / PyCharm： * 进入 `Settings` > `Version Control` > `GitHub`。
    * 移除旧账号，选 Log In with Token... 粘贴新令牌。

---

## 🔍 5. 常见问题排查 (2026 特别版)
* 为何另一个账号没提示？ 可能是长期不活跃的“僵尸”账号，或处于 GitHub 审计盲区。但在 2026 年，一旦该账号产生新操作，必然会触发 2FA。
* 安全性： 浏览器插件虽然方便，但安全性依赖于电脑本地安全，建议电脑设置强登录密码。

---

## ✅ 总结树图 (Summary Tree)

```markdown
🔐 GitHub 安全链路 (GitHub Security Chain)
├── 🧩 认证源 (Auth Source)
│   └── 🌐 浏览器插件 (Authenticator Extension)
├── 🎫 通信桥梁 (Communication)
│   └── 🔑 PAT 令牌 (Personal Access Token / repo 权限)
└── 🛡️ 救命稻草 (Emergency)
    └── 💾 恢复代码 (Recovery Codes / 必须离线保存)