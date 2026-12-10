---
title: '1210 FrontierSmith：把有标准答案的竞赛题改造成没有最优解的开放题，拿来做代码 RL'
description: '现在的代码 RL 几乎全是「闭式题」（竞赛题、修 bug），答案非对即错；可现实里很多编程任务是「开放题」（调度、布线、压缩），没有已知最优解，只能比谁更好。开…'
pubDate: '2026-12-10'
---

> 2026-12-10 · 每日读论文 #99 · 本周领域 <strong>Code（代码 LLM）</strong>（本周第 4 篇）· <strong>把有标准答案的竞赛题改成没有最优解的开放题，拿来做代码 RL</strong> · UC Berkeley（Gonzalez / Cheung / Dimakis）+ UCSD + Stanford + Princeton · NeurIPS 2026 Spotlight

## TL;DR

<strong>一句话：现在的代码 RL 几乎全是「闭式题」（竞赛题、修 bug），答案非对即错；可现实里很多编程任务是「开放题」（调度、布线、压缩），没有已知最优解，只能比谁更好。开放题训练数据极少（FrontierCS 约 240 道、ALE-bench 40 道，全靠专家手工出）。FrontierSmith 用 LLM 把现成的竞赛题「改坏」成开放题：改目标、加输出约束或放宽输入，让精确解变得不可行；再用「随便抽两份解法，它们用的不是同一种算法的概率」（idea divergence）筛掉只有一种套路的题；最后让出测试的 agent 和写打分器的 agent 互相挑错。只用 200 道合成题做 100 步 GRPO：Qwen3.5-9B 在 FrontierCS 上 1.80 → 10.62（人工题训练 11.17），ALE-bench 327 → 634；Qwen3.5-27B 在 FrontierCS 上 7.70 → 19.82，超过人工题训练的 13.98。</strong>

- <strong>做了什么</strong>：种子池 = HardTests 的竞赛题；每轮抽 1000 道 → GPT-5.4 改写成开放题候选 → 粗筛（是否有优化目标、多种解法、能打分）→ Sonnet 4.6 每题写 10 份解法，LLM 评委两两判「是不是同一思路」取前 100 → 两个 agent 互相校验地造测试和打分器（只有约 10% 的候选能过）→ 按执行分数向量的差异再排，取前 50；跑 4 轮得 200 道
- <strong>结论 1（追平人工题）</strong>：9B 上 FrontierCS Avg@5 10.62 vs 人工 FrontierCS 题 11.17（后者训练集就是评测集，表里标红），ALE-bench Best@5 782.30 为全表最高；27B 上两项都超过人工题
- <strong>结论 2（开放化本身有用）</strong>：直接拿种子 HardTests 200 题做 0/1 奖励 RL，9B 只有 5.38 / 397.18；随机奖励对照 3.04 / 376.82，和不训差不多
- <strong>结论 3（筛题有用）</strong>：去掉两道筛子、直接给 200 道改写题造环境，FrontierCS 8.57、ALE-bench 564.4，比完整流程低 2.05 和 69
- <strong>结论 4（合成题能拖长 agent）</strong>：Claude SDK（Sonnet 4.6）做 FrontierSmith 题平均 113 轮、630 万 token，和 ALE-bench 一个量级
- <strong>仓库</strong>：FrontierCS/FrontierSmith，88 star，<strong>没有 license</strong>；verl GRPO 训练脚本（含消融和对照）+ 200 道题（题面、1998 组测试、checker）+ 评测脚本 + 9B 权重齐；<strong>出题编排器和生成测试 / 打分器的代码作者明说故意不放</strong>，27B 权重没放
- <strong>主要问题</strong>：① 论文真正的贡献是出题流水线，而它不开源，只能用作者出好的 200 道题；② FrontierCS 是作者团队自己的基准，10 道合成题后来还并进了 FrontierCS 主仓库（306～315 号），以后拿它评测要小心泄漏；③ 全是单次运行，表格每格取「测试集上最好的检查点」；④ 闭式对照用 0/1 奖励、开放题用连续分，「开放题更好」和「连续奖励更好」没拆开；⑤ 图 5 的发散度差距在误差棒里，人工 FrontierCS 题在 agent 实验里也是短程，和摘要「与人工题相似」的说法打架

