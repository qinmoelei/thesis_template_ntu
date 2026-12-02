# 审稿意见逐条处理（v5）

原文逐句引用。判断分三类：肯定、中性、问题。处理方式分七类：【不用改】【改文字】【删减】【argue】【已有结果】【已完成】【补实验】。实验表放在文末：表 A 是你已补的实验；表 C、E 已用论文里的数算好；表 B、D 已填好默认设置那一行，其余留空由你填。标 [确认] 的地方需要你核对。

## 总览

| 编号 | 范围 | 处理 | 改哪里 |
|---|---|---|---|
| E1-1 | AlphaQD | 改文字（说明 embargo） | §6.5 |
| E1-2 | EarnHFT | 已完成（表 A） | §4.5 |
| E1-3 | FineFT | 已完成 + argue | §5.5.3 |
| E1-4 | FineFT | 补实验（表 B） | §5.5.3 |
| W1、W1a–c | 总体 | 改文字 | Ch2 |
| W2 | 总体 | 改文字 | §3.1 |
| W3 | 总体 | 删减 | 全文 |
| R1–R3 | 总体 | 改文字 + repo | §4.4、§5.4、§6.5 |
| R4 | EarnHFT、FineFT | 改文字（COI） | §4.2.1、§4.4、§5.4 |
| C1、C1a、C1c、C3 | 总体 | 改文字 | 各章小结、Ch7 |
| C1b | EarnHFT、FineFT | 已有结果（单边检验，表 C） | §4.5、§5.5 |
| C2 | EarnHFT | 已有结果 | §4.5 |
| T4-1 | EarnHFT | argue | §4.1 |
| T4-2 | EarnHFT | 已有结果 | §4.5.2 |
| T5-1 (a)(b) | FineFT | argue | §5.3.1 |
| T5-1 (c)(d) | FineFT | 补实验（表 D） | §5.5.2 |
| T6-1 | AlphaQD | 解释 + 已有结果（表 E） | §6.5、§6.6.1 |

---

## Examiner 1

> This thesis makes three original contributions to reinforcement learning for quantitative trading.

判断：肯定

> Across the studies, specialised policies or signals are constructed separately from the mechanism that selects or combines them. The thesis explains how this choice serves a different purpose in each setting.

判断：肯定

*（"Chapter 4 presents EarnHFT, which uses…" 是方法概述，略）*

> EarnHFT achieves the highest total return on all four held-out order-book replays.

判断：肯定

> These results are informative within the replay model, which assumes immediate access to displayed depth and omits latency, queue priority, and market impact.

判断：中性｜EarnHFT　处理：【不用改】回复时指向 §4.2、§7.3

*（"Chapter 5 presents FineFT, which trains…" 略）*

> FineFT has the lowest average maximum drawdown across the four futures markets, although RAQR has lower drawdown on two markets.

判断：中性｜FineFT　处理：【不用改】p.49、p.59 已写

> The routing ablation supports the fallback’s value on BTC.

判断：肯定｜FineFT

*（"Chapter 6 introduces AlphaQD, which separates…" 略）*

> Under a shared validation-fitted ridge combiner, AlphaQD achieves the highest annualised net return on A-shares and is competitive on the U.S. panel.

判断：肯定｜AlphaQD

> The conditional analysis motivates the archive and selection design.

判断：肯定｜AlphaQD

> The thesis distinguishes what the methods establish in historical tests from what would require live execution or stronger theoretical assumptions.

判断：肯定

> The component studies and common evaluation protocol for the formula pools make the empirical comparisons easier to interpret.

判断：肯定

### E1-1

> I suggest clarifying how AlphaQD handles 20-day forward-return labels that cross split boundaries.

判断：问题｜AlphaQD

处理：【改文字】回复：三段之间做了 embargo，标签不会跨越 split。每段的区间按标签来定义，即从第一个标签的第一天到最后一个标签的最后一天。

| 段 | 区间 | 用途 |
|---|---|---|
| train | 2010-01-04 – 2021-12-31（最后一个标签用到的最后一天是 2021-12-31） | 7 个 pool 类方法搜公式；MLP、XGBoost、LightGBM、GP (predictor) 训练 |
| valid | 2022 全年（作为标签日） | 拟合 ridge 组合器（λ = 1，pool 类方法和 Alpha101 共用） |
| test | 2023-01-01 – 2026-04-30 | 最终评估 |

