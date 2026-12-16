---
title: '1216 DiffuCoder：代码扩散模型其实大多还是从左往右写；调高温度让它乱序，再用一对互补遮字估概率做 GRPO，EvalPlus +4.3'
description: 'Apple 把 Qwen2.5-Coder-7B 续训 130B token 改成扩散语言模型 DiffuCoder，先拿它量了量「扩散模型写代码到底有多不按从…'
pubDate: '2026-12-16'
---

> 2026-12-16 · 每日读论文 #103 · 本周领域 <strong>dLLM（扩散语言模型）</strong>（本周第 3 篇）· <strong>扩散模型写代码到底多「不按顺序」？再用一对互补遮字给它做 RL</strong> · Apple + HKU · ICLR 2026 Poster

## TL;DR

<strong>一句话：Apple 把 Qwen2.5-Coder-7B 续训 130B token 改成扩散语言模型 DiffuCoder，先拿它量了量「扩散模型写代码到底有多不按从左往右的顺序」——答案是大部分时候还是从左往右，但写代码比写数学更会跳着写，而且调高温度不只换字、还会换写的顺序；再据此设计 coupled-GRPO：估 token 概率时用一对互补的随机遮字（这一份遮住的字，那一份正好露出来），让每个字都被算到一次。只用 21K 道题做 RL，EvalPlus 63.6 → 67.9（+4.3，论文写 +4.4），但仍低于同数据 SFT 的 AR 版 Qwen2.5-Coder（70.9）。</strong>

- <strong>做了什么</strong>：① 4 段训练：续训（65B token）→ 中期训练（16B 高质量代码数据，4 个 epoch 共 65B）→ 指令微调（OpenCoder 436K 条）→ coupled-GRPO（AceCode-87K 里挑 21K 道难题）；② 定义局部 / 全局 AR-ness 两个指标，量化解码顺序；③ coupled-GRPO：一对互补遮字 + 全遮一份，三份平均当 log 概率
- <strong>结论 1（分析）</strong>：dLLM 解码有「熵汇」现象——紧挨着 prompt 右边的位置置信度最高，所以天然偏向从左往右；代码的全局 AR-ness 比数学低、方差更大；温度 0.2 → 1.2，生成顺序明显变乱，pass@10 变高
- <strong>结论 2（RL）</strong>：DiffuCoder-Instruct 加 coupled-GRPO：HumanEval 72.0 → 73.2、HE+ 65.2 → 68.3、MBPP 75.1 → 78.6、MBPP+ 61.9 → 67.5、BigCodeBench(C) Full 35.7 → 40.4，但 Hard 12.2 → 10.8 反而掉了
- <strong>结论 3（副作用）</strong>：RL 之后解码步数减半（约 2 倍速），HumanEval 只掉 16.7%（Instruct 掉 30.6%），说明模型更会「一次填几个」
- <strong>仓库</strong>：apple-aiml-research/ml-diffucoder，843 star，Apple 自定义 license；有 coupled-GRPO 训练代码（要手动合进 open-r1）、数据切分脚本、8 卡启动脚本、Base / Instruct / cpGRPO 三档 7B 权重。<strong>缺</strong>：续训 / 中期 / SFT 代码与数据流水线、评测脚本；默认配置的 rollout 温度是 1.0（论文说 1.2，且图里 1.0 训不动），优势函数写死成 leave-one-out
- <strong>主要问题</strong>：① 关键消融很薄：coupled 和 de-coupled（同样采样次数、只是不互补）在 BigCodeBench 两列完全同分，MBPP+ 只差 1.1，差距主要来自 HumanEval（164 题里约 7 题）；② RL 收益和 AR 上普通 GRPO 差不多（MBPP+ +5.6 vs +6.7），训练时间却是 AR 的 2 倍；③ 「方差一定更小」的证明几乎是平凡的，而且证的不是 GRPO 真正用的那个量

## 文献信息

