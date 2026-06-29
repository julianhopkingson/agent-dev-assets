# 🚀 Antigravity Colab 协作指南 V2 (IDE 原生版)

> **核心变革**：告别浏览器复制粘贴，直接在 Antigravity (VS Code) 内部调用 Colab 的免费 GPU 算力。
> **Local UI + Remote Compute** = 最佳体验。

---

## 1. 为什么要用 V2 版本？ 🤔

| 特性 | V1 (浏览器版) | **V2 (IDE 插件版)** |
| :--- | :--- | :--- |
| **代码编写** | 网页编辑器 (功能弱) | **VS Code (智能补全, Copilot, 快捷键)** |
| **工作流** | 复制 -> 切换窗口 -> 粘贴 | **直接打开 -> 点击运行** |
| **文件管理** | 手动上传/下载 | **项目内直接生成 (虽然运行在云端)** |
| **体验** | 割裂感强 | **无缝丝滑** |

简单来说：**你在 Antigravity 里写代码，也是在 Antigravity 里点运行，但原本会烧你显卡的那部分计算，被“偷梁换柱”挪到了 Google 的服务器上。**

---

## 2. 极速配置 (Setup) ⚙️

确保你的 Antigravity 环境已安装 **Google Colab Extension** (通常已预装)。

1.  **打开任意 .ipynb 文件**：
    *   如果没有，让 Antigravity 现生成一个。
2.  **连接内核 (Connect Kernel)**：
    *   看编辑器 **右上角**，通常显示 "Select Kernel" 或 "Python 3..."。
    *   点击它，在弹出的菜单中选择 **"Connect to Google Colab"**。
3.  **连接计算资源**：
    *   点击后，可能会弹出 **"Select a Jupyter Server"** 菜单。
    *   请选择 **`+ New Colab Server`** (建议)。
    *   紧接着选择 **`GPU`** (不要选 CPU，否则没法白嫖 T4)。
4.  **登录与确认**：
    *   IDE 会弹窗提示登录 Google 账号，按提示操作。
    *   连接成功后，IDE 右下角会显示 `Google Colab (GPU)`，此时你的代码就在 Google 的显卡上跑了！

---

## 3. 沉浸式实战流：微调 BERT 模型 🛠️

我们将通过一个真实的 **BERT 情感分析微调** 案例，演示这套“写在本地，跑在云端”的工作流。

### Phase 1: 蓝图设计与指令工程 (Local) 🗣️
在 IDE 里，你不需要去网上找代码，也不用自己手写 Boilerplate。
**直接把“黄金指令”发给我 (Antigravity)。**

#### ❌ 糟糕的指令 (Bad Prompt) - 别这么发！🙅‍♂️
> "帮我写个 BERT 训练代码。"

*   **为什么烂？**：
    *   🤔 **太模糊**：我不知道你要存哪、用什么卡、数据在哪。
    *   🐢 **这会导致**：生成的代码**经常报错**（路径找不到、显存溢出），你得反复问我十几次才能修好。
    *   📉 **效率**：低。

#### ✅ 黄金指令 (The Golden Prompt) - 直接复制这个！🌟
> "我要在 Google Colab 上微调一个 **[BERT-base]** 模型来完成 **[情感分类任务]**。
> 请在当前目录下直接生成一个 `train_bert.ipynb` 文件，必须满足以下 **Colab 生产级要求**：
>
> 1.  **环境配置**：第一个 Cell 必须包含 `!pip install` 命令，安装 transformers, datasets, accelerate, scikit-learn 等必要库。
> 2.  **云盘挂载**：代码包含 `from google.colab import drive; drive.mount('/content/drive')` (数据建议放在云盘)。
> 3.  **路径规范**：所有数据读取和模型保存路径，都要指向 `/content/drive/MyDrive/[my_bert_project]/`。
> 4.  **防断连保存**：在 `TrainingArguments` 中设置 `save_strategy="epoch"`，确保每个 Epoch 结束自动把 Checkpoint 保存到云盘。
> 5.  **显存优化**：开启 fp16 混合精度训练 (`fp16=True`)，Batch Size 设为 16 以适应 T4 显卡。"

**结果**：你左侧的文件列表里会瞬间多出一个 `train_bert.ipynb`。双击打开它。

### Phase 2: 数据“搬家” (Google Drive) ☁️
虽然代码在本地看，但运行是在云端。为了读取大文件（如训练集），最稳妥的方式依然是走 Google Drive。

在你的 Google Drive 根目录下创建文件夹 `my_bert_project`：
```text
/my_bert_project
    ├── data/
    │   ├── train.csv      <-- 训练数据
    │   └── test.csv
    └── output/            <-- (空) 自动存放模型权重
```
*   **操作技巧**：在本地电脑整理好文件夹，拖拽上传到 Drive 网页版。

