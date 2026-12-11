---
title: '1211 Critique-Coder：代码 RL 里把两成题换成「判这份代码对不对」，Qwen3-4B LiveCodeBench 比纯 RL 高 2.4'
description: '标准代码 RL 只奖励「写出能过测试的代码」，从不让模型练「看一份别人的代码、判断它对不对」。Critique-Coder 提出 CRL（Critique RL…'
pubDate: '2026-12-11'
---

> 2026-12-11 · 每日读论文 #100 · 本周领域 <strong>Code（代码 LLM）</strong>（本周第 5 篇）· <strong>代码 RL 里把两成题换成「判这份代码对不对」</strong> · University of Waterloo TIGER-Lab（Wenhu Chen）+ Vector Institute · ICLR 2026 Poster

## TL;DR

<strong>一句话：标准代码 RL 只奖励「写出能过测试的代码」，从不让模型练「看一份别人的代码、判断它对不对」。Critique-Coder 提出 CRL（Critique RL）：给模型一道题 + 一份候选解，让它写一段分析，最后输出 \\conclusion{T} 或 \\conclusion{F}，和真实标签一致就给 1 分。把 rStar-Coder 训练集里 20% 的题换成这种判卷题、其余 80% 照常做代码 RL，混在同一个 GRPO 里训。Qwen3-4B 在 LiveCodeBench v5 上 54.2 → 59.0（纯 RL 56.6），Qwen3-8B 57.5 → 60.8（纯 RL 59.6），五项平均分比纯 RL 高 1.5 / 1.7。</strong>

- <strong>做了什么</strong>：rStar-Coder 种子题 29,365 道，砍掉过长测试、每题最多留 30 个测试，剩 23,069 道；用 Qwen3-Coder-30B-A3B-Instruct 给题写候选解，跑测试，通过率超过 80% 标 True，否则标 False，变成判卷题；随机 20% 题当判卷题，80% 当普通写代码题
- <strong>结论 1（比纯 RL 好）</strong>：同数据、同超参，4B 平均 45.7 → 47.2，8B 49.8 → 51.5；最大单项是 4B 的 LiveCodeBench +2.4、8B 的 BigCodeBench-Hard +2.7
- <strong>结论 2（比例要小）</strong>：判卷题占 0% / 20% / 50% / 100% 时，4B 平均 45.7 / 47.2 / 46.2 / 44.5；全换成判卷题比不训还差（基线 44.8）
- <strong>结论 3（迁移到逻辑题）</strong>：BBEH 4 个子任务平均 46.7（基线）→ 48.8（纯 RL）→ 52.8（Critique-Coder）
- <strong>结论 4（判卷能力用不上）</strong>：让 4B 自己写 10 份解、每份自评 64 次再挑，LiveCodeBench 没有提升，作者在 3.7 节自己承认
- <strong>仓库</strong>：TIGER-AI-Lab/Critique-Coder，13 star，MIT；基于 verl-tool 的 GRPO 训练脚本（Qwen3-4B，16K 和 32K 两段）+ 训练数据（HF TIGER-Lab/rStar-Critique-Data）+ 4B / 8B 权重齐；<strong>造判卷题的脚本没放</strong>（提交记录里删了 data\_preprocess 目录）、纯 RL 对照的数据和配置没放、8B 脚本和评测脚本没放
- <strong>主要问题</strong>：① 判卷题里带着另一个模型（Qwen3-Coder-30B）写的解，增益可能来自「多看了别人的代码」，没有「同样的解拿来 SFT」或「随机标签」的对照；② 论文从头到尾没报模型判卷准不准，唯一一次检验判卷能力（3.7 节）结果是没用；③ 用 LiveCodeBench v5 挑检查点，又拿它当头条测试，且全是单次运行；④ 几处说法比表格夸张：「所有基准都超过纯 RL」（4B BigCodeBench-Hard 打平 23.0）、「4B 全面超过 DeepCoder-14B」（LiveCodeBench 59.0 &lt; 60.6）

## 文献信息

