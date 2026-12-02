---
title: '1202 Retrofitted Recurrence：不用从头训循环模型：把现成 1B 模型的中后段接成环、圈数从 1 慢慢加，同样的数学数据 GSM8K 多十几分'
description: '不从头训循环模型，而是拿现成的 Llama-3.2-1B / OLMo-2-1B / TinyLlama，砍掉中间几层，把后面一段层改成可以反复走的「循环块」，…'
pubDate: '2026-12-02'
---

> 2026-12-02 · 每日读论文 #93 · 本周领域 <strong>Loop（循环 / 递归深度 LLM）</strong>（本周第 5 篇，当天加读）· <strong>现成 1B 模型改装成循环模型：多转几圈，数学更好</strong> · UMD（Tom Goldstein 组）+ LLNL + ELLIS Tübingen（Jonas Geiping）等 · COLM 2026

## TL;DR

<strong>一句话：不从头训循环模型，而是拿现成的 Llama-3.2-1B / OLMo-2-1B / TinyLlama，砍掉中间几层，把后面一段层改成可以反复走的「循环块」，再用一个「圈数逐步加大」的课程继续训约 50B token 数学数据。结果：同样的数据、同样的训练算力，循环版的 GSM8K / MATH 比「原模型直接续训」更高，而且推理时多转几圈还能再涨一点。</strong>

- <strong>做了什么</strong>：模型手术 + 续训配方。prelude（前几层）→ 循环块（中后段几层，可转 r 圈）→ coda（最后几层）；每圈把 prelude 输出和当前状态拼起来过一个线性 adapter（输入注入）；训练时圈数从泊松-对数正态分布里抽，均值按 1-sqrt 课程从 1 慢慢加到目标值；只对最后 8 圈反传；用 Muon 优化
- <strong>结论 1（初始化）</strong>：从 Llama-3.2-1B 的层初始化，比随机初始化的同结构循环模型 loss 低得多，作者外推至少要约 950B token 两条线才可能相交
- <strong>结论 2（主结果）</strong>：OLMo（4,6,4），训练均值 32 圈、测试 32 圈 GSM8K 51.6，同数据续训的原 OLMo 35.3；Llama（4,6,4）49.4 vs 37.1；TinyLlama（4,8,4）45.0 vs 26.6。MATH 提升小得多（OLMo 29.3 vs 25.1）
- <strong>结论 3（数据课程）</strong>：只喂数学数据会掉通用能力；先用 26B FineWeb-Edu「养伤」、再上 26B 高质量混合数据（两阶段），循环 TinyLlama 的 ARC-C 多 5 个点，通用基准基本追平原模型
- <strong>仓库</strong>：mcleish7/retrofitting-recurrence，73 star，Apache-2.0；模型转换、训练、评测、画图代码全有；HF 放了 18 个模型（三个底座 × 4 档训练圈数的成品 + 未训练的转换版 + 两阶段对照），还有 Llama-3 分词后的 FineWeb-Edu 数据
- <strong>主要问题</strong>：① 推理多转圈的收益到「训练时的平均圈数」就封顶，转得比训练多基本不涨；② 头条数字用测试 32 圈，单 token 计算量约是原模型的 12 倍（我算的），公平比较要看 4 圈左右；③ 只在 1B、base 模型、1-shot 评测上做，没有 SFT / RL / CoT；④ 先被 ICLR 2026 拒，后中 COLM 2026，不在 ICML / NeurIPS / ICLR 之列

## 文献信息

