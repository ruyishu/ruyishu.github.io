---
title: '1202 Looped-MoE：循环模型别让同一层把同样的事做两遍：FFN 换成 MoE，第二圈自动换一组专家'
description: '循环模型（同一叠层走两遍）在同样训练算力下一直比普通 transformer 差。作者只改一处：把每层的稠密 FFN 换成 top-2/8 的 MoE。这样同一…'
pubDate: '2026-12-02'
---

> 2026-12-02 · 每日读论文 #92 · 本周领域 <strong>Loop（循环 / 递归深度 LLM）</strong>（本周第 4 篇）· <strong>循环层里换上 MoE：同一层第二圈换一组专家</strong> · USC ISI + Edward J. Hu · NeurIPS 2026 Poster

## TL;DR

<strong>一句话：循环模型（同一叠层走两遍）在同样训练算力下一直比普通 transformer 差。作者只改一处：把每层的稠密 FFN 换成 top-2/8 的 MoE。这样同一个物理层在第一圈和第二圈会挑不同的专家，等于「层是共享的，算的东西不一样」，差距被补了回来；另外循环边界本身就是很好的早退点。</strong>

- <strong>做了什么</strong>：一个受控的 scaling 对比。四种架构 Base（16 层稠密）、Looped（8 层 × 2 圈稠密）、MoE（16 层，8 选 2）、Looped-MoE（8 层 × 2 圈，8 选 2），激活参数和 FLOPs 对齐，μP 调学习率，FineWeb-Edu 从头预训练，4 档算力 5e16～1e18 FLOPs 拟合 isoFLOP 曲线
- <strong>结论 1（scaling）</strong>：同激活参数下 Looped-MoE 的测试 loss 低于 Base，Looped 高于 Base；幂律斜率几乎一样（α：Base 0.076，Looped-MoE 0.077），差别在整条线往下平移。但普通 MoE 比 Looped-MoE 还要好（附录 Figure 10）
- <strong>结论 2（早退）</strong>：训练时完全不管早退，推理时按输出熵在循环边界退出。省 10% FLOPs 时困惑度：Looped 50.2、Looped-MoE 51.0、Base 55.4、MoE 75.7（满深度都在 34.8～36.2）。2 层 × 8 圈的 Looped-MoE 省 10% 时只有 42.0
- <strong>机制</strong>：同一个 token 过同一层两次，25%～53% 的 token 两次选的专家完全不同（第 7 层例外）；循环模型在第一圈结束时约 65% 的 token 已接近最终输出，普通 MoE 同深度只有约 30%
- <strong>仓库</strong>：ml-ryanlee/looped-moe-scaling，MIT，0 star，2026-11-02 才放出。四种架构、单卡训练脚本、所有扫描配置、拟合 / 早退 / 路由 / OLMES 评测脚本齐全；README 没有权重链接
- <strong>主要问题</strong>：① 下游 benchmark 上 Looped-MoE 37.1±0.4 vs Base 36.9±0.4，差距在一个标准差内，而且 Looped（稠密）也是 36.9，「稠密循环有缺陷」在下游根本看不出来；② 规模最大只到 305M 激活参数，HellaSwag 约 26、ARC-C 约 24，接近随机；③ 早退省的是理论 FLOPs，没测真实吞吐；④ 32 层实验里稠密 Looped（39.74）反而高过 Base（38.71），和正文「循环会损害表达力」的说法打架

## 文献信息

