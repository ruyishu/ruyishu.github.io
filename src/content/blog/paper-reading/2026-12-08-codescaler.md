---
title: '1208 CodeScaler：代码 RL 不跑单测：换成奖励模型打分'
description: '代码 RL 的奖励通常是「把代码丢进沙箱跑单测，全过给 1 分、否则 0 分」（RLVR），可高质量单测很少；CodeScaler 改成训一个代码专用的奖励模型…'
pubDate: '2026-12-08'
---

> 2026-12-08 · 每日读论文 #97 · 本周领域 <strong>Code（代码 LLM）</strong>（本周第 2 篇）· <strong>代码 RL 不跑单测：换成奖励模型打分</strong> · HKUST(GZ) LARK + 快手 · NeurIPS 2026 Poster

## TL;DR

<strong>一句话：代码 RL 的奖励通常是「把代码丢进沙箱跑单测，全过给 1 分、否则 0 分」（RLVR），可高质量单测很少；CodeScaler 改成训一个代码专用的奖励模型（RM）直接给代码打分，不执行、不要单测。RM 的训练数据来自一次普通 RLVR 跑出来的轨迹（全过单测的当好答案、没全过的当坏答案），再加两个防作弊补丁：只认单个完整代码块且必须过 AST 语法检查，否则奖励直接给 0；RM 原始分数过一个 softplus 保证合法代码的奖励永远比 0 大。Qwen3-8B-Base 在 DeepCoder 上 4 个基准平均 RLVR 37.01 → CodeScaler 38.56，14B 39.12 → 43.35。</strong>

- <strong>做了什么</strong>：Bradley-Terry 奖励模型（从 Skywork-Reward-V2-Qwen3-8B 接着训，5.26 万对偏好）+ 两条 RL 稳定技巧；同一个 RM 也拿来做 Best-of-N 选答案
- <strong>结论 1（RL 训练）</strong>：DeepCoder / KodCode / rStarCoder 三份数据、8B 和 14B 两个底座，6 组全部平均分高于单测 RLVR，幅度 +0.64 到 +4.23；直接用现成 RM（SkyworkRM、AceCodeRM）则全部低于 RLVR，8B 上分别 −7.68 和 −3.82
- <strong>结论 2（不要单测也能扩数据）</strong>：DeepCoder 24K + 2 万道 GPT-4o 合成的无单测新题 = 44K，Qwen3-8B-Base 平均 24.96 → 39.60（+14.64）；同设置下 SkyworkRM 训崩（回答长度爆炸）
- <strong>结论 3（测试时选答案）</strong>：ReasonFlux-Coder-7B 生成 8 个候选，CodeScaler 选的 BoN@8 平均 42.88，生成单测再执行的 CURE 是 43.21；在 CodeForces 467 题上每题 0.31 秒 vs 3.20 秒，约快 10 倍
- <strong>结论 4（顺带变成更好的通用 RM）</strong>：RM-Bench 平均 81.4 → 84.1，代码 73.6 → 76.9，数学 75.0 → 79.9，聊天 80.6 → 83.0
- <strong>仓库</strong>：LARK-AI-Lab/CodeScaler，51 star，未声明 license；verl 内嵌的 RL 训练脚本、数据准备、评测脚本、1.7B / 4B / 8B 三个 RM 权重、偏好数据集都放了；<strong>没有 RM 训练脚本、没有训好的策略权重、没有 2 万道合成题</strong>
- <strong>主要问题</strong>：① 「不要单测」只是第二步不要，第一步造 RM 数据得先跑一次带单测的 RLVR；② DeepCoder 上「赢 RLVR」的 RM 就是在同一批题、同一个底座的轨迹上训的；③ 「+14.64」是对底座比，44K 比只用 DeepCoder 的 CodeScaler 只多 1.04 分；④ 论文写 KL 系数 0.005 并说 KL 对稳定很重要，仓库脚本里 KL 全关、还多开了 clip-higher 和动态过滤；⑤ 不同表 / 版本的数字对不上，全部单次运行、没有方差