| 字段 | 内容 |
|-|-|
| 标题 | DiffuCoder: Understanding and Improving Masked Diffusion Models for Code Generation |
| 方法名 | DiffuCoder（7B 代码 dLLM）+ coupled-GRPO（互补遮字估概率的 GRPO）+ AR-ness 指标；权重名 DiffuCoder-7B-Base / -Instruct / -cpGRPO |
| 作者 | PDF 首页 7 人：Shansan Gong（Apple 实习，HKU 博士生）、Ruixiang Zhang、Huangjie Zheng、Jiatao Gu、Navdeep Jaitly、Lingpeng Kong、Yizhe Zhang；PDF 机构只有 Apple（1）和 HKU（2），Jaitly、Kong 标「Core advising」。ICLR 注册同 7 人同序；<strong>差异</strong>：注册里 Ruixiang Zhang 是 MILA / University of Montreal，Jiatao Gu 是 University of Pennsylvania \\| Apple（PDF 都标 Apple）。照实记 |
| 录用 | ICLR 2026 <strong>Poster</strong>。一手证据：ICLR 2026 官方 virtual 全量 json（iclr.cc/static/virtual/data/iclr-2026-orals-posters.json，5691 条）id 10011497，name「DiffuCoder: Understanding and Improving Masked Diffusion Models for Code Generation」，decision「Accept (Poster)」，eventtype「Poster」，paper\_url「https://openreview.net/forum?id=58NA3unZj5」。阳性对照：同一份 json 里已知录用的 TraceRL（10010138）、Fast-dLLM v2（10011837）都是「Accept (Poster)」。arXiv abs 的 Comments 原文只有「minor update」，没有 Journal-ref |
| arXiv | 2506.20639（v1 2025-06-25，v2 2025-06-26）。ICLR 终版有没有改数字没核对，本文数字以 arXiv v2 为准 |
| 代码 | github.com/apple-aiml-research/ml-diffucoder（原 apple/ml-diffucoder 已 301 跳转过来）：843 star、62 fork，Apple 自定义 license（不是 OSI 标准协议），最后 push 2026-09-11（只是改根目录文件），GitHub issues 功能关闭。<strong>有</strong>：coupled\_grpo.py（继承 TRL GRPOTrainer，614 行）、grpo.py 主脚本、代码奖励与格式奖励（rewards.py，走 E2B 沙箱）、AceCode 难题切分（process\_data.py）、run.sh（单机 8 卡 ZeRO-2）+ config\_coupled\_code.yaml、推理 demo。<strong>没有 / 有问题</strong>：① 要自己 clone open-r1 再把文件覆盖进去，run.sh 里调用的 scripts/e2b\_router.py 来自 open-r1；② 130B token 续训、中期训练、SFT（论文说基于 LLaMA-Factory）的代码和数据处理都没放；③ 评测只说「基于 Qwen2.5-Coder eval」，仓库里没有评测脚本；④ 默认 generation\_temperature 是 1.0，论文写 rollout 温度 1.2，而论文图 7 右正好显示 1.0 训不上去；⑤ 代码里 leave\_one\_out = True 写死，主表那行非 LOO 的 coupled-GRPO 用默认代码复现不了；⑥ README 里 14B 从 2025-07 一直写着「still training」 |
| 权重 / 数据 | HF：apple/DiffuCoder-7B-Base、-Instruct、-cpGRPO（license 标 apple-amlr，2025-12-08 更新；cpGRPO 下载 952、点赞 322）。RL 数据：TIGER-Lab/AceCode-87K，按参考解通过率挑「均值后 20%、方差前 40%」的难题，约 21K 条 |
| 底座与算力 | Qwen2.5-Coder-7B（架构、分词器、推理实现和 Dream-7B 相同）。续训 10 节点 × 8 H100，65B token 约 40 小时；中期训练 8 × 8 A100 约 90 小时；SFT 8 × 8 H100 约 24 小时；<strong>coupled-GRPO 单机 8 × H100 约 40 小时</strong> |