| 字段 | 内容 |
|-|-|
| 标题 | Teaching Pretrained Language Models to Think Deeper with Retrofitted Recurrence（下文简称 Retrofitted Recurrence，论文没有起缩写） |
| 作者（PDF / arXiv v1） | 10 人：Sean McLeish¹（一作，通讯 smcleish@umd.edu）、Ang Li²、John Kirchenbauer¹、Dayal Singh Kalra¹、Brian R. Bartoldson³、Bhavya Kailkhura³、Avi Schwarzschild⁴、Jonas Geiping⁵、Tom Goldstein¹、Micah Goldblum⁶ |
| 机构（PDF） | 1 University of Maryland；2 New York University；3 Lawrence Livermore National Laboratory；4 University of North Carolina；5 ELLIS Institute Tübingen / MPI-IS / Tübingen AI Center；6 Columbia University |
| 作者（OpenReview 注册） | COLM 2026 记录（forum PXVQTHYwgt）10 人同名同序（Sean Michael McLeish 为全名），与 PDF 一致。注：NeurIPS 2025 ER workshop 版里 Goldblum 和 Goldstein 的顺序是反的 |
| 录用 | <strong>COLM 2026</strong>（Conference on Language Modeling）。一手来源：OpenReview API notes/search 返回 forum PXVQTHYwgt，venue「COLM 2026」，venueid「colmweb.org/COLM/2026/Conference」，带 Submission830 的 Camera\_Ready 环节。对照：同一查询里它的 ICLR 2026 投稿 eC85h3y4pG 的 venueid 是「ICLR.cc/2026/Conference/Rejected\_Submission」，venue「Submitted to ICLR 2026」；更早还有 NeurIPS 2025 ER Workshop Spotlight（Oq3Xblt0x1）。arXiv abs 页 Comments 逐字「code: this https URL, models: this https URL」，没有录用信息，也没有 Journal-ref。另查 ICLR / ICML / NeurIPS 2026 官方全量 json，均没有这篇。COLM 官网录用列表页没抓到正文，没能做第二来源 |
| arXiv | 2511.07384，cs.CL，只有 v1（2025-11-10），40 页（正文 10 页）。COLM 终稿和 v1 是否有差别没核对（OpenReview PDF 需要人机验证） |
| 仓库 | <a href="https://github.com/mcleish7/retrofitting-recurrence">github.com/mcleish7/retrofitting-recurrence</a>，73 star，7 fork，Apache-2.0（文件名 LICENCE），2025-11-09 建库，最后推送 2025-11-11 |
| 仓库里有 | convert\_pretrained\_model/（TinyLlama / Llama / OLMo 的转换脚本和循环版建模文件，含逐层对齐校验）、train.py（基于 Huginn 微调脚本，加了 parquet 读取、Muon、圈数课程）、shells/（每张图对应的训练命令）、数据下载 / 打包 / 混合脚本、lm\_eval 评测命令和改过的 gsm8k-cot yaml、多圈验证 loss 脚本、paper\_plots/（论文图的原始数据和画图代码）。HF：<a href="https://huggingface.co/collections/tomg-group-umd/retrofitting-recurrence">tomg-group-umd/retrofitting-recurrence</a>，Recurrent-{Llama-3.2, TinyLlama-3T, OLMo-2-0425}-train-recurrence-{4,8,16,32} 共 12 个成品、3 个未训练转换版、1 个 2-4-2 版、TinyLlama 单 / 两阶段 2 个；另有 Llama-3 分词的 FineWeb-Edu parquet |
| 仓库里没有 / 要注意 | Nemotron 数据因许可不能直接放，要自己申请下载再按脚本处理；转换流程要手动来回替换建模文件，且锁 transformers==4.51.0；save\_n\_mins\_before\_timeout 只适配 LLNL 的 flux 调度；没有 SFT / RL 代码；仓库一年没更新 |
| 底座与算力 | 底座：TinyLlama-1.1B-3T、OLMo-2-0425-1B、Llama-3.2-1B。主实验每个模型续训约 50B token（Nemotron-CC-Math-v1-4plus），上下文 1024，全局 batch 1024；默认 8 节点 × 4 张 AMD MI300A（32 卡），OLMo 那组脚本注释是 16 × 4 卡；初始化对比实验 64 节点、120B token。论文没给总 GPU 时，只给了一个锚点：4 张 MI300A 跑 48 小时约 1e20 FLOPs |

## 一、先看例子（大白话：把 OLMo-2-1B 改成循环模型）

OLMo-2-1B 原本 16 层。作者的 (4,6,4) 改法如下（层号从 0 数，取自论文正文和附录 Table 9）：