## 文献信息

| 字段 | 内容 |
|-|-|
| 标题 | CodeScaler: Scaling Code LLM Training and Test-Time Inference via Reward Models |
| 作者（PDF / arXiv v3） | 8 人：Xiao Zhu、Xinyu Zhou（共同一作，LARK, HKUST(GZ)；脚注写两人工作做于快手实习期间）、Boyu Zhu（快手 + UCL）、Hanxu Hu（UZH）、Mingzhe Du（NUS）、Haotian Zhang（快手）、Huiming Wang（快手，通讯）、Zhijiang Guo（HKUST(GZ) + HKUST，通讯） |
| 作者（会议注册） | NeurIPS 2026 官方 json 同样 8 人、顺序一致。机构差异照实记：Boyu Zhu 只写 UCL；Hanxu Hu 写 University of Zurich, Meituan LongCat；Mingzhe Du 写 Nanyang Technological University（PDF 是 NUS）；Huiming Wang 写 Singapore University of Technology and Design（PDF 是快手）；Haotian Zhang 写 Kwai |
| 录用 | <strong>NeurIPS 2026 Poster</strong>。一手来源①：neurips.cc/static/virtual/data/neurips-2026-orals-posters.json，id 149471，decision「Accept (poster)」，eventtype「Poster」，session「Sydney Poster Session 1」，OpenReview forum prz41cA9Og。阳性对照：同一 json 里 StraTA（11-13 已读）152317「Accept (poster)」、ParaVT（11-18 已读）151385「Accept (poster)」。一手来源②：arXiv abs 页 Comments 逐字「Accepted to NeurIPS 2026」，无 Journal-ref |
| arXiv | 2602.17684，v1 2026-02-04，v2 2026-05-17，v3 2026-09-27（本文按 v3 读，32 页） |
| 仓库 | <a href="https://github.com/LARK-AI-Lab/CodeScaler">github.com/LARK-AI-Lab/CodeScaler</a>，51 star，未声明 license，最后推送 2026-09-27（改 README 加录用消息）；HF：LARK-Lab/CodeScaler-1.7B / 4B / 8B，数据 LARK-Lab/CodeScalerPair-51K |
| 仓库里有 | scripts/train.sh（Qwen3-8B-Base + CodeScaler-8B 做 GRPO，单机 8 卡）；recipe/codescaler（奖励管理器、代码抽取、AST 检查、FSDP worker、ray trainer）；data/prepare\_deepcoder.py、prepare\_evaluation.py；scripts/eval.sh + recipe/codescaler/eval.py、livecodebench.py；README 里给了直接调 RM 打分的示例代码 |
| 仓库里没有 / 要注意 | ① <strong>没有 RM 训练脚本</strong>（偏好对怎么从 RLVR 轨迹里抽、错配负样本怎么加、BT 训练超参，都只能看论文附录 B 自己写）；② 没有 RL 训好的策略权重，也没有第 4.1.2 节那 2 万道合成题；③ <strong>train.sh 和论文配置不一致</strong>：脚本 use\_kl\_loss=False、kl\_loss\_coef=0、kl\_coef=0，论文附录 C.3 写 KL 系数 β=0.005 且 C.1 说保留 KL 对 RM 训练的稳定性有帮助；脚本还开了 clip\_ratio\_high=0.28（DAPO 式 clip-higher）和 filter\_groups 动态过滤，论文都没提；④ README 让运行 data/download\_dataset.py，仓库里实际文件叫 download\_data.py；⑤ 没写 license |
| 底座与算力 | 策略 Qwen3-8B-Base / Qwen3-14B-Base；RM 底座 Skywork-Reward-V2-Qwen3-8B（另有 1.7B、4B 版）。RM 训练：3 epoch，AdamW，lr 1e-6。RL：verl + GRPO，batch 128，mini-batch 64，lr 1e-6，每题 8 条 rollout，最长 16384 token，温度 0.6，250 步；论文原话「All experiments are conducted on a cluster of 8x NVIDIA A100 80G GPUs」，单机 8 卡能跑 |