## 一、先看例子（大白话：扩散模型怎么写代码、RL 难在哪）

题目：写一个 has\_close\_elements(numbers, threshold)，判断列表里有没有两个数离得比 threshold 近。生成长度先定成 256 个 token，全部是 \[M\]（遮住的空格），每一步模型同时猜所有空格，挑一个最有把握的填上，填 256 步。

| 情况 | 大概怎么写 |
|-|-|
| 普通 AR（Qwen2.5-Coder） | for → i → in → range → ( → … 严格从左往右，一次一个 |
| DiffuCoder，温度 0.2 | 也基本从左往右：紧挨着 prompt 的位置模型最有把握（论文叫「熵汇」），所以先写 for i in range…，偶尔先把末尾的 &lt;\\|dlm\_pad\\|&gt;（决定代码多长）填掉 |
| DiffuCoder，温度 1.2 | 顺序明显乱了：先把结尾的 pad 和 return result 这类「骨架」定下来，再回头填中间的 if / for 细节，像程序员先写框架再填空（论文图 1a、图 10） |

温度高时写出来的答案更五花八门（不同顺序 + 不同用字），pass@10 更高——这正是 RL 需要的：一组 10 个答案里有对有错，才有优势信号可学。

<strong>难点在 RL 的那个比值 π\_new / π\_old</strong>。AR 模型一个前向就能算出每个字的 log 概率；扩散模型没有「这个字的概率」这种现成的东西，只能遮掉一部分字、让模型去猜，用猜的交叉熵当代理。拿 4 个 token 的补全「return a + b」举例：

| 估法 | 喂给模型的样子 | 问题 |
|-|-|-|
| d1 / 全遮（t = 1） | \[M\] \[M\] \[M\] \[M\]，一次前向读出 4 个字的概率 | 每个字都在「什么都看不见」的情况下被估，和真实解码时的上下文差得远；而且左边的字熵最高，更新偏向左边 |
| 普通随机遮（t = 0.6） | \[M\] a \[M\] \[M\] | 「a」这次没被遮，拿不到它的估计；要采很多次才能覆盖所有字 |
| coupled（t = 0.6 和 t̂ = 0.4 一对） | 第一份 \[M\] a \[M\] \[M\]，第二份 return \[M\] + b——遮法正好相反 | 每个字恰好在其中一份里被遮、被估一次，而且估的时候能看到一部分真实上下文；再加上全遮那一份，三份平均 |

![仓库首图（论文图 1）：(a) 温度 1.2 时 DiffuCoder-Instruct 的真实解码顺序，红色最早、紫色最晚，末尾 pad 和中段代码先于开头某些行被填；(b) 各 benchmark 雷达图；(c) 解码步数减半时，RL 后的模型掉分更少](/images/paper-reading/2026-12-16-diffucoder/2026-12-16-d104-1.webp)

## 二、动机

- <strong>扩散写代码直觉上很合适</strong>：写代码本来就常常前后跳着改；Mercury、Gemini Diffusion 这类商用扩散模型的代码能力已经接近 AR。但开源 dLLM 在代码上怎么样、到底是不是真的「全局规划」，没人量过
- <strong>已有 dLLM 后训练收益小或者靠半自回归</strong>：LLaDA 1.5 用 DPO 涨得少；d1、MMaDA 用 GRPO，但 rollout 和评测都要用块很小的半自回归解码，等于又把 AR 请回来了
- <strong>SFT 对 dLLM 的帮助特别小</strong>：同样的 436K 条 OpenCoder SFT 数据，AR 的 Qwen2.5-Coder EvalPlus 涨 14.3（56.6 → 70.9），DiffuCoder 只涨 3.0（60.6 → 63.6），LLaDA 指令版反而比基座低 6.1，Dream 只涨 1.2——所以想试 RL
- <strong>RL 卡在估概率</strong>：GRPO 要每个 token 的 log 概率算比值；dLLM 只能蒙特卡洛估，估一次又贵又噪；d1 的「全遮一次」偏差大，d1 再随机遮 15% prompt 在代码上奖励不稳定

## 三、方法

### 1. DiffuCoder 本体：4 段训练

![仓库流程图（论文图 2）：前三段是续训、中期训练、指令微调；右边是 coupled-GRPO：一份按 t=0.6 部分遮字、一份按 t̂=0.4 互补遮字、再加一份全遮，三份概率平均](/images/paper-reading/2026-12-16-diffucoder/2026-12-16-d104-2.webp)

- <strong>阶段 1 续训</strong>：从 Qwen2.5-Coder-7B 出发，按 DiffuLLaMA 的办法把因果注意力逐步退火成双向（10,000 步），在约 400B token 的 RefineCode + Stack v2 + 少量 FineWeb 文本 / 数学上训；训到 700B token 反而变差，于是只用 65B token 的检查点（lr 2e-5，100,000 步）
- <strong>阶段 2 中期训练</strong>：OpenCoder 的 16B 退火代码数据训 4 个 epoch（共 65B），lr 1e-5
- <strong>阶段 3 SFT</strong>：OpenCoder 436K 条，条件遮罩（prompt 不加噪），每条补 pad 到 2048，训 5 个 epoch
- <strong>阶段 4 coupled-GRPO</strong>：见下

### 2. AR-ness：量一量到底多「从左往右」

- 每步只填 1 个字（步数 = 长度），记下第 t 步填的位置 p\_t
- <strong>局部 AR-ness@k</strong>：新填的字和它前面连续 k 个已填的字是不是正好依次挨着（像 next-token）
- <strong>全局 AR-ness@k</strong>：新填的字是不是落在剩下空格里最靠左的 k 个之一（像从前往后填）
- AR 模型两个指标恒为 1；越低越「不按顺序」

![论文图 3：左边四格是 LLaDA 和改造型 dLLM（数学用 Dream、代码用阶段 1 的 DiffuCoder）在代码 / 数学上的局部、全局 AR-ness；右上 (a) 第一步每个位置的置信度呈 L 形（熵汇）；右下 (b) 两个指标的示意](/images/paper-reading/2026-12-16-diffucoder/2026-12-16-d104-3.webp)

- 从 AR 改造来的 dLLM 比从头训的 LLaDA 更 AR（继承了左到右的习惯）
- 代码的全局 AR-ness 均值更低、方差更大：写代码更常先写后面
- 训练阶段的变化：每段高质量数据的第 1 个 epoch AR-ness 会升高，后续 epoch 又降下来；RL 之后全局 AR-ness 也下降

### 3. coupled-GRPO

- <strong>优势</strong>：和 AR 的 GRPO 一样，组内 G = 10 个答案，奖励减组均值（不除标准差）；也试了 leave-one-out（减其他 9 个的均值）
- <strong>奖励</strong>：r = 2.0 × 测试用例通过率 + 0.5 × 格式分；格式分：有 Markdown 代码块且语法检查通过 0.5，块对但语法错 0.25，没代码块 0；格式分为满分时才跑测试
- <strong>log 概率怎么估（核心）</strong>：每次更新随机抽一个 t ∈ \[0.2, 0.8\]，t̂ = 1 − t；按 t 随机遮一份、把遮法取反得到另一份，再加一份全遮。每个 token 的「log 概率」= ( 全遮那份的 log p + 它被遮的那一份的 log p × 1/t 或 1/t̂ ) / 2。论文写成 \[L\_t + L\_t̂ + L\_T\] / (λ+1)，λ = 1
- <strong>新旧策略用同一套遮法</strong>：代码里每轮随机一个 mask seed，算 π\_old、π\_ref、π\_θ 都用同一个 seed，比值里的遮字噪声能抵掉一部分
- <strong>为什么 t 只取 \[0.2, 0.8\]</strong>：t 太小或太大时 1/t 加权的损失会出极端值（附录图 8）
- <strong>理论</strong>：附录把它说成「对偶变量（antithetic variates）」降方差：一对里每个 token 恰好一项非零，所以两项乘积恒为 0、协方差恒为负，方差一定比独立采样 2N 次小

### 4. 关键超参

| 项目 | 设置 |
|-|-|
| RL 数据 | AceCode-87K 难题约 21K 条，训 1 个 epoch |
| rollout | G = 10，扩散步数 256，最长补全 256，温度 1.2（仓库默认 1.0） |
| GRPO | μ = 2（每批数据更新 2 次），β = 0.01，ε = 0.5，lr 1e-6，参考模型每 64 步同步一次 |
| batch（仓库 yaml） | 每卡 5 条 × 8 卡 × 梯度累积 2 = 80 条补全 / 步，即每步 8 道题 |
| 算力 | 单机 8 × H100，约 40 小时；端到端是 AR 模型 GRPO 的 2 倍时间 |
| 评测 | HumanEval / MBPP / EvalPlus / BigCodeBench（C、I）；RL 模型报 {0.2, 0.3, 0.4} 三个温度里最好的 |

## 四、实验

### 1. 主结果（论文表 1，指令模型）

| 模型 | HE | HE+ | MBPP | MBPP+ | EvalPlus | BCB Full | BCB Hard | 平均 |
|-|-|-|-|-|-|-|-|-|
| Qwen2.5-Coder-Instruct | 90.2 | 85.4 | 83.9 | 72.0 | 78.7 | 50.7 | 21.6 | 67.3 |
| Qwen2.5-Coder + 同款 SFT | 82.9 | 75.6 | 80.1 | 66.1 | 70.9 | 46.9 | 16.2 | 61.3 |
| LLaDA-Instruct | 35.4 | 31.7 | 31.5 | 28.6 | 30.2 | 16.5 | 2.7 | 24.4 |
| Dream-Instruct | 57.9 | 53.7 | 68.3 | 56.1 | 54.9 | 10.6 | 0.7 | 41.2 |
| DiffuCoder-Instruct | 72.0 | 65.2 | 75.1 | 61.9 | 63.6 | 35.7 | 12.2 | 53.7 |
| <strong>+ coupled-GRPO</strong> | 73.2 | 68.3 | 78.6 | 67.5 | 67.9 | 40.4 | 10.8 | 56.5 |

<strong>怎么读</strong>：dLLM 里它确实最强（SFT 版平均比 Dream-Instruct 高 12.5，加 RL 后高 15.3）。但要看清两件事：① 最公平的 AR 对照是「Qwen2.5-Coder + 同款 SFT」——同一个底座、同一份 SFT 数据。DiffuCoder 加完 RL 后 EvalPlus 67.9 仍比它低 3.0，BigCodeBench Full 低 6.5；② 基座层面 DiffuCoder 本身就是从 Qwen2.5-Coder 续训来的，基座表里 BigCodeBench(C) Full 40.2 vs 原 Qwen2.5-Coder 46.1——改成扩散先亏了 6 分，「和 AR 打平」是平均分意义上的。

### 2. GRPO 消融（论文表 2，增量相对各自起点）

| 设置 | HE | HE+ | MBPP | MBPP+ | BCB-C Full | BCB-C Hard | BCB-I Full | BCB-I Hard |
|-|-|-|-|-|-|-|-|-|
| Qwen2.5-Coder+SFT | 82.9 | 75.6 | 80.1 | 66.1 | 46.9 | 16.2 | 39.5 | 14.9 |
| + 普通 GRPO（AR） | 80.5（−2.4） | 75.0（−0.6） | 84.4（+4.3） | 72.8（+6.7） | 49.7（+2.8） | 16.2（0） | 40.0（+0.5） | 10.2（−4.7） |
| DiffuCoder-Instruct | 72.0 | 65.2 | 75.1 | 61.9 | 35.7 | 12.2 | 34.0 | 8.8 |
| <strong>+ coupled-GRPO</strong> | 73.2（+1.2） | 68.3（+3.1） | 78.6（+3.5） | 67.5（+5.6） | 40.4（+4.7） | 10.8（−1.4） | 37.5（+3.5） | 10.8（+2.0） |
| + coupled-GRPO（LOO） | 70.7（−1.3） | 62.2（−3.0） | 79.6（+4.5） | 68.5（+6.6） | 41.2（+5.5） | 13.5（+1.3） | 37.6（+3.6） | 12.8（+4.0） |
| 换成全遮（d1 式，p=0） | 66.5（−5.5） | 59.1（−6.1） | 77.0（+1.9） | 65.1（+3.2） | 38.0（+2.3） | 8.8（−3.4） | 35.6（+1.6） | 13.5（+4.7） |
| 换成不互补的随机遮（de-coupled） | 68.9（−3.1） | 62.8（−2.4） | 78.3（+3.2） | 66.4（+4.5） | 40.4（+4.7） | 10.8（−1.4） | 36.5（+2.5） | 10.8（+2.0） |

（BCB-I Hard 起点 8.8 是按表里「10.8，+2.0」反推的，表里这一格没印出来。）

- <strong>coupled vs de-coupled 逐列</strong>：HE +4.3、HE+ +5.5、MBPP +0.3、MBPP+ +1.1、BCB-C Full 0、BCB-C Hard 0、BCB-I Full +1.0、BCB-I Hard 0。8 列里 3 列完全同分，差距几乎全在 HumanEval（164 题，4.3 分 ≈ 7 题）
- <strong>和 AR GRPO 比</strong>：MBPP+ 上 AR GRPO +6.7，coupled +5.6；HumanEval 上 AR GRPO 还掉了 2.4。说明「RL 在 dLLM 上也有效」，但没说明「比 AR 的 RL 更有效」
- <strong>LOO 那行</strong>：MBPP、BigCodeBench 全面更好，但 HumanEval 系列比 SFT 起点还低——而仓库代码恰恰写死用 LOO

![论文图 7：训练奖励曲线。左：d1（随机遮 15% prompt）约 0.4 epoch 跌到接近 0，全遮版在 1.2 附近，coupled 稳定升到约 1.75；中：coupled 和 de-coupled 前 0.5 epoch 几乎重合，之后 de-coupled 掉到约 1.2～1.4；右：rollout 温度 1.0 卡在约 1.35，1.2 才能升上去](/images/paper-reading/2026-12-16-diffucoder/2026-12-16-d104-4.webp)

- 奖励曲线上 coupled 的优势比测试分数明显得多：de-coupled 后半程掉下去，但最终测试分只差 1～5 分。附录图 12 画了同类曲线，说明里写着是「基于早期版本的 DiffuCoder-Instruct」；图 7 和主表是不是同一个起点、同一批实验，论文没讲清楚

### 3. 副作用：更能并行解码（附录图 11）

![论文图 11：解码步数从等于长度（1x）减半到 2x，各变体掉分比例；Instruct(1ep) 是只训 1 个 epoch 的 SFT 版本，w. GRPO 分温度 0.2 和 0.4](/images/paper-reading/2026-12-16-diffucoder/2026-12-16-d104-5.webp)

- HumanEval 步数减半：Instruct 72.0 → 约 50（−30.6%）；GRPO 温度 0.2 约 73 → 58（−20.9%），温度 0.4 约 73 → 61（−16.7%）
- MBPP+：Instruct −14.1%，GRPO 温度 0.4 −9.5%
- 图 1(c) 用的是温度 0.4 那组（掉得最少）；按论文自己的发现，温度本身就会降低 AR-ness，用温度 0.2 的 GRPO 对比 Instruct 更公平，掉分 −20.9% vs −30.6%，结论方向不变但幅度小一些

### 4. 温度改变生成顺序（附录图 10）

![论文图 10：同两道 HumanEval 题，左边温度 0.2、右边温度 1.2，字符底色从红（最早）到紫（最晚）表示填字顺序；温度 0.2 基本从上往下，温度 1.2 时末尾 pad 和若干中间行提前被填](/images/paper-reading/2026-12-16-diffucoder/2026-12-16-d104-6.webp)

## 五、Limitations

⚠️ 本篇没有独立 Limitations 章节；附录 D「Discussions」自述了 5 条：数据质量（全用开源数据）、RL 训练数据的指令模板单一、只做了 Python、没训长推理链（序列短、dLLM 推理慢）、没分析 RL 中 token 熵的变化。下面是我读出来的：

- <strong>核心消融支撑不了「coupled 是关键」</strong>：和同采样次数的 de-coupled 比，8 列里 3 列同分、另 3 列只差 ≤ 1.1，差距集中在 164 题的 HumanEval；单次运行、没有方差，而且每个模型取 {0.2, 0.3, 0.4} 三个温度里在测试集上最好的那个
- <strong>RL 本身不比 AR 更强</strong>：MBPP+ 涨幅 +5.6 vs AR GRPO +6.7；加完 RL 的 DiffuCoder EvalPlus 67.9 还比同数据 SFT 的 AR 版低 3.0，BCB-C Hard 还掉了 1.4；训练时间却是 AR 的 2 倍
- <strong>理论和实际用的量脱节</strong>：附录的「方差一定更小」证明很平凡——一对里每个 token 只有一项非零，乘积恒为 0，协方差自然是负的；而且比较对象是「独立采 2N 次」，不是 de-coupled 实验的设置。更重要的是 GRPO 实际用的是「全遮 log p 和 1/t 加权的部分遮 log p 的平均」，这已经不是 log 概率，比值 π/π\_old 里部分遮那一项被放大 0.6～2.5 倍（1/t 除以 2），ε = 0.5 的裁剪到底管多宽，论文没讨论
- <strong>仓库默认配置和论文对不上</strong>：rollout 温度默认 1.0（论文 1.2，论文自己的图说 1.0 训不动）；LOO 写死在代码里，主表那行非 LOO 结果用默认代码跑不出来；只放了 RL 阶段，续训 / 中期 / SFT / 评测都要自己补；奖励依赖 E2B 在线沙箱
- <strong>附录结论和自己的图打架</strong>：附录 C.3 说「SFT 训更多 epoch 会降低 AR-ness（步数减半掉得少）」，但图 11 里 HumanEval 1 个 epoch 掉 26.4%、5 个 epoch 掉 30.6%，HE+ 28.3% vs 29.9%，只有 MBPP 两列符合
- <strong>其他小矛盾</strong>：续训语料写「约 400B token」，又说「训到 700B token 变差」（超过语料量，没说是重复了几遍）；正文说「全部实验在 8～10 个 H100 节点」，附录中期训练写的是 8 × 8 A100
- <strong>「扩散原生」打了折扣</strong>：AR-ness 分析显示模型大部分时候还是从左往右（熵汇），续训 65B 比 700B 好、续训后基座 BigCodeBench 比原 Qwen2.5-Coder 低 6 分——「改成扩散」本身是亏的，后面的 RL 是在补这个亏

## 六、前文对照

| 前文 | 相同点 | 不同点 |
|-|-|-|
| TraceRL（12-14，dLLM RL） | 都在解决「dLLM 做 GRPO / PPO 时 token 概率怎么估」 | DiffuCoder 走「随机遮字 + 互补配对」，和真实解码顺序无关；TraceRL 认为应该按模型自己的填字轨迹逐步回放，它的 SFT 小实验里「按轨迹」54.4 vs「随机遮字」45.1。DiffuCoder 用全注意力 dLLM、不用半自回归；TraceRL 主力是块扩散 SDAR。两篇都没有在同一底座上正面比过 |
| Fast-dLLM v2（12-15，块扩散加速） | 都用了「互补掩码」：一份遮、一份反着遮，保证每个字都被训到 / 估到 | Fast-dLLM v2 把互补掩码用在 SFT 训练损失上，DiffuCoder 用在 RL 的概率估计上；Fast-dLLM v2 靠块把 AR 请回来换速度，DiffuCoder 明确反对半自回归，但它自己测出模型本来就大部分从左往右写 |
| Critique-Coder / CodeScaler（12-11 / 12-08，代码 RL） | 都在代码 RL 上用测试用例通过率当奖励，都报 HumanEval / MBPP / EvalPlus | 那两篇是 AR 的 Qwen3，比的是奖励 / 数据设计；DiffuCoder 的奖励设计很普通（通过率 + 格式分），新意全在概率估计。DiffuCoder 的 RL 数据是从 AceCode-87K 按参考解通过率挑的 21K 道难题 |
| SERA（12-07，代码 agent SFT） | 都想说明「便宜的后训练也能提代码能力」 | SERA 在 SWE-bench 级别的 agent 任务上；DiffuCoder 还停在单函数生成（最长 256 token），离 agent 任务很远 |

## 七、启发与待跟进

- <strong>想复现</strong>：直接拿 HF 上的 DiffuCoder-7B-Instruct 当起点，clone open-r1 合并文件，<strong>把 generation\_temperature 改成 1.2</strong>，决定要不要 LOO（改 coupled\_grpo.py 里那行），E2B 或自建沙箱；单机 8 × H100 约 40 小时跑一遍，先看奖励曲线能不能到 1.75
- <strong>先补的消融</strong>：coupled vs de-coupled 多种子 + 固定评测温度，看 HumanEval 那 4 分是不是噪声；再加一组「只用部分遮、不加全遮那份」，看三份平均里到底哪份在起作用
- <strong>可以接着做</strong>：① 在同一个 DiffuCoder-Instruct 上正面比 coupled 和 TraceRL 的轨迹回放估计；② 把奖励换成 CodeScaler 那种学习型奖励，或者加长补全长度做长推理；③ 利用「温度改变顺序」这一点，专门在 rollout 里控制顺序多样性（比如按不同解码顺序采样）当探索手段
- <strong>待查</strong>：ICLR 终版有没有补多种子和非 LOO 的复现说明；OpenReview 审稿意见里对「方差证明」的看法；cpGRPO 权重对应的是 LOO 还是非 LOO 版本

## 八、结论

DiffuCoder 做了两件事：一是认真量了量扩散模型写代码的顺序——大多数时候还是从左往右（紧挨 prompt 的位置最有把握），但写代码比写数学更会跳着写，调高温度连顺序一起变；二是给 dLLM 的 GRPO 换了一种估 token 概率的办法：一对互补遮字加一份全遮，每个字都能被估到一次。21K 道题、单机 8 卡 40 小时，EvalPlus +4.3，步数减半时掉分也更少。7B 三档权重和 RL 代码都开源，是代码 dLLM RL 很好上手的起点。

需要打折看的地方：决定性的消融（互补 vs 不互补）在 8 列里 3 列同分；RL 收益和 AR 上普通 GRPO 差不多，最后还是没追上同数据 SFT 的 AR 模型；方差证明是平凡的，和实际用的加权代理量也对不上；仓库默认温度和优势函数都和论文主结果不一致，续训 / SFT / 评测没放。

> 💡 <strong>今日一句</strong>：扩散模型写代码并没有想象中那么「全局规划」，大部分时候还是从左往右；coupled-GRPO 让每个字都被估到一次，奖励曲线很好看，但测试分上和「不互补的随机遮」只差在 HumanEval 那几道题。