| 字段 | 内容 |
|-|-|
| 标题 | Sparse Layers are Critical to Scaling Looped Language Models（下文简称 Looped-MoE，论文里的架构名） |
| 作者（PDF / arXiv） | 4 人：Ryan Lee¹（通讯）、Jacob Biloki²、Edward J. Hu³、Jonathan May¹ |
| 机构（PDF） | 1 USC Information Sciences Institute；2 Netflix；3 Independent Researcher |
| 作者（NeurIPS 注册） | NeurIPS 2026 官方全量 json 里 4 人同名同序。机构：Ryan Lee 写 University of Southern California，Jacob Biloki 写 Apple Inc.，Edward J Hu 写 Mila / Université de Montréal，Jonathan May 写 USC ISI。<strong>人数一致，Biloki 和 Hu 的机构与 PDF 不一致</strong>（PDF 是 Netflix、Independent Researcher），照实记录 |
| 录用 | <strong>NeurIPS 2026 Poster</strong>。一手来源：① NeurIPS 2026 官方 json（neurips.cc/static/virtual/data/neurips-2026-orals-posters.json，9275 条）：id 148156，decision「Accept (poster)」，eventtype「Poster」，OpenReview forum zt77AglOvq。阳性对照：同一份 json 里查到已确认录用的 StraTA（152317）、ActGuide-RL（148912）、Iso-Depth（150418 Accept (spotlight)，与其 arXiv Comments 一致）；② arXiv v3 PDF 页脚「40th Conference on Neural Information Processing Systems (NeurIPS 2026).」；arXiv abs 页没有 Comments 和 Journal-ref 字段 |
| arXiv | 2605.09165，cs.LG，v1 2026-05-09，v2 2026-06-30，v3 2026-11-17；16 页（正文 9 页） |
| 仓库 | <a href="https://github.com/ml-ryanlee/looped-moe-scaling">github.com/ml-ryanlee/looped-moe-scaling</a>，0 star，0 fork，MIT，2026-11-02 建库、当天最后推送，一共 5 次提交 |
| 仓库里有 | looped\_scaling/models.py（四种架构，μP 初始化，MoE 用 torch grouped\_mm）、config.py（由宽度和预算自动推 d\_ff、头数、步数）、optim.py（μP 学习率 + WSD）；scripts/ 下 prepare\_data.py（tokenize FineWeb-Edu 10BT）、train.py、sweep.py、fit\_isoflops.py、early\_exit.py、routing.py、convergence.py、eval\_olmes.py、upload\_hf.py；configs/ 下 μP 迁移、16 层主实验（isoFLOP、6 seed、循环深度）、32 层附录的全部扫描文件；README 有「论文哪张图 ↔ 哪条命令」对照表 |
| 仓库里没有 | README 里没有权重链接。HF 上作者账号有 ml-ryanlee/looped-scaling-base / looped / moe / looped-moe 四个库，存了大量 .ckpt（2026-03～05 上传），但命名和当前代码输出的 final.pt 不同，还有论文里没出现的 2e16 预算，能否直接用当前代码加载未验证。没有多卡 DDP（train.py 是单卡循环）；OLMES 要另装作者 fork，依赖 torch≥2.10 |
| 底座与算力 | 从头预训练，不用现成底座。GPT-2 分词器，上下文 1024，batch 16 × 1024 token；宽度 128～1024，最大 305M 激活 / 711M 存储（MoE）。全文约 2000 H100 GPU 时（isoFLOP 约 1200、μP 验证约 200、早退与循环深度约 300、分析约 100），6 seed 和 32 层实验用 A100 |

## 一、先看例子（大白话：一个 token 在 8 层 × 2 圈里怎么走）

下面是按论文机制画的示意，专家编号是举例，不是论文数据。

| 情形 | 第 3 层，第 1 圈 | 第 3 层，第 2 圈 |
|-|-|-|
| 稠密循环（Looped） | 同一个 FFN | 还是这同一个 FFN，同一套运算再做一遍 |
| 循环 + MoE（Looped-MoE） | 路由器给这个 token 挑专家 2、专家 5 | 这时 token 的隐状态已经变了，路由器改挑专家 1、专家 7 |

- <strong>参数没多</strong>：8 个专家都存在这一层里，两圈共用；每圈只激活 2 个，所以计算量和稠密版一样
- <strong>运算不同了</strong>：稠密循环里「第 3 层」在两圈做的是一模一样的变换；换成 MoE 后，路由器根据当前隐状态挑专家，第二圈自然会选别的组合，同一个物理层在两圈里像两个不同的层
- <strong>早退</strong>：第 1 圈走完（第 8 个有效层），把隐状态直接送进输出头算一次分布。如果熵低于阈值 τ（模型已经很确定，比如「法国的首都是」后面的「巴黎」），这个 token 就不走第 2 圈，省下一半计算；不确定的 token 继续走完
- <strong>为什么循环模型早退更好</strong>：第 1 圈的最后一层就是整个模型最后一层，它本来就被训练成「输出给词表」的那层；普通 16 层模型在第 8 层退出时，第 8 层从没被训练过要直接对接输出头

![论文 Figure 1：左边是 Base（16 层稠密）和 Looped-MoE（8 层 × 2 圈，FFN 换成稀疏专家，循环边界可以早退）；中间是 isoFLOP 拟合线，Looped-MoE 在 Base 下面、Looped 在 Base 上面；右边是早退的困惑度-省算力曲线，圈数越多越平](/images/paper-reading/2026-12-02-looped-moe/2026-12-02-d93-1.webp)