## 一、先看例子（大白话：RM 打分和单测打分差在哪）

拿附录 I 里论文自己给的一道题（Figure 8）：n 个黑白球排成一行（字符串里 1 是黑、0 是白），每次只能交换相邻两个，问把黑球都挪到右边、白球都挪到左边最少要几步。

| 候选 | 代码长什么样 | 单测（RLVR）怎么判 | CodeScaler 怎么判 |
|-|-|-|-|
| A：278 字符 | 从左往右扫一遍，每遇到一个白球，就把它左边的黑球个数加进答案 | 全过 → 奖励 1 | RM 分 3.969 |
| B：661 字符 | 从右往左扫，注释写得很满，但不小心解的是反过来的目标（黑左白右） | 有错 → 奖励 0 | RM 分 7.531，<strong>比对的那个还高</strong> |

这就是用 RM 代替单测的代价：它不运行代码，只是「看起来像不像对的」。论文统计了 347 个「组内最高分其实是错的」和 166 个「组内最低分其实是对的」案例：错的高分代码平均长 28%、算法关键词多 37%、思维链长 38%；对的低分代码平均短一半。<strong>RM 有明显的「越长越像对」偏置</strong>。

那为什么还要用它？因为单测很贵：DeepCoder 这种题干净、单测可靠的数据只有 2.4 万道；KodCode（44.7 万）、rStarCoder（41.8 万）这种合成数据量大，但单测是 LLM 自己造的，覆盖不到刁钻情况。论文第 2 节的实验：同样 GRPO 训 Qwen3-8B-Base，用接近 2 倍数据量的 KodCode，平均分 11.51，反而比只用 DeepCoder 的 14.41 低 2.9 分。RM 的好处是能给每条回答一个连续分数（不是 0/1），而且没单测的题也能打分。

类比数学推理：RLVR 像只对最终答案判对错，CodeScaler 像训一个结果奖励模型（ORM）来替代判分器，换来的是「没有标准答案的题也能训」，风险是被它的偏好钻空子。

## 二、动机

- <strong>单测数据不随规模涨</strong>：高质量竞赛题少，合成题的单测不可靠；上面 KodCode vs DeepCoder 的例子说明数据多了、分数没多
- <strong>现成 RM 接进 RL 都不如单测</strong>：DeepCoder 上用 Skywork-Reward-V2-Qwen3-8B 当奖励训，平均 10.78；用代码专用 AceCodeRM-7B，12.5；单测 RLVR 是 14.41（第 2 节 / Figure 1 的口径）
- <strong>测试时也一样</strong>：同一个策略在 LiveCodeBench 上做 BoN@8，生成单测再执行的 CURE 43.63，SkyworkRM 只有 37.70，差 5.93 分；但 CURE 要生成单测 + 沙箱执行，慢
- <strong>目标</strong>：一个代码专用 RM，训练时能替代单测给奖励、测试时能替代单测选答案

![论文 Figure 1：左边是训练时的对比，柱子是各数据集的题量（合成数据多一个量级），曲线是 CodeForces Pass@1 随训练步数，DeepCoder 上的 RLVR 最高，KodCode RLVR 和两个现成 RM 都在下面；右边是测试时的对比，CURE 43.63 vs SkyworkRM 37.70，前者准但慢（乌龟），后者快但不准（兔子）](/images/paper-reading/2026-12-08-codescaler/2026-12-08-d98-1.webp)

## 三、方法

<strong>1. 造偏好数据（附录 B）</strong>：先用 GRPO 在 DeepCoder 上训 Qwen3-8B-Base 250 步（温度 0.6，每题 8 条），扔掉前 100 步的 rollout，剩下的里面「全过单测」当正样本、「有任何一个没过」当负样本，配成 52,574 对。作者强调用 on-policy 的 RL 轨迹，而不是拿几个开源模型随便生成，理由是 RL 过程中答案质量从差到好都有，分布更全。