| 字段 | 内容 |
|-|-|
| 标题 | Critique-Coder: Enhancing Coder Models by Critique Reinforcement Learning |
| 方法名 | CRL（Critique Reinforcement Learning，判卷式强化学习）；训出来的模型叫 Critique-Coder |
| 作者 | PDF 首页 4 人：Chi Ruan、Dongfu Jiang、Yubo Wang、Wenhu Chen；机构 University of Waterloo（4 人）、Vector Institute（后 3 人），一作邮箱是 uottawa.ca。ICLR 会议注册同样 4 人同名同序；<strong>差异</strong>：Chi Ruan 注册信息没有机构，其余 3 人注册只写 University of Waterloo、没写 Vector Institute。照实记录 |
| 录用 | ICLR 2026 <strong>Poster</strong>。一手证据：ICLR 2026 官方 json id 10006945，decision「Accept (Poster)」，eventtype「Poster」，paper\_url「https://openreview.net/forum?id=tsuxIeLUsz」，sourceurl「https://openreview.net/group?id=ICLR.cc/2026/Conference」（主会）。阳性对照：同一 json 中 UTRL（arXiv Comments「Accepted to ICLR 2026」）id 10009099「Accept (Poster)」、Breaking the SFT Plateau（arXiv Comments「Accepted to ICLR 2026」）id 10011864「Accept (Poster)」。arXiv abs 页：无 Comments、无 Journal-ref；PDF 页眉「Published as a conference paper at ICLR 2026」 |
| arXiv | 2509.22824（v1 2025-09-26，v2 2026-03-12） |
| OpenReview | forum tsuxIeLUsz |
| 代码 | github.com/TIGER-AI-Lab/Critique-Coder：13 star、0 fork、MIT，创建 2025-09-26，最后 push 2026-04-11，0 个 open issue。<strong>有</strong>：内嵌 verl + verl-tool 的 GRPO 训练代码、判卷奖励 crl.py、Qwen3-4B 的 16K / 32K 两段启动脚本；HF 数据 TIGER-Lab/rStar-Critique-Data（train 20,821 条 + test 452 条，其中判卷题 4,244 条、标签 False 2,410 / True 1,834）；HF 权重 TIGER-Lab/Critique-Coder-4B、Critique-Coder-8B。<strong>没有</strong>：造判卷题的脚本（采候选解、跑测试、打标签）、纯 RL 对照的数据与配置、8B 启动脚本、评测脚本（README 只指向 EvalPlus / BigCodeBench / Aider / LiveCodeBench 官方仓库）、训练日志、算力说明 |
| 底座与算力 | Qwen3-4B、Qwen3-8B（thinking 模式）。GRPO，batch 128，每题采 8 条，lr 1e-6，clip 下 0.2 / 上 0.3，1 个 epoch；先 16K 回复长度，奖励稳定后到 32K。论文没写卡数和时长；仓库脚本是单机 8 卡、FSDP + 参数 offload、Ulysses 序列并行 2 |
| 一句话 | 代码 RL 里把两成题换成「判这份代码对不对」，Qwen3-4B LiveCodeBench 比纯 RL 高 2.4 |

## 一、先看例子（大白话：写代码题和判卷题）

同一道 Codeforces 题（比如论文图 3 里那道「You are an experienced Codeforces user…」），在 Critique-Coder 的训练集里可能以两种样子出现：

| 题型 | 模型看到什么 | 模型要输出什么 | 怎么给分 |
|-|-|-|-|
| 普通 RL 题（80%） | 题面 | 一段思考 + 一份 Python 代码 | 跑最多 30 个测试，分数 = 通过比例（0～1） |
| 判卷题 CRL（20%） | 题面 + 一份别人写的解（import bisect / def main …） | 一段分析 + \\conclusion{T} 或 \\conclusion{F} | 和真实标签一致得 1，不一致或没写结论得 0 |

判卷题的「真实标签」是这样来的：拿 Qwen3-Coder-30B-A3B-Instruct 给题写一份解，跑测试，通过率超过 80% 就标 True。所以一份 30 个测试过了 25 个的解，标签是「对」。