## 文献信息

| 字段 | 内容 |
|-|-|
| 标题 | FrontierSmith: Synthesizing Open-Ended Coding Problems at Scale |
| 方法名 | FrontierSmith（Frontier 题的「铁匠铺」：把闭式题锻造成开放题） |
| 作者 | PDF 首页 17 人：Runyuan He\*、Qiuyang Mang\*（项目负责）、Shang Zhou、Kaiyuan Liu、Hanchen Li、Huanzhi Mao、Qizheng Zhang、Zerui Li、Bo Peng、Lufeng Cheng、Tianfu Fu、Yichuan Wang、Wenhao Chai、Jingbo Shang、Alex Dimakis、Joseph E. Gonzalez、Alvin Cheung；机构 UC Berkeley、UCSD、UW、Stanford、Princeton、MIT、Bespoke Labs，署名「FrontierCS Team」。NeurIPS 会议注册同样 17 人同名同序；<strong>机构差异</strong>：Tianfu Fu PDF 写 MIT、注册写 Google；Zerui Li PDF 无机构、注册写 Lakeside School；Lufeng Cheng PDF 无机构、注册写 University of Toronto。照实记录 |
| 录用 | NeurIPS 2026 <strong>Spotlight</strong>。一手证据：NeurIPS 官方 json id 151843，decision「Accept (spotlight)」，eventtype「Poster」，session「Sydney Poster Session 2」，主会（sourceurl 为 NeurIPS.cc/2026/Conference）。阳性对照：同一 json 中 ECHO（12-09 已读）154932「Accept (spotlight)」、CodeScaler（12-08 已读）149471「Accept (poster)」、StraTA（11-13 已读）152317「Accept (poster)」。arXiv abs 页只有 v1，无 Comments、无 Journal-ref |
| arXiv | 2605.14445（v1，2026-05-14） |
| OpenReview | forum XWrgnSu8qf |
| 代码 | github.com/FrontierCS/FrontierSmith：88 star，<strong>未声明 license</strong>，创建 2026-05-13，最后 push 2026-10-17。<strong>有</strong>：内嵌 verl 的 GRPO 训练脚本（9B 主实验、无过滤、HardTests、随机奖励、两阶段、27B 等 15 个启动脚本）、200 道合成题（题面 + 1998 组输入/答案 + C++ checker + judge 配置）与训练 parquet、FrontierCS / ALE-Bench 评测脚本、FSDP 转 HF 脚本、9B 权重（HF runyuanhe/qwen35-9b-frontiersmith）。<strong>没有</strong>：出题编排器和 LLM 生成测试 / checker 的代码（README 原话「intentionally withheld」）、27B 权重（issue #1 求放，只放了题）、合成成本。200 道题 2026-09-28 录用后才放，8 道题的 checker 和参考答案 2026-10 才由外部 PR #4 修好 |
| 底座与算力 | Qwen3.5-9B：8×A100 训 1.5 天，最长回复 16K；Qwen3.5-27B：32×H200 训 1.5 天，最长回复 32K。GRPO，lr 1e-6（27B 5e-7），rollout batch 8，组大小 8，100 步，每 10 步评测。出题用 GPT-5.4 Thinking（改写、粗筛、发散度评委）+ Claude Sonnet 4.6（写解法、测试、打分器） |
| 一句话 | 把有标准答案的竞赛题改造成没有最优解的开放题，拿来做代码 RL |

## 一、先看例子（大白话：闭式题怎么变开放题）

论文图 1 的例子：<strong>最小生成树</strong>是经典闭式题，Kruskal 贪心就是最优解，判题只看「总权重是不是 12」，对就满分、错就零分。FrontierSmith 让 LLM 改写出几个候选：

| 候选 | 改法 | 还有标准答案吗 | 结局 |
|-|-|-|-|
| A | 总权重最小，同时边数最少 | 生成树边数恒为 n−1，加了等于没加 | 发散度低，被筛掉 |
| B | 总权重最小，且每个点度数 ≤ D（改输出约束） | 度约束生成树是 NP 难，大规模时没法证明最优 | 不同解法（贪心修补、局部搜索、拉格朗日松弛…）分数各不相同，留下 |
| C | 总权重最小，同时鼓励子树大小均衡（改目标） | 目标变成多目标折中 | 看发散度和打分器能否造出来 |