<strong>2. 错配负样本</strong>：约 30% 的样本额外配一个「别的题的代码」当负样本，防止策略学会答非所问还拿高分。附录 H：不加时错配代码平均得 −6.87 分、AUROC 0.911；加 30% 后 −14.85、AUROC 0.990；加到 50% 基本不再涨。

<strong>3. 训 RM</strong>：标准 Bradley-Terry 损失，最大化 σ(r(好) − r(坏)) 的对数似然；从 Skywork-Reward-V2-Qwen3-8B 初始化，3 epoch，lr 1e-6。另外训了 1.7B 和 4B 版。

<strong>4. 接进 RL 的两个补丁（第 3.2 节）</strong>：

- <strong>只认语法正确的单个代码块</strong>：回答里只能有一个完整代码块，多块的直接作废；抽出来的代码过一遍 AST 静态检查，语法不对也作废。作废的代码换成空串
- <strong>保底奖励</strong>：最终奖励 R = softplus(r(代码))，作废的直接给 0。BT 模型的原始分数可以是负数，空串也不一定最低；softplus 把合法代码的分压到 0 以上，保证「写不出合法代码」一定是最差

<strong>5. RL 本体</strong>：就是 GRPO，组内 8 条 rollout 的 R 做均值方差归一化当优势；论文写保留 KL（β=0.005）。<strong>和 RLVR 唯一的区别是奖励从 0/1 换成了 RM 的连续分</strong>。

<strong>6. 测试时</strong>：生成 N 个候选，每个过一次 RM 前向，取最高分。

![论文 Figure 2：左边训练时，策略对一道题采 G 条回答，先做语法感知的代码抽取，再交给 CodeScaler 打分（不执行、不需要测试用例），分数经保底变换后算组内优势；右边测试时，CodeScaler 给 N 个候选打分选最高](/images/paper-reading/2026-12-08-codescaler/2026-12-08-d98-2.webp)

## 四、实验

评测统一是 LiveCodeBench（2024-08 到 2025-02 的题，避开 DeepCoder 训练集）、CodeContests（239 题）、MBPP、CodeForces（467 题）四个，每题采 8 次取平均正确率（Avg@8），温度 0.6。

<strong>主表</strong>（Table 1 + Table 2，平均分）：

| 训练数据 / 底座 | 底座 | 单测 RLVR | CodeScaler | 备注 |
|-|-|-|-|-|
| DeepCoder · 8B | 24.96 | 37.01 | <strong>38.56</strong>（+1.55） | SkyworkRM 29.33，AceCodeRM 33.19；MBPP 上 CodeScaler 75.90 略低于 RLVR 76.01 |
| DeepCoder · 14B | 31.79 | 39.12 | <strong>43.35</strong>（+4.23） | CodeContests 34.30 → 39.33，CodeForces 20.79 → 24.89；SkyworkRM 35.08，AceCodeRM 38.17 |
| KodCode · 8B / 14B | 24.96 / 31.79 | 33.54 / 37.73 | <strong>35.26 / 39.44</strong> | +1.72 / +1.71，合成数据的单测本身不可靠 |
| rStarCoder · 8B / 14B | 24.96 / 31.79 | 35.43 / 38.42 | <strong>36.07 / 40.60</strong> | +0.64 / +2.18；8B 的 MBPP 掉 2.72，14B 的 CodeContests 掉 0.63 |
| DeepCoder + 2 万合成题（44K）· 8B | 24.96 | —（合成题没单测） | <strong>39.60</strong>（对底座 +14.64） | SkyworkRM 训崩，取崩前最好点 30.98；AceCodeRM 一路往下掉，32.43 |

![论文 Table 1：三份训练数据 × 两个底座，每组比较底座、单测 RLVR 和 CodeScaler 的 Avg@8。括号里是相对 RLVR 的涨跌，绿色为下降：8B DeepCoder 的 MBPP、8B rStarCoder 的 MBPP、14B rStarCoder 的 CodeContests](/images/paper-reading/2026-12-08-codescaler/2026-12-08-d98-3.webp)