类比数学：普通 RL 是「做这道题」；判卷题是「这是某位同学的解答，判一下对不对」。老师都知道判卷能逼着学生把题目条件和边界情况过一遍，这篇的赌注就是：练判卷能反过来让自己写代码时也更仔细。

![论文 Figure 3：判卷题的生成。原始数据集过滤后得到 RL 题集 → 模型推理生成候选解 → 执行测试 → 按通过率打上判断标签，变成 CRL 数据](/images/paper-reading/2026-12-11-critique-coder/2026-12-11-d101-1.webp)

## 二、动机

- <strong>RLVR 只练「写」不练「评」</strong>：标准代码 RL 只看最终代码过没过测试，作者认为这很难激发模型对已有解的反思和批评
- <strong>已有的「学批评」方法要靠老师</strong>：CFT（Critique Fine-Tuning）、CGD 让模型模仿老师写的批评过程，需要强模型产出批评文本
- <strong>CRL 的想法</strong>：不给批评文本，只给对错标签，让模型自己探索怎么判；奖励可验证（标签对得上就行），能直接塞进 GRPO
- <strong>为什么混着训</strong>：只练判卷会让模型偏向「评价」而不是「写完整答案」，所以只换 20%

![论文 Figure 2：左边是数据准备（rStarCoder 种子 → 过滤慢测试）；中间上半是标准 RL（题 → 解 → 测试 → 奖励），下半是 CRL（题 + 解 → 判断 → 判得对不对 → 奖励），两路奖励一起进 GRPO；右边是示意的四个对比维度（准确率、代码注释、思考长度、函数数）](/images/paper-reading/2026-12-11-critique-coder/2026-12-11-d101-2.webp)

## 三、方法

<strong>1. 数据过滤</strong>：rStar-Coder 种子集原来平均每题 87 个测试、测试输入平均 96,208 字符，RL 时跑测试太慢。作者扔掉长于 200 token 的测试、每题随机留 30 个，剩 23,069 道题，平均 24 个测试、输入平均 40 字符。Qwen3-4B（thinking）在这批题上 Pass@1 43.72%、Pass@4 52.98%，难度适中。

<strong>2. 造判卷题</strong>：用 Qwen3-Coder-30B-A3B-Instruct（非推理模型，在这批题上 Pass@1 只有 32.20%，比 Qwen3-4B 还弱）给每题写解，丢掉空代码，跑测试，通过率 &gt; 80% 标 True，否则 False。作者特意强调这个模型比学生弱，所以「不算蒸馏」。阈值定 80% 而不是 100%，理由是有些测试会超时，把对的解误判成错。

<strong>3. 奖励</strong>：

- 判卷题：从 \\conclusion{} 里抽 T / F，和标签一致得 1，否则（包括没写）得 0；论文说 16K 阶段把这个奖励乘 0.8，以免压过写代码题
- 写代码题：奖励 = 通过的测试数 / 测试总数，连续值 0～1

<strong>4. 训练</strong>：两种题按题目随机混在同一个 batch 里，各自在组内（8 条）算 GRPO 优势，用同一个目标更新。超参：batch 128、lr 1e-6、clip 0.2 / 0.3、1 个 epoch；先 16K 再 32K（照 DeepCoder 的做法）。用 LiveCodeBench v5 挑最好的检查点。

<strong>说白了</strong>：整个方法就是「数据配方」——把 20% 的写代码题替换成判卷题，奖励函数按题型分开算，GRPO 本身一个字没改。

<strong>仓库对照</strong>（我对着代码查的）：

- crl.py 按 extra\_info 里有没有 correctness 字段区分题型；判卷题奖励就是 1.0 / 0.0，<strong>代码里没找到论文说的 ×0.8</strong>
- 写代码题走 prime\_code 的连续通过率（binary=False），和论文一致
- 脚本开了 filter\_groups（组内奖励全相同就丢掉、再采，类似 DAPO 动态采样），论文没提；kl\_loss\_coef=0，论文公式里有 KL 项但没给系数
- 放出的 train.parquet 是 20,821 条，加 test 452 条也只有 21,273 条，和论文「过滤后 23,069 道」对不上；判卷题 4,244 条，占 20.4%，比例和论文一致
- 16K 脚本里有一行说明文字没加注释符（temp file for action tokens…），bash 会报命令找不到但不会中断；32K 脚本要手填 16K 检查点路径