### Phase 3: 云端点火 (IDE Execution) 🔥
1.  **挂载云盘**：
    在 IDE 里运行 Notebook 的第一个 Cell：
    ```python
    from google.colab import drive
    drive.mount('/content/drive')
    ```
    *   IDE 顶部会弹出一个输入框，让你输入验证码（或者自动完成验证）。
    *   成功后，你可以在代码里访问 `/content/drive/MyDrive/...`。
2.  **一键运行**：
    点击 IDE 上方的 **"Run All"**。
3.  **实时监控**：
    你会看到 loss 下降的进度条直接在你的 VS Code 里滚动。
    *   *此时，你可以关掉显示器去睡觉，只要不把 IDE 进程杀掉，它就会一直通过网络接收云端的日志。*

### Phase 4: 😭 报错了怎么办？(Antigravity Debug Loop) 🚑
**别慌！这是最关键的一步。在 V2 模式下，修 Bug 简直是享受。**

假设你的代码跑到一半变红了，报错：`FileNotFoundError: /content/drive/MyDrive/xxx/train.csv`。

**❌ 以前 (V1)**：你需要截图，或者复制一堆乱码，切窗口发给我。
**✅ 现在 (V2) - 极速修复三部曲**：

1.  **👉 选中报错信息**
    在 IDE 里直接选中那行红色的报错文字（以及出错的代码块）。
2.  **💬 一键问我 (Chat)**
    按快捷键（通常是 `Ctrl+L` 或 `Cmd+L`）把选中的内容直接“扔”进左边的聊天框。
    *   *Prompt*："这行报错了，帮我看下路径哪里不对？"
3.  **✨ 自动应用 (Apply)**
    我会直接分析出：“哦，你的 Drive 文件夹名字多打了个空格”。
    然后我会生成修正后的代码块。
    **你只需要点击我回复框里的 `Apply` 按钮**，IDE 里的错误代码瞬间就被替换成正确的了！
4.  **▶️ 再次点击运行**
    问题解决，继续训练！🚀

> **这就是完整的闭环：生成 (Generate) -> 运行 (Run) -> 报错 (Error) -> 选中问我 (Ask) -> 自动修复 (Apply) -> 成功 (Success)!** 🎉

---

## 4. 薅羊毛与避坑指南 💡

### 残酷的真相 (Free Tier Limits) ⚠️

| 限制类型 | 真实情况 | 应对策略 |
| :--- | :--- | :--- |
| **显卡抽奖** | 通常是 **Tesla T4 (16GB)**，运气不好是 **K80**。 | 运行 `!nvidia-smi` 查看。如果是 K80，断开重连试试。 |
| **使用时长** | 单次会话最长 **12小时**。 | 务必设置 **Checkpoint** 保存到 Drive，随时准备断点续训。 |
| **闲置踢出** | 无操作超过 **90分钟** 断开。 | V2 版本 IDE 只要保持连接通常视为“活跃”，比网页版更稳，但不要让电脑休眠。 |
| **并发限制** | 免费版通常只能开 **1个** 有效 GPU 会话。 | 遇到 "Too many servers" 报错时，参考下方 FAQ。 |

---

## 5. 常见问题 (FAQ) ❓

**Q: 报错 "Unable to assign server. You have too many..." 怎么办？**
A: **这是因为你的 Google 账号同时开启了太多 Colab 会话。**
*   **方法 1 (推荐)**：直接点击报错弹窗上的蓝色按钮 **"Remove Server"**，杀掉一个旧的会话来给新会话腾位置。
*   **方法 2**：去 [Colab 网页版](https://colab.research.google.com/) -> 菜单栏 "Runtime" -> "Manage sessions"，手动关掉不需要的后台任务。

**Q: 遇到 "To work around microsoft/vscode-jupyter #17094..." 弹窗怎么办？**
A: 这是 VS Code 插件的一个已知小 Bug。
*   **解决方法**：无需惊慌，只需 **关闭当前的 .ipynb 文件，然后重新打开**。再次尝试连接即可。

**Q: 我在 IDE 里生成的图片/图表能看到吗？**
A: **可以**。matplotlib 的图表会直接渲染在 IDE 里，体验和本地 Jupyter 一模一样。

---

**总结**：
Antigravity V2 工作流 = **VS Code 的极致体验** + **Google 的免费算力**。
用“黄金指令”生成代码，用 Drive 管理数据，用 IDE 掌控全局。🚀

---

## 6. 参考资料 (References) 🔗
*   [Google Colab + VS Code Extension + Gemma 3 vLLM Service 实战](https://medium.com/@simon3458/google-colab-vscode-extension-gemma-3-vllm-service-a9e06245986d) (Medium)