## 二、动机

- <strong>循环模型的卖点</strong>：同一叠层反复用，存储小；每圈结束都是天然的退出点。Universal Transformer、Huginn、Ouro 都是这一路
- <strong>老问题</strong>：在同样训练 FLOPs 下比，循环模型打不过普通 transformer（Kaplan 等早就观察到，作者自己的 Looped 曲线也是全程在 Base 上方）。Ouro 看起来强，是按「存储参数」比，却用了 4 倍的有效深度
- <strong>作者的假设</strong>：瓶颈在稠密 FFN。它对每个 token 做同样的变换，循环之后这种「不变」被放大，第二圈只是在重复第一圈
- <strong>对症下药</strong>：MoE 的路由本身就是输入相关的计算，可能把权重共享损失的表达力找回来。以前 MoEUT 也把 MoE 和循环放一起，但同时改了注意力（SwitchHead）和 LayerNorm，分不清是谁的功劳。本文只换 FFN 这一处，做受控对比

## 三、方法

严格说这不是一个新方法，而是一个 scaling 对比实验。要点如下。

| 部件 | 设置 |
|-|-|
| 骨架 | decoder-only，RoPE，SwiGLU，pre-RMSNorm（无可学习增益）；四种架构只差「FFN 稠密还是 MoE」和「是否循环」 |
| 循环 | L 个独立层重复 R 次，有效深度 L × R；主实验 8 × 2 = 16，对应 16 层的 Base / MoE。循环深度实验加 4 × 4、2 × 8。没有输入注入、没有 prelude / coda，就是整叠层原样再走一遍 |
| MoE | 8 个专家选 2 个（token-choice top-k，选中的两个概率重新归一化）；每个专家宽度 = d\_ff / k，所以激活参数和稠密版相同；辅助 loss：负载均衡 0.01、router z-loss 0.001（照 OLMoE） |
| μP | 基础宽度 128，初始化方差和学习率都按 d\_model / 128 缩放，扩展到 router、专家和 unembedding；去掉原版 μP 的输入 / 输出乘子。循环层不做额外处理。迁移测试（4 层，宽度 128～1024）最优学习率最多差 0.8% loss |
| 算力记账 | C = 6 · N\_active · D。N\_active 把循环层每次调用都算上、MoE 只算激活的 2 个专家、包含词嵌入和输出头。四种架构同宽度时 N\_active 相同，所以同预算同 token 数 |
| 训练 | FineWeb-Edu 10BT，GPT-2 分词器（词表 50257）；AdamW（0.9, 0.999, 1e-8），独立权重衰减 1e-4；WSD：前 10% 预热、最后 10% 用 sqrt 衰减到峰值 5%；峰值学习率 0.01（32 层实验 0.005）；梯度裁剪 1.0 |
| isoFLOP | 预算 5e16、2e17、5e17、1e18 FLOPs，每档扫 5～9 个宽度，对 loss 拟合二次曲线取最低点作为计算最优点，再拟合 L ∝ N^−α |
| 早退（免训练） | 每个候选退出点把隐状态过最终 norm + 输出头，熵低于 τ 就退出，跳过的深度算作省下的 FLOPs。循环模型只能在循环边界退；普通模型任意层都能退。扫 τ 画困惑度-省算力曲线。附录还有「top-1 与 top-2 概率差」判据 |

1e18 预算下的计算最优宽度：Base d896、Looped d896、MoE d832、Looped-MoE d704。存储参数分别是 246M、168M、486M、216M。

## 四、实验

### 4.1 isoFLOP scaling

- <strong>主图</strong>：同激活参数下，Looped-MoE 整条线在 Base 下方，Looped 在 Base 上方
- <strong>斜率</strong>：Base α = 0.076，Looped-MoE α = 0.077，和 Kaplan 的 0.076 一致。也就是说，差别是平移，不是斜率；「scales better」更准确的说法是「同算力下 loss 低一截」
- <strong>四条线的完整排序</strong>（附录 Figure 10）：MoE &lt; Looped-MoE &lt; Base &lt; Looped（loss 越低越好）。普通 MoE 才是最好的，Looped-MoE 赢的是存储参数（216M vs MoE 486M）

![论文附录 Figure 10：四种架构的 isoFLOP 拟合线放在一起。斜率几乎相同，只是上下平移；普通 MoE（绿线）最低，Looped-MoE 第二，Base 第三，稠密 Looped 最差](/images/paper-reading/2026-12-02-looped-moe/2026-12-02-d93-2.webp)