留下来的题不再判对错，而是打连续分。论文的通用打分公式：先找一个弱基线解 s\*（贪心或随便一个合法解都行），你的解比它好多少就得多少分，最小化问题 V = max(0, (O(s\*) − O(s)) / max(O(s), O(s\*)))。比如基线总权重 20，你做到 15，得分 (20−15)/20 = 0.25；做到 10 得 0.5；比基线还差或程序崩了得 0。

类比数学：闭式题像「求这个方程的根」，答案唯一；开放题像「给这个不等式找一个尽量紧的界」，人人都能交答案，比的是谁更紧。RL 里前者大部分 rollout 拿 0 分，后者每条 rollout 都有个分数可比，GRPO 的组内对比信号天然更丰富。

## 二、动机

- <strong>闭式代码题的数据问题基本解决了</strong>：Codeforces、LeetCode 有几十万道带验证的题，HardTests、CodeContests+、rStar-Coder 会批量造测试，RLVR 直接用
- <strong>开放题是短板</strong>：FrontierCS 上人类专家 95.41 分，Gemini 3.0 Pro 只有 29.37；ALE-bench 上前沿模型仍不如普通人类参赛者。而开放题训练数据只有人工出的几百道，每道都要专家设计目标、写能打连续分的打分器、造测试、确认「不是一种套路就能通吃」
- <strong>已有合成方法都只造闭式题</strong>：AutoCode、SWE-smith、Endless Terminals、GASP 等造的题都是二元判对错；NP-Engine 手写了 10 类 NP 难问题的生成器，但题目种类固定，只能调难度
- <strong>关键观察</strong>：闭式题可以当开放题的种子，只要改动它的形式化定义，把「已知的高效最优解」打掉，同时保留一个能比好坏的分数

![论文 Figure 1：FrontierSmith 流水线。0 种子闭式题（最小生成树）→ 1 改写成开放候选 A/B/C → 2 按样本解法两两判是否同一策略，算发散度、保留前 N → 3 测试 agent 与打分器 agent 交叉校验，按执行分数再排 → 4 输出带连续分的开放题（度数 ≤ 2 的生成树）](/images/paper-reading/2026-12-10-frontiersmith/2026-12-10-d100-1.webp)

## 三、方法

<strong>1. 三种改写（Mutate）</strong>：把一道题写成三元组（目标 O，允许的输入 C\_I，输出约束 C\_O），然后：

- <strong>改目标</strong> O → O′：判定或求精确值换成优化。例：2-SAT 判可满足 → Min-True 2-SAT（可满足且真变量最少）
- <strong>加输出约束</strong> C\_O → C\_O′：例：最小生成树 → 度约束生成树（NP 难）
- <strong>放宽输入</strong> C\_I → C\_I′：例：二分图最大独立集（Kőnig 定理多项式可解）→ 一般图最大独立集（NP 完全）

三种可以同时用。实现就是给 GPT-5.4 题面和改写类型，让它先抽出原三元组再写新题。

<strong>2. 粗筛</strong>：再问一次 LLM 三个问题：有没有「没有已知最优解」的优化目标？是否可能有多种不同策略？能不能设计打分函数给提交排序？任一不满足就扔。论文验证：拿 100 道闭式 HardTests 题测，误放 9 道（假阳性 9%）；拿 100 道 FrontierCS 人工开放题测，误杀 19 道（假阴性 19%）。

<strong>3. Idea divergence（思路发散度）筛子</strong>：定义 d(c) = 从解题模型随机抽两份解法，它们核心算法不同的概率。两种估计：

- <strong>LLM 估计</strong>（造测试前）：Sonnet 4.6 写 n=10 份解法，GPT-5.4 当评委两两判「同一策略 / 不同策略」，d = 判为不同的比例（成批判，省掉 O(n²) 次调用）；每轮保留前 N\_div = 100
- <strong>执行估计</strong>（造测试后）：每份解法在 m 个测试上跑出分数向量 q\_i，d = 两两 ‖q\_i − q\_j‖₂ / √m 的平均；用来重排，取前 N\_final = 50

为什么要这个筛子：如果一道题有一种套路就能通吃，它其实退化成闭式题；而 GRPO 下组内解法思路越不同、分数差越大，梯度信号越强。