<strong>测试时 Best-of-8</strong>（Figure 3，策略统一用 ReasonFlux-Coder-7B，因为 CURE 要用同一个模型生成单测）：

| 方法 | LiveCodeBench | CodeContests | CodeForces | MBPP | 平均（我算的） |
|-|-|-|-|-|-|
| CURE（生成单测 + 执行） | <strong>43.63</strong> | 34.72 | 13.06 | <strong>81.44</strong> | <strong>43.21</strong> |
| SkyworkRM | 37.70 | 33.47 | 12.11 | 78.46 | 40.44 |
| AceCodeRM | 38.94 | 30.54 | 12.21 | 74.66 | 39.09 |
| CodeScaler | 41.29 | <strong>36.82</strong> | <strong>13.33</strong> | 80.09 | 42.88 |

![论文 Figure 3：四个基准上的 BoN@8。蓝柱是 CURE，红框里三根是 RM；CodeScaler 在 CodeContests、CodeForces 上超过 CURE，在 LiveCodeBench、MBPP 上低于 CURE](/images/paper-reading/2026-12-08-codescaler/2026-12-08-d98-4.webp)

<strong>延迟</strong>（Table 4，单张 A100 + vLLM，CodeForces 467 题，不算生成候选的公共时间）：CURE 生成单测 979.3 秒 + 执行 516.7 秒，合每题 3.20 秒；CodeScaler 打分 146.1 秒，每题 0.31 秒。

<strong>关键消融</strong>：

- <strong>两个补丁 vs RM 本身</strong>（Figure 4，8B、DeepCoder）：SkyworkRM 原样 → 加代码抽取和保底奖励 → 换成 CodeScaler，LiveCodeBench 18.50 → 20.74 → 24.80，CodeContests 23.22 → 27.45 → 33.94，MBPP 67.59 → 69.79 → 75.90，CodeForces 8.00 → 10.00 → 19.61。补丁有用，但大头在 RM 本身
- <strong>RM 训练数据的来源</strong>（Table 7）：用 KodCode 的 RLVR 轨迹训 RM，再去 rStarCoder 上训策略，比用 DeepCoder 轨迹的版本低：LiveCodeBench 23.79 vs 24.50，CodeContests 28.19 vs 30.75，CodeForces 11.58 vs 15.95。RM 的质量吃单测的质量
- <strong>正样本要严格</strong>（Table 8 / 9）：把「过 70% 单测」也当正样本，RL 平均 37.94 vs 严格版 38.56，BoN 42.41 vs 42.88
- <strong>RM 大小</strong>（Table 10）：RL 平均 1.7B 35.40、4B 37.20、8B 38.56；1.7B 就已经超过 AceCodeRM-7B（33.19）
- <strong>RM 判对错有多准</strong>（第 5.1 节，在 DeepCoder 训练轨迹上）：一对一错的 AUROC 0.879；对的平均 10.94 分、错的 3.77 分，Cohen d = 1.71；组内最高分是正确答案的比例 79.8%
- <strong>稳不稳</strong>（附录 G）：作废率从早期 30%～37% 降到 250 步时约 7%（8B）和 1.3%（14B）；8B 延长训到 650 步，RM 分和 LiveCodeBench pass@1 一起涨，作者据此说没有 reward hacking

![论文 Figure 4：从 SkyworkRM 原样，到加上代码抽取和保底奖励，再到换成 CodeScaler，四个基准的 Avg@8 逐级上升；CodeForces 上从 10.00 到 19.61 那一级最大](/images/paper-reading/2026-12-08-codescaler/2026-12-08-d98-5.webp)

## 五、Limitations

⚠️ 本篇没有独立 Limitations 章节。附录 A（Broader Impact）只提了更强的代码模型可能引入安全漏洞、可能放大合成或 on-policy 数据里的偏差；附录 I 的失败分析算是半个自述：RM 偏好长代码、多关键词、长思维链，低估短而对的代码。