## 四、实验

<strong>主结果（论文 Table 3，thinking 模式，温度 0.6、top-p 0.95、最长 32K）</strong>：

![论文 Table 3：Critique-Coder 与基线、纯 RL 模型对比。EvalPlus 为 HumanEval / MBPP 及其 plus 版的平均；BigCodeBench-Instruct 分 Full / Hard；LiveCodeBench 为 v5（2024.10–2025.02）](/images/paper-reading/2026-12-11-critique-coder/2026-12-11-d101-3.webp)

| 模型 | EvalPlus | BCB Full | BCB Hard | Aider | LCB v5 | 平均 |
|-|-|-|-|-|-|-|
| Qwen3-4B 基线 | 85.2 | 42.0 | 20.9 | 21.8 | 54.2 | 44.8 |
| Qwen3-4B 纯 RL | 84.9 | 40.6 | 23.0 | 23.6 | 56.6 | 45.7 |
| <strong>Critique-Coder-4B</strong> | <strong>86.5</strong> | <strong>43.1</strong> | 23.0（打平） | <strong>24.4</strong> | <strong>59.0</strong> | <strong>47.2</strong> |
| Qwen3-8B 基线 | 85.8 | 44.6 | 23.6 | 28.4 | 57.5 | 48.0 |
| Qwen3-8B 纯 RL | 86.2 | 44.5 | 24.3 | 34.5 | 59.6 | 49.8 |
| <strong>Critique-Coder-8B</strong> | <strong>87.7</strong> | <strong>46.6</strong> | <strong>27.0</strong> | <strong>35.6</strong> | <strong>60.8</strong> | <strong>51.5</strong> |
| DeepCoder-14B（参照） | 85.3 | 38.2 | 18.2 | 18.4 | 60.6 | 44.1 |
| GPT-o1（参照） | 88.6 | 50.4 | 28.4 | 61.7 | 59.5 | 57.7 |

真正该看的是「纯 RL → Critique-Coder」这一列差：4B 是 +1.6 / +2.5 / 0 / +0.8 / +2.4，8B 是 +1.5 / +2.1 / +2.7 / +1.1 / +1.2。全都是 1～3 分的量级，而且没有误差棒。

<strong>关键消融（Table 5，Qwen3-4B，换掉多少比例）</strong>：

| 判卷题比例 | EvalPlus | BCB Full | BCB Hard | Aider | LCB v5 | 平均 |
|-|-|-|-|-|-|-|
| 0%（纯 RL） | 84.9 | 40.6 | 23.0 | 23.6 | 56.6 | 45.7 |
| <strong>20%（本文）</strong> | 86.5 | 43.1 | 23.0 | 24.4 | 59.0 | <strong>47.2</strong> |
| 50% | 86.5 | 42.4 | 22.3 | 24.0 | 56.0 | 46.2 |
| 100%（只判卷） | 85.2 | 41.6 | 17.6 | 21.3 | 56.6 | 44.5 |

有意思的是 100% 判卷题时 LiveCodeBench 还是 56.6，和纯 RL 一样，说明「只练判卷、一行代码不写」也能把 LiveCodeBench 从 54.2 拉到 56.6；但 BigCodeBench-Hard 掉到 17.6，比不训还低 3.3。50% 时 LiveCodeBench 反而 56.0，比 20% 低 3 分——曲线这么不平滑，单次运行的噪声可能不小。

<strong>其他实验</strong>：