| 部分 | 用原模型哪几层 | 干什么 |
|-|-|-|
| prelude | 第 0～3 层 | 只走一次，把输入读进来，输出记作 e |
| 扔掉 | 第 4、5 层 | 直接删除（剩约 900M 参数，原模型的 87.5%） |
| 循环块 | 第 6～11 层 | 可以反复走 r 圈；每圈开头把 e 和上一圈的状态拼起来，过一个新加的线性 adapter（2h→h）；第 0 圈的状态是随机噪声 |
| coda | 第 12～15 层 | 只走一次，接输出头 |

推理时圈数 r 可以随便调，有效深度 = 4 + 6r + 4。下面是训练均值 16 圈的那个 OLMo 循环模型在 GSM8K 上的成绩（附录 Table 4），对照是用同样数据、同样顺序续训的原版 16 层 OLMo：

| 测试圈数 r | 有效层数 | GSM8K | 怎么读 |
|-|-|-|-|
| 1 | 14 | 18.0 | 比原模型还浅，分数很低 |
| 2 | 20 | 36.2 | 深度约为原模型 1.25 倍，追平续训的原模型（35.3） |
| 4 | 32 | 46.6 | 深度 2 倍，已经高出 11 个点 |
| 8 | 56 | 48.4 | 继续小涨 |
| 16 / 32 | 104 / 200 | 48.7 / 48.3 | 到训练均值（16）就不涨了 |
| 原 OLMo 续训 | 16 | 35.3 | 同数据、同 token 数的对照 |

- <strong>直观理解</strong>：一道应用题，原模型 16 层「想」一遍就得出答案；循环版用更少的独立参数，但可以把中间 6 层反复用，相当于每个 token 在隐空间里多算几轮再输出，不用多写一个字
- <strong>注意</strong>：原版 OLMo-2-1B 直接测 GSM8K 只有 3.6（1-shot），所以大部分涨幅来自 50B 数学数据本身；这篇比的是「同样的数据下，改成循环再训」比「不改直接训」多出来的那部分

![论文 Figure 1：左边是原模型的层，前两层做 prelude、中间灰色层删掉、绿色层做循环块、最后两层做 coda；右边是改装后的结构，prelude 输出 e 与当前状态 s_i 拼接后过 adapter，再进循环块，循环若干圈后进 coda](/images/paper-reading/2026-12-02-retrofitted-recurrence/2026-12-02-d94-1.webp)

## 二、动机

- <strong>循环模型的卖点</strong>：推理时多转几圈就能多花算力，不占更多显存、不变长上下文，也不需要专门的推理轨迹数据
- <strong>痛点是训练太贵</strong>：Huginn-3.5B 从头训了 800B token，训练时平均 32 圈，比同参数普通模型慢很多
- <strong>作者的想法</strong>：transformer 各层写回同一个残差流，层与层在同一个表示空间里，所以把现成模型的一段层「接成环」是可行的。现成模型已经吃过万亿级 token，从它出发续训应该比从头训省得多
- <strong>和前人的区别</strong>：Relaxed Recursive Transformers（Bae 等 2024）也改造现成模型，但只转 2～3 圈、要 LoRA 和蒸馏补性能，而且圈数一多性能反而降；Koishekenov 等同期把 OLMo 改成循环，但不做输入注入、不删层、固定圈数，也没按算力报结果

## 三、方法

