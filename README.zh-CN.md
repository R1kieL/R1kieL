# 理论物理与应用概率

[English](https://github.com/R1kieL) · **简体中文**

从电流涨落或单个信号的自关联中，能推断多少热力学驱动？从完成一次循环的用时中，能辨认出多少个隐藏状态？这里还收录了重复量子测量、重启搜索、随机信号首次越阈，以及通过关联探测不可逆性和隐藏晶格秩序的研究。

这些工作稿均未署名，推导、写作和代码开发有 OpenAI Codex 参与。每项研究都附有固定版本的英文论文和相应的复核代码。点击「构建记录」可查看默认分支的数值验证、论文编译及运行状态。各稿仍待独立人工同行评阅。

## 环上的电流与熵首达时间

**[什么样的高阶电流涨落能来自同一个纯环？](https://github.com/R1kieL/ring-winding-cumulants)**<br>
第一篇给出双向马尔可夫环的闭凸包与变号阈值。第二篇刻画单个纯环的完整可达区域。以 $C_j$ 表示净绕行数的长时间累积量率，当 $C_3/C_1=0$ 时，$C_4/C_2$ 的上确界约为 0.04196136。有限正速率只允许两个边界点。

[完整区域 · v0.2](https://github.com/R1kieL/ring-winding-cumulants/blob/v0.2/boundary/output/pdf/region.pdf) · [凸包与阈值 · v0.1](https://github.com/R1kieL/ring-winding-cumulants/blob/v0.1/output/pdf/winding.pdf) · [精确判定](https://github.com/R1kieL/ring-winding-cumulants/blob/v0.2/boundary/exact.py) · [阈值复核](https://github.com/R1kieL/ring-winding-cumulants/blob/v0.1/verify.py) · [构建记录](https://github.com/R1kieL/ring-winding-cumulants/actions/workflows/reproduce.yml?query=branch%3Amain)

---

**[一条电流，三个问题](https://github.com/R1kieL/cycle-current-synthesis)** · [8 页英文图解](https://github.com/R1kieL/cycle-current-synthesis/blob/v0.3.1/reading/output/pdf/guide.pdf) · [按方向下载](https://github.com/R1kieL/cycle-current-synthesis/releases/tag/v0.3.1) · [复现实验](https://github.com/R1kieL/cycle-current-synthesis/blob/v0.3.1/reading/reproduce.md) · [构建记录](https://github.com/R1kieL/cycle-current-synthesis/actions/workflows/reproduce.yml?query=branch%3Amain)

**[给定电流涨落，最少需要多少个状态？](https://github.com/R1kieL/cycle-current-synthesis/blob/v0.3.1/reading/size.md)**<br>
环长一点，总状态数反而能少一些。在一组给定前四阶累积量的例子中，最短环有 42 个站点，还要 29 个支路状态。把环加长到 46 站，只需再挂 12 片叶子，总数就降到最低的 58 态。另一例中，限制总离开速率会把最小规模从五态提高到七态。

[环长与亲和力](https://github.com/R1kieL/cycle-current-synthesis/blob/v0.1/output/pdf/synthesis.pdf) · [最少总状态数](https://github.com/R1kieL/cycle-current-synthesis/blob/v0.2/minimum/output/pdf/minimum.pdf) · [固定亲和力](https://github.com/R1kieL/cycle-current-synthesis/blob/v0.3/fixed/output/pdf/fixed.pdf) · [状态数资料包](https://github.com/R1kieL/cycle-current-synthesis/releases/download/v0.3.1/size.zip)

**[两个不同的网络，能产生完全相同的观测规律吗？](https://github.com/R1kieL/cycle-current-synthesis/blob/v0.3.1/reading/topology.md)**<br>
只观察一个通道，六态双环与七态单环在任意长度的稳态窗口中，跨越时刻和方向的联合分布完全一致。允许任意拓扑时最少六态，限定带树单环时最少七态。

[完整记录与拓扑](https://github.com/R1kieL/cycle-current-synthesis/blob/v0.3/fixed/output/pdf/invisible.pdf) · [精确速率](https://github.com/R1kieL/cycle-current-synthesis/blob/v0.3.1/fixed/data/marked-pair.json) · [拓扑资料包](https://github.com/R1kieL/cycle-current-synthesis/releases/download/v0.3.1/topology.zip)

**[要观察多久才能区分隐藏结构？](https://github.com/R1kieL/cycle-current-synthesis/blob/v0.3.1/reading/time.md)**<br>
设每个支路状态回到环上的平均用时不超过 $T$。在给定的判别问题中，若小网络实际最多六态，达到固定错误率需要 $T^2$ 量级的观测时间。若只要求前四阶累积量能用六态解释，所需时间升至 $T^4$ 量级。

[观测时间](https://github.com/R1kieL/cycle-current-synthesis/blob/v0.3/fixed/output/pdf/sampling.pdf) · [对抗性审查](https://github.com/R1kieL/cycle-current-synthesis/blob/v0.3/fixed/REVIEW.md) · [观测时间资料包](https://github.com/R1kieL/cycle-current-synthesis/releases/download/v0.3.1/time.zip)

<details>
<summary>原始版本与计算细节</summary>

[三稿复核](https://github.com/R1kieL/cycle-current-synthesis/blob/v0.3/fixed/README.md) · [v0.3 发布包](https://github.com/R1kieL/cycle-current-synthesis/releases/tag/v0.3) · [最少总数复核](https://github.com/R1kieL/cycle-current-synthesis/blob/v0.2/minimum/README.md) · [反推与构造](https://github.com/R1kieL/cycle-current-synthesis/blob/v0.1/cycle.py) · [特例复核](https://github.com/R1kieL/cycle-current-synthesis/blob/v0.1/budget.py) · [初稿复核](https://github.com/R1kieL/cycle-current-synthesis/blob/v0.1/verify.py)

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

## 重复测量下的量子动力学

**[有限次数的测量怎样分辨三个暗态？](https://github.com/R1kieL/three-dark-state-recurrence)**<br>
三个慢衰减率共同决定重启后的平均返回次数和窗口内成功时的条件平均。在一个四能级模型中，两对相位以不同尺度分裂，重启均值从 1 升至 2，出现平台后再升至 4。若每轮最多测量 $T$ 次，整条凹陷的半宽按 $T^{-1/4}$ 缩小。

[英文论文 · v0.1](https://github.com/R1kieL/three-dark-state-recurrence/blob/v0.1/output/pdf/three_dark_states.pdf) · [直接测量与量子更新方程复核](https://github.com/R1kieL/three-dark-state-recurrence/blob/v0.1/verify.py) · [构建记录](https://github.com/R1kieL/three-dark-state-recurrence/actions/workflows/reproduce.yml?query=branch%3Amain)

## 搜索与首次越阈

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

引用论文时，可导入相应仓库的 `CITATION.bib`。条目按论文题名引用，链接指向固定版本的英文 PDF。引用复核代码时，可从仓库的 **Cite this repository** 获取对应版本的 APA 或 BibTeX 条目。论文和原创图采用 CC BY 4.0 许可，Python 代码采用 MIT 许可。