举例：如果不做 embargo，2021-12-31 当天的 20 日标签要用到 A 股 2022-02-07、美股 2022-01-31 的价格，这些日期都落在 2022 年。

[确认] 送审版 §6.5 只写了 "2010–2021 / 2022 / 2023-01-01 to 2026-04-30"，全文搜不到 embargo 一词。回复里写"已在 §6.5 补充说明"，不要写"原文已写"。

### E1-2

> For EarnHFT, additional chronological windows and training seeds would help separate market-path sensitivity from training variability.

判断：问题｜EarnHFT

处理：【已完成】已补 BTCU rolling 多 seed 实验（表 A）。回复要点：
- 三个窗口里，EarnHFT 的均值 TR 都为正，并且在学习型和规则型方法中都是最高；
- seed 之间的标准差在 0.53–2.21，和窗口之间的差异是同一量级，这正是他要的"训练随机性"和"市场路径"的区分；
- w2 是单边上涨行情，buy & hold（5.00）更高。仓位上限相同的 long-only 策略只能靠择时超过 buy & hold，单边行情里很难做到；
- 只做 BTCU 的理由：每个配置都要重跑完整的三阶段流程，算力有限。

### E1-3 / E1-4

> For FineFT, I would strengthen the risk interpretation by reporting how familiarity scores relate to subsequent specialist losses and comparing the fallback with a simple exposure-matched rule.

判断：两个问题｜FineFT

- **E1-3** 处理：【已完成 + argue】直接报：familiarity score 与之后亏损的相关系数是 0.12，相关性弱。原因有两条：
  1. 不同 agent 在这个市场上的收益本身方差就很大，"之后的亏损"噪声很大；
  2. VAE 路由平均每 4.1 步就切换一次 dynamic，比市场 dynamic 实际的变化快约 4 倍，说明 familiarity score 判断不准当前的 dynamic。

  所以 familiarity score 的定位是"当前状态是否熟悉"的信号。它的作用是在所有分数都低时触发保守的 fallback（BTC 上的 routing 消融支持这一点），而不是预测某个 specialist 接下来会不会亏。§5.5.3 补上这组数，保持 p.56 的 proxy 定位。

  [确认] "快约 4 倍"的比较对象，我按"市场 dynamic 标签的实际切换频率"写的。
- **E1-4** 处理：【补实验】见表 B，用现有模型做，不用重训。

> The three studies demonstrate the originality, technical depth, and experimental judgement expected of a doctoral thesis. I recommend a Pass.

判断：肯定（Pass）

---

## Examiner 2

> I am reviewing this thesis through the lens of reinforcement learning. Hopefully there are members of the committee who can evaluate its merits in terms of quantitative trading.

判断：中性。他是 RL 背景，回复要用 RL 的术语和文献。

> The quality of the three main contributions seems high. Most of my concerns should be easily addressed.

判断：肯定

### Writing and Background

> Overall, the writing was strong. There are a few places that could use improvement.

判断：肯定

#### W1（总体）

> I’m used to the introduction/background sections being deep enough that a 1st year grad student could pick up the thesis and understand the majority of the novel contributions.

→ 铺垫，说明他的标准

> Unfortunately, this manuscript assumes the reader already knows quite a bit about both finance and artificial intelligence.

→ 问题

> For example, page six talks about “second-level spot position control in replay,” which I could not parse.

→ 问题（例子）：p.6 这句改成白话

> Page twelve, the second page in the Background section, dives into the limit order book. This should be explained more thoroughly --- my guess is that few 1st year computing science students would be able to easily appreciate this dense description.

→ 问题（例子）：p.12 的 LOB 部分要展开

> Given the reader needs to understand both AI/RL and finance/trading, I would expect this background section would be roughly twice the length of a background chapter in a single-discipline thesis.

→ 问题（他给的目标篇幅）

处理：【改文字】Ch2 从 8 页扩到约 16 页。金融部分补订单簿、仓位/杠杆/强平、replay 回测及其假设、alpha/IC；RL 部分见 W1c。

#### W1a（总体）

> Some variables (sigma on page 14, m on page 15) are not defined.