| 部件 | 设置 |
|-|-|
| 结构 | 沿用 Huginn 的 prelude / 循环块 / coda。p = C(s\_r)，s\_i = R(e, s\_{i−1})，s\_0 \~ N(0, σ²)。循环块开头的线性 adapter 把 \[e, s\_i\] 从 2h 映射到 h。保留原模型的约定：OLMo 有 QK-norm 和 post-norm，Llama 系是 pre-norm；每个 block 两个 norm；GQA；不绑词嵌入和输出头 |
| 选哪些层 | 前几层做 prelude，靠后的层做循环块和 coda，删中间的。TinyLlama (4,8,4) 取 \[0–3\]、\[10–17\]、\[18–21\]，删第 4～9 层，剩约 700M（72.7%）；OLMo / Llama (4,6,4) 删第 4、5 层。附录做了小规模搜索，并对比了按 ShortGPT 打分删层，作者的选法更好 |
| 圈数采样 | 每步从泊松-对数正态分布抽圈数 r，「训练圈数 = k」指这个分布的均值是 k。截断反传：只对最后 8 次经过循环块的计算记梯度 |
| 圈数课程 | 均值从 1 涨到目标值，主实验用 1-sqrt 曲线，在前 75% 的训练步里涨完，之后固定。理由：截断反传下前向占比大，前期少转几圈能省不少时间。Figure 3：同样到 1e20 FLOPs，加了课程的验证 loss 更低 |
| 优化器 | Muon（学习率 0.001），对照 AdamW（5e−5）在循环模型上 loss 会炸成 NaN；权重衰减 1e−4，梯度裁剪 1，WSD 学习率；bf16、Flash Attention、torch.compile |
| 数据 | 主实验约 50B token Nemotron-CC-Math-v1-4plus。数据混合实验：单阶段 = 26B token 的 FineWeb-Edu、Nemotron-Pretraining-SFT-v1-General、Nemotron-Pretraining-SFT-v1-Math 三份等量混合；两阶段 = 先 26B FineWeb-Edu「养伤」，再上这 26B 混合，共 52B（剔除了 R1 类推理模型生成的行） |
| 算力记账 | 普通模型 6ND；循环模型 (6N₁ + 2N₂)D，N₁ 是记梯度的那部分有效参数，N₂ 是只做前向的部分，按平均圈数算 |
| 评测 | lm\_eval；GSM8K 1-shot、flexible extract（prompt 加了「Let's think step by step.」）；MATH 1-shot、Minerva 判分 + Math-Verify；通用基准 0-shot |

## 四、实验

### 4.1 从现成模型初始化 vs 随机初始化

- (2,4,2) 结构、训练均值 32 圈、FineWeb-Edu 约 120B token：Llama-3.2-1B 初始化的 loss 一直低于随机初始化；训练第 1000 步时，Llama 初始化的模型已经能靠多转圈提升 HellaSwag，随机初始化的各档圈数都还在随机水平附近
- 作者在 log-log 空间外推两条 loss 曲线，约 950B token 才相交，并说这多半还是低估

![论文 Figure 2：左边是训练 loss，蓝线是从 Llama-3.2-1B 初始化，橙线是随机初始化；右边是 HellaSwag 准确率随训练步数的变化，颜色越深代表测试圈数越多，蓝色系整体高于橙色系](/images/paper-reading/2026-12-02-retrofitted-recurrence/2026-12-02-d94-2.webp)

### 4.2 同数据续训：循环版 vs 原模型（主结果，测试 32 圈，附录 Table 3～5）

| 模型 | GSM8K | MATH | HellaSwag | ARC-C | MMLU | 独立参数 |
|-|-|-|-|-|-|-|
| OLMo 原版（未续训） | 3.6 | 3.4 | 67.0 | 39.2 | 24.6 | 1.07B（不含嵌入） |
| OLMo 续训（非循环） | 35.3 | 25.1 | 50.7 | 40.8 | 40.0 | 1.07B |
| OLMo (4,6,4) 训练 16 圈 | 48.3 | 29.0 | 49.8 | 39.8 | 39.8 | 0.94B |
| OLMo (4,6,4) 训练 32 圈 | <strong>51.6</strong> | <strong>29.3</strong> | 49.8 | 40.2 | 40.5 | 0.94B |
| Llama 续训（非循环） | 37.1 | 27.4 | 45.8 | 38.2 | 38.7 | 0.97B |
| Llama (4,6,4) 训练 32 圈 | <strong>49.4</strong> | <strong>31.5</strong> | 46.2 | 36.8 | 38.4 | 0.85B |
| TinyLlama 续训（非循环） | 26.6 | 24.0 | 45.3 | 34.9 | 33.4 | 0.97B |
| TinyLlama (4,8,4) 训练 32 圈 | <strong>45.0</strong> | <strong>27.1</strong> | 45.1 | 35.6 | 34.6 | 0.70B |

