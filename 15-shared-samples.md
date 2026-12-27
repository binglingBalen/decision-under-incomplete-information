# 第 15 篇　一次观察可以为多少个候选付账？

**共享样本、精查单价与观察权限**

研究稿 v0.1 · 2026-12-27 · [研究目录](./README.md) · [共享反馈](./06-shared-feedback.md) · [观察与价格](./11-observation-and-prices.md) · [近似报价](./16-approximate-quotes.md)

只检查一组时，「这次没命中」可能源于两件事。也许所有组都没命中，也许恰好只有这一组没命中。再加一个陪同组，用同一份样本同时检查，才分得开这两种情况。即使只想核实第一个组，第二个回答也可能大幅降低费用。

下文计算交付一个合格组的最低观察成本。第一种接口下，精查单价的排序足以确定成本量级。第二种接口下，保持每种价格的数量完全一样，仅改变贵价配给哪些组，最优成本就可能相差指数倍。两种接口每次都只抽一个样本。

[任务与分布](#model) · [共享一批](#batch) · [异价精查](#prices) · [完整影响集](#full) · [谱与下界](#spectrum) · [换价的位置](#permutation) · [可核证近似](#approx) · [停止](#stop) · [复算](#verify) · [边界](#scope)

<a id="model"></a>

## 1　要找出一个合格组，允许看什么？

令 $`M=[m],\ m\ge k\ge2`$， $`s=k-1`$， $`\mathcal H=\{H\subseteq M:|H|=s\}`$， $`N=\binom ms`$。用 $`i`$ 也指代第 $`i`$ 个组。设

~~~math
\rho=\frac1{8kN2^s},\qquad d=\frac12-2\rho,\qquad
u=(u_i)_{i\in\mathcal H}\in[-\rho,\rho]^N .
~~~

一次抽样得到随机影响集 $`A`$。以概率 $`d`$ 有 $`A=\varnothing`$，其余事件写成 $`A=M\setminus B,\ |B|\le s`$。令 $`a_b`$ 表 $`u=0`$ 时每个大小为 $`b`$ 的补集的概率。实际概率如下。

~~~math
\begin{aligned}
a_b&=2\rho\binom{m-b}{s-b}\quad(1\le b\le s),\\ a_0&=1-d-2\rho N(2^s-1),\\ w_B(i)&=-(-1)^{s-|B|}{\bf1}_{\{B\subseteq H_i\}},\\ y_B(u)&=a_{|B|}+w_B^\top u .
\end{aligned}
\tag{1}
~~~

**空补集**对应 $`A=M`$。它与概率为 $`d`$ 的空影响集不同。系数按 $`B`$ 相加为零， $`a_0\gt3/8`$，各 $`y_B`$ 在相应基准值的 $`1/2`$ 到 $`3/2`$ 之间。对非空 $`J`$，命中率 $`F(J)=\Pr(A\cap J\ne\varnothing)`$。由容斥，只有 $`s`$ 元组的命中率依赖 $`u`$，且

~~~math
F(H_i)=1/2+u_i,\qquad y_{H_i}=2\rho-u_i .
~~~

这是[第十一篇引理 2](./11-observation-and-prices.md#hidden)的分布。有理参数时可由有限编码中独立新原文、新位置的翻转实现。单次命中表示有消息改变，不保证能读出原位。本文的实验直接由 (1) 定义，可取全实数盒。限制为有理参数且 $`g`$ 有理时下文结论也成立。

给定 $`0\lt g\le\rho`$， $`0\lt\alpha,\beta\le1/4`$。允许随机程序交付具体的 $`i`$ 或返回未决，须对每个世界同时满足

~~~math
\begin{aligned}
\Pr(\text{交付某个 }u_i\lt0\text{ 的组})&\le\alpha,\\ \max_i u_i\ge g\quad\Longrightarrow\quad
\Pr(\text{交付某个 }u_i\ge0\text{ 的组})&\ge1-\beta.
\end{aligned}
\tag{2}
~~~

称后一行前提成立时为强世界。第一行对灰区也有效， $`u_i=0`$ 本身合格。

| 接口 | 一次付款得到什么 |
|---|---|
| 同层批次 | 先选至多 $`r`$ 个不同的 $`s`$ 元组，返回它们对同一个 $`A`$ 的命中位， $`1\le r\le N`$ |
| 完整影响集 | 返回 $`A`$ 本身 |
| 精查 | 付公开的 $`c_i\gt0`$，得到 $`u_i`$ 的精确值并可缓存。 $`c_i=\infty`$ 表示无此权限 |

前两行是两个分别研究的实验，一次新样本都定价为 1。不同批次独立，每批在见到本批任何结果前选完。预排程序可先抽随机种子确定付费序列，之后只能决定停止和输出。自适应程序可以改选下一项。分别优化所有路径的硬费用上限与逐世界期望再取上确界的费用。均计入灰区、未决路径及所有已发生的精查。不包含搭建观察接口、计算矩阵或执行最终动作的费用。

<a id="batch"></a>

## 2　陪同观察究竟改变了什么？

一批 $`S`$ 含至少两个同层组，若 $`A\ne\varnothing`$，组 $`H_i`$ 漏掉它恰好要求 $`H_i=B`$。故联合回答只有下面的取值。

| 结果 | 概率 |
|---|---|
| 全部漏掉 | $`d`$ |
| 仅 $`i`$ 漏掉， $`i\in S`$ | $`2\rho-u_i`$ |
| 全部命中 | $`1-d-\sum_{i\in S}(2\rho-u_i)`$ |

记 $`Z_i`$ 为仅 $`i`$ 漏掉的指示量。估计 $`\widehat u_i=2\rho-\overline Z_i`$ 时，每次的方差至多 $`3\rho`$。不同位置的协方差为 $`-(2\rho-u_i)(2\rho-u_j)`$，不能把它们当成独立样本。只剩一个待核候选时可以补任一不同的陪同组。若只许单组，改用命中频率减 $`1/2`$，方差量级为 1。

写 $`L=\ln(1/\beta)`$， $`A_0=\ln(1/\alpha)`$，并记

~~~math
v=v_r=\begin{cases}1/g^2,&r=1,\\ \rho/g^2,&r\ge2.\end{cases}
~~~

**定理 1。** 无精查时，硬费用与最坏期望费用在各自的程序类别里有相同量级，

~~~math
C_{\rm ad}\asymp v[(N/r)L+\ln(N/\alpha)],\qquad
C_{\rm pre}\asymp v\lceil N/r\rceil[L+\ln(N/\alpha)] .
\tag{3}
~~~

本文 $`\asymp`$ 只表示两侧有常数倍上下界。除另行指出，常数与参数无关。由一组变两组，固定误差额度下已有 $`1/\rho`$ 量级的节省。再把 $`r`$ 增大，主要减少遍历全部候选的批次数。这里 $`g`$ 也受 $`\rho`$ 约束，不能把 $`1/g^2`$ 固定后单独取极限。

### 2.1　确定长度的上界

共享时 Bernstein 界给出，用 $`n`$ 次新样本，对 $`0\lt x\le\rho`$ 有

~~~math
\Pr(|\widehat u_i-u_i|\ge x)
\le 2\exp\{-nx^2/(6\rho+2x/3)\}.
\tag{4}
~~~

单组时可用 Hoeffding 界。以下用足够大的常数倍取整，具体可将需要的单项失败率 $`\delta`$ 代入 $`n=\lceil8v(g/x)^2\ln(2/\delta)\rceil`$。预排把候选划成至多 $`r`$ 个一批，必要时补陪同，按 $`x=g/2,\ \delta=\min(\alpha,\beta)/(2N)`$ 重复。选估计值最大的组，至少到 $`g/2`$ 才交付。由并界，所有估计误差同时小于 $`g/2`$ 的失败率至多 $`\min(\alpha,\beta)/2`$。在成功事件上，没有负项过线，且强世界至少有一项过线。这同时保证两条要求，即使 $`\beta`$ 远小于 $`\alpha`$。

自适应用[中位淘汰法](https://www.jmlr.org/papers/volume7/evendar06a/evendar06a.pdf#page=10)的以下版本。若第 $`l`$ 轮仍多于 $`r`$ 个候选，按同样方式分批，取

~~~math
x_l=(g/32)(3/4)^{l-1},\qquad
\delta_l=\beta/2^{l+2}\quad(l\ge1).
~~~

每项误差超过 $`x_l`$ 的概率至多 $`\delta_l/4`$，保留估计值较高的上取整一半。当前最大真值项被严重低估的概率至多 $`\delta_l/4`$。由 Markov 界，严重高估的项数达到保留数的概率至多 $`\delta_l/2`$。其余情况下若最大真值项被淘汰，保留者中仍有一个真值距它至多 $`2x_l`$。全程损失至多 $`\sum_l2x_l=g/4`$，失败率至多 $`\beta/4`$。这些判断均条件于历史，不需同批独立。

淘汰阶段第 $`l`$ 轮批数至多为常数倍 $`N/(r2^{l-1})`$。用 $`\sum_l(8/9)^{l-1}(L+l)=O(L)`$，费用至多 $`O(vNL/r)`$。剩余至多 $`r`$ 项，再用一批重复的新样本，取 $`x=g/4,\ \delta=\min(\alpha,\beta)/(4r)`$，仍以 $`g/2`$ 为交付线。给定淘汰历史，末批任一估计误差达到 $`g/4`$ 的概率至多 $`\min(\alpha,\beta)/4`$。误交付只可能发生在这个坏事件上。强世界若淘汰成功，仍有一项真值至少 $`3g/4`$，合计交付失败率至多 $`\beta/2`$。得 (3) 上界。

### 2.2　下界只看真实的一次联合回答

令 $`W_0`$ 全部 $`u_i=-g`$， $`W_i`$ 只把第 $`i`$ 项变为 $`+g`$。若本批不含 $`i`$，分布完全相同。含 $`i`$ 且批量至少二时，只有两格改变 $`2g`$，分母分别至少为 $`\rho`$ 和 $`1/4`$。由相对熵不超过卡方散度，双向相对熵至多常数倍 $`1/v`$。单组的伯努利观察也满足相应上界，包括允许共享却只问一组时。

记 $`T_i`$ 为含 $`i`$ 的新样本数， $`T`$ 为全部新样本数，逐路径 $`\sum_i T_i\le rT`$。用相对熵的链式法则与事件上的数据处理，任一可由停时记录判断的事件 $`E`$ 满足

~~~math
\operatorname{kl}(\Pr_0(E),\Pr_i(E))\le C\,\mathbb E_0 T_i/v .
\tag{5}
~~~

交换两个世界亦成立。有限截断后逐次条件求和再取极限即可，随机种子初始分布相同。可对照 [Kaufmann、Cappé 与 Garivier 的换测度引理](https://jmlr.org/papers/volume17/kaufman16a/kaufman16a.pdf#page=7)。这里把整批作为一次观察。

取不交付 $`i`$ 的事件，两侧概率至少 $`1-\alpha`$ 与至多 $`\beta`$，得 $`\mathbb E_0T_i\gtrsim vL`$，同时求和得第一项。再令 $`q_i=\Pr_0(\text{交付 }i)`$， $`\sum_iq_i\le\alpha`$。取 $`q_i\le\alpha/N`$ 的项，反向比较交付 $`i`$ 的事件得 $`\mathbb E_i T\gtrsim v\ln(N/\alpha)`$。这里用的基本估计为，对固定 $`p_*\gt1/4`$，当 $`p\ge p_*,q\le1/4`$ 时 $`\operatorname{kl}(p,q)\gtrsim\ln(1/q)`$，可由 $`p\ln(1/q)-\ln2`$ 与紧区间的正下界拼接。

预排的最坏期望若为 $`B_0`$，在下一笔会超过 $`8B_0`$ 前改回未决，强世界成功率损失至多 $`1/8`$。按种子固定并补齐预算前缀，只为下界使用，程序原先停下后的数据不给它。每个 $`i`$ 的前缀样本数 $`n_i`$ 分布与世界无关。反向比较交付 $`i`$ 得 $`\mathbb E n_i\gtrsim v\ln(1/q_i)`$。求和用凸性，再用每批出现至多 $`r`$ 项及每项至多一次，得 (3) 的另一半。 $`\square`$

<a id="prices"></a>

## 3　先缩短名单，再花钱精查

令 $`S_c=\sum_i c_i`$， $`c_*=\max_i c_i`$， $`M_c=\sum_i\min(1,c_i/v)`$，用 $`c_{(1)}\ge\cdots\ge c_{(N)}`$ 表示降序。

**定理 2。** 同层批次加异价精查，硬费用和最坏期望费用各自都满足 $`C_{\rm ad}\asymp\mathcal D(v,r)`$， $`C_{\rm pre}\asymp\mathcal P(v,r)`$，其中

~~~math
\begin{aligned}
\mathcal D(v,r)={}&\min(S_c,vL)+
\sum_i\min(c_i,vL/r)\\ &+v\ln(1+M_c)+\min(c_*,vA_0),\\ \mathcal P(v,r)={}&\min_{0\le n\le N}
\left[\sum_{i\gt n}c_{(i)}
 +\left\lceil n/r\right\rceil v(L+\ln(n/\alpha))\right].
\end{aligned}
\tag{6}
~~~

$`n=0`$ 时第二项定义为零。例如 $`r=N`$，错误额度固定， $`c_i=v\ln N/N`$。自适应仅需 $`\Theta(v\ln\ln N)`$，预排仍需 $`\Theta(v\ln N)`$。后者在 $`n\lt N/2`$ 时已由精查项保证， $`n\ge N/2`$ 时由抽样项保证。此时可见的随机样本一样，改选精查对象本身就有价值。

### 3.1　带硬上限的自适应程序

若 $`S_c\le vL`$ 则全查。否则先精查 $`c_i\le vL/r`$ 的所有项，有合格项即可结束。对剩下的做第 2.1 节的淘汰，直至至多 $`r`$ 项。已付款及淘汰费由 (6) 前两项的常数倍覆盖。若无剩余且未找到合格项，返回未决。

对幸存者同批重新抽样，以 $`x=g/8,\ \delta=\beta/[16(1+M_c)]`$ 控制每项估计误差，标记估计值至少 $`g/2`$ 的项。

1. 对 $`c_i\lt v`$ 的已标记者依次精查，遇合格即停。此段限付 $`2v`$，下一笔将超限就返回未决。真负项被误标的期望总价至多 $`\delta\sum_{c_i\lt v}c_i\le\beta v/16`$。超出 $`v`$ 的概率至多 $`\beta/16`$，再加第一份合格结果仍能放进 $`2v`$。
2. 对 $`c_i\ge v`$ 的已标记者取估计最高者。共至多 $`M_c`$ 个高价候选，它们的误差可同时控制。若有低价强幸存者，只需该固定一项未漏标。若最好的幸存者在高价端，其真值至少 $`3g/4`$ 时，选中的高价者真值至少 $`g/2`$。
3. 最后这一个高价候选，用精查或独立新批中较便宜者验证。抽样时以 $`g/4`$ 为交付线，误差半宽 $`g/4`$，失败率取 $`\min(\alpha,\beta/8)`$。若无候选或未通过则未决。

所有统计交付都经过独立的最后核验，灰区误交付至多 $`\alpha`$。把淘汰、标记、超支和末检失败率相加不超过 $`\beta`$。末检费至多常数倍 $`\min(c_*,vA_0)+vL`$。预排上界直接精查最便宜的 $`N-n`$ 项，另 $`n`$ 项使用第 2.1 节预排法。

### 3.2　精查会直接暴露世界，必须在回答前截断

记最坏期望为 $`B_0`$。在 $`W_0,W_i`$ 间比较时，记录到首次请求精查 $`i`$ 为止，**保留请求标志，不接收这次答案**。其余精查在两个世界中完全相同，故 (5) 对截断记录仍成立。

- 若 $`W_0`$ 下请求精查 $`i`$ 的概率至少 $`1/8`$，该点精查费的期望至少 $`c_i/8`$。否则「不精查 $`i`$ 且不交付 $`i`$」在 $`W_0`$ 下概率至少 $`5/8`$，在 $`W_i`$ 下至多 $`\beta`$。因此 $`\mathbb E_0T_i\gtrsim vL`$。在同一个 $`W_0`$ 下求和，用 $`\sum T_i\le rT`$ 得 (6) 的第二项。若所有位置精查概率都高则支付 $`S_c/8`$，否则某一位置要求 $`\Omega(vL)`$ 个样本，给第一项。
- 对最高价位置的 $`W_i`$，若请求该精查的概率不小于 $`1/8`$，费用已够。否则「未精查而交付 $`i`$」在 $`W_i`$ 下至少 $`5/8`$，在 $`W_0`$ 下至多 $`\alpha`$，反向用 (5) 给第四项。
- 令 $`q'_i=\Pr_0(\text{请求精查 }i\text{ 或交付 }i)`$，在 $`W_i`$ 下对应概率至少 $`1-\beta`$。再反向用 (5)，得普适常数 $`c,C\gt0`$ 使 $`q'_i\ge c\exp(-CB_0/v)`$。所以

~~~math
cvM_c\exp(-CB_0/v)
\le\sum_i\min(c_i,v)q'_i\le B_0+\alpha v .
~~~

当 $`M_c`$ 足够大时，这迫使 $`B_0\gtrsim v\ln(1+M_c)`$，否则右端仅为对数级，左端至少为平方根级。 $`M_c`$ 有界时由第一项及 $`S_c\ge v M_c`$ 即得。四项取最大与相加只差常数倍。

**预排下界的两个不同事件。** 按随机种子补齐 $`8B_0`$ 预算前缀。把前缀里安排精查的概率至少 $`1/4`$ 的位置放入 $`E`$，则 $`\sum_{i\in E}c_i\le32B_0`$。对其余 $`n`$ 个位置，按原程序的停时和前缀逐项比较。

- 在前缀内自然停下、没有精查 $`i`$ 且交付 $`i`$，在 $`W_i`$ 下概率至少 $`1-\beta-1/8-1/4\ge3/8`$。在 $`W_0`$ 下这 $`n`$ 个事件互斥，总概率至多 $`\alpha`$。逆向比较并求和，至少要 $`\Omega(nv\ln(n/\alpha))`$ 个位置观察。
- 在前缀内自然停下、没有精查 $`i`$ 且未交付 $`i`$，在 $`W_0`$ 下概率至少 $`1-\alpha-1/8-1/4\ge3/8`$，在 $`W_i`$ 下至多 $`\beta`$。由 (5)，前缀每项还需 $`\Omega(vL)`$ 个观察。人为截断的未决不能算进这个事件。

两事件均可在精查回答前判定是否发生。按总量除以 $`r`$ 和每项单独需要的量取大，再用 $`E`$ 至少要付等量最廉价项的费用，得 $`\mathcal P`$ 的下界。 $`\square`$

<a id="full"></a>

## 4　完整影响集比同层全部回答多了什么？

当 $`A\ne\varnothing`$ 且 $`|B|\lt s`$，同层所有候选都命中。直接看到 $`A`$ 时，不同的 $`B`$ 仍能区分，它们的概率仍含有参数信息。定义

~~~math
G=\rho\sum_{|B|\le s}\frac{w_Bw_B^\top}{a_{|B|}},\quad
K=G_{ii},\qquad \sigma=(G^{-1})_{ii}.
\tag{7}
~~~

由对称性两种对角元都与 $`i`$ 无关。第 $`s`$ 层贡献 $`I/2`$，故 $`G`$ 正定。 $`G`$ 是原子概率线性变化在基准分布下的加权内积矩阵。

**定理 3。** 只许看完整 $`A`$，不准精查。最小硬费用和最小最坏期望费用均为

~~~math
\Theta\left(\frac{\rho\sigma}{g^2}[\ln(N/\alpha)+L]\right).
\tag{8}
~~~

**上界。** 看到非空 $`A`$ 时返回估计向量 $`Y=\rho G^{-1}w_B/a_{|B|}`$，空影响集时取零。由 $`\sum_Bw_B=0`$ 及 (1)，

~~~math
\mathbb E_uY=u,\qquad
\mathbb E_u YY^\top\preceq2\rho G^{-1}.
~~~

逆矩阵元素绝对值至多 $`\sigma`$。对 $`B\ne\varnothing`$， $`w_B`$ 的非零项数为 $`a_{|B|}/(2\rho)`$。对 $`B=\varnothing`$， $`\rho N/a_0\lt1/2`$。故 $`|Y_i|\le\sigma/2`$。对 $`0\lt x\le\rho`$，样本均值误差达到 $`x`$ 的概率至多 $`2\exp(-c n x^2/(\rho\sigma))`$。用第 2.1 节最后的阈值法即可。充分样本数量级不会小于一，因 $`K\le2^s`$ 且 $`K\sigma\ge1`$。

<a id="spectrum"></a>

## 5　为什么最难的方向会同时改变很多组？

### 5.1　谱和重数

令 $`h=\min(s,m-s)`$，约定非法下指标的组合数为零。对 $`0\le j\le h`$， $`G`$ 的特征值和对应空间维数为

~~~math
\lambda_j=\rho\sum_{b=j}^s
\frac{\binom{s-j}{b-j}\binom{m-b-j}{s-b}}{a_b},\qquad
d_j=\binom mj-\binom m{j-1},\qquad
\sigma=\frac1N\sum_{j=0}^h d_j/\lambda_j .
\tag{9}
~~~

这是[包含矩阵的谱公式](https://arxiv.org/pdf/0902.4367#page=12)的应用。为说明归一化，令 $`W_b`$ 为行标 $`b`$ 元组、列标 $`s`$ 元组的包含矩阵，则 $`G=\rho\sum_b W_b^\top W_b/a_b`$。在 $`s`$ 元层上以 $`f_J(H)={\bf1}_{\{J\subseteq H\}}`$， $`|J|=j`$，张成空间 $`U_j`$。这些空间嵌套， $`j\le h`$ 时维数为 $`\binom mj`$。事实上若所有 $`s`$ 元组上的包含和恒零，交换一个内点与一个外点，得到删去两编号的 $`s-1`$ 层上 $`j-1`$ 阶系数差的包含和恒零。由 $`j=0`$ 开始归纳，所有相邻系数相等，再用原和为零即全为零。

对 $`|J|=j`$，直接计数得

~~~math
(W_b^\top W_b f_J)(H)=
\sum_{\substack{D\subseteq H\\|D|=b}}
\binom{m-b-j+|D\cap J|}{m-s}.
~~~

按 $`|D\cap J|`$ 用 Vandermonde 展开，含 $`\binom{|D\cap J|}{i}`$ 的项求和产生 $`\binom{s-i}{b-i}\binom{|H\cap J|}{i}`$。除 $`i=j`$ 外均落入 $`U_{j-1}`$，而 $`i=j`$ 的系数正是 (9) 中的组合数乘积。由对称性取 $`U_j\cap U_{j-1}^\perp`$ 即得。 $`U_h`$ 已有维数 $`N`$。逐项看 $`\lambda_j`$ 随 $`j`$ 不增，最小值重数至少 $`d_h\ge N/(h+1)`$。

### 5.2　把其他未知参数也当作可以变化的量

令 $`u^0=-\delta\mathbf1`$， $`\delta\gt0`$ 足够小，在 (7) 中将分母换成 $`y_B(u^0)`$ 得 $`G_0`$。按 (1) 有 $`G_0\asymp G`$（二次型意义）。记 $`\sigma_0=(G_0^{-1})_{ii}`$， $`R_0=G_0^{-1}/\sigma_0`$。取备择

~~~math
u^{(i)}=u^0+(g+\delta)R_0 e_i .
~~~

第 $`i`$ 项恰为 $`g`$。正定且对角为一，非对角元素的绝对值都严格小于一。对固定尺寸，利用 $`\delta=0`$ 处的严格余量与连续性，可取充分小的正有理 $`\delta\le g`$，使所有备择仍在盒中，包括 $`g=\rho`$。其他项可以也合格，故这里只比较是否交付。

单次在备择 $`i`$ 下相对基准的似然比记作 $`L_i`$。由 (1) 和矩阵定义直接消去 $`G_0`$，

~~~math
\mathbb E_0[(L_i-1)(L_j-1)]
=\frac{(g+\delta)^2}{\rho\sigma_0}(R_0)_{ij}.
\tag{10}
~~~

对角给出卡方散度。由原子概率之比有常数界，反向相对熵也至多是常数倍 $`g^2/(\rho\sigma)`$。比较未决事件即得 (8) 中 $`L`$ 项。

### 5.3　均匀混合备择

将费用截在最坏期望 $`B_0`$ 的八倍，未成功则改为未决，补齐 $`n=\lfloor8B_0\rfloor`$ 份样本。**先选同一个备择，再在其下抽全部样本。** 设 $`z=n(g+\delta)^2/(\rho\sigma_0)`$。由乘积似然及 (10)，

~~~math
\chi^2(P_{\rm mix},P_0)
\le N^{-2}\sum_{i,j}(\exp(z(R_0)_{ij})-1)
\le \frac{\|R_0\|_{\rm op}}{N}(\exp z-1).
\tag{11}
~~~

末步用 $`|x|\le1`$ 时 $`\exp(zx)-1\le zx+(\exp z-1-z)x^2`$，以及矩阵元素和、平方和均至多 $`N\|R_0\|_{\rm op}`$。 $`G_0`$ 的各层分母仍然只依大小，故 (9) 的重数论证给 $`\|R_0\|_{\rm op}\le h+1`$。交付事件在混合下至少 $`1-\beta-1/8`$，在基准至多 $`\alpha`$，由柯西不等式卡方散度至少为常数倍 $`1/\alpha`$。因 $`h\le\log_2N`$，(11) 给出 $`B_0\gtrsim(\rho\sigma/g^2)\ln(N/\alpha)`$，证毕。 $`\square`$

**两个对照。** $`s=m-1`$ 时 $`N=m`$， (9) 的非常数特征值为

~~~math
\lambda_1=\sum_{b=1}^{m-1}\frac{\binom{m-2}{b-1}}{2(m-b)}
=\frac{2^{m-1}-1}{2(m-1)} .
~~~

分母是 $`2(m-1)`$。 $`m=2,3`$ 分别给 $`1/2,3/4`$。所以 $`\sigma=\Theta(m/2^m)`$，只看同层全部回答相对直接看 $`A`$ 需要 $`\Theta(2^m/m)`$ 倍费用。反之，若 $`s\le(1/2-\zeta)m`$， $`\zeta\gt0`$ 固定，则

~~~math
K=\rho/a_0+\frac1{2N}\sum_{b=1}^s\binom mb=O_\zeta(1).
\tag{12}
~~~

配合 $`1/K\le\sigma\le2`$，两种观察费同阶。式 (12) 的等式对全部 $`s`$ 有效，亦可由 $`G`$ 对角所含至多 $`2^s`$ 个各不超过 1 的项得到 $`K\le2^s`$。

<a id="permutation"></a>

## 6　同样多的昂贵精查，为什么放在不同位置会差指数倍？

现在允许完整影响集与异价精查同时存在。将 (6) 分别代入

~~~math
v_-=\frac{\rho}{Kg^2},\qquad v_+=\frac{\rho\sigma}{g^2},\qquad r=N .
~~~

前者给自适应与预排的常数倍下界，后者给相应上界。下界只改第 $`i`$ 个参数，单次相对熵至多 $`Cg^2 K/\rho`$，可在它的精查回答前截断。上界用第 4 节估计量代替批次估计。 $`K\sigma`$ 有界时即匹配，包含第 5 节的两个对照范围。一般不能照搬 (10) 的方向，因为只要精查另一个也变化的参数，就可能泄露整个备择。

**定理 4（价格排列）。** 令 $`m`$ 沿 320 的倍数增长，

~~~math
s=3m/5,\quad k=s+1,\quad l=m/64,\quad n=2^l,\quad g=\rho .
~~~

两项错误额度固定。候选中恰好 $`n`$ 个精查价为 $`N^3/\rho`$，其余均为 1。令 $`E`$ 为贵价组的集合。存在两种安排，使预排与自适应、硬费用与最坏期望四种口径下各自均有

~~~math
C_{\rm spread}=\Theta(v_-\ln n),\qquad
C_{\rm cube}=\Omega\big(v_-(144/143)^l\ln n\big).
\tag{13}
~~~

两种安排都另有匹配式 $`C=\Theta(\rho\sigma_E\ln n/g^2)`$， $`\sigma_E`$ 是主子矩阵 $`G_{EE}`$ 求逆后的共同对角。式 (13) 只给比值的指数下界，不断言底数最优。

### 6.1　先把已知坐标扣掉

上界先买完 $`E^c`$。下文两种 $`E`$ 都在某个保持 $`E`$ 的编号置换群下传递，因此逆对角相等。完整样本非空时先取 $`\rho G_{EE}^{-1}w_{B,E}/a_{|B|}`$，空影响集时先取零。对样本均值必须再减

~~~math
G_{EE}^{-1}G_{E,E^c}u_{E^c}.
~~~

由 (1) 这给 $`u_E`$ 的无偏估计，减常数不影响方差。第 4 节的方差与幅度证明仍适用，故费用 $`O(N+\rho\sigma_E\ln n/g^2)`$。因 $`1/K\le\sigma_E\le2,\ K\le2^s`$，可吸收 $`N`$，充分费用为 $`o(N^3/\rho)`$。

相应下界在任何一次贵价精查的答案返回前截断。具体地，若最坏期望已达贵价的 $`1/8`$，目标下界已成立。否则取八倍期望硬截断，完全看不到贵价回答。以下备择只在 $`E`$ 上变化，廉价答案相同。故可用截断交付事件，强世界仍至少有 $`5/8`$ 的成功率。

### 6.2　分散的贵价组

用 $`m/5`$ 个固定编号和 $`2m/5`$ 对可选编号，每对取一个。以 $`l`$ 维二元向量的线性像指定选择。存在单射使不同选择至少错开 $`m/10`$ 对。对随机二元矩阵，每个固定非零向量映成重量小于 $`m/10`$ 的概率至多 $`\exp(-m/20)`$，乘 $`2^l`$ 后趋零。线性像上的平移由相应的对内交换实现，故传递。

把 (12) 的各层贡献除以 $`K`$ 作概率权重。对互缺 $`a`$ 个编号的两组，第 $`b`$ 层的非对角与对角之比为

~~~math
\binom{s-a}b/\binom sb\le(1-a/s)^b.
~~~

在 $`b\ge m/4`$ 时至多 $`(5/6)^{m/4}`$，其余层总权至多 $`O(\exp(-m/8))`$，由公平二项尾及 $`s=3m/5`$ 得到。空补集项也满足该上界，因为 $`2N\rho/a_0=O(2^{-s})`$。乘 $`n-1`$ 仍趋零。所以 $`G_{EE}`$ 的所有特征值为 $`K(1+o(1))`$。单项改变的备择只在贵组中选，用交付具体编号的事件及 $`\sum q_i\le\alpha`$ 即给 (13) 第一式的下界。

### 6.3　集中在一个二选一立方体

用 $`s-l`$ 个固定编号和 $`l`$ 对可选编号，每对取一个，取尽所有选择。对任意目标点 $`i`$，按相异选择的对数 $`\operatorname{dist}`$ 定义

~~~math
z_H=(-1/12)^{\operatorname{dist}(H,i)}\quad(H\in E).
~~~

计算 $`z^\top G_{EE}z/K`$。从目标组均匀抽 $`b`$ 个编号，令 $`T`$ 为所触及的可变对数。给定所触及的这些对，包含矩阵只要求两组在这些对上取相同值。各触及对在平方和中贡献 $`1+1/144`$，未触及对贡献 $`(1-1/12)^2`$。故归一化二次型为按 (12) 权重平均的

~~~math
\mathbb E(145/144)^T(121/144)^{l-T}
\le \left(121/144+b/(6s)\right)^l .
\tag{14}
~~~

确切地说，将每对的因子写成 $`121/144+{\bf1}_{\rm touched}/6`$，乘开后任意指定 $`j`$ 对均被抽中的概率为下降阶乘比 $`(b)_j/(s)_j\le(b/s)^j`$。若 $`b\le11m/20`$，(14) 不超过 $`(143/144)^l`$。余层总权 $`O(\exp(-m/200))`$，即使乘 $`(145/144)^l`$ 仍可被前一界吸收。

取公共负世界全为 $`-g/72`$，备择在 $`E`$ 上加 $`(73g/72)z`$。目标变为 $`g`$，其余仍严格负，均在盒内。由基准原子概率的倍数界，单次相对熵至多常数倍

~~~math
\frac{g^2}{\rho} z^\top G_{EE}z
=O\left(\frac{(143/144)^l}{v_-}\right).
~~~

现在有唯一合格项，仍用具体交付事件，得到 (13) 第二式。

### 6.4　两个安排各自的匹配下界

在一个传递的贵价集合上，若 $`\|G_{EE}^{-1}\|_{\rm op}/\sigma_E=O(n^{1-c})`$ 对某个固定 $`c\gt0`$ 成立，则第 5.2、5.3 节的逆列混合证明可只改 $`E`$。基准仍可取全部 $`-\delta`$。廉价位置在全部备择保持基准值，限制后的 $`G_0`$ 与 $`G_{EE}`$ 仍在常数倍内，传递性保持。把 (11) 的 $`N`$ 换为 $`n`$，右端系数为 $`O(n^{-c})`$，得到 $`\Omega(\rho\sigma_E\ln n/g^2)`$。这里沿用第 6.1 节的贵价截断与廉价总费条件。

分散安排显然符合。集中安排中，固定一层，把包含核按触及的可变对集合分解，每项都是按投影相等分块的半正定矩阵。触及全部 $`l`$ 对的一项就是单位阵。对 $`b\ge m/2`$，其系数 $`(b)_l/(s)_l\ge(3/4)^l`$。这些层的总权有正常数下界。因此最小特征值至少为常数倍 $`K(3/4)^l`$，结合 $`\sigma_E\ge1/K`$，得所需比值 $`O((4/3)^l)`$，指数 $`\log_2(4/3)\lt1`$。 $`\square`$

<a id="approx"></a>

## 7　没有闭式时，如何逼近最小最坏期望费用？

**命题 5（有限规划证书）。** 设参数界、 $`g,\alpha,\beta`$ 和有限价格均为正有理数。允许有限种单位价带噪观察，每种是 (1) 的一次新抽样经过固定有限值映射（也可为已知有理随机核），以及逐项正价精查。允许程序内部随机化。先给出一份已验证的有限程序，硬费用上界 $`U\gt0`$，错误额度不超过 $`\alpha/4,\beta/4`$。对于预排问题，这份程序也须是预排的。则对任意有理 $`\xi\gt0`$，最小最坏期望费用的下确界可用有限有理线性规划夹在宽度至多 $`\xi`$ 的区间内，并交付达到上端的程序。

证明。取有理数 $`0\lt\tau\le\min(1/4,\xi/(6U))`$ 及整数 $`M_0\ge\max(U,8U/(\tau\beta))`$。若最坏期望至多 $`U`$，在下一笔会超过 $`M_0`$ 前改为未决，功效损失至多 $`U/M_0`$。这给出放宽功效后的下界问题。

建包含 $`-\rho,0,g,\rho`$ 的有理网格，最大间距 $`a`$。逐项向下取网格点保留了「严格负」「非负但弱」「至少为 $`g`$」三种类别。枚举路径费用至多 $`M_0`$ 的所有确定树，预排时只枚举固定序列加停止规则。目录有限、最小正价存在、网格精查结果有限，因此树集有限。对各树的混合权重做线性规划，在每个网格世界限制误交付不超过 $`\alpha`$，在强世界限制成功率至少 $`1-\beta-U/M_0`$，最小化所有网格世界期望费的最大值，记其值为 $`L_\xi`$。任一原程序在网格上截断后都能通过预抽全部随机币写成这样的混合（对费用超过 $`U`$ 的程序只需用已知方案替代），故 $`L_\xi`$ 是下界。

反向执行时，把精查结果先向下取到相同网格，带噪观察照常。每个坐标只改变 $`2^s`$ 个原子，单次总变差至多 $`N2^{s-1}a`$，后处理不增大。逐步耦合至第一次分叉，精查不会造成分叉，路径中最多有 $`M_0`$ 次带噪观察。故总变差至多 $`\delta=M_0N2^{s-1}a`$，期望费增加至多 $`M_0\delta`$。选网格使

~~~math
\delta\le\min\{\tau\alpha/8,\tau\beta/8,\xi/(3M_0)\}.
~~~

最后以概率 $`\tau`$ 执行原有高可靠程序，其余执行规划所得程序。两种错误分别至多 $`(1-\tau)(\alpha+\delta)+\tau\alpha/4`$ 和 $`(1-\tau)(\beta+U/M_0+\delta)+\tau\beta/4`$，均不超过原额度。费用至多 $`L_\xi+M_0\delta+\tau U\le L_\xi+\xi`$。保存对偶可行解、原树混合与耦合余量即可独立核证。 $`\square`$

这个构造的规模可能极大。它用了一份有严格余量的初始程序。对已证接口可以用第 2、4 节的上界生成它。改变为任意精确实数观察或缺少可靠初始方案，证明不能直接照搬。它也没有给出硬预算的同精度逼近，因为混合中小概率分支仍要有足够硬预算。

<a id="stop"></a>

## 8　提前停止与不同大小的组

**可以反复查看的区间。** 对共享批次，先分 $`\sum_i\delta_i\le\delta`$， $`\delta_i\gt0`$。第 $`i`$ 个组第 $`n`$ 次有效出现后取

~~~math
t_{i,n}=\ln\frac{2n(n+1)}{\delta_i},\qquad
b_{i,n}=\sqrt{6\rho\,t_{i,n}/n}+2t_{i,n}/(3n).
~~~

将 $`\widehat u_i\pm b_{i,n}`$ 与原盒和已有区间相交。零次保留原盒，精查直接交单点。批次在本次回答前决定，因此可按各组自己的有效抽样次数用条件 Bernstein 界。若某组早停未满 $`n`$ 次，可在理论上用独立新批补至 $`n`$ 次，早先已观测值不变。对 $`i,n`$ 取并界，所有区间同时正确的概率至少为 $`1-\delta`$。

- 某下端非负即可交付。所有上端严格小于 $`g`$ 说明没有强项，所有上端严格小于零才说明没有合格项。
- 区间冲突时报告证据不一致。预算耗尽且未证实时返回未决。若要同时满足 (2) 的功效，必须另保留足够预算及失败额度，不能只靠区间不误交付。
- 在[第十一篇的特定保护系统](./11-observation-and-prices.md#bridge)中，开始操作前可退回任意固定 $`k`$ 元组，其覆盖量为 $`1/2+2\rho`$。相比 $`s`$ 元组名义多四步。已经开始操作时需按当前状态重计。统计错误事件也不能写成确定成功。

**改变允许的组大小。** 若同批允许任意子集，两个命中位的分布只依赖两集合及其并的覆盖量，其中至多两个不同的 $`s`$ 元组。这两问的量级仍如同层情形，因为受影响的非零概率格至少含有一个质量不小于 $`\rho`$ 的原子。若 $`r\ge m`$ 则用全部单点就得到完整影响集，不能再套同层下界。

当 $`s+1\le r\lt m`$，预排可独立均匀选择 $`r`$ 个编号，逐个询问单点。同一次回答可对选中的全部 $`\binom rs`$ 个 $`s`$ 元组识别独有漏保，因总有一个额外编号可区分空影响集。每组入选概率 $`\binom rs/N`$，由有效次数的二项下尾和 (4)，无精查的充分费用为

~~~math
O\left(\frac{N}{\binom rs}\frac{\rho}{g^2}[\ln(N/\alpha)+L]\right).
~~~

当 $`s`$ 固定，这也是预排的量级。任一批回答的分布由各子批全部漏掉的概率按容斥决定，只有并集为 $`s`$ 元时才涉及可变量。这样的并集至多用 $`s`$ 个集合即可生成，故每批至多涉及 $`\sum_{j=1}^s\binom rj=O_s(\binom rs)`$ 项。单项改变的相对熵不超过完整影响集的上界 $`O_s(g^2/\rho)`$。用第 2.2 节的前缀计数即得必要性。随维数增长的任意组大小与自适应批次仍需另作分析。

<a id="verify"></a>

## 9　可复算的矩阵与概率表

以下两段均可单独用 Python 3.10+ 运行，需保留断言。第一段从原子有理权重形成矩阵，直接求逆并与谱的迹及逆迹比较。随后遍历四组尺寸的全部符号端点。逐个子批的复算在 $`(5,3)`$ 时只取前八个世界，其他尺寸全取。输出的 12,616 是世界与子批的组合数。

~~~python
from itertools import product,combinations
from math import comb
from fractions import Fraction as F
from collections import Counter
def inv(G):
    M=len(G);a=[r[:]+[F(i==j)for j in range(M)] for i,r in enumerate(G)]
    for i in range(M):
        v=a[i][i]; assert v
        a[i]=[z/v for z in a[i]]
        for j in range(M):
            if i!=j and a[j][i]:
                c=a[j][i]
                a[j]=[z-c*t for z,t in zip(a[j],a[i])]
    assert all(row[i]==1 for i,row in enumerate(a))
    return [r[M:] for r in a]
def bas(m,s):
    M=(1<<m)-1;sets=[j for j in range(M+1) if j.bit_count()==s];N=len(sets)
    rate=8*(s+1)*N*(1<<s)
    d=rate//2-2
    b=[j for j in range(M)if j.bit_count()<=s]
    cnt={j:2*sum(j&~h==0 for h in sets) for j in b if j}
    cnt[0]=rate-d-sum(cnt.values())
    return M,sets,N,rate,d,b,cnt
def make(m,s):
    M,sets,N,rate,d,bs,cnt=bas(m,s)
    G=[[sum(F(1,cnt[b]) for b in bs if not b&~x and not b&~y) for x in sets]for y in sets]
    H=inv(G);psi=H[0][0]
    assert all(H[i][i]==psi for i in range(N))
    assert all(sum(x*y for x,y in zip(X,Y))==(i==j) for i,X in enumerate(G) for j,Y in enumerate(H))
    k=min(s,m-s)
    vals=[sum(F(comb(s-j,u-j)*comb(m-u-j,s-u),cnt[(1<<u)-1]) for u in range(j,s+1)) for j in range(k+1)]
    dims=[comb(m,u)-(comb(m,u-1) if u else 0) for u in range(k+1)]
    assert sum(d/v for d,v in zip(dims,vals))==N*psi
    assert sum(x*x for r in H for x in r)<=N*(k+1)*psi*psi
    assert sum(d*v for d,v in zip(dims,vals))==N*G[0][0]
    if k==1 and s==m-1:
        assert vals[1]==F(2**(m-1)-1,2*(m-1))
        assert vals[1]!=F(2**(m-1)-1,2*m)
    print('matrix',m,s,N,vals[-1])
for m,s in [(3,1),(4,2),(5,3),(5,4),(6,3),(6,4),(6,5),(8,7),(10,9),(2,1),(3,2),(4,3)]:
    make(m,s)
def prob(m,s):
    M,hs,N,rate,d,bs,cnt=bas(m,s)
    coeff=[[(-1)**(s-b.bit_count()+1) if not b&~x else 0 for x in hs] for b in bs]
    def masses(args):
        y={M^b:cnt[b]+sum(v*r for v,r in zip(args,row)) for b,row in zip(bs,coeff)};y[0]=d
        assert min(y.values())>0 and sum(y.values())==rate
        val=[sum(yt for t,yt in y.items()if not t&x) for x in range(M+1)]
        assert all(rate//2-a==val[x] for x,a in zip(hs,args))
        return y,val
    return M,hs,N,rate,d,masses
num=0
for m,s in [(3,1),(4,2),(5,3),(5,4)]:
    M,hs,N,rate,d,fn=prob(m,s)
    worlds=batches=0
    for u in product((-1,1),repeat=N):
        y,val=fn(u);worlds+=1
        signature={a:sum(1<<i for i,x in enumerate(hs) if a&x==0)for a in y}
        complete=Counter()
        for a,mass in y.items():complete[signature[a]]+=mass
        assert len(complete)==N+2 and complete[(1<<N)-1]==d and all(complete[1<<i]==2-x for i,x in enumerate(u))
        if (m,s)==(5,3)and worlds>8:continue
        for subset in range(1,1<<N):
            if subset.bit_count()<2:continue
            seen=Counter()
            for a,z in complete.items():seen[a&subset]+=z
            assert len(seen)==subset.bit_count()+2 and seen[subset]==d and all(seen[1<<i]==2-u[i] for i in range(N)if subset>>i&1)
            batches+=1
    num+=batches
    print('batches',m,s,worlds,batches)
assert num==12616
print('total',num)
~~~

~~~text
matrix 3 1 3 1/2
matrix 4 2 6 1/2
matrix 5 3 10 2/3
matrix 5 4 5 15/8
matrix 6 3 20 1/2
matrix 6 4 15 11/12
matrix 6 5 6 31/10
matrix 8 7 8 127/14
matrix 10 9 10 511/18
matrix 2 1 2 1/2
matrix 3 2 3 3/4
matrix 4 3 4 7/6
batches 3 1 8 32
batches 4 2 64 3648
batches 5 3 1024 8104
batches 5 4 32 832
total 12616
~~~

第二段对集中安排按距离形成径向矩阵。二元立方体上的字符向量 $`(-1)^{x\cdot f}`$ 将其对角化，按频率重量合并特征值。代码中的 `eig` 对距离 $`d`$ 与相交数 $`b`$ 求和，`energy` 对方向 $`z`$ 的逐位乘积作同一变换。前四组另用直接求逆和逐字符回代。显式分散例将 $`l`$ 位向量与全部 $`2^l`$ 个向量作二元内积，重复完整列块并用零列补齐，任意两行相差 $`w`$ 位。后三组 $`m=320,640,1280`$ 才采用定理 4 的比例，最后两组不生成稠密大矩阵。

`explicit` 行给尺寸、互缺数、分散的 $`K\sigma_E`$、集中与分散的逆对角比。`cube` 行给 $`m,l`$、集中的 $`K\sigma_E`$ 和 $`z^\top G_{EE}z/K`$。全部比较用分数，打印时一次取到小数点后九位。

~~~python
from math import comb
from fractions import Fraction as F
def inv(G):
    M=len(G);a=[r[:]+[F(i==j)for j in range(M)] for i,r in enumerate(G)]
    for i in range(M):
        v=a[i][i]; assert v
        a[i]=[z/v for z in a[i]]
        for j in range(M):
            if i!=j and a[j][i]:
                c=a[j][i]
                a[j]=[z-c*t for z,t in zip(a[j],a[i])]
    assert all(row[i]==1 for i,row in enumerate(a))
    return [r[M:] for r in a]
def rel(q):
    assert q>=0
    k,r=divmod(q.numerator*10**9,q.denominator)
    k+=2*r>=q.denominator
    return f"{k//10**9}.{k%10**9:09d}"
def exact(m,L,do=True):
    assert 5*(3*m//5)==3*m
    N=comb(m,3*m//5);s=3*m//5;k=s+1;T=2**L
    rate=8*k*N*2**s
    c00=F(1,rate//2+2-2*N*(2**s-1))
    # Normalized inner products by intersection size
    l=s*11//12
    factor=[F(comb(m,b),2*N) if b else c00 for b in range(s+1)]
    K=sum(factor)
    rad=[K]
    vals=factor.copy()
    for j in range(1,L+1):
        d=s-j+1
        vals=[x*F(d-b,d) for b,x in enumerate(vals)]
        rad.append(sum(vals))
    eig=[sum(((-1)**b)*comb(j,b)*comb(L-j,d-b)*rad[d] for d in range(L+1) for b in range(max(0,d-(L-j)),min(j,d)+1))for j in range(L+1)]
    assert all(x>0 for x in eig)
    assert all(eig[j]>=eig[j+1]for j in range(L))
    assert eig[-1]==sum(factor[b]*F(comb(b,L),comb(s,L))for b in range(L,s+1))
    psi=sum(F(comb(L,j))/eig[j]for j in range(L+1))/T
    a=F(1,12)
    energy=sum(comb(L,j)*eig[j]*(1-a)**(2*(L-j))*(1+a)**(2*j)for j in range(L+1))/T
    assert psi*energy>=1
    bound=sum(factor[b]*(1+a*a-2*a*(1-F(b,s)))**L for b in range(s+1))
    upper=sum(factor[:l+1])*F(143,144)**L+sum(factor[l+1:])*F(145,144)**L
    assert energy<=bound<=upper
    # uniform angular version: average Walsh character evaluated independently
    if do:
        def coeff(t):
            return c00+sum(F(comb(s-t,b),2*comb(m-b,s-b))for b in range(1,s-t+1))
        assert all(coeff(t)==v for t,v in enumerate(rad))
        G=[[rad[(i^j).bit_count()]for j in range(T)]for i in range(T)]
        H=inv(G)
        assert all(H[i][i]==psi for i in range(T))
        assert energy==sum((-a)**(i.bit_count()+j.bit_count())*G[i][j]for j in range(T)for i in range(T))
        for f in range(T):
            vec=[(-1)**((x&f).bit_count())for x in range(T)]
            assert all(sum(u*v for u,v in zip(row,vec))==eig[f.bit_count()]*vec[i] for i,row in enumerate(G))
        # Every nonzero difference has Hamming weight w.
        J=m-s;w=(J//T)*(T//2)
        assert J//T>=1 and w>=J//4
        z=coeff(w)
        pw=(F(T-1,K-z)+F(1,K+(T-1)*z))/T
        U=inv([[K if i==j else z for i in range(T)]for j in range(T)])
        assert all(U[j][j]==pw for j in range(T))
        print('explicit',m,s,L,w,'Kpsi separated',rel(K*pw),'ratio',rel(psi/pw))
    print('cube',m,L,rel(K*psi),rel(energy/K))
    if m>=320:
        assert eig[-1]*4>=K*F(3,4)**L and K>=2 and upper<=K*2*F(143,144)**L
        assert rate>=8*k*N*K and K*psi>=F(144,143)**L/2
        t=m//10
        z=c00+sum(F(comb(s-t,b),2*comb(m-b,s-b))for b in range(1,s-t+1))
        assert z*(T-1)<=K/2

for m,L in [(10,2),(20,3),(40,4),(320,5),(640,10),(1280,20)]:exact(m,L,m<=320)
~~~

~~~text
explicit 10 6 2 2 Kpsi separated 1.014513363 ratio 1.115951048
cube 10 2 1.132147250 0.932641335
explicit 20 12 3 4 Kpsi separated 1.000157266 ratio 1.142841244
cube 20 3 1.143020974 0.917659050
explicit 40 24 4 8 Kpsi separated 1.000000006 ratio 1.146932344
cube 40 4 1.146932352 0.907497957
explicit 320 192 5 64 Kpsi separated 1.000000000 ratio 1.149385575
cube 320 5 1.149385575 0.900444590
cube 640 10 1.320394703 0.810919808
cube 1280 20 1.742682923 0.657658987
~~~

<a id="scope"></a>

## 10　边界与尚未算出的费用

中位淘汰、停时换测度与包含矩阵的谱是已有工具。本文先固定整批真实回答的联合分布，再分别构造能共同达到的观察程序和相容的困难世界。第 6 节的指数差依赖完整影响集、指明的精查价格和子集位置。有限矩阵的逆对角比不等于实测成本比。

一般异价精查与完整影响集的联合最优费用仍未给出简单闭式。若取得一次完整影响集比只问一组昂贵，或需要另付传输和精查准备费，应修改成本目录。下一篇把抽样换成[只返回一个带误差的最优价格](./16-approximate-quotes.md)，同样要求交付一个可用的具体组。