处理：【改文字】在 §2.1.3 开头单独列出符号。p.14 其实已经定义了，只是埋在段落里。回复写"已单独列出并移到前面"。

#### W1b（总体）

> In reinforcement learning, gamma is typically [0,1) for continuing tasks and [0,1] for episodic tasks. Defining gamma to be (0,1] should be justified.

处理：【改文字】改为 γ ∈ [0,1]，并加一句：三个任务都是有限步的 episodic 任务，所以 γ = 1 是合法的。

#### W1c（总体）

> I don’t think someone without a background in RL will be able to appreciate the methods. For instance, on page 16, experience replay, target network, overestimate bias, and hindsight are not defined. On page 28, dynamic programming and continuation values are discussed without being defined.

处理：【改文字】在 §2.2 补上这 6 个术语的定义，Ch4 首次出现处加交叉引用。

#### W2（总体）

> In the background section, it would be helpful to be explicit about what methods are / have been used in the real world vs. what has only appeared in academic papers. If the author does not know which (or if any) of these techniques have been deployed, this would be worth underlying.

处理：【改文字】在 §3.1 开头写一段：
- 业界大部分策略仍是人工设计 utility，再用 Optuna 调参（引 Akiba et al., KDD 2019）；
- 只有一小部分容量很大的问题需要用 RL；
- RL 基于深度网络，容易得到指标差不多、但收益来源不同的策略，可以帮助分散风险；
- 注明这是来自业界的经验，公开的部署资料很少。

#### W3（总体）

> There were a few places where the writing went into implementation details and/or correcting mistakes in the original papers, such as in footnote 3 on page 40 and the top paragraph on page 70. These could be moved to an appendix.

处理：【删减】不挪到附录，直接在正文删掉或弱化对原论文的修正（p.16、p.32、p.38、p.39、p.40 脚注 3、p.51、p.75）。正文按实际实现来写，比如直接写 target-network DQN，不再提原文叫 DDQN。回复：已删除或精简这些段落。

### Reproducibility

#### R1（总体）

> It’s not clear to me if the code and data for chapters 4-6 are available. For reproducibility, it’s critical that both are available so that others can check the results and build on this (interesting!) work. For example, page 32 just refers to “the released implementation” without giving a URL.

处理：【改文字 + repo】在 §4.4、§5.4、§6.5 各加一段 Code and data availability：
- EarnHFT：https://github.com/TradeMaster-NTU/EarnHFT（public）
- FineFT：https://github.com/qinmoelei/FineFT_code_space（public；qinmoelei/FineFT 是 private）
- AlphaQD：p.85 写的 https://github.com/qinmoelei/AIFML 现在是 private，examiner 打不开。要么公开（或另建一个 public 版本），要么在回复里说明不公开的原因。[确认]

#### R2（总体）

> If the code cannot be released for some reason, there should be executable versions of the code made available so that the binaries can be run to validate results.

处理：【不用改】回复：代码已公开；没有公开的部分见 R4。

#### R3（总体）

> If the data cannot be released, there should be detailed discussions on how to download it and/or an opensource data set should be used and released along with the code.

处理：【改文字】写清数据来源和获取方式：
- EarnHFT、FineFT：数据来自 Tardis，需要付费 API key；两个 repo 里都有下载脚本，Tardis 也提供样例数据。
- AlphaQD：用 BaoStock（免费）和 Tiingo（需要 API key）。

#### R4（EarnHFT、FineFT）

> I don’t think the state features are fully defined. For instance, page 30 talks about the “54 selected micro-level features.” Knowing the features is critical to both understanding how a method works and for reproducibility. Without knowing the state features, I don’t think this work can be replicated from the text provided.

处理：【改文字】回复要点：
- 所有因子的构造方式和筛选方法都已公开：
  - EarnHFT：`data_preprocess/preprocess/create_feature.py` 和 `data_preprocess/ic_analysis/calculate_ic.py`；
  - FineFT：`data_preprocess` 里的特征构造代码和 `feature_selection` 全流程。
- 最终选出的特征子集（EarnHFT 的 `second_feature.npy`、`minitue_feature.npy` 等）用在正在运行的加密货币实盘里，有 conflict of interest，所以不公开。
- 正文或附录加一段，概述特征族和筛选流程。
- p.39 那句"repo 缺 .npy、无法复现"也要改成上面的说法。