- <strong>看 GSM8K 那一列</strong>：三个底座都涨了 12～18 个点，训练圈数越多，GSM8K 越高（OLMo 4→8→16→32 圈：40.6 → 44.6 → 48.3 → 51.6）
- <strong>看 MATH 那一列</strong>：只涨 2～4 个点，TinyLlama 训练 16 圈（29.0）反而高过 32 圈（27.1）
- <strong>看 HellaSwag 那一列</strong>：只喂数学数据，OLMo 从 67.0 掉到 50 左右，循环和非循环一起掉，说明这是数据的问题，不是结构的问题
- <strong>按训练算力比</strong>：Figure 5 左图里，同样的 token 数，循环版要多花约 3 倍训练 FLOPs（训练 16 圈的线到约 0.85e21，非循环约 0.3e21）。但在同一个 FLOPs 点上（约 0.3e21）循环版大约 0.37、非循环大约 0.27，所以按训练算力算也是循环版占优（从图上读的近似值）

![论文 Figure 5（TinyLlama，GSM8K）：左边横轴是训练 FLOPs，循环版（橙、蓝）在同 FLOPs 下高过非循环（绿），而且非循环很早就平了；右边横轴是测试圈数，训练 4 圈的模型到 4 圈就平，训练 16 圈的模型到 4～8 圈基本平](/images/paper-reading/2026-12-02-retrofitted-recurrence/2026-12-02-d94-3.webp)

![论文 Figure 7：三个底座在最终检查点上的 GSM8K（蓝）和 MATH（绿），测试 32 圈。从左到右是非循环、训练 4 / 8 / 16 / 32 圈；GSM8K 随训练圈数单调上升，MATH 涨幅小](/images/paper-reading/2026-12-02-retrofitted-recurrence/2026-12-02-d94-4.webp)

### 4.3 数据课程：先养伤再学（Table 1，TinyLlama (4,8,4) 训练 4 圈）

| 模型 | ARC-E | ARC-C | HellaSwag | MMLU | GSM8K | MATH |
|-|-|-|-|-|-|-|
| 循环，单阶段，测试 32 圈 | 52.7 | 32.7 | 58.2 | 39.4 | 52.0 | 14.5 |
| 循环，两阶段，测试 32 圈 | 65.2 | 37.7 | 60.4 | 44.8 | 51.2 | 14.2 |
| 循环，两阶段，测试 4 圈 | 63.8 | 36.9 | 60.0 | 44.3 | 51.7 | 13.6 |
| 非循环，单阶段 | 61.2 | 35.2 | 58.9 | 45.1 | 46.2 | 14.4 |
| 非循环，两阶段 | 62.5 | 36.5 | 60.3 | 44.4 | 45.2 | 12.8 |

- <strong>养伤有用</strong>：单阶段时循环版通用能力输给非循环（ARC-E 52.7 vs 61.2）；两阶段后反超（65.2 vs 62.5），ARC-C 多 5 个点。非循环版两种训法差不多，因为它没被「动手术」，没什么要养的
- <strong>GSM8K 依然领先</strong>：两阶段循环版 51.2 vs 非循环 45.2；MATH 基本打平（14.2 vs 12.8～14.4）
- <strong>和 Huginn 比</strong>：作者说他们 700M 的模型比 3.5B 的 Huginn MMLU 高 12 个点以上、GSM8K 高约 10 个点。但 Huginn 的数字是直接抄 Huginn 论文的，评测设置不同（作者自己也注明了），只能当参考

### 4.4 其他消融（附录）

- <strong>课程</strong>：线性课程和 1-sqrt 课程效果差不多；课程控制「最大反传深度」比控制「平均圈数」按 FLOPs 更省、按步数更差
- <strong>删不删层</strong>：TinyLlama 用 (7,8,7)（不删层，prelude / coda 更厚）相比 (4,8,4) 提升很小，删层是划算的
- <strong>Muon</strong>：循环模型上 AdamW 会出现 loss 尖峰并变成 NaN；非循环模型两种优化器差别不大

![论文 Figure 3：(2,4,2) Llama 初始化模型的验证 loss。左边横轴是训练步数，右边是 FLOPs；绿线不加课程，橙线用 6250 步线性课程；实线 / 虚线 / 点线分别是测试 2 / 4 / 16 圈，加课程的整体更低](/images/paper-reading/2026-12-02-retrofitted-recurrence/2026-12-02-d94-5.webp)

## 五、Limitations

