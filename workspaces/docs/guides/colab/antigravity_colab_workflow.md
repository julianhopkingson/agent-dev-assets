# ⚡ Antigravity + Colab：云端“重计算”白嫖指南

这份指南不是教你跑 `Hello World` 的。
它是为那些想利用 Colab 免费 Tesla T4 GPU 进行**模型微调 (Fine-tuning)**、**深度学习训练**、**批量推理**等“重活儿”的用户准备的。

核心理念：**本地做架构 (Antigravity) -> 云端做苦力 (Colab)**

---

## 1. 核心架构：为什么这么玩？ 🏗️

不要把 Colab 当作写代码的地方，把它当作一个**远程的、临时的、性能强劲的计算终端**。

*   **Antigravity (本地)**：架构师。负责设计网络结构、编写复杂的 `.ipynb` 脚本、清洗小样本数据。这里不消耗算力，只消耗脑力（AI 的脑力）。
*   **Google Drive (云存储)**：中转站。代码、训练数据、训练好的模型权重 (Checkpoints) 全部存放在这里。这是你和 Colab 之间的数据桥梁。
*   **Colab (云计算)**：黑奴 / 苦力。只负责读取 Drive 里的脚本和数据 -> 开启 GPU 狂奔 -> 把结果写回 Drive。即便Colab 崩溃断连，你的数据已经在 Drive 里了。

---

## 2. 实战工作流：微调一个 LLaMA/BERT 模型 🛠️

假设我们要微调一个小模型，或者训练一个图像分类器。

### Step 1: 蓝图设计与指令工程 (Command Engineering) 🗣️
这是最关键的一步。**你给 AI 的指令 (Prompt) 质量，直接决定了你在 Colab 上是“一键起飞”还是“频繁报错”。**

#### ❌ 错误示范 (Bad Prompt)
> "帮我写个 BERT 训练代码，用来做情感分析。"

**结果预测**：
*   😱 **路径错误**：代码会默认读取本地路径（如 `C:/data`），上传到 Colab 直接找不到文件。
*   😱 **环境缺失**：没有安装 `transformers` 等库的命令，运行第一行就报错。
*   😱 **白跑一趟**：训练完没有保存模型到 Google Drive，Colab 一断连，所有成果瞬间消失。

#### ✅ 黄金指令 (The Golden Prompt)
直接复制下面这段话发给我（Antigravity），只需替换`[ ]`里的内容：

> "我要在 Google Colab 上微调一个 **[BERT-base]** 模型来完成 **[情感分类任务]**。
> 请帮我生成一个完整的 Jupyter Notebook (.ipynb) 文件，必须满足以下 **Colab 生产级要求**：
>
> 1.  **环境配置**：第一个 Cell 必须包含 `!pip install` 命令，安装 transformers, datasets, accelerate, scikit-learn 等必要库。
> 2.  **云盘挂载**：代码必须包含 `from google.colab import drive; drive.mount('/content/drive')`。
> 3.  **路径规范**：所有数据读取和模型保存路径，都要指向 `/content/drive/MyDrive/[my_bert_project]/`。
> 4.  **防断连保存**：在 `TrainingArguments` 中设置 `save_strategy="epoch"` 和 `save_total_limit=2`，确保每个 Epoch 结束自动把 Checkpoint 保存到云盘，防止 Colab 掉线丢失进度。
> 5.  **显存优化**：开启 fp16 混合精度训练 (`fp16=True`)，Batch Size 设为 16 或 32 以适应 T4 显卡。
> 6.  **可视化**：包含 TensorBoard 日志记录配置。"

**Antigravity 的回应**：
我会给你一个名为 `train_bert_colab.ipynb` 的完美脚本，你甚至不需要看懂代码，只需要知道它已经为你铺好了所有的路。

### Step 2: 数据“搬家” (Google Drive)
在你的 Google Drive (网盘) 根目录下，建立一个清晰的项目结构。
假设项目名叫 `my_bert_project`，结构如下：

```text
/my_bert_project
    ├── data/
    │   ├── train.csv      <-- 你的训练数据
    │   └── test.csv       <-- 你的测试数据
    ├── output/            <-- (空文件夹)用于自动存放微调后的模型 Checkpoints
    └── logs/              <-- (空文件夹)用于存放 TensorBoard 日志
```