### Claims

#### C1（总体）

> In chapters 4-6, it’s often not clear what claims are being made about the results. For instance, the table on page 42 might be trying to argue that EarnHFT outperforms the other methods. But if that’s the case, this needs to be clearly stated. Before the discussion of computational cost in each chapter, I’d expect to see a very specific discussion about 1) what the results showed and 2) what implications this has for the algorithms introduced in the thesis.

处理：【改文字】每章在 computational cost 之前加一段 Summary of findings，写清结论、适用范围，以及对算法的意义。

#### C1a（总体）

> Normally in RL we only care about the return. I understand that in this domain there are multiple metrics we measure, be the thesis needs to explain which actually matter.

处理：【改文字】在 §2.1.3 区分主指标和辅助指标：EarnHFT 主看 TR；FineFT 主看收益和 MDD；AlphaQD 主看净收益和 Sharpe，IC 只作诊断用。

#### C1b（EarnHFT、FineFT）

> It’s unclear to me if the results are statistically significant. For instance, in the MDD column for BTCT, is the 0.65 of PPO actually worse than the 0.61 of CDQNRP? Numbers can be highlighted when best, but if the differences are not significant, how much weight should we put on these results?

处理：【已有结果】回复：在四个市场上做配对的单边 t 检验，显著性水平 10%（即 90% 置信；n = 4，df = 3，临界值 t = 1.64）。结果见表 C，已用 Table 4.2 和 Table 5.2 算好。
- EarnHFT：TR 和 ASR 对全部 6 个 baseline 都显著（单边 p ≤ 0.091）。
- FineFT：对每个 baseline，TR、ASR、MDD 中至少有一项显著更好，并且没有任何一项显著更差。
  - 对 EHFT、MHFT：TR 和 ASR 不显著，但 MDD 显著更低；
  - 对 RAQR：MDD 不显著（RAQR 在 DOT、ETH 上几乎不交易，收益为负），但 TR 和 ASR 显著更高。
- 他举的 PPO 0.65 vs CDQNRP 0.61 是两个 baseline 之间的差：承认不显著，论文也不据此下结论；表注写明加粗只代表点估计最好。
- 回复里交代检验设置的理由：比较方向事先确定（我们的方法优于 baseline），所以用单边；只有 4 个市场，自由度为 3，检验功效低，所以取 10% 水平，并在表中报出确切 p 值。

#### C1c（总体）

> It’s not clear to me if the author thinks these methods will work well in other places. The algorithms can only be tested on a small set of data sets. Does the author think these methods would work on other data sets (with similar settings)? What about if the algorithms were able to trade live rather than using fixed data sets?

处理：【改文字】在 Ch7 加一段，写三件事：方法在什么条件下能迁移；已有的证据（FineFT 在玉米/ES 期货上的结果 §5.5.5，AlphaQD 在美股上的结果）；离实盘还缺什么（延迟、排队、冲击、alpha 衰减、容量）。

#### C2（EarnHFT）

> The algorithms are explained well, but engineering decisions don’t always seem to be justified. For instance, in Chapter 4, there are 3 stages. But I’m not sure there are empirical results showing that each of those stages are necessary and beneficial?

处理：【已有结果】在 §4.5 加一段，逐个 stage 对应已有证据：
- Stage I → Table 4.3
- Stage III → Fig 4.3：router 在四条路径上都超过池里的每一个 specialist，相当于说明去掉 router 会变差
- Stage II → 同一张图：router 能超过最好的单个 specialist，说明 specialist 之间确实不同，组合起来才有用（见 T4-2）
- 整体 → Table 4.2 中和 DQN 的对比

#### C3（总体）

> This thesis focuses on electronic trading. But it introduces a number of new ideas in RL. Where else would the author expect these novel algorithms to function well? Are they limited to trading markets?

处理：【改文字】在 Ch7 Future Work 加一段：
- hindsight teacher：适用于能离线算出事后最优解的模拟环境；
- selective update 加 familiarity 回退：可用于 safe RL 和 OOD 检测；
- QD 加解耦的 reward：可用于符号回归和分子设计。

### Technical Content