⚠️ 本篇没有独立 Limitations 章节，下面 5.1 来自第 5 节 Discussion。

### 5.1 论文自述

- 循环模型每个参数要花更多 FLOPs，训练更贵；本文只是缓解（初始化、圈数课程、数据课程），没有消除
- 还没解决「测试时转得比训练时更多、去解更难的题」
- 没有自适应停机（难题多转、易题少转）
- 删哪些层是靠搜出来的，可能有更好的方法
- 只做到 1B 参数、50B token，更大规模没验证；主要做数学，其他推理领域没做

### 5.2 我读出来的问题

- <strong>测试时多转圈的收益封顶</strong>：训练 4 圈的 TinyLlama，测试 4 圈 38.0、32 圈 37.9；训练 16 圈的 OLMo，16 圈 48.7、32 圈 48.3；两阶段 TinyLlama 4 圈 51.7、32 圈 51.2。也就是「训练时转几圈，推理就只能用到几圈」。摘要和引言里讲的 test-time scaling，实质是「训练时就多付算力」
- <strong>头条数字的推理成本没摆在正文表里</strong>：OLMo (4,6,4) 测试 32 圈有效深度 200 层，原模型 16 层，单 token 前向计算量大约是 12 倍（我按层数粗算，未计 adapter 和嵌入）。更公平的对比点是测试 4 圈（32 层，约 2 倍），这时训练 16 圈的 OLMo 是 46.6 vs 35.3，仍然领先 11 个点，结论站得住，但幅度比 32 圈小。作者在附录 Figure 22 / 25 用有效参数作横轴画了推理侧对比，正文没有展开
- <strong>没有和「多写几个 token」比</strong>：循环是在隐空间多算，CoT / 多数投票是在 token 维度多算。同样的推理 FLOPs 下，给非循环模型多采几次或做 SFT 让它写更长的推理，会不会更好，论文没比
- <strong>只停在 base 模型</strong>：全部 1-shot 评测，没有 SFT、RL、指令跟随，也没有 AIME 这类更难的题；GSM8K 50% 左右、MATH 30% 左右，离能实际使用的水平还远
- <strong>通用能力的掉分只在 TinyLlama 上修了</strong>：OLMo / Llama 的数学续训让 HellaSwag 掉了 16～18 个点，两阶段养伤只在 TinyLlama 上做；即便两阶段，MMLU 也还是略低于非循环（44.8 vs 45.1，在一个标准误内）
- <strong>MATH 的结论偏弱</strong>：涨幅 2～4 个点，TinyLlama 训练 16 圈高过 32 圈，Table 1 两阶段时 MATH 和非循环打平。真正稳定的增益在 GSM8K
- <strong>和 Huginn 的对比不对等</strong>：Huginn 的数字是从原论文抄的，评测设置不同；参数量差 4 倍以上，训练数据也完全不同
- <strong>没有和其他改造方法做实验对比</strong>：Relaxed Recursive Transformers、Koishekenov 等同期工作只在相关工作里文字比较
- <strong>算力门槛</strong>：完整复现每个模型约 50B token、32～64 张 MI300A；按论文锚点（4 卡 48 小时约 1e20 FLOPs）粗算，一条约 0.85e21 FLOPs 的训练大约要 1600 个 MI300A 卡时（我的推算）。好在成品权重都放了
- <strong>录用</strong>：ICLR 2026 被拒，后中 COLM 2026；arXiv 一直是 v1，COLM 终稿的改动没核对

## 六、前文对照

