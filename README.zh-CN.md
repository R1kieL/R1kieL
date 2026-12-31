# 理论物理与应用概率

[English](https://github.com/R1kieL) · **简体中文**

一只分子钟需要几个隐藏状态？布朗粒子什么时候应该折返？量子测量中，为什么每一项都偏离目标，平均值却恰好命中？这里收录随机热力学、量子物理和应用概率的工作稿与可复算例子。

<p align="center">
<a href="https://github.com/R1kieL/markov-ring-coherence/blob/v0.1/reading/output/pdf/guide.pdf" title="十一态时钟 · 英文图解"><img src="https://raw.githubusercontent.com/R1kieL/markov-ring-coherence/v0.1/reading/frontispiece.svg" alt="十一态时钟" width="31%"></a>
<a href="https://github.com/R1kieL/spatial-reset-search/blob/v0.1/reading/output/pdf/guide.pdf" title="重置与势场 · 英文图解"><img src="https://raw.githubusercontent.com/R1kieL/spatial-reset-search/v0.1/reading/frontispiece.svg" alt="重置与势场" width="31%"></a>
<a href="https://r1kiel.github.io/cycle-current-synthesis/" title="一条电流究竟能告诉我们什么？ · 英文交互导览"><img src="https://raw.githubusercontent.com/R1kieL/R1kieL/main/plates/winding-current.svg" alt="绕行电流与隐藏状态" width="31%"></a>
<br>
<a href="https://github.com/R1kieL/qubit-star-entanglement/blob/v0.1/reading/output/pdf/guide.pdf" title="五自旋星 · 英文图解"><img src="https://raw.githubusercontent.com/R1kieL/qubit-star-entanglement/v0.1/reading/frontispiece.svg" alt="五自旋星" width="31%"></a>
<a href="https://github.com/R1kieL/record-reset-search/blob/v0.1/reading/output/pdf/guide.pdf" title="纪录与回撤 · 英文图解"><img src="https://raw.githubusercontent.com/R1kieL/record-reset-search/v0.1/reading/frontispiece.svg" alt="纪录与回撤" width="31%"></a>
<a href="https://github.com/R1kieL/higher-order-unbiased-measurements/blob/v0.1/reading/output/pdf/guide.pdf" title="第八阶迹 · 英文图解"><img src="https://raw.githubusercontent.com/R1kieL/higher-order-unbiased-measurements/v0.1/reading/frontispiece.svg" alt="第八阶迹" width="31%"></a>
</p>

**点击插图，翻阅英文导览。** 下方的实验按插图顺序排列，六个都能在线操作，也可以下载后离线运行。

**在线实验** · [分子钟](https://r1kiel.github.io/markov-ring-coherence/) · [空间重置](https://r1kiel.github.io/spatial-reset-search/) · [绕行电流](https://r1kiel.github.io/cycle-current-synthesis/) · [自旋星](https://r1kiel.github.io/qubit-star-entanglement/) · [纪录搜索](https://r1kiel.github.io/record-reset-search/) · [八阶矩](https://r1kiel.github.io/higher-order-unbiased-measurements/)

这些工作稿均未署名，推导、写作和代码开发有 OpenAI Codex 参与。每项研究都附有固定版本的英文论文和相应的复核代码。点击「构建记录」可查看默认分支的数值验证、论文编译及运行状态。各稿仍待独立人工同行评阅。

## 环上的电流、分子钟与熵首达时间

**[一只分子钟最少要几个状态？](https://github.com/R1kieL/markov-ring-coherence)** · [11 页英文图解](https://github.com/R1kieL/markov-ring-coherence/blob/v0.1/reading/output/pdf/guide.pdf) · [在线实验](https://r1kiel.github.io/markov-ring-coherence/)<br>
双向马尔可夫环上，最慢的非稳态特征值对为 $-1\pm2i$ 时，谱角要求至少七态。若每单位时间的熵产生不超过 5，最少就要十一态。角频率低于衰减率时，最优代价又有不同的规律。

[相干与耗散](https://github.com/R1kieL/markov-ring-coherence/blob/v0.1/output/pdf/coherence.pdf) · [有限规模](https://github.com/R1kieL/markov-ring-coherence/blob/v0.1/output/pdf/finite.pdf) · [弱振荡](https://github.com/R1kieL/markov-ring-coherence/blob/v0.1/output/pdf/low.pdf) · [离线 HTML](https://github.com/R1kieL/markov-ring-coherence/releases/download/v0.1/experiment.html) · [复核方法](https://github.com/R1kieL/markov-ring-coherence/blob/main/reading/reproduce.md) · [v0.1 · 下载](https://github.com/R1kieL/markov-ring-coherence/releases/tag/v0.1) · [构建记录](https://github.com/R1kieL/markov-ring-coherence/actions/workflows/reproduce.yml?query=branch%3Amain)

---

**[什么样的高阶电流涨落能来自同一个纯环？](https://github.com/R1kieL/ring-winding-cumulants)**<br>
第一篇给出双向马尔可夫环的闭凸包与变号阈值。第二篇刻画单个纯环的完整可达区域。以 $C_j$ 表示净绕行数的长时间累积量率，当 $C_3/C_1=0$ 时，$C_4/C_2$ 的上确界约为 0.04196136。有限正速率只允许两个边界点。

[完整区域 · v0.2](https://github.com/R1kieL/ring-winding-cumulants/blob/v0.2/boundary/output/pdf/region.pdf) · [凸包与阈值 · v0.1](https://github.com/R1kieL/ring-winding-cumulants/blob/v0.1/output/pdf/winding.pdf) · [精确判定](https://github.com/R1kieL/ring-winding-cumulants/blob/v0.2/boundary/exact.py) · [阈值复核](https://github.com/R1kieL/ring-winding-cumulants/blob/v0.1/verify.py) · [构建记录](https://github.com/R1kieL/ring-winding-cumulants/actions/workflows/reproduce.yml?query=branch%3Amain)

---

**[一条电流，三个问题](https://github.com/R1kieL/cycle-current-synthesis)** · [英文交互导览](https://r1kiel.github.io/cycle-current-synthesis/) · [8 页英文图解](https://github.com/R1kieL/cycle-current-synthesis/blob/v0.3.2/reading/output/pdf/guide.pdf) · [按方向下载](https://github.com/R1kieL/cycle-current-synthesis/releases/tag/v0.3.2) · [复现实验](https://github.com/R1kieL/cycle-current-synthesis/blob/v0.3.2/reading/reproduce.md) · [构建记录](https://github.com/R1kieL/cycle-current-synthesis/actions/workflows/reproduce.yml?query=branch%3Amain)

**[给定电流涨落，最少需要多少个状态？](https://github.com/R1kieL/cycle-current-synthesis/blob/v0.3.2/reading/size.md)**<br>
环长一点，总状态数反而能少一些。在一组给定前四阶累积量的例子中，最短环有 42 个站点，还要 29 个支路状态。把环加长到 46 站，只需再挂 12 片叶子，总数就降到最低的 58 态。另一例中，限制总离开速率会把最小规模从五态提高到七态。

[环长与亲和力](https://github.com/R1kieL/cycle-current-synthesis/blob/v0.1/output/pdf/synthesis.pdf) · [最少总状态数](https://github.com/R1kieL/cycle-current-synthesis/blob/v0.2/minimum/output/pdf/minimum.pdf) · [固定亲和力](https://github.com/R1kieL/cycle-current-synthesis/blob/v0.3/fixed/output/pdf/fixed.pdf) · [状态数资料包](https://github.com/R1kieL/cycle-current-synthesis/releases/download/v0.3.2/size.zip)

**[两个不同的网络，能产生完全相同的观测规律吗？](https://github.com/R1kieL/cycle-current-synthesis/blob/v0.3.2/reading/topology.md)**<br>
只观察一个通道，六态双环与七态单环在任意长度的稳态窗口中，跨越时刻和方向的联合分布完全一致。允许任意拓扑时最少六态，限定带树单环时最少七态。

[完整记录与拓扑](https://github.com/R1kieL/cycle-current-synthesis/blob/v0.3/fixed/output/pdf/invisible.pdf) · [精确速率](https://github.com/R1kieL/cycle-current-synthesis/blob/v0.3.2/fixed/data/marked-pair.json) · [拓扑资料包](https://github.com/R1kieL/cycle-current-synthesis/releases/download/v0.3.2/topology.zip)

**[要观察多久才能区分隐藏结构？](https://github.com/R1kieL/cycle-current-synthesis/blob/v0.3.2/reading/time.md)**<br>
设每个支路状态回到环上的平均用时不超过 $T$。在给定的判别问题中，若小网络实际最多六态，达到固定错误率需要 $T^2$ 量级的观测时间。若只要求前四阶累积量能用六态解释，所需时间升至 $T^4$ 量级。

[观测时间](https://github.com/R1kieL/cycle-current-synthesis/blob/v0.3/fixed/output/pdf/sampling.pdf) · [对抗性审查](https://github.com/R1kieL/cycle-current-synthesis/blob/v0.3/fixed/REVIEW.md) · [观测时间资料包](https://github.com/R1kieL/cycle-current-synthesis/releases/download/v0.3.2/time.zip)

<details>
<summary>原始版本与计算细节</summary>

[三稿复核](https://github.com/R1kieL/cycle-current-synthesis/blob/v0.3/fixed/README.md) · [v0.3 发布包](https://github.com/R1kieL/cycle-current-synthesis/releases/tag/v0.3) · [v0.3.1 原版导览](https://github.com/R1kieL/cycle-current-synthesis/releases/tag/v0.3.1) · [最少总数复核](https://github.com/R1kieL/cycle-current-synthesis/blob/v0.2/minimum/README.md) · [反推与构造](https://github.com/R1kieL/cycle-current-synthesis/blob/v0.1/cycle.py) · [特例复核](https://github.com/R1kieL/cycle-current-synthesis/blob/v0.1/budget.py) · [初稿复核](https://github.com/R1kieL/cycle-current-synthesis/blob/v0.1/verify.py)

</details>

---

**[三个首达时间统计量合起来，能识别多少个状态？](https://github.com/R1kieL/ring-passage-cumulants)**<br>
对整圈亲和力为正的任意有限双向马尔可夫单环，稿件给出了大阈值极限下熵首达时间的缩放偏度和缩放超额峰度的锐界。在一个六态例子中，归一化方差、缩放偏度、缩放超额峰度任取两项都能由某个三态环解释，三项合起来却能排除所有五态及以下的环。

[英文论文 · v0.1](https://github.com/R1kieL/ring-passage-cumulants/blob/v0.1/output/pdf/ring_passage.pdf) · [首达方程与状态数复核](https://github.com/R1kieL/ring-passage-cumulants/blob/v0.1/verify.py) · [构建记录](https://github.com/R1kieL/ring-passage-cumulants/actions/workflows/reproduce.yml?query=branch%3Amain)

## 酶周转与四态特例

**[一次次周转的用时，能揭示多少个隐藏状态？](https://github.com/R1kieL/turnover-moment-bounds)**<br>
在只有一个不可逆释放出口的单环中，若等待时间的方差除以均值平方等于 1/2，偏度等于 1.99，这两个总体量合起来至少要求 53 个状态。稿件构造了恰好实现它们的 53 态环，也算出了用这两个样本矩排除 52 态需要的精度。

[英文论文 · v0.1](https://github.com/R1kieL/turnover-moment-bounds/blob/v0.1/output/pdf/turnover_bounds.pdf) · [精确矩与状态数复核](https://github.com/R1kieL/turnover-moment-bounds/blob/v0.1/verify.py) · [构建记录](https://github.com/R1kieL/turnover-moment-bounds/actions/workflows/reproduce.yml?query=branch%3Amain)

**[什么样的四态环能让熵首达时间的偏度最低？](https://github.com/R1kieL/four-state-entropy-passage)**<br>
给定正的整圈亲和力，熵首次达到高阈值所需时间的缩放偏度有四条下界分支。最后一个交点约为 7.895864。在它左侧，加快中间态可以逼近下界。从交点起，只有均匀环能用有限正速率达到下界。

[英文论文 · v0.1](https://github.com/R1kieL/four-state-entropy-passage/blob/v0.1/output/pdf/four_state_skewness.pdf) · [谱公式与提升链复核](https://github.com/R1kieL/four-state-entropy-passage/blob/v0.1/verify.py) · [构建记录](https://github.com/R1kieL/four-state-entropy-passage/actions/workflows/reproduce.yml?query=branch%3Amain)

## 量子测量、纠缠与动力学

**[四个邻居能胜过海森堡交换吗？](https://github.com/R1kieL/qubit-star-entanglement)** · [10 页英文图解](https://github.com/R1kieL/qubit-star-entanglement/blob/v0.1/reading/output/pdf/guide.pdf) · [在线实验](https://r1kiel.github.io/qubit-star-entanglement/)<br>
中心和四个邻居组成一颗五自旋星。允许局域场、固定单键谱宽时，一个整数矩阵就能使纠缠能隙超过海森堡基准。固定整颗星的谱宽时，海森堡仍最优。两篇伴随论文讨论均匀场与热纠缠。

[星形图的界](https://github.com/R1kieL/qubit-star-entanglement/blob/v0.1/output/pdf/stars.pdf) · [均匀磁场](https://github.com/R1kieL/qubit-star-entanglement/blob/v0.1/output/pdf/field.pdf) · [热纠缠阈值](https://github.com/R1kieL/qubit-star-entanglement/blob/v0.1/output/pdf/temperature.pdf) · [离线 HTML](https://github.com/R1kieL/qubit-star-entanglement/releases/download/v0.1/experiment.html) · [复核方法](https://github.com/R1kieL/qubit-star-entanglement/blob/main/reading/reproduce.md) · [v0.1 · 下载](https://github.com/R1kieL/qubit-star-entanglement/releases/tag/v0.1) · [构建记录](https://github.com/R1kieL/qubit-star-entanglement/actions/workflows/reproduce.yml?query=branch%3Amain)

**[第八阶看见了什么？](https://github.com/R1kieL/higher-order-unbiased-measurements)** · [9 页英文图解](https://github.com/R1kieL/higher-order-unbiased-measurements/blob/v0.1/reading/output/pdf/guide.pdf) · [在线实验](https://r1kiel.github.io/higher-order-unbiased-measurements/)<br>
在 Designolle 和 Farkas 的八维例子中，任取三台测量装置都满足条件。选定四个结果，把对应投影加成矩阵 S。对 256 串标签分别求平均，S 的四次迹和六次迹都恰好命中目标，八次迹却高出 $3/128$。

[识别与噪声](https://github.com/R1kieL/higher-order-unbiased-measurements/blob/v0.1/output/pdf/unbiased.pdf) · [纯态障碍](https://github.com/R1kieL/higher-order-unbiased-measurements/blob/v0.1/output/pdf/four.pdf) · [离线 HTML](https://github.com/R1kieL/higher-order-unbiased-measurements/releases/download/v0.1/experiment.html) · [复核方法](https://github.com/R1kieL/higher-order-unbiased-measurements/blob/main/reading/reproduce.md) · [v0.1 · 下载](https://github.com/R1kieL/higher-order-unbiased-measurements/releases/tag/v0.1) · [构建记录](https://github.com/R1kieL/higher-order-unbiased-measurements/actions/workflows/reproduce.yml?query=branch%3Amain)

**[有限次数的测量怎样分辨三个暗态？](https://github.com/R1kieL/three-dark-state-recurrence)**<br>
三个慢衰减率共同决定重启后的平均返回次数和窗口内成功时的条件平均。在一个四能级模型中，两对相位以不同尺度分裂，重启均值从 1 升至 2，出现平台后再升至 4。若每轮最多测量 $T$ 次，整条凹陷的半宽按 $T^{-1/4}$ 缩小。

[英文论文 · v0.1](https://github.com/R1kieL/three-dark-state-recurrence/blob/v0.1/output/pdf/three_dark_states.pdf) · [直接测量与量子更新方程复核](https://github.com/R1kieL/three-dark-state-recurrence/blob/v0.1/verify.py) · [构建记录](https://github.com/R1kieL/three-dark-state-recurrence/actions/workflows/reproduce.yml?query=branch%3Amain)

## 搜索与首次越阈

**[改变目标分布，能让两种搜索的胜负反转吗？](https://github.com/R1kieL/spatial-reset-search)** · [10 页英文图解](https://github.com/R1kieL/spatial-reset-search/blob/v0.1/reading/output/pdf/guide.pdf) · [在线实验](https://r1kiel.github.io/spatial-reset-search/)<br>
目标只抽一次，位置保持不变。对称分布下，若最优平均时间有限且为正，允许依位置免费瞬时重置至少能比最优静态势场节省 27.90%。方向有偏时，两个目标分布的最优势场耗时可以完全相同，赢家却恰好相反。

[重置与势场](https://github.com/R1kieL/spatial-reset-search/blob/v0.1/output/pdf/search.pdf) · [方向偏置](https://github.com/R1kieL/spatial-reset-search/blob/v0.1/output/pdf/direction.pdf) · [离线 HTML](https://github.com/R1kieL/spatial-reset-search/releases/download/v0.1/experiment.html) · [复核方法](https://github.com/R1kieL/spatial-reset-search/blob/main/reading/reproduce.md) · [v0.1 · 下载](https://github.com/R1kieL/spatial-reset-search/releases/tag/v0.1) · [构建记录](https://github.com/R1kieL/spatial-reset-search/actions/workflows/reproduce.yml?query=branch%3Amain)

**[布朗搜索者何时应该折返？](https://github.com/R1kieL/record-reset-search)** · [8 页英文图解](https://github.com/R1kieL/record-reset-search/blob/v0.1/reading/output/pdf/guide.pdf) · [在线实验](https://r1kiel.github.io/record-reset-search/)<br>
目标固定在未知位置 $a$，只知道距离有一个正的下界。设扩散系数为 $D$，允许连续观察并免费瞬时重置。即使按最不利的目标位置计算，最佳策略也能把平均搜索时间控制在约 $0.956289\,a^2/D$ 以内。回撤线会随最远纪录升高。

[纪录策略](https://github.com/R1kieL/record-reset-search/blob/v0.1/output/pdf/records.pdf) · [离线 HTML](https://github.com/R1kieL/record-reset-search/releases/download/v0.1/experiment.html) · [复核方法](https://github.com/R1kieL/record-reset-search/blob/main/reading/reproduce.md) · [v0.1 · 下载](https://github.com/R1kieL/record-reset-search/releases/tag/v0.1) · [构建记录](https://github.com/R1kieL/record-reset-search/actions/workflows/reproduce.yml?query=branch%3Amain)

**[不知道目标有多远，该用怎样的重置时钟？](https://github.com/R1kieL/brownian-renewal-resetting)**<br>
一个布朗粒子在直线上寻找固定目标，每轮搜索都独立抽取重置时间。给定目标距离的正下界后，可以选定同一个重置时钟，使每个允许距离 $x$ 的平均搜索时间都不超过 $4x^2/D$。其中 $D$ 是扩散系数，4 是能保证的最小常数。复核代码用时间积分和空间核两种方法计算搜索时间。

[英文论文 · v0.1](https://github.com/R1kieL/brownian-renewal-resetting/blob/v0.1/output/pdf/robust_resetting.pdf) · [时间积分与空间核复核](https://github.com/R1kieL/brownian-renewal-resetting/blob/v0.1/verify_resetting.py) · [构建记录](https://github.com/R1kieL/brownian-renewal-resetting/actions/workflows/reproduce.yml?query=branch%3Amain)

**[让一队布朗搜索者定时重新出发，能省多少时间？](https://github.com/R1kieL/collective-brownian-sharp-restart)**<br>
所有粒子从同一地点独立出发，只要有一颗到达目标，搜索就结束。对任意有限队伍，全队同步重启都有唯一的最优周期。队伍有 50 颗粒子时，即使用上这个周期，节省的时间占自由扩散平均搜索时间的比例也只有约 $7.36\times10^{-23}$。复核代码对尾部的正函数直接积分，算出这个微小差值。

[英文论文 · v0.2](https://github.com/R1kieL/collective-brownian-sharp-restart/blob/v0.2/output/pdf/collective_restart.pdf) · [高精度积分复核](https://github.com/R1kieL/collective-brownian-sharp-restart/blob/v0.2/verify.py) · [构建记录](https://github.com/R1kieL/collective-brownian-sharp-restart/actions/workflows/reproduce.yml?query=branch%3Amain)

**[随机脉冲何时把信号推过阈值？](https://github.com/R1kieL/erlang-renewal-shot-noise)**<br>
信号在脉冲之间按指数衰减，每次脉冲的幅度是两个独立同率指数随机变量之和。脉冲间隔独立同分布，并与幅度独立。两个幂级数给出首次越阈时间、触发越阈的脉冲序号和超出阈值的幅度三者的联合变换。直接递推和 60 万条模拟轨迹提供了两种核对方法。

[英文论文 · v0.1](https://github.com/R1kieL/erlang-renewal-shot-noise/blob/v0.1/output/pdf/erlang_passage.pdf) · [递推与轨迹模拟](https://github.com/R1kieL/erlang-renewal-shot-noise/blob/v0.1/verify.py) · [构建记录](https://github.com/R1kieL/erlang-renewal-shot-noise/actions/workflows/reproduce.yml?query=branch%3Amain)

## 主动粒子的集体重置

**[弹道前沿空着时，领头粒子落后多远？](https://github.com/R1kieL/run-and-tumble-front-vacancies)**<br>
一群粒子以固定速率运动、随机反向，并由外部时钟同时送回原点。在平稳观测时刻，若没有粒子占据运动所允许的最右端，领头粒子与这个前沿之间就有一段间隙。若重置间隔服从拉伸指数分布，随着粒子数增多，这段间隙的条件中位数在指数低于 ½ 时趋于无穷，高于 ½ 时趋于零。复核用到单粒子传播子和整群粒子的轨迹模拟。

[英文论文 · v0.1](https://github.com/R1kieL/run-and-tumble-front-vacancies/blob/v0.1/output/pdf/front_vacancies.pdf) · [传播子与轨迹复核](https://github.com/R1kieL/run-and-tumble-front-vacancies/blob/v0.1/verify.py) · [构建记录](https://github.com/R1kieL/run-and-tumble-front-vacancies/actions/workflows/reproduce.yml?query=branch%3Amain)

**[第一颗粒子碰壁，全群一起重置](https://github.com/R1kieL/first-passage-resetting-telegraph-gas)**<br>
任一粒子首次碰到右侧墙壁，所有粒子便回到原点并重新选择运动方向。至少有三颗粒子时，系统存在平稳分布。固定墙距并增加粒子数，领头粒子的位置分布趋于原点与墙之间的均匀分布。若墙距随粒子数按对数尺度增长，极限分布取决于增长系数。复核代码统计模拟轨迹在各位置区间的停留时间，检验有限粒子数的结果。

[英文论文 · v0.1](https://github.com/R1kieL/first-passage-resetting-telegraph-gas/blob/v0.1/output/pdf/stationary_leader.pdf) · [平稳分布与停留时间复核](https://github.com/R1kieL/first-passage-resetting-telegraph-gas/blob/v0.1/verify.py) · [构建记录](https://github.com/R1kieL/first-passage-resetting-telegraph-gas/actions/workflows/reproduce.yml?query=branch%3Amain)

## 关联、不可逆性与隐藏的秩序

**[只看一个信号的两个自关联值，能推断多少隐藏驱动？](https://github.com/R1kieL/two-lag-markov-affinity)**<br>
即使单个信号正放倒放没有区别，两个自关联值仍可能揭示底层马尔可夫网络的驱动。第一篇从 $d=\rho(h)^2-\rho(2h)>0$ 给出最大环路亲和力的最优下界。第二篇固定 $0<r=\rho(h)<1$，让 $d$ 趋于零。即使允许隐藏状态数不断增长，也只有在 $r=1/e$ 时才能逼近算子给出的首项下界。

[38 页双篇读本 · v0.2](https://github.com/R1kieL/two-lag-markov-affinity/blob/v0.2/output/pdf/readers/two-lags.pdf) · [两篇论文与复核代码（ZIP）](https://github.com/R1kieL/two-lag-markov-affinity/releases/download/v0.2/two-lags-core-v0.2.zip) · [按问题浏览](https://github.com/R1kieL/two-lag-markov-affinity/blob/v0.2/guide/README.md) · [构建记录](https://github.com/R1kieL/two-lag-markov-affinity/actions/workflows/reproduce.yml?query=branch%3Amain)

<details>
<summary>原始论文与独立复核</summary>

[九页入门稿 · v0.1](https://github.com/R1kieL/two-lag-markov-affinity/blob/v0.1/output/pdf/sharp_gap.pdf) · [取等定理](https://github.com/R1kieL/two-lag-markov-affinity/blob/v0.1/followup/rigidity/output/pdf/rigidity.pdf) · [复核与算例](https://github.com/R1kieL/two-lag-markov-affinity/blob/v0.1/followup/rigidity/README.md)

</details>

**[只看有限时滞的关联，能推断多少不可逆性？](https://github.com/R1kieL/finite-lag-correlation-asymmetry)**<br>
在平稳的有限状态马尔可夫跳跃过程中，只要归一化分母非零，微观环路亲和力给出的关联不对称性上界对任意正时滞都成立。五状态环上的有理数界还证实，按固定间隔采样后，某条观测环路的亲和力可以超过原系统的微观环路亲和力。

[英文论文 · v0.2](https://github.com/R1kieL/finite-lag-correlation-asymmetry/blob/v0.2/output/pdf/finite_lag.pdf) · [五状态环的精确界与网络复核](https://github.com/R1kieL/finite-lag-correlation-asymmetry/blob/v0.2/verify.py) · [构建记录](https://github.com/R1kieL/finite-lag-correlation-asymmetry/actions/workflows/reproduce.yml?query=branch%3Amain)

**[粒子随机偏离格点后，要看几阶关联才能认出晶格？](https://github.com/R1kieL/higher-order-lattice-cloaking)**<br>
将布拉菲晶格整体随机平移，再让各格点上的粒子独立地按同一分布偏移。两组粒子相隔很远时，要观察到几阶关联才能检出周期信号，由位移分布的特征函数决定。文中的一个一维晶格直到十四阶关联才显出周期性。对于三角晶格，允许任意位移分布时的最小位移代价仍是开放问题。

[英文论文 · v0.2](https://github.com/R1kieL/higher-order-lattice-cloaking/blob/v0.2/output/pdf/lattice_cloaking.pdf) · [有限环计数与积分复核](https://github.com/R1kieL/higher-order-lattice-cloaking/blob/v0.2/verify.py) · [构建记录](https://github.com/R1kieL/higher-order-lattice-cloaking/actions/workflows/reproduce.yml?query=branch%3Amain)

## 如何引用

引用论文时，可导入相应仓库的 `CITATION.bib`。条目按论文题名引用，链接指向固定版本的英文 PDF。引用复核代码时，可从仓库的 **Cite this repository** 获取对应版本的 APA 或 BibTeX 条目。论文和原创图采用 CC BY 4.0 许可，Python 代码采用 MIT 许可。其他材料的许可见各仓库说明。
