# Token 消耗深度分析与免费模型调研报告 (2026最新版)

## 第一部分：为什么 Agent 框架 (如 Superpowers) 极其消耗 Token？

像 `obra/superpowers` 这样高级的 Agent 框架，其 Token 消耗量通常是普通“一问一答”模式的 **10倍甚至 100倍**。以下是具体原因分析：

### 1. 上下文“填鸭” (Context Stuffing)
为了让 Agent 理解项目，这些框架会自动读取项目中的关键文件。
*   **实例**: 你只问改一个函数。但 Agent 必须读取：
    *   该函数所在的文件 (2k tokens)
    *   引用的依赖文件 (5k tokens)
    *   项目的 `README.md` 和规范文档 (2k tokens)
    *   **Result**: 还没开始写代码，初始 Prompt 就消耗了 **10k+ Tokens**。

### 2. 也是最昂贵的：思维链与多轮规划 (Chain of Thought & Planning)
`superpowers` 强制执行“三步走”：
1.  **Brainstorming**: 至少 3-5 轮对话。每轮对话都会带上之前的历史记录。
    *   第1轮: 10k context + 500 output
    *   第2轮: 10.5k context + 500 output
    *   第3轮: 11k context + 500 output
    *   **累积消耗**: 约 **33k Tokens**，只为了定方案。
2.  **Writing Plans**: 将方案“翻译”为 JSON 任务列表。又要一次全量 Context 输入。

### 3. 循环与重试 (Utility Loops)
在 TDD (测试驱动开发) 模式下：
1.  写测试 -> 运行 (消耗 Token 读取报错) -> 失败
2.  改代码 -> 运行 -> 失败 (Agent 再次读取报错)
3.  再改代码 -> 运行 -> 成功
**每一次修正**，都是一次完整的 Context 输入 + 输出。如果一个 Bug 修了 5 次，消耗量是惊人的。

### 4. 幽灵消耗 (Invisible Overhead)
Agent 框架在后台会悄悄运行很多你看不见的指令：
*   `git diff`: 哪怕改一个字，它也要把 diff 读一遍。
*   `ls -R`: 扫描目录结构。
*   `Self-Correction`: 如果生成的 JSON 格式错了，它会自己对自己喊“格式错了！重来！”，这又是一次消耗。

---

## 第二部分：2026年免费 AI 模型与额度调研 (Free Tier Survey)

针对高消耗问题，利用各大厂商的**免费层 (Free Tier)** 是最佳策略。以下是截止 2026年2月的最新调研数据：

### 1. Google Gemini API (推荐首选)
Google 提供了目前业界最慷慨的免费层，特别适合高频、大上下文的 Agent 操作。