### 4.2 下游 benchmark（1e18 预算的计算最优模型，6 个数据顺序 seed）

| 模型 | 存储参数 | ARC-E | ARC-C | HellaSwag | BoolQ | Core 9 | Core 8（正文用） |
|-|-|-|-|-|-|-|-|
| Looped | 168M | 41.1 | 24.4 | 25.5 | 59.4±4.2 | 39.4±0.5 | 36.9±0.3 |
| Base | 246M | 41.6 | 24.7 | 26.3 | 60.8±2.2 | 39.6±0.4 | 36.9±0.4 |
| Looped-MoE | 216M | 41.4 | 24.4 | 26.1 | 63.4±0.7 | <strong>40.0±0.3</strong> | 37.1±0.4 |
| MoE | 486M | 41.5 | 25.4 | 26.5 | 54.2±10.3 | 39.1±1.4 | <strong>37.2±0.5</strong> |

- <strong>正文说法</strong>：Looped-MoE 平均 37.1 最高，比 Base 36.9 高，存储还更少
- <strong>看 Core 8 那一列</strong>：其实最高的是 MoE（37.2），而且四个模型 36.9～37.2 全在一个标准差内；稠密 Looped 和 Base 同为 36.9。正文去掉 BoolQ 的理由是方差大，这没问题，但去掉之后「Looped-MoE 最高」并不成立
- <strong>看 Core 9 那一列</strong>：Looped-MoE 40.0 确实最高，但领先主要来自 BoolQ（63.4 vs Base 60.8）
- <strong>绝对水平</strong>：HellaSwag 25.5～26.5、ARC-C 24.4～25.4，四选一随机就是 25，这个规模的模型下游分数基本在地板上，拿来区分架构说服力有限

### 4.3 早退

| 模型（熵判据，Table 7） | 满深度 | 省 5% | 省 10% | 省 20% | 省 30% |
|-|-|-|-|-|-|
| Base | 34.8 | 43.1 | 55.4 | 112.6 | 272.6 |
| MoE | 34.8 | 51.9 | 75.7 | 167.5 | 369.2 |
| Looped 8 × 2 | 36.2 | 40.9 | 50.2 | 84.3 | <strong>156.0</strong> |
| Looped-MoE 8 × 2 | 35.9 | 41.1 | 51.0 | 89.7 | 182.6 |
| Looped-MoE 4 × 4 | 35.4 | 38.2 | 44.3 | 71.0 | 160.1 |
| Looped-MoE 2 × 8 | 37.3 | 38.8 | <strong>42.0</strong> | <strong>57.6</strong> | 153.5 |

- <strong>循环确实更耐早退</strong>：同样省 10%，Base 困惑度从 34.8 涨到 55.4，Looped-MoE 2 × 8 只涨到 42.0
- <strong>功劳在循环，不在 MoE</strong>：MoE 是掉得最快的；8 × 2 时稠密 Looped 在每一档都比 Looped-MoE 好（30% 时 156.0 vs 182.6）。作者自己也承认这一点
- <strong>圈数越多越好</strong>：8 × 2 → 4 × 4 → 2 × 8，退出点从 1 个变成 3 个、7 个，大部分省算力档位都更好；代价是 2 × 8 满深度困惑度变差（37.3 vs 35.9）
- <strong>注意尺度</strong>：即使最好的配置，省 20% 时困惑度也从 37.3 涨到 57.6，摘要里的「minimal degradation」说得重了

![论文 Figure 4：左边是熵判据早退的示意，循环模型只在第 1 圈结束处判断，熵低于阈值的 token 直接送输出头；右边是困惑度-省算力曲线，MoE（绿）最陡，Base（蓝）其次，两条循环线最平](/images/paper-reading/2026-12-02-looped-moe/2026-12-02-d93-3.webp)

### 4.4 机制分析（都在 1e18 计算最优模型上，80 万测试 token）