![论文 Figure 2：两种发散度估计。左：LLM 评委对 6 份解法两两判断，蓝色格为不同策略、灰色为相同，d 为蓝格比例；右：每份解法在 t1…tm 上的分数向量 q_i，d 为向量两两距离的平均](/images/paper-reading/2026-12-10-frontiersmith/2026-12-10-d100-2.webp)

<strong>4. 造测试和打分器（交叉校验）</strong>：测试 agent 写测试生成程序（稀疏 / 稠密图、均匀 / 偏斜分布），还能看到第 3 步的样本解法，专门造能让某种策略露馅的输入；打分器 agent 把目标翻成 0～1 的评分程序（上面那个公式）。两边互相用对方的产物自检：某个输入让样本解法崩溃或输出无法解析，说明输入有问题，测试 agent 改；分数挤在一个窄带里或和解法真实好坏矛盾，说明打分器有问题，打分器 agent 改。固定轮数内不收敛就扔，<strong>只有约 10% 的候选能拿到一对通过校验的测试和打分器</strong>。

![论文 Figure 3：测试 agent 产出输入 T_c，打分器 agent 产出评分程序 V_c；样本解法在两者上运行，各自用对方的结果检查自己（虚线），迭代到一致](/images/paper-reading/2026-12-10-frontiersmith/2026-12-10-d100-3.webp)

<strong>5. 迭代</strong>：通过的题放回种子池，下一轮从更多样的池子里抽。实验跑 4 轮，每轮抽 B=1000 道种子（初始池为 HardTests），产出 50 道，共 200 道，格式与 FrontierCS 一致、复用其沙箱评测。

<strong>6. 训练</strong>：完全标准的单轮 GRPO（verl），奖励就是打分器给的连续分；没有任何算法改动。

## 四、实验

<strong>设置</strong>：评测 FrontierCS 的 172 道算法题（0～100 分，另 68 道需要云资源的排除）和 ALE-bench-lite（10 道 AtCoder 启发式赛题，按表现折算 Elo 式分数）；每题采 5 次报 Avg@5 / Best@5。对照：不训（Base）、人工 FrontierCS 172 题、ALE-bench 40 题（用公开测试算奖励）、HardTests 200 题（0/1 奖励）、随机奖励（FrontierCS 172 题，奖励取 U\[0,100\]）。

![论文 Table 1：主结果。100 步、每 10 步评一次，每格取最好的检查点；红色格表示训练题与评测基准重叠；27B 只跑了四组](/images/paper-reading/2026-12-10-frontiersmith/2026-12-10-d100-4.webp)

| 训练数据 | 9B FrontierCS Avg@5 | 9B ALE Avg@5 | 27B FrontierCS Avg@5 | 27B ALE Avg@5 | 怎么读 |
|-|-|-|-|-|-|
| Base | 1.80 | 327.22 | 7.70 | 352.52 | 9B Base 的 ALE Best@5 也是 327.22，5 次采样分数完全一样，疑似是地板分 |
| FrontierCS 172（人工） | 11.17 | 558.49 | 13.98 | 543.80 | FrontierCS 列是训练集即评测集 |
| ALE-bench 40 | 10.64 | 657.40 | - | - | ALE 列同样是域内 |
| <strong>FrontierSmith 200</strong> | 10.62 | 633.58 | <strong>19.82</strong> | <strong>661.64</strong> | 9B 跨域两列都接近域内上限；27B 全面最好 |
| HardTests 200（种子，0/1 奖励） | 5.38 | 397.18 | 11.20 | 529.12 | 27B ALE Best@5 922.50 仍很接近 FrontierSmith 的 938.10 |
| 随机奖励 | 3.04 | 376.82 | - | - | 排除「只是见过题型」 |

<strong>关键消融（图 4）</strong>：去掉两道筛子（No Filter）后，FrontierCS 8.57 vs 10.62，ALE-bench 564.4 vs 633.6。但看曲线：FrontierSmith 在 FrontierCS 上第 40 步就到 10.5，之后基本平台；ALE-bench 上第 70 步掉到约 516，反而低于 No Filter 的约 597，正文「consistently outperforms」说得过满。两道筛子是一起去掉的，没有单独去掉发散度筛子的训练实验。