![论文 Figure 8：同一道黑白球题，左边 278 字符的正确解 RM 只给 3.9，右边 661 字符、把目标方向弄反的错误解 RM 给 7.5](/images/paper-reading/2026-12-08-codescaler/2026-12-08-d98-6.webp)

<strong>我读出来的问题</strong>：

- <strong>「不需要单测」只说对了一半</strong>：RM 的 5.26 万对偏好全部来自一次带单测的 RLVR（DeepCoder 上 250 步），Table 7 还证明单测越可靠 RM 越好。准确的说法是「用一份有可靠单测的数据训一个 RM，之后在没单测的题上也能训」，单测成本是前置了，不是省掉了
- <strong>DeepCoder 上「赢 RLVR」近似自己考自己</strong>：RM 是用 Qwen3-8B-Base 在 DeepCoder 上的 RLVR 轨迹训的，主表最显眼的那一格又是 Qwen3-8B-Base 在 DeepCoder 上训。RM 等于把这批题的单测结果蒸馏成了连续分，比 0/1 信号更密是合理的，但这不是「RM 比单测更准」。真正说明泛化的是 14B 底座和 KodCode / rStarCoder 那几格，幅度在 +0.64 到 +2.18 之间
- <strong>「+14.64」的对照选得讨巧</strong>：44K 数据版 39.60 是和底座 24.96 比；和只用 DeepCoder 24K 的 CodeScaler（38.56）比只多了 1.04，也就是加 2 万道合成题只换来约 1 分。摘要和结论都把 +14.64 当成「扩数据有效」的证据，说服力不够
- <strong>论文和代码的训练配置对不上</strong>：附录 C 说 KL β=0.005、并强调 KL 对稳定 RM 训练有帮助；仓库 train.sh 里 KL 全是 0，还开了论文没提的 clip-higher（0.28）和按奖励过滤整组的动态采样。到底哪套配置出的主表数字，读者没法判断
- <strong>数字前后打架</strong>：① 第 2 节 / Figure 1 说 DeepCoder RLVR 平均 14.41、SkyworkRM 10.78，而 Table 2 同样设置是 37.01、29.33，口径没解释；② Table 10 里 CodeScaler-8B 的 BoN 平均 44.15、SkyworkRM 41.17，Table 9 / Figure 3 算出来是 42.88 和 40.44；③ 仓库 README 至今写的是「五个基准、+11.72、比 RLVR 高 1.82」，v3 摘要改成「四个基准、+1.55」，少掉的那个基准没交代
- <strong>全部单次运行</strong>：几组差距只有 0.6～1.7 分，没有种子、没有方差，MBPP 还有两格是负的；「consistently outperforms」的说法偏满
- <strong>reward hacking 的证据偏弱</strong>：附录 G 只看了 LiveCodeBench pass@1 和 RM 分一起涨；但附录 I 自己发现 RM 偏好长代码，却没报告 RL 过程中回答长度怎么变，也没试长度惩罚
- <strong>缺了一个最该有的对照</strong>：单测 RLVR 用 0/1，CodeScaler 用连续分，提升里有多少来自「奖励更密」？用单测通过率（pass ratio）当 RLVR 的连续奖励这个最直接的对照没做（第 5.4 节的 pass ratio 只用在 RM 的标注上）
- <strong>测试时并没有全面追平 CURE</strong>：平均 42.88 vs 43.21，LiveCodeBench 低 2.34；10 倍提速是真的，但 Table 4 里 CURE 的大头是生成单测（979.3 秒），执行只占 516.7 秒，而且测速只在 CodeForces 一个基准上做

## 六、前文对照