- <strong>路由在两圈之间分叉</strong>（Figure 5）：第 1～6 层和第 8 层，25%～53% 的 token 两圈选的专家完全不重合，只有 4%～14% 完全相同，多数 token 是「一个专家留着、一个换掉」
- <strong>第 7 层是例外</strong>：37% 完全相同、只有 3% 完全不同。作者猜它在循环边界前负责稳定表示，没有验证
- <strong>循环边界收敛更快</strong>（Figure 6）：以「与最终输出分布的归一化 JSD &lt; 0.5」算收敛，第 8 个有效层（第 1 圈结束）时 Looped-MoE 约 65% 的 token 已收敛，MoE 约 30%；从图上看 Base 约 20%、Looped 约 53%
- <strong>循环深度</strong>（Figure 7）：同 1e18 预算、同宽度，Looped-MoE 2 × 8 在多数省算力档位最好，所有 Looped-MoE 配置都好过非循环 MoE（后者有 15 个可选退出层）
- <strong>32 层附录</strong>：Core 9 上 Looped-MoE 16 × 2 39.98、Looped 16 × 2 39.74、MoE 39.43、Base 38.71；专家从 8 个加到 16 个（激活不变），计算最优 loss 16 × 2 从 3.5698 到 3.5664、8 × 4 从 3.5723 到 3.5537

![论文 Figure 5：Looped-MoE（8 层 × 2 圈，8 选 2）每个物理层上，同一 token 两圈所选专家的重合情况。绿色完全相同、蓝色共用一个、橙色完全不同；第 7 层绿色最高，是唯一的例外](/images/paper-reading/2026-12-02-looped-moe/2026-12-02-d93-4.webp)

![论文 Figure 6：左边是每个有效层的输出分布与最终输出的平均 JSD，右边是 JSD 低于 0.5 的 token 比例。两条循环线在第 8 层（循环边界）处突然跳升，Base 是平滑上升](/images/paper-reading/2026-12-02-looped-moe/2026-12-02-d93-5.webp)

## 五、Limitations

### 5.1 论文自述（第 8 节 Limitations 段）

- μP 在深度变化时不迁移，所以主实验固定 16 个有效层只扩宽度；32 层用附录验证
- 算力限制，最大只到 305M 激活 / 711M 存储参数，更大规模靠小规模拟合的 scaling law 外推；打算以后在 1B、7B 上验证
- 早退省的是理论 FLOPs，没有在优化过的推理引擎上测端到端吞吐

### 5.2 我读出来的问题

- <strong>下游结论在误差内</strong>：Core 8 上四个模型 36.9～37.2，标准差 0.3～0.5，Looped-MoE（37.1）甚至不是最高（MoE 37.2）。「Looped-MoE achieves the highest average score」只在去掉 BoolQ 之前的 Core 9 成立，而 BoolQ 是作者自己说方差太大才去掉的指标
- <strong>「稠密循环有缺陷」在下游看不到</strong>：16 层时 Looped 和 Base 的 Core 8 都是 36.9；32 层时稠密 Looped（39.74）还高过 Base（38.71），而且 32 层表没有标准差，看起来是单 seed。和正文「looping strictly reduces expressivity」打架
- <strong>「scales better」的措辞</strong>：斜率 0.077 vs 0.076，基本一样，差别是平移。平移能不能保持到 1B 以上，论文没有数据，只有外推
- <strong>对比对象挑得有利</strong>：标题和摘要强调 Looped-MoE 打败 Base，但同 FLOPs 下普通 MoE 比 Looped-MoE 更好。Looped-MoE 真正的优势只有存储（216M vs 486M），没有和「同存储量的普通 MoE」比
- <strong>早退对比不公平</strong>：Base 的中间层从没被训练过对接输出头，Looped 的退出点正好是最后一层。作者把这说成「架构本身的优势」，但没比 LayerSkip 这类给普通模型加早退训练的做法，循环模型的早退优势可能大部分会被一点点额外训练抹平
- <strong>早退的功劳不是 MoE 的</strong>：8 × 2 时稠密 Looped 早退全面好过 Looped-MoE，所以标题里的「sparse layers are critical」只对应 scaling 那一半结论
- <strong>机制只有相关性</strong>：路由分叉、JSD 收敛都是观测，没有因果消融，比如强制第二圈沿用第一圈的专家，看 loss 是否退回 Looped 的水平。第 7 层的解释是猜测
- <strong>规模太小</strong>：最大 305M 激活，1e18 FLOPs 大约是几亿 token 的训练量，下游分数接近随机；循环模型真正被关注的推理能力（数学、多步推理）完全没测
- <strong>仓库</strong>：代码完整但非常新（0 star，2026-11-02 才放）；README 不给权重，HF 上那批 .ckpt 和当前代码格式不一致；单卡训练没有 DDP，跑完整 isoFLOP 网格要约 1200 GPU 时

## 六、前文对照