![论文 Figure 4：Qwen3.5-9B 的测试曲线（各 200 题）：红 FrontierSmith、绿 No Filter（两道筛子都去掉）、黄 HardTests；ALE-bench 上第 70 步红线低于绿线](/images/paper-reading/2026-12-10-frontiersmith/2026-12-10-d100-5.webp)

<strong>发散度当分类器（图 5 左）</strong>：四个来源各抽 10 道题、每题 10 份解法。LLM 估计：FrontierCS 0.40、FrontierSmith 0.42、ALE-bench 约 0.4，HardTests 0.14；执行估计：0.11 / 0.14 / 0.24 vs 0.08。LLM 估计的差距确实明显，但执行估计里 FrontierCS 0.11 和 HardTests 0.08 的误差棒大面积重叠。

<strong>长程 agent 行为（图 5 右）</strong>：用 Harbor 跑 Claude SDK（Sonnet 4.6）、Codex（GPT-5.5）、Kimi Code（K2.6）。ALE-bench 让三家都超过 100 轮、300 万 token；FrontierSmith 上 Claude SDK 113 轮、630 万 token；<strong>HardTests 和人工 FrontierCS 题都停在短程区</strong>。

![论文 Figure 5：左为四个来源的发散度（实心 LLM 估计、斜纹执行估计，误差棒很宽）；右为三种 agent 在各来源上的平均轮数与 token（对数轴），颜色对应来源，FrontierCS（蓝）与 HardTests（黄）在左下短程区](/images/paper-reading/2026-12-10-frontiersmith/2026-12-10-d100-6.webp)

## 五、Limitations

<strong>论文自述（Discussion 一段）</strong>：只覆盖自包含的算法题（文本输入、程序输出），不含需要复杂环境的仓库级开放任务（系统优化、GPU kernel 调优、多文件工程）；受算力限制只做了 100 步单轮 GRPO，没做多轮 agentic RL。

<strong>读出来的问题</strong>：

- <strong>核心贡献不可复现</strong>：论文的方法就是出题流水线，而编排器和生成测试 / 打分器的代码作者明说故意不放；外人只能用这 200 道题，没法换种子、换模型、扩到 2000 道，也没法复查「10% 通过率」和筛题细节。合成成本（GPT-5.4 + Sonnet 4.6 处理 4×1000 道种子、每题 10 份解法加多轮 agent 校验）全文没给
- <strong>评测基准是自家的</strong>：作者署名就是 FrontierCS Team，FrontierCS 是他们自己的基准；README 写明 10 道合成题后来作为 306～315 号并进了 Frontier-CS 主仓库，以后谁拿新版 FrontierCS 评测、又用这 200 道题训练，就会有直接重叠
- <strong>统计很薄</strong>：所有配置单次运行；每格取「测试集上最好的检查点」，等于在测试集上做了模型选择；ALE-bench-lite 只有 10 道题。9B FrontierCS 上 FrontierSmith 10.62 vs 人工题 11.17、vs ALE 训练 10.64，这种差距在单次运行下说不出谁赢
- <strong>对照混了两个变量</strong>：HardTests 对照用 0/1 奖励，FrontierSmith 用连续分。「开放题更好」和「连续奖励更好」是两件事，本可以给 HardTests 加一个「通过测试的比例」当部分分做对照
- <strong>随机奖励对照训的是另一批题</strong>：它在 FrontierCS 172 题上做，而不是在 FrontierSmith 200 题上做，排除「见过题型」的力度打了折扣
- <strong>说法与图打架</strong>：摘要说合成题让 agent「像人工题一样」跑更多轮，但图 5 里人工 FrontierCS 题和闭式 HardTests 一样停在短程区，像的其实只有 ALE-bench；图 4 说「consistently outperforms」，但 ALE-bench 第 70 步并不成立；发散度执行估计的「clear separation」在误差棒里
- <strong>仓库细节</strong>：没有 license（严格讲不能直接拿来改了发布）；主训练脚本 total\_epochs=60（200 题 / batch 8 = 每 epoch 25 步，即 1500 步），和论文 100 步不一致，要手动截；8 道题的 checker 和参考答案在论文结果之后才修好，公开的题和论文训练用的题不完全相同