- <strong>BBEH 逻辑题（Table 4，4B）</strong>：Time Arithmetic 40.5 / 45.0 / 48.5，DisambiguationQA 43.3 / 43.3 / 47.5，Zebra Puzzles 36.5 / 40.5 / 44.0，BoardgameQA 66.5 / 66.5 / 71.0（基线 / 纯 RL / 本文），平均 46.7 / 48.8 / 52.8
- <strong>输出分析（Figure 4）</strong>：LiveCodeBench 上平均思考长度 11,251.7（纯 RL）vs 11,881.8 token（多约 5.6%）；代码注释数约 290 vs 360，函数数约 150 vs 175，import 数基本一样
- <strong>串行加预算（Figure 5，4B）</strong>：budget forcing 每次逼模型再想一轮，LiveCodeBench 59.0 → 第 4 轮 62.0，之后不再涨；每题平均 token 从约 13K 到约 14.5K
- <strong>并行自评挑答案（3.7 节）</strong>：4B 每题写 10 份、每份自评 64 次，按 True 票数挑，<strong>没有提升</strong>

![论文 Figure 4（左）：LiveCodeBench v5 上纯 RL 与 CRL 的平均思考长度与代码质量统计（import / 函数 / 注释数）；Figure 5（右）：Critique-Coder-4B 串行测试时扩展，起点约 0.590，迭代 1–6 后约 0.620](/images/paper-reading/2026-12-11-critique-coder/2026-12-11-d101-4.webp)

## 五、Limitations

<strong>论文自述</strong>：3.7 节「Limitations in Self-Critique」——训练后模型仍然不能在只看最终答案时可靠地自评，并行自评挑答案无提升；作者解释为增益来自「训练中内化了批评式判断」，而不是事后自评。

<strong>我读出来的问题</strong>：

- <strong>缺最关键的对照</strong>：判卷题里带着 Qwen3-Coder-30B 写的 4,244 份解，模型等于额外看到了另一个模型的代码。增益到底来自「判断这件事」，还是来自「多看了一批外来代码」？没有「同样的题 + 解拿来做 SFT」「随机打乱标签再做 CRL」这类对照，就分不开
- <strong>判卷能力本身从没被测过</strong>：全文没有一个数字说「训完后判卷准确率从多少到多少」，训练奖励曲线也没给。唯一一次直接用判卷能力（3.7 节）结果是没用。标题叫「用批评能力增强」，但批评能力增强了没有，论文没证据
- <strong>标签有噪声</strong>：通过率 &gt; 80% 就标 True，一份错了 5 个测试的解也算「对」。等于在教模型「差不多就行」，和代码题「全过才算对」的评测口径不一致；没做阈值消融
- <strong>挑检查点和测试用同一个集合</strong>：3.1 节原话「selected the best-performing checkpoint using the LiveCodeBench (v5) as the validation set」，然后 LiveCodeBench v5 又是头条结果（59.0、60.8）。其他四个基准才算干净
- <strong>单次运行、差距小</strong>：和纯 RL 的差多在 1～3 分，没有多种子、没有标准差；50% 比例时 LiveCodeBench 比 20% 低 3 分，提示噪声不小
- <strong>说法比表格夸张</strong>：摘要「consistently outperforms RL-only baselines on all the evaluated benchmarks」，但 4B BigCodeBench-Hard 是 23.0 打平；「4B significantly outperforms DeepCoder-14B across all evaluated benchmarks」，但 LiveCodeBench 59.0 &lt; 60.6；「8B only lags behind GPT-o1 on Aider-Polyglot」，但 EvalPlus 87.7 &lt; 88.6、BCB Full 46.6 &lt; 50.4、BCB Hard 27.0 &lt; 28.4 也都落后
- <strong>「想得更多 = 反思更多」证据薄</strong>：思考长度只多 5.6%，注释多一些，就推出「更深入的思考和反思」；BBEH 只报 4 个子任务，没说挑选标准
- <strong>论文和代码不一致</strong>：论文 16K 阶段判卷奖励 ×0.8，代码里没找到；脚本开了论文没提的动态采样（filter\_groups）；放出的数据条数（20,821 + 452）和论文 23,069 对不上
- <strong>仓库残缺</strong>：造判卷题的流水线没放（想换数据源、换阈值都得自己写）；纯 RL 对照没放，最关键的对照得自己复现；没有算力说明和训练日志
- <strong>新鲜度</strong>：arXiv 首版是 2025-09，底座是 Qwen3，放到现在已经不算新

## 六、前文对照