| 前文 | 它做了什么 | 和 Looped-MoE 的关系 |
|-|-|-|
| 11-30 MoR（#90） | 中间层做成循环块，每圈线性路由器挑哪些 token 继续，从头预训练；360M 同 FLOPs 胜 Vanilla，1.7B 输 | 都是「循环 + 路由」。MoR 路由的是 token 走不走下一圈（深度维），Looped-MoE 路由的是每圈用哪几个专家（宽度维），两者正交、可以叠加。两篇都在 1B 以下好看、规模上去存疑 |
| 11-30 TaH（#89） | 在 Qwen3-1.7B 上只让难 token 多走一圈，第二圈挂 LoRA 专门做修正 | TaH 第二圈挂 LoRA，本质上也是让同一层两圈「算的不一样」。Looped-MoE 用 MoE 路由实现这件事，不用额外参数，但是从头预训练；TaH 是改造现成模型 |
| 12-01 PoLar（#91） | 冻结 LLM，小网络为每道题预测哪几段层跳过 / 重复 | PoLar 说明现成模型里重复某几层有时有用；Looped-MoE 说明从头训循环模型时，稠密 FFN 让重复几乎没有新东西可算。两篇都在问「同一层再走一遍到底多算了什么」 |
| 论文内对照：MoEUT、Ouro、Parcae | MoEUT 循环 + σ-MoE + SwitchHead + 改 LayerNorm；Ouro 1.4B / 2.6B 稠密循环；Parcae 用谱范数稳定循环训练 | 本文的价值是把 MoEUT 里「MoE 这一项」单独拎出来做受控对比；对 Ouro 的批评（按存储参数比、用了 4 倍有效深度）是对的，值得记住 |

## 七、启发与待跟进

- <strong>最值得带走的</strong>：循环模型里，同一层两圈「算一样的东西」是浪费；任何让每圈运算依赖于当前状态的机制（MoE 路由、按圈的 LoRA、按圈的调制）都可能补回表达力。以及：循环边界正好是最后一层，免训练早退就比普通模型好
- <strong>想复现</strong>：拉 ml-ryanlee/looped-moe-scaling，uv sync --extra data --extra hf --extra wandb；prepare\_data.py 先 tokenize FineWeb-Edu 10BT（约 20 GB）；单个模型 uv run python scripts/train.py --config configs/16L/looped\_moe.yaml --d\_model 704 --budget 1e18；早退 scripts/early\_exit.py，路由 scripts/routing.py
- <strong>能往下做的</strong>：① 补因果消融：强制第二圈复用第一圈的专家、或给路由器加圈号嵌入，看 loss 变化；② 和「同存储量的普通 MoE」以及 LayerSkip 式训练早退比；③ 扩到 1B 以上，并加数学 / 多步推理评测，看平移是否保持；④ 和 MoR 的深度路由叠加（每圈既选专家又选 token）；⑤ 用 vLLM / SGLang 测真实吞吐，MoE 的分发开销可能吃掉早退的收益
- <strong>待查</strong>：HF 上那批 .ckpt 能否用当前代码加载；32 层表是不是单 seed；Looped-MoE 2 × 8 的 scaling 曲线（论文留给以后）

## 八、结论

这篇做的是一个干净的受控实验：激活参数和 FLOPs 对齐，只把循环模型的稠密 FFN 换成 top-2/8 MoE。结论是同算力下 Looped-MoE 的 loss 比普通 transformer 低一截（斜率几乎不变），原因是同一层在两圈里会挑不同的专家；另外循环边界是很好的免训练早退点，2 × 8 的 Looped-MoE 省 10% FLOPs 时困惑度 42.0，Base 是 55.4。代码短小、单卡可训、MIT，适合作为「循环模型该怎么搭」的起点。

需要打折看的地方：下游 benchmark 四个模型差距全在一个标准差内，而且分数接近随机；32 层实验里稠密循环反而赢了 Base，和正文说法打架；同 FLOPs 下普通 MoE 才是最好的；早退的优势来自循环本身而不是 MoE，也没和训练式早退比；规模只到 305M 激活。拿来当 baseline 前，先补一个「第二圈强制复用专家」的消融，再放大到 1B 看平移还在不在。

> 💡 <strong>今日一句</strong>：循环模型别让同一层把同样的事做两遍，换成 MoE，第二圈自然会换一组专家；但在 300M 规模上，这个好处在 loss 上看得到，在 benchmark 上还在误差里。