| 前文 | 它做了什么 | 和本篇的关系 |
|-|-|-|
| 11-30 TaH（#89） | Qwen3-1.7B 上只让难 token 多走一圈，第二圈挂 LoRA | 都是改造现成模型。TaH 每个 token 自己决定转不转，最多 2 圈，不删层；本篇所有 token 统一转 r 圈，可以转 32 圈，但没有自适应。TaH 是 SFT 规模（100K 条），本篇是 50B token 续训 |
| 11-30 MoR（#90） | 从头预训练，中间循环块，按 token 路由圈数 | MoR 1.7B 输给普通模型；本篇说明从现成模型出发能绕开「从头训循环模型很贵」的问题。MoR 的 token 级路由可以叠到本篇的结构上 |
| 12-01 PoLar（#91） | 冻结 LLM，为每道题预测跳过 / 重复哪几层 | PoLar 不训练主干，靠搜索出来的层路径；本篇是把「重复某几层」训成模型的固定能力，并且能转很多圈。PoLar 里重复层有时有用，本篇说明续训之后重复会稳定有用 |
| 12-02 Looped-MoE（#92） | 从头训 305M 循环模型，FFN 换 MoE | 正好补上 Looped-MoE 太小的短板：本篇在 1B 底座上、用 GSM8K / MATH 这种真实推理题证明循环有用，并且有成品权重 |
| 论文内对照：Huginn、Ouro、Relaxed Recursive Transformers | Huginn 3.5B 从头训 800B token；Ouro 1.4B / 2.6B 从头训；Relaxed Recursive 改造现成模型但只转 2～3 圈 | 本篇的结构直接沿用 Huginn（同一作者圈子：Geiping、Goldstein），差别在于从现成模型出发 + 圈数课程 + Muon |

## 七、启发与待跟进

- <strong>最值得带走的</strong>：循环模型不必从头训。删掉中间几层、把后段接成环，再用「圈数从 1 慢慢加」的课程续训，就能用 50B token 量级的数据拿到能用的循环模型；数据上要先养伤再学新东西
- <strong>为什么适合当 baseline</strong>：底座是公开的 1B 模型；转换、训练、评测代码完整，Apache-2.0；HF 上有三个底座 × 4 档训练圈数的成品，可以跳过最贵的续训，直接在成品上做后训练
- <strong>能往下做的</strong>：① 在成品上做 RL（GRPO 时随机抽圈数或按难度给圈数），看能否打破「训练几圈就只能用几圈」；② 加 token 级自适应停机（TaH / MoR 那种），把 32 圈的推理成本降下来；③ 换成 Qwen3-1.7B 这类更强的底座，验证「底座越强转得越好」；④ 加 STARS 那种雅可比谱半径正则，看能不能让测试时转得比训练时多；⑤ 和同推理 FLOPs 的 CoT / 多数投票正面比
- <strong>想复现</strong>：pip install -r requirements.txt；下载 HF 上的 smcleish/Recurrent-OLMo-2-0425-train-recurrence-32 直接评测（shells/eval.sh，GSM8K 用仓库里的 yaml）；要自己续训，按 README 用 convert\_olmo.py 转换（锁 transformers 4.51.0），数据用 utils/download\_ds.py + preprocess\_data\_packing.py，命令在 shells/olmo.sh
- <strong>待查</strong>：COLM 终稿相对 arXiv v1 的改动；附录 Figure 22 / 25 推理 FLOPs 对比的具体数字；HF 上 2026-05 新传的 Llama-3.2-non-recurrent-posttrained 是否对应终稿的新实验

## 八、结论

这篇给了一个实用配方：把现成 1B 模型拆几层、把后段改成可循环的块，用「圈数逐步加大」的课程加 Muon 续训约 50B token 数学数据。同样的数据下，循环版的 GSM8K 比原模型续训高 12～18 个点（OLMo 51.6 vs 35.3），按训练 FLOPs 比也占优；先用 FineWeb-Edu 养伤再学高质量数据，能把通用能力基本保住。代码和 12 个成品权重都放了，是目前能拿到的最像样的「1B 循环模型 + 训练代码」组合之一。

需要打折看的地方：推理时多转圈的收益在训练圈数处封顶；头条数字用 32 圈，推理计算量约是原模型的 12 倍，4 圈时领先幅度更能说明问题；MATH 增益小；只在 base 模型和 1-shot 上做；没有和 CoT 这类 token 维度的扩展比；会议是 COLM（先被 ICLR 拒）。拿来当 baseline，最自然的下一步是直接在成品权重上做 RL 或自适应停机。

> 💡 <strong>今日一句</strong>：循环模型不用从头训：把现成 1B 模型的中后段接成环，圈数从 1 慢慢加，同样的数学数据，GSM8K 能多十几分；但训练时转几圈，推理时也就只能用到几圈。