> Excepting my worries above, I found Chapters 4-6 well structured. The ideas are laid out logically and there is a nice mix of empirical and theoretical results. I can see why the ideas in Chapters 4 and 5 were successfully published in top venues.

判断：肯定

#### T4-1（EarnHFT）

> 27: The claim that a long horizon requires more data to converge needs to be justified. I would argue that a simple task with a dense reward can trivial to learn even if the horizon is long.

处理：【argue】部分同意。horizon 长度本身并不决定难度：reward 稠密且信息量高时，即使 horizon 很长也容易学（可引 Wang, Du, Yang & Kakade, NeurIPS 2020）。但金融数据信噪比极低，动作的效果要通过持仓延迟体现，所以 horizon 越长，credit assignment 越复杂，需要的数据也越多。据此改写 §4.1 那句。

#### T4-2（EarnHFT）

> 38: Agent selection makes sense, but there’s not a discussion of if or how we know that the agents are diverse. If agents are not diverse, would having multiple candidates make any difference in final algorithmic performance?

处理：【已有结果】前半句是肯定。回复：如果 agent 之间没有差异，router 不可能超过最好的单个 agent。Fig 4.3 中 router 在四条路径上都超过了池里的每一个 specialist；Fig 4.4 显示 router 确实在多个 specialist 之间切换，比如 ETH 的选择分布在多个趋势标签上。在 §4.5.2 加一段说明。

#### T5-1（FineFT）

> 49: It wasn’t clear to me why Stage I should only update a network with the smallest error, and its neighbours.

判断：问题，包含下面四个子问题。

**(a)**

> If there are enough networks, in the limit, you’d find a network that could perfectly predict a one-step return. If you only update the one network that guesses the best, will that actually cause you to make progress?

处理：【argue】这属于 multiple choice learning 的设定（Guzman-Rivera et al., NeurIPS 2012；Lee et al., NeurIPS 2016）。只更新胜者，相当于对"最小误差"这个目标做坐标下降，和 k-means 类似。已经完美拟合的样本本来就不需要再更新，这正是我们想要的不动点。而且 learner 数量有限，不可能由一个 learner 覆盖所有 dynamic。

**(b)**

> It’s not clear how the networks are ordered. Is there a sense of similarity such that updating networks near each other will make sense?

处理：【argue】编号顺序本身是任意的（p.52 已写）。这和 Kohonen SOM 类似：胜者和它的邻居一起更新，会让编号相邻的 learner 逐渐变得相似。可引 Fig 5.5。

**(c)**

> It seems like these two factors (only update a single network and updating multiple neighbours of this network) are in conflict. To understand whether this approach makes sense, I think we’d need to 1) Compare updating all networks vs. updating a small set of networks with low error vs. updating a network with the lowest error. But also 2) understand how updating neighbourhoods of different sizes impacts the learning rate and performance. As it stands, I’m not sure this engineering decision is justified by the results.

处理：【补实验】见表 D。

**(d)**

> I’d also like to better understand the difference between selecting a network with the lowest TD error for a single step vs. updating based on a small trajectory and updating the neural network with the lowest TD error for that trajectory.

处理：【补实验】放在表 D 最后一行。文字解释：按单步选择噪声大、切换频繁；按轨迹选择更稳定，也更符合 dynamic 变化缓慢的假设。

#### T6-1（AlphaQD）

> 86: I’m used to authors justifying why a certain number of seeds is sufficient. In this case, 4 seeds are chosen. Why was this chosen, and is it enough to justify the claims?

处理：【解释 + 已有结果】4 个 seed 是在算力预算下的选择。至于够不够，用和 C1b 相同的标准（单边、10%）在 seed 层面做检验（表 E）：
- A 股年化收益和 RankIC 对 AlphaSAGE 的领先显著（p = 0.035、0.039）；
- 年化收益对 Alpha101、GP w/ filter，以及 RankIC 对两个 GP 的领先不显著。

回复：4 个 seed 足以支撑差距较大的比较；差距小的几项，正文改成"均值最高，但与 Alpha101、GP 的差距在 seed 波动范围内"。美股只写 competitive，不声称领先。

> Also, why are 3 seeds a single digit and one seed is 5 digits? I’m not sure if there’s significance in this decision.