## 六、前文对照

| 论文 | 做法 | 和 FrontierSmith 的关系 |
|-|-|-|
| SERA（12-07 已读） | 老师随手改一处、写成 PR 再复现，不用单测造代码 agent 的 SFT 数据 | 同是「合成代码训练数据」：SERA 造 SFT 轨迹且放了完整流水线；FrontierSmith 造 RL 题目但流水线不放。两者都靠强闭源老师（GLM-4.6 / GPT-5.4 + Sonnet 4.6） |
| CodeScaler（12-08 已读） | 代码 RL 不跑单测，换奖励模型打连续分 | 都在把 0/1 奖励变连续：CodeScaler 改奖励来源（学一个 RM），FrontierSmith 改题目本身，让程序化打分器天然给连续分，不会被 RM 钻空子 |
| ECHO（12-09 已读） | 终端 agent RL 顺便预测终端输出，让失败轨迹也有梯度 | 都在治「稀疏奖励下大部分 rollout 没信号」：ECHO 加辅助损失，FrontierSmith 让每条 rollout 都有可比的分数。FrontierSmith 自己没做多轮 agent RL，正好可以接 ECHO 的 SkyRL 多轮栈 |
| RLVE（10-28 已读） | 可验证环境按模型水平自适应调难度 | RLVE 是程序化生成器、题型固定、只调难度（和 NP-Engine 同类）；FrontierSmith 用 LLM 改写题型本身，多样性更高，但可控性和可复现性更差 |

## 七、启发与待跟进

- <strong>最值得拿走的</strong>：「把闭式题改成开放题」这个思路和「两份解法是不是同一思路的概率」这个筛题指标都很便宜，不依赖作者的私有代码，自己用任何 LLM 都能复刻一个简化版；200 道带 checker 的开放题 + verl 脚本，9B 单机 8 卡 1.5 天能跑一次
- <strong>能往下做的</strong>：① 拆变量：同一批 HardTests 题分别用 0/1 奖励和「通过比例」部分分训练，再和 FrontierSmith 比，看增益到底来自开放题还是连续奖励；② 多轮 agentic RL：题目本来就会让 agent 跑 100 多轮，单轮 GRPO 没用上这一点；③ 把发散度当课程信号：按 d(c) 或模型当前解法的发散度调采样权重；④ 迁到 SWE：性能优化类任务（SWE-Perf / SWE-fficiency 这种）天然是开放题，可以用同样的「改目标」思路从修 bug 题造出来
- <strong>想复现</strong>：用仓库的 run\_verl\_grpo\_frontiercs\_qwen35\_9b\_synthetic.sh，把 total\_epochs 改到 4 左右（约 100 步）；评测时用论文时点的 FrontierCS 172 题，别把 306～315 号算进去；记得用修好 checker 之后的题，并注意和论文数字可能有出入
- <strong>待查</strong>：OpenReview 上审稿人对「自家基准」和单次运行的意见；作者是否会补放出题流水线和 27B 权重；仓库是否补 license

## 八、结论

FrontierSmith 抓住了一个真实的数据缺口：开放式代码题极少，而闭式竞赛题海量。它用 LLM 改写目标 / 输出约束 / 输入范围，把竞赛题变成没有已知最优解的优化题，用思路发散度筛掉一种套路就能通吃的题，再让测试和打分器两个 agent 互相挑错，最后 200 道合成题做 100 步标准 GRPO，9B 追平、27B 超过人工开放题训练（FrontierCS 19.82 vs 13.98），远好于直接用种子闭式题（11.20）。仓库给了能跑的 9B 训练脚本、题和权重，是做开放题 RL 的顺手起点。

需要打折看的地方：真正的贡献（出题流水线）不开源；评测基准是作者自家的、且部分合成题已并进基准；全部单次运行、按测试集挑检查点；闭式对照混入了 0/1 奖励与连续奖励的差别；「像人工题一样长程」的说法和自己的图 5 不一致；仓库无 license、默认配置与论文步数不符。

> 💡 <strong>今日一句</strong>：竞赛题改一改约束就变成了没有标准答案的开放题，每条 rollout 都有分可比，RL 信号一下子变稠；但这篇最值钱的出题机器锁在作者手里，我们能拿到的只是它出好的 200 道题。