| 论文 | 做法 | 和 Critique-Coder 的关系 |
|-|-|-|
| CodeScaler（12-08 已读） | 训一个奖励模型给代码打分，代替单测做 RL | 都在练「判代码好坏」：CodeScaler 把判断能力放进一个独立 RM、拿来给策略打分；Critique-Coder 把判断当成策略自己的一种训练题，不单独用来打分（3.7 节也说明它判得不够准，当不了 RM） |
| ECHO（12-09 已读） | 终端 agent 做 GRPO 时顺便给终端输出加交叉熵 | 同一类思路：主任务 RL 之外塞一个辅助任务。ECHO 是同一条 rollout 上加辅助损失，不加数据；Critique-Coder 是换掉 20% 的题，辅助任务也走 RL 奖励 |
| FrontierSmith（12-10 已读） | 把竞赛题改成开放题，让每条 rollout 都有连续分 | 都在改「题」而不是改算法：FrontierSmith 改题目形式，Critique-Coder 改题型（写 → 判）；两篇都只用标准 GRPO |
| SERA（12-07 已读） | 不靠单测造代码 agent 的 SFT 数据 | SERA 认为「验证不太重要」（软验证就够）；Critique-Coder 反过来把「验证对错」本身当训练目标，两篇对验证的价值看法正好相反 |
| SDFT（11-04 已读） | 同一模型看示范当自己的老师 | 都在让模型扮演第二个角色：SDFT 当老师给 token 级信号，Critique-Coder 当判卷人只拿 0/1 奖励，信号更粗 |

## 七、启发与待跟进

- <strong>最值得拿走的</strong>：「把一部分 RL 题换成判卷题」几乎零成本——只要有带测试的题和随便一个模型生成的解，改 prompt 和奖励函数就能做，不动 GRPO；仓库的 crl.py 很短，换到 math / SWE 都容易
- <strong>能往下做的</strong>：① 补对照：同样 4,244 份外来解做 SFT、标签随机打乱做 CRL，看增益到底来自哪里；② 判卷题用策略自己的 rollout 当候选解（on-policy 判卷），而不是外部模型的解，等于同一组 rollout 既练写又练判；③ 把判卷准确率当训练监控指标，看它和写代码能力是不是同涨；④ 阈值 80% → 100% 的消融，看标签噪声的影响；⑤ 迁到 SWE：给 patch 判「能不能修好这个 issue」，SWE 环境里跑测试比写 patch 便宜
- <strong>想复现</strong>：用 train\_qwen3\_4b\_16k.sh 起 4B，单机 8 卡；先删掉脚本里那行没注释的说明文字；纯 RL 对照要自己从数据里把判卷题还原成写代码题（判卷题 prompt 里带着原题面）；评测时 LiveCodeBench 别用 v5 挑检查点，换一个时间窗口
- <strong>待查</strong>：OpenReview 上审稿人是否提过「外来解对照」和「判卷准确率」；HF 4B / 8B 权重对应 16K 还是 32K 阶段

## 八、结论

Critique-Coder 的做法非常简单：代码 RL 训练集里 20% 的题换成「给你一份解，判它对不对」，判对得 1 分，和普通写代码题混在同一个 GRPO 里训。Qwen3-4B / 8B 上比纯 RL 平均高 1.5 / 1.7 分，LiveCodeBench v5 到 59.0 / 60.8，BBEH 四个逻辑子任务也涨了。仓库给了能跑的 4B 训练脚本、混好的数据和两个权重，是试「辅助判卷任务」最顺手的起点。

需要打折看的地方：缺「外来代码 SFT」和「随机标签」对照，说不清增益来自判断还是来自多看了代码；判卷能力本身从没被测过，唯一一次使用还失败了；LiveCodeBench 同时用来挑检查点和报结果，全部单次运行；摘要和正文有几处比表格夸张；造判卷题的流水线和纯 RL 对照没开源。

> 💡 <strong>今日一句</strong>：让模型练判卷，代码确实写得好了一点；但它到底是学会了挑错，还是只是多看了一批别人的代码，这篇没回答——而它自己的实验显示，训完的模型拿来挑答案并不灵。