处理：【改文字】0、1、2 是惯例；12345 是 Ch4 用的固定 seed。所有方法都用同一组 seed，事先确定，没有事后挑选。

---

## 附：实验表

### 表 A（E1-2，已完成）BTCU rolling 多 seed，TR (%)

| 市场 · 窗口 | 测试期 | EarnHFT | DQN | CDQNRP | PPO | DRA | MACD | IV | Buy & hold |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCU w0 | 2022-10-07 至 10-15 | 0.72 ± 1.23 | −2.62 ± 0.61 | −3.66 ± 0.83 | −4.56 ± 0.51 | −4.24 ± 2.22 | −6.08 | −3.00 | −4.57 |
| BTCU w1 | 2022-10-15 至 10-20 | 3.21 ± 2.21 | 0.23 ± 1.36 | −1.23 ± 0.93 | 1.55 ± 0.85 | 2.31 ± 0.69 | −3.21 | −1.32 | −0.70 |
| BTCU w2 | 2022-10-20 至 10-25 | 1.32 ± 0.53 | 0.98 ± 0.25 | −1.32 ± 0.34 | −2.46 ± 0.19 | 0.03 ± 0.39 | −6.64 | −1.43 | 5.00 |

表注要写清三点：seed 的个数和取值；rolling 时 train 和 valid 怎么移动；区间是左闭右开（现在 w0 和 w1 的端点都写了 10-15）。

定稿前核对：
- w0 就是原来的测试窗。DQN、CDQNRP、PPO、DRA 的数和 Table 4.2 不同，表注要写明 Table 4.2 是 seed 12345 的单次结果，这里是多 seed 的均值。
- MACD、IV 是确定性方法，w0 的结果应该和 Table 4.2 完全一致，现在差了 0.01（−6.08 vs −6.07，−3.00 vs −2.99）。
- Buy & hold 是新加的对照，要说明它的持仓上限和 EarnHFT 相同。[确认]

### 表 B（E1-4）FineFT fallback 与同敞口规则对比（BTC 测试期）

FineFT 这一行来自 Table 5.2，其余留空。

| 方法 | fallback 时间占比 (%) | 平均 \|持仓\| | TR↑ | ASR↑ | MDD↓ |
|---|---:|---:|---:|---:|---:|
| FineFT（默认设置） | 85.40 | 8.43| 76.90 | 2.13 | 23.51 |
| 随机门控（敞口与 FineFT 相同，20 次的均值 ± std） | 85.40| 14.36| 35.64| 0.43| 45.70|
| 波动率门控（阈值调到敞口相同） |85.63 | 14.23| 34.92|1.19 | 36.48|



理想结果：两种门控和 FineFT 的敞口接近，但 FineFT 的 MDD 明显更低，TR 也不低于它们。这样能说明价值来自 VAE 判断什么时候交给 specialist、什么时候退出，而不只是交易得少。

### 表 C（C1b）显著性：四个市场配对、单边 t 检验（已算好）

n = 4，df = 3，单边 10% 的临界值 t = 1.64。格子里是 t（单边 p），✓ 表示 p < 0.10。数据来自 Table 4.2 和 Table 5.2；MDD 按越低越好计算。

**EarnHFT（Table 4.2）**。EarnHFT 不是回撤最低的方法，所以不检验 MDD。

| 对比 | TR | ASR |
|---|---|---|
| vs DRA | 1.73（0.091）✓ | 4.41（0.011）✓ |
| vs PPO | 1.82（0.083）✓ | 3.85（0.016）✓ |
| vs CDQNRP | 2.53（0.043）✓ | 2.50（0.044）✓ |
| vs DQN | 2.29（0.053）✓ | 1.95（0.073）✓ |
| vs MACD | 3.54（0.019）✓ | 5.68（0.005）✓ |
| vs IV | 2.09（0.064）✓ | 2.71（0.037）✓ |

**FineFT（Table 5.2）**