| 对照 | 它们怎么做 | 和 CodeScaler 的区别 |
|-|-|-|
| SERA（12-07 已读，代码 agent SFT 数据） | 不要单测：老师改一遍、照 PR 再复现一遍，两次补丁行重合度当软验证，主模型甚至不验证 | 两篇都在绕开单测，但位置不同：SERA 绕开的是 SFT 数据的验证，CodeScaler 绕开的是 RL 的奖励。SERA 的行重合度如果换成 RM 打分，就是 agent 版的 CodeScaler |
| CURE（论文的测试时基线） | 同一个模型既写代码又写单测，互相对练；测试时生成单测选答案 | CodeScaler 用一次 RM 前向替代「写单测 + 跑单测」，BoN 平均 42.88 vs 43.21，速度约快 10 倍 |
| AceCoder / AceCodeRM（论文的 RM 基线） | 合成单测，按通过率阈值（0.8）构造偏好对训代码 RM | CodeScaler 改成 on-policy RL 轨迹 + 严格全过才算正样本 + 错配负样本，RL 里 8B 上 33.19 → 38.56 |
| RLVE（10-28 已读） | 让可验证环境按模型水平自动调难度，坚持用可验证奖励 | RLVE 的思路是把可验证的环境造得更多更好，CodeScaler 的思路是不要可验证；两者对「奖励从哪来」给了相反的答案 |
| ArenaRL（11-11 已读） | 开放式 agent 任务里 LLM 评委逐条打分会塌缩，改成组内两两对战排名 | 同一个问题的两种解法：ArenaRL 换掉打分方式，CodeScaler 训一个专用 RM 并加两个补丁。CodeScaler 里 SkyworkRM 在 44K 上训崩、回答长度爆炸，正是 ArenaRL 担心的那种塌缩 |

## 七、启发与待跟进

- <strong>最值得拿走的</strong>：一套能单机 8 卡跑的「RM 当代码 RL 奖励」基线（verl 脚本 + 现成 RM 权重），以及两个很便宜的稳定技巧：只认单个合法代码块、softplus 保底。任何把学习到的奖励接进 RL 的场景都能直接搬
- <strong>能往下做的</strong>：① 混合奖励：有单测的题用单测、没单测的用 RM，或者把 RM 分当单测 0/1 之外的稠密补充，看能不能同时拿到准和密；② 针对附录 I 的长度偏置，做长度归一化或去偏的 RM，看 RL 后回答长度和分数怎么变；③ 补上 pass ratio 当 RLVR 奖励的对照，拆开「奖励更密」和「RM 更会判」各占多少；④ 把 RM 搬到 SWE / 代码 agent 场景，给 SERA 这类没单测的轨迹打分做 RL
- <strong>想复现</strong>：先按论文附录 C 把 train.sh 的 KL 改回 0.005 跑一组、再按仓库原样跑一组，确认主表来自哪套；RM 训练要自己按附录 B 写（250 步 RLVR 轨迹、去掉前 100 步、30% 错配负样本、3 epoch、lr 1e-6）
- <strong>待查</strong>：OpenReview 上审稿人有没有问「RM 用的是同一批题的单测」和 KL 配置；README 里的第五个基准是哪个、为什么拿掉

## 八、结论

CodeScaler 的做法很直接：用一次单测 RLVR 的轨迹训一个代码 RM，再给它加上「只认合法代码块 + softplus 保底」两个补丁，就能替代单测当 RL 奖励，在 8B / 14B、三份数据上平均分都比单测 RLVR 高 0.6～4.2 分；同一个 RM 做 Best-of-8 和生成单测的 CURE 打平（42.88 vs 43.21），快约 10 倍。仓库给了单机 8 卡的 verl 脚本和 RM 权重，是做代码 RL 奖励设计的顺手起点。

需要打折看的地方：单测成本只是前置到了 RM 训练里；DeepCoder 上的优势有「自己考自己」的成分；「+14.64」对的是底座，扩数据本身只多 1 分；代码里的 KL 配置和论文对不上；多处数字前后不一致，全是单次运行；RM 偏好长代码的问题自己发现了但没处理。

> 💡 <strong>今日一句</strong>：CodeScaler 说明代码 RM 只要用干净的 RL 轨迹训、再堵住格式漏洞，就能顶替单测做 RL 奖励；但它的 RM 本身就是单测喂出来的，「不要单测」更准确的说法是「单测只要用一次」。