*   **官方入口**: [Google AI Studio](https://aistudio.google.com/)
*   **免费额度 (Free Tier)**:
    *   **Gemini 2.5 Flash** (速度快，适合读取大量代码):
        *   **1,500 次请求 / 天** (部分文档显示 1,000 ~ 2,000 浮动)
        *   **15 次请求 / 分钟 (RPM)**
        *   **Token 上限**: 单次支持 1M Token 上下文 (极具优势)。
    *   **Gemini 2.5 Pro** (推理强，适合写复杂逻辑):
        *   **50 次请求 / 天** (较少，省着用于 Brainstorming)
        *   **2 次请求 / 分钟 (RPM)**
*   **注意**: 免费层的数据可能会被用于改进模型（隐私非敏感项目可用）。

### 2. iFlow CLI
iFlow 采取了独特的商业模式，其 CLI 工具面向个人开发者提供了非常宽松的免费策略。

*   **政策**: 个人用户使用 CLI 基础功能目前声明为 **“永久免费” (Permanently Free)**。
*   **额度**: 
    *   **无明确硬性日限额**。
    *   官方描述为“无流量限制 (Unlimited usage and traffic)”。
*   **当前可用免费模型 (2025-2026)**:
    *   **Kimi K2 / K2 Thinking**: 适合中文语境下的逻辑推理。
    *   **Qwen3 Coder (通义千问)**: 阿里最新的代码专用模型，编程能力极强。
    *   **DeepSeek v3 / v3.2**: 深度求索最新版本，性价比与性能的平衡。
    *   **GLM-4.7 / 4.6 (智谱)**: 提供优秀的双语能力和复杂的 Agent 规划能力。
    *   **MiniMax-M2.1**: 另一款强力的通用大模型。
    *   *注：模型列表可能会随官方策略调整，建议以 CLI 实际可用为准。*
*   **优势**: 适合作为 Agent 的底层“大规模吞吐”管道。
*   **风险**: 随时可能因策略调整而收紧，建议关注官方公告。

### 3. OpenCode (详细深度解析)
OpenCode 本身是一个**开源的终端 AI 编程 Agent**，其“免费”的定义取决于你选择的**连接方式**。它主要分为三种模式：

#### 模式 A: 开源核心 (The Open Source Core) - **完全免费 + BYOK**
这是最推荐给开发者的模式。
*   **成本**: **$0** (软件本身免费)。
*   **原理**: "Bring Your Own Key" (自带 Key)。你直接修改 `opencode.json` 配置文件，填入你申请的 API Key。
*   **如何免费使用**:
    1.  申请 **Google Gemini API Key** (免费层)。
    2.  申请 **DeepSeek** (利用赠送体验金)。
    3.  申请 **Groq** (Beta 免费层)。
    *   **配置示例**:
        ```json
        {
          "models": [
            { "provider": "google", "model": "gemini-2.5-flash", "apiKey": "YOUR_KEY" }
          ]
        }
        ```

#### 模式 B: OpenCode Zen Service - **付费服务 ($20 起)**
这是官方提供的托管服务，适合不想折腾配置的用户。
*   **付费模式**: 预充值制。起充 **$20**，余额低于 $5 自动续充。
*   **计费**: 按 Token 实时扣费 (Pay-as-you-go)。
    *   **GPT-4o**: 约 $2.5/M input, $10/M output (价格波动)。
    *   **Claude 3.5 Sonnet**: 标准费率。
*   **Zen 模式下的“限时免费”**:
    *   官方为了测试，经常会在 Zen 服务中上线**限时免费 (Beta)** 模型。
    *   **当前可能有**: `GLM-4.7 Free`, `MiniMax M2.1 Free`, `Big Pickle`。
    *   *⚠️ 关键注意*: 经确认为 **“付费激活制”**。
        *   **必须支付入场费**: 您通常需要**先充值 $20** 来激活 Zen 服务账号。
        *   **关于“免费模型”**: 一旦激活了账号（余额 > 0），您可以免费使用那些标记为 Free 的模型。
        *   **拦截机制**: 如果您的 Zen 余额为 $0，系统通常会直接拦截所有请求（包括对免费模型的请求），并提示“余额不足”。
    *   **结论**: 如果您追求**绝对的 0 成本**，**不要使用 Zen Service**。请直接使用 OpenCode 开源版客户端 + Google Gemini Free API Key。

#### 模式 C: 订阅制 (The "Black" Tier) - **传闻中**
*   社区有传闻即将推出月付订阅制 ($20/月)，但目前尚未正式上线。

**总结策略**: 
*   **最省钱**: 使用 OpenCode 开源版客户端 + **Google Gemini Free Tier Key**。
*   **最省心**: 充值 $20 使用 Zen 服务。

### 4. DeepSeek (深度求索)
虽然性价比极高，但**API 层面**并非完全免费。

*   **API**:
    *   注册赠送少量 **体验金** (如 10元RMB 或 5M Tokens)，用完即止。
    *   **没有**像 Google 那样不仅免费还每日刷新的“永久免费层”。
*   **Web/App**: 网页版对话免费，但无法轻易集成到 Agent 自动化流程中。

### 5. Groq (极速推理之选)
对于需要**超低延迟代码补全 (Code Completion)** 的场景，Groq 是目前的最优解。

*   **免费层 (Free Tier) 现状 (2026)**:
    *   **无需绑定信用卡**，注册即用。
    *   **速率限制 (Rate Limits)**: 极其慷慨，远超一般测试需求。
        *   **Llama 3.3 70B**: 1,000 requests / 天, 6,000 tokens / 分钟。
        *   **Llama 3.1 8B**: 14,400 requests / 天（约等于无限）, 18,000 tokens / 分钟。
        *   **Mixtral 8x7B**: 适合代码生成的强力模型。
        *   **DeepSeek R1 Distill**: 甚至支持部分推理蒸馏模型。
*   **适用场景**: 
    *   将其配置为 Editor 的 **"Autocomplete"** 模型。
    *   由于速度极快 (500+ Tokens/s)，补全体验几乎无感。
    *   *注意*: Context Window 通常较小 (8k-32k)，不适合丢入整本技术书，但写单文件代码绰绰有余。

### 6. 其他值得关注的
*   **HuggingFace Serverless API**: 提供部分开源模型 (Qwen, Llama 3) 的免费推理端点，但速率限制（Rate Limit）极严，容易由繁忙导致的请求失败，不适合 Agent 的长链路操作。

---

## 结论与建议策略

为了在运行 `Superpowers` 类框架时实现 **0成本**：

1.  **主力输出**: 申请 **Google Gemini API Key** (Flash 模型)。将其配置为 Agent 的默认模型。用它来处理 Read 动作、Git Diff 分析、代码补全等“高吞吐”任务。每天 1500 次请求足够支撑一整天的高强度开发。
2.  **核心大脑**: 申请 **Gemini Pro** 或利用 **iFlow** 的免费能力，用于 `Brainstorming` 和 `Writing Plans` 等需要高智商推理的环节。
3.  **避坑**: 尽量不要用按 Token 计费的模型（如 GPT-4）去跑 `Superpowers` 的完整流程，除非你准备好了信用卡账单。

## 附件：结构化总结 (Summary)

```markdown
📌 Token 消耗分析与免费模型 (Token & Free Quotas)
├── ⚠️ Token 黑洞 (Consumption Causes)
│   ├── 📚 Context Stuffing ("ReadAll")
│   ├── 🔄 Chain of Thought (Reasoning)
│   └── 🐛 Utility Loops (Retry/Fix)
├── 🆓 2026 免费资源 (Free Tier Survey)
│   ├── 🥇 Google Gemini (Best Overall)
│   │   ├── ⚡ Flash: 1500 req/day (Workhorse)
│   │   └── 🧠 Pro: 50 req/day (Planner)
│   ├── 🥈 iFlow CLI (Unlimited)
│   │   ├── ♾️ No Hard Limit
│   │   └── 📦 Models: Kimi-K2, Qwen3, GLM4.7
│   ├── 🥉 Groq (Speed King)
│   │   ├── 🚀 Llama 3 8B: 14k req/day
│   │   └── 🏎️ Strict limit for Completion
│   └── 💰 OpenCode (Model Dependent)
│       └── ✅ Use Open Source Core + BYOK
└── 💡 0成本策略 (Zero-Cost Strategy)
    ├── 🛠️ Hands: Gemini Flash
    ├── 🧠 Brain: Gemini Pro / iFlow
    └── 🚫 Avoid: Paid APIs (GPT-4)
```