| 对比 | TR | ASR | MDD |
|---|---|---|---|
| vs DRA | 4.72（0.009）✓ | 4.46（0.011）✓ | 9.87（0.001）✓ |
| vs PPO | 5.09（0.007）✓ | 4.37（0.011）✓ | 11.44（0.001）✓ |
| vs CDQNRP | 5.00（0.008）✓ | 3.90（0.015）✓ | 9.61（0.001）✓ |
| vs DQN | 7.49（0.002）✓ | 2.47（0.045）✓ | 24.86（<0.001）✓ |
| vs MACD | 2.56（0.041）✓ | 2.49（0.044）✓ | 5.76（0.005）✓ |
| vs IV | 6.44（0.004）✓ | 6.93（0.003）✓ | 12.86（0.001）✓ |
| vs EDQN | 4.56（0.010）✓ | 4.36（0.011）✓ | 10.32（0.001）✓ |
| vs SUNRISE | 6.42（0.004）✓ | 3.47（0.020）✓ | 9.60（0.001）✓ |
| vs RAQR | 2.60（0.040）✓ | 4.44（0.011）✓ | 0.82（0.237） |
| vs Winnow | 1.88（0.078）✓ | 2.02（0.069）✓ | 3.40（0.021）✓ |
| vs EHFT | 0.61（0.292） | 0.99（0.198） | 4.41（0.011）✓ |
| vs MHFT | 0.47（0.337） | 1.27（0.147） | 3.05（0.028）✓ |

### 表 D（T5-1 c/d）FineFT Stage I 更新规则消融（沿用 Table 5.3 的协议）

默认设置（邻居 = 1）这一行来自 Table 5.3，CS 是收敛步数，RS 是各 dynamic 的 reward sum；RS 平均是我按 5 个 dynamic 算的算术平均。其余行留空，除更新规则外参数都和默认设置相同。

| 更新规则 | CS↓ | RS Dyn1 | Dyn2 | Dyn3 | Dyn4 | Dyn5 | RS 平均 |
|---|---:|---:|---:|---:|---:|---:|---:|
| 默认：最优 + 邻居，邻居 = 1 | 66528 | 45.29 | 18.21 | 4.77 | 24.48 | 40.23 | 26.60 |
| 全部 learner 均匀更新 | 126483| -10.43|-6.49 | 0.69| 26.34| 32.56| |
| 低误差子集 top-2 |82385 | 30.25| 6.92|0.95 |10.43 |20.61 | |
| 低误差子集 top-3 |98354 | 20.53|10.59 | 2.11| 10.15| 16.96| |
| 只更新最优（邻居 = 0） |52519|25.67|6.23 | -0.51|8.52 | 30.29| |
| 最优 + 邻居，邻居 = 2 | 74292| 28.91|7.98 | 1.32| 5.31| 31.83| |
| 最优 + 邻居，邻居 = 3 | 83290| 18.63| 14.10| 4.15|12.52 |20.18 | |
| 轨迹级选择（窗口 288 步） |68394 | 38.67|20.35 |5.51| 15.61| 39.45| |

理想结果：
- 默认设置的 CS 最少或接近最少，RS 最高或接近最高；
- 全部均匀更新：收敛慢、RS 低，因为 learner 无法分化；
- 只更新最优：不稳定，部分 learner 很少被更新；
- 邻居过多：效果接近全部更新；
- 轨迹级选择：和单步选择接近，或者略稳定一些。

### 表 E（T6-1）AlphaQD 显著性：seed 层面单边 t 检验（已算好）

数据来自 Table 6.1，4 个 seed，用 Welch t 检验；表中的总体标准差已换成样本标准差。✓ 表示单边 p < 0.10。

| 指标（A 股） | AlphaQD | 对比方法 | 差值 | t | 单边 p | |
|---|---:|---|---:|---:|---:|---|
| 年化净收益 (%) | 24.7 | AlphaSAGE 14.9 | +9.8 | 2.70 | 0.035 | ✓ |
| 年化净收益 (%) | 24.7 | GP w/ filter 18.6 | +6.1 | 1.44 | 0.104 | |
| 年化净收益 (%) | 24.7 | Alpha101 19.9 | +4.8 | 1.34 | 0.136 | |
| RankIC | 0.112 | AlphaSAGE 0.095 | +0.017 | 2.16 | 0.039 | ✓ |
| RankIC | 0.112 | GP w/ filter 0.105 | +0.007 | 0.82 | 0.223 | |
| RankIC | 0.112 | GP w/o filter 0.102 | +0.010 | 0.63 | 0.280 | |