*   **操作技巧**：你可以先在本地电脑整理好这个文件夹，然后直接拖拽上传到 Google Drive 网页版。
*   **上传脚本**：把 Antigravity 生成的 `train_bert_colab.ipynb` 也上传到这个文件夹里。

### Step 3: 云端点火 (Colab) 🔥
1.  在 Google Drive 网页版里，右键点击 `train_bert_colab.ipynb` -> 打开方式 -> Google Colaboratory。
2.  **开启 GPU**：菜单栏 `Runtime` -> `Change runtime type` -> `T4 GPU`。
3.  **挂载云盘**：运行第一行代码：
    ```python
    from google.colab import drive
    drive.mount('/content/drive')
    ```
    (按提示登录授权)
4.  **一键运行**：点击菜单栏 `Runtime` -> `Run all`。

### Step 4: 坐享其成
你可以去喝咖啡了。哪怕你关掉浏览器，Colab 后台（在一定时间内）也会继续跑，或者你可以挂着网页看 Log。
只要代码里写了 `model.save_pretrained('/content/drive/MyDrive/...')`，训练完的权重就会自动出现在你的网盘里。

---

## 3. 薅羊毛与避坑指南 (Advanced Tips) 💡

### 技巧一：防断连 (Anti-Disconnect)
虽然 Colab 允许后台运行，但如果长期无操作（判定为 idle），会被杀后台。
*   **物理外挂**：在训练循环的 Log 中，加入一些交互式的打印，或者利用 JavaScript 会话保活脚本（Antigravity 可以提供）。
*   **Checkpoint 是救命稻草**：永远不要等跑完100%才保存。务必设置 `save_steps=500` 或 `save_strategy="epoch"`，把模型存到 `drive` 路径下。这样就算断了，下次还能加载权重继续跑 (`resume_from_checkpoint`)。

### 技巧二：显存榨干 (Maximize T4 Memory)
免费的 T4 GPU 只有 16GB 显存。跑大模型容易 OOM (Out of Memory)。
*   **让 Antigravity 帮你算**：
    > "我要跑一个 7B 的模型，用 LoRA 微调，显存只有 16GB，请帮我修改 TrainingArguments，开启 4bit 量化 (bitsandbytes)、设置合适的 batch_size 和 gradient_accumulation_steps。"
*   **混合精度训练**：务必在代码里开启 `fp16=True`，速度快还省显存。

### 技巧三：环境持久化 (虽然很难)
Colab 每次重启环境都会重置，必须重新 `pip install`。
*   **解决方案**：不要试图持久化环境（太麻烦）。把安装命令写在 Notebook 的第一个 Cell 里 (`!pip install -q transformers ...`)。Antigravity 生成代码时会自动加上这些。

### 技巧四：认清“白嫖”的残酷真相 (Free Tier Limits) ⚠️
天下没有无限的免费午餐，Google 对免费版 Colab 有严格（且不透明）的限制，请管理好预期：

| 限制类型 | 真实情况 | 应对策略 |
| :--- | :--- | :--- |
| **显卡抽奖** | 通常是 **Nvidia Tesla T4 (16GB)**，运气不好会分到古董级的 **K80** (慢很多)。 | 运行 `!nvidia-smi` 查看。如果是 K80，尝试 `Factory Reset Runtime` 重刷，或换个时间段。 |
| **使用时长** | 官方宣称单次会话最长 **12小时**。但实际上往往跑不到这么久就会被系统回收。 | 务必设置 **Checkpoint** (技巧一)，随时准备“崩撤卖”。 |
| **闲置踢出** | 网页关闭或无操作超过 **90分钟**，会话直接断开，临时文件全清空。 | 保持浏览器标签页前台运行，或使用脚本模拟点击。 |
| **小黑屋** | 如果你短时间内高强度占用 GPU（比如连续跑了两天），系统会提示 **"No backend with GPU available"**以限制使用。 | 此时只能乖乖等系统冷却（通常 12-24 小时），或者切换 Google 账号继续战斗。 |

---

## 5. 总结

**别在 Colab 上写代码，在 Colab 上跑代码。**
让 Antigravity 在本地做好一切准备（代码、数据处理逻辑），把 Colab 仅仅当作一个免费的 **GPU 云服务器** 来使用。这才是白嫖算力的终极奥义。
