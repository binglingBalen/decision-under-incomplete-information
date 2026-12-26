# 第 6 篇　能认出多少后继，值得花多少次试验？

**有多种合格改进时，主动选组、固定顺序和重复定位的最低费用**

研究稿 v0.1 · 2026-12-26 · [研究目录](./README.md) · [共享误差与回退规则](./05-errors-and-fallback.md)

一个系统允许在八处分别保留或替换原操作。排除全部不改，还有 255 套候选。每次试验只给一个真实结果。若至少一套候选的真实改善达到预定门槛 $1/64$，要求至少九成五的把握交出一套严格更好的方案。无论能否达到门槛，错误接管概率都要控制在百分之五以内。

在[第 8 节的有限例子](#numbers)中，若看得见这次结果来自哪个共同出口，4,726 次真实标注已经足够。只隐去出口身份，其余条件不动，**任何合格程序的整数硬预算至少是 20,941 次标注**。从起点重新运行计费，相应的充分与必要次数是 42,000 和 167,528。

本文证明一族更一般的结果。哪些候选可以共用证据，每一组试验的价格是多少，拿到结果后能否改选下一组，这三件事共同决定最低费用。每份候选都是一套完整承诺，最终只要求交付其中一份合格者。没有把各处局部最好成绩拼成一份虚构的方案。

<a id="experiment"></a>

## 1　同一项任务的三种观察能力

### 1.1　已知的实验

取两个独立的有限随机量 $Z,U$，参考分布已知，只在正概率支撑上工作。一个共同出口是 $(z,u)$。到达后产生 $Y\in\{-1,1\}$，其条件均值 $\mu(z,u)\in[-1,1]$ 未知。允许的世界是整个均值盒子。**同一出口的收益律不因到达方式改变。** 每次试验在给定过去及本次预选方案后，按规定的核重新独立生成。

取一批已知的正交符号函数。在相应的参考分布下，函数值为正负一，任意两个不同函数的乘积均值为零。本文以给定的分布和满足这些条件的函数族为输入，不断言任意分布都容许任意多的此类函数。每个非空候选组 $h\in\mathcal H$ 有 $m_h\ge1$ 个候选，组集合有限且非空。

- 非零组使用 $U$ 的符号函数 $\chi_h$，彼此正交，且均值为零。定义 $\chi_0=1$ 以表示基准项，可以另有可见组 $h=0$。
- 组 $h$ 内使用 $Z$ 的符号函数 $\phi_{hj}$，$1\le j\le m_h$，在该组内正交。不同组之间可重复使用。可见组里的函数还要求均值为零。
- 候选 $s=(h,j)$ 对应 $f_s(z,u)=\phi_{hj}(z)\chi_h(u)$。因此所有 $f_s$ 都有零均值且两两正交。

基准以参考分布进入共同出口层。候选 $s$ 进入该层后的分布相对于参考分布的密度为 $1+f_s$，只取 0 或 2，积分为一。每次试验须在看到本次任何结果之前选好基准或一整份候选。到达后不能临时改组。

基准和所有候选都以已知概率 $\lambda$ 进入这一层。基准另有 $\gamma$ 的概率质量直接获得 $+1$，其余结果为零。候选不进层时收益为零。约定

$$
0<\gamma\le\lambda/4,\qquad \lambda+\gamma\le1,\qquad
a=2\gamma/\lambda\in(0,1/2].
$$

所以真实的起点改进为

$$
\Delta_s=-\gamma+\lambda\theta_s,\qquad
\theta_s=\mathbb E[f_s(Z,U)\mu(Z,U)].
\tag{1}
$$

全文用这个收益尺度。若把全部终局收益改成 $(Y+1)/2$，包括层外结果，收益差及改善门槛都减半，原来的概率质量不变。模型只规定某些方案诱导的分布，无须假设现实系统的任意局部修改都能产生这种变化。

### 1.2　可买的结果

**条件标注。** 付费后直接生成一次入层试验。只看见 $(Z,Y)$ 及自己事先选的操作。不看 $U$，不能指定这次的 $Z$，不能免费预览身份、丢弃结果再重新抽。每份基准标注价格为一，组 $h$ 每份标注价格为 $c_h\ge1$，若可见组存在则 $c_0=1$。价格确定且公开，单位是一次基准标注的费用。

**从根启动。** 按相同价格先付一次启动费，以概率 $\lambda$ 才得到一次相应标注。是否入层及未入层的结果在给定所选方案后都不含未知均值的信息。未入层也付费。

**可按身份定位。** 允许指定所选方案支撑内的 $z$，按其条件分布独立生成一个 $Y$。看不见 $U$，不改变所选方案在给定 $z$ 下的隐藏条件分布。此接口需要额外能力，[第 7 节](#revisit)单列。

### 1.3　安全、功效和交付

给定 $0<\alpha,\beta\le1/4$。程序可以自行随机化，须在每个允许世界几乎必然终止，交出一份候选或决定保留基准。对每一份 $\mu$ 都要求

$$
\begin{aligned}
\Pr_\mu(\text{交出某个 }\Delta_s\le0\text{ 的候选})&\le\alpha,\\
\max_s\Delta_s\ge\gamma\quad\Longrightarrow\quad
\Pr_\mu(\text{交出某个 }\Delta_s>0\text{ 的候选})&\ge1-\beta .
\end{aligned}
\tag{2}
$$

第一行把打平也算作错误接管。第二行允许多份合格答案，不要求找出最强者。若最好的改进在零与 $\gamma$ 之间，仍须满足第一行。始终保留基准不能通过第二行。

**为何需要门槛？** 在第 8 节的二元例中固定一个索引 $t$。比较 $\mu_0=(\gamma/\lambda)f_t$ 与 $\mu_\xi=(\gamma/\lambda+\xi)f_t$，$0<\xi<\gamma/\lambda$。前者的 $t$ 打平，后者的 $t$ 改善 $\lambda\xi$，其余都亏损。每次即使看见完整出口，两个世界也可选同一出口、用同一均匀数生成正负结果，不一致概率至多 $\xi/2$。所以至多标注 $n$ 次的同一程序，在后者交出 $t$ 的概率至多 $\alpha+n\xi/2$。若 $n=4726,\alpha=0.05,\xi=10^{-5}$，上界只有 $0.07363$。即使只要求几乎必然停，也可先在打平世界选一个有限的截断点，使尾概率任意小，再令 $\xi$ 趋零。因而不能把功效要求延伸到所有严格改善。

我们分别求两种最低费用。硬预算限制每个世界的总支出以概率一不超限。最坏期望费用先在各世界分别取期望，再取上确界。两者都覆盖中间区域。两者都要在满足 (2) 的程序中取下确界。没有指定先验平均价格。

<a id="result"></a>

## 2　主要结果

定义

$$
C=\sum_{h\in\mathcal H}c_h,\quad c_*=\max_h c_h,\quad
w_h=c_h/C,\quad H(w)=\sum_h w_h\ln(1/w_h),
$$

$$
L=\sum_{h\in\mathcal H} c_h\bigl(1+\ln m_h+\ln(1/\beta)\bigr).
$$

空的可见组不列入这些和，但基准始终可用。对数为自然对数。

**定理 1（最低试验费用）。** 在第 1 节的条件标注接口下，最小硬预算与最小最坏期望费用分别满足下表同一量级的上下界，隐含常数与全部模型参数无关。

| 程序可用的能力 | 两种最优费用的量级 |
|---|---|
| 预先决定整张试验表及长度，允许事前随机化 | $\Theta\!\left(a^{-2}[L+C\ln(1/\alpha)+C H(w)]\right)$ |
| 预排付费组次序，允许按结果早停，也允许在预定组内改选 | $\Theta\!\left(a^{-2}[L+C\ln(1/\alpha)+C H(w)]\right)$ |
| 可按已有结果改选下一组、组内试验和停止时间 | $\Theta\!\left(a^{-2}[L+c_*\ln(1/\alpha)]\right)$ |

预排是指在第一份结果前，用与未知世界和未来结果独立的随机性生成组次序。必须锁定每个付费位置的组身份，仅有相同的价格不能互换组。基准与零组候选可共用一类事先标明的位置，均按价格一计。不能跳过表中某项而免费改选下一项，只能终止。各类程序拥有相同的合法实验。改用从根启动，三个量级都再乘 $1/\lambda$。

**怎样理解这张表。** 要保证不漏掉好方案，可能不得不为每个组支付辨别费。控制误放的额外高置信检验却可以留到最后，只对已经选出的候选执行一次。若组次序事前固定，必须为可能出现在不同组的确认证据都留出资源。付价占比的熵来自这一步的联合分配。只许早停不能在这里改变最坏量级，它仍可能在个别实例或具体常数上节省很多。

这里比较的是两个最优量的阶，不能把两条 $\Theta$ 表达式直接相减来计算具体节省额。输出结论也没有包括构造候选目录、计算全部系数、核实实验模型或训练的时间。

### 2.1　只露出部分出口时

取 $r\ge1$ 个二元选择位，所有选择先作完整承诺。零向量为基准。令 $Z$ 是 $b$ 个均匀独立比特，$U$ 是另外 $r-b$ 个均匀独立比特。取全部非零索引 $(p,h)$，

$$
f_{p,h}(z,u)=(-1)^{p\cdot z+h\cdot u},
$$

点积在模二下计算。不同索引的两个符号函数相乘对应非零索引，平均为零。记 $P=2^b,\ G=2^{r-b}$。非零组各有 $P$ 个候选，零组有 $P-1$ 个，空时删去。

同价标注、固定错误额度下，定理 1 变成

$$
\text{按结果改组}\asymp G(b+1)\lambda^2/\gamma^2,\qquad
\text{预排或只早停}\asymp G(r+1)\lambda^2/\gamma^2 .
\tag{3}
$$

隐藏全部身份时，改组把随 $r$ 增长的一项因子省去。全部可见时两个量级相同。可见一半时，不能把“每次看到一个 $Y$”简单当作只评价了一套方案。

<a id="construct"></a>

## 3　上界如何实现？

### 3.1　用同一对结果估计整组

记 $\psi_h(z)=\mathbb E_U[\mu(z,U)\chi_h(U)]$。基准条件均值为 $\psi_0(z)$。对非零组 $h$，固定一个组内索引 $k$。该次可见的 $Z$ 仍服从参考分布，给定 $z$ 时结果均值为

$$
\psi_0(z)+\phi_{hk}(z)\psi_h(z).
$$

取一次该组结果 $(Z_h,Y_h)$ 和一次独立基准结果 $(Z_0,Y_0)$。对本组任意 $j$，使用

$$
D_{hj}=-\gamma+\lambda\left[
(\phi_{hj}\phi_{hk})(Z_h)Y_h-
(\phi_{hj}\phi_{hk})(Z_0)Y_0\right].
\tag{4}
$$

第二项按期望消去共同的 $\mathbb E_Z[\phi_{hj}(Z)\phi_{hk}(Z)\psi_0(Z)]$，由 $\phi_{hk}^2=1$ 得 $\mathbb E D_{hj}=\Delta_{hj}$。不要求两个 $Z$ 相同。可见组只需用基准的 $-\gamma+\lambda\phi_{0j}(Z_0)Y_0$。不能把非零组的参考边缘分布结论直接套给可见组的候选分布。

每个估计量的值域宽度至多 $4\lambda$。把同组 $m$ 个均值全部估准到 $\eta$、失败概率不超过 $\delta$，独立重取

$$
n(m,\eta,\delta)=
\left\lceil 8(\lambda/\eta)^2\ln(2m/\delta)\right\rceil
\tag{5}
$$

对就够。由 Hoeffding 界和并界可得此式。每对费用至多 $2c_h$。同一对给出的多项估计通常高度相关，无须把它们当成独立证据。若只评估指定的一份候选，也可以直接用一次该候选和一次基准的 $-\gamma+\lambda(Y_s-Y_0)$，在 (5) 取 $m=1$。

### 3.2　预排上界

对每组先安排 $n(m_h,\gamma/4,w_h\min(\alpha,\beta))$ 对。取全部估计中最大的一个，至少为 $\gamma/2$ 才接管。同一成功事件上，误放不会发生，且存在至少 $\gamma$ 的改进时必交出严格改善者。把费用相加就得到表中第一行。因为 $\sum_h c_h\ln(1/w_h)=CH(w)$，这里允许把不同的出错额度给不同价格的组。

### 3.3　分组中位淘汰

以下是一个公用子程序。输入 $n_0$ 组，每组至多 $m$ 份候选，单次标注价格至多 $c$。目标是以失败概率至多 $\delta$ 返回一份距这些候选中最佳真实值不超过 $\epsilon$ 的候选。每轮使用新样本，分数相同时按固定规则排序。

1. 第 $\ell=0,1,\ldots$ 轮，若还剩多组，取 $\eta_\ell=(\epsilon/16)(3/4)^\ell$，$\delta_\ell=\delta/2^{\ell+2}$。
2. 对每个存活组用 (5)，精度 $\eta_\ell$，失败额度 $\delta_\ell/4$。按各组最大的估计值保留前 $\lceil n_\ell/2\rceil$ 组。
3. 只剩一组时，另用新样本把全组估准到 $\epsilon/4$，失败额度 $\delta/2$，返回估计最大者。

**误差。** 条件于本轮之前的一切，固定当前真实最佳组。该组估错的概率至多 $\delta_\ell/4$。估错组数的条件期望至多为 $n_\ell\delta_\ell/4$，由 Markov 不等式，估错组达到保留数的概率至多 $\delta_\ell/2$。除去这些失败情况，如果最佳组没留下，排在它之前至少有一个准确组，最优真实值只会下降至多 $2\eta_\ell$。所有轮次合计至多 $\epsilon/2$，最后组内选答再损失至多 $\epsilon/2$。失败概率之和不超过 $\delta$。

**费用。** 仍在淘汰的轮次有 $n_\ell\le2n_0/2^\ell$。将 (5) 代入，几何因子为 $(8/9)^\ell$，额外的 $\ell$ 因子也可求和。总硬费用为

$$
O\!\left(c n_0(\lambda/\epsilon)^2
              [1+\ln m+\ln(1/\delta)]\right)
$$

这里取 $0<\epsilon\le\lambda$。只有一份候选的组也适用。

### 3.4　组大小和价格都不相等时

对每一组算出一个已知数
$D_h=c_h(1+\ln m_h+\ln(1/\beta))$，其总和为 $L$。按 $2^k\le D_h<2^{k+1}$ 分档，只处理非空档。

**第一步，档内择优。** 在每个档中执行 §3.3，取 $\epsilon=\gamma/4,\delta=\beta/4$。每个组在 (5) 中使用自己的 $m_h$，因此不要求档内价格或组规模分别接近。第 $\ell$ 轮一个存活组的硬费用至多为

$$
O\!\left(a^{-2}(16/9)^\ell(1+\ell)D_h\right).
$$

档内 $D_h$ 至多相差两倍，组数逐轮减半，最后胜出的组也只需按同一档的上限再估一次。对各轮及各档求和得 $O(a^{-2}L)$。每档交出一份代表。

**第二步，重测各档代表。** 令 $u_k=2^k/\sum_{k'\text{ 非空}}2^{k'}$。每份代表用新样本估准至 $\gamma/8$，失败额度 $\beta u_k/4$。取估计最大者。若最大非空档为 $K$，则

$$
\sum_k2^k\ln(1/u_k)
\le 2^K\ln2\sum_{j\ge0}(j+1)2^{-j}=4\cdot2^K\ln2 .
$$

档内代表价格不超过 $2^{k+1}/(1+\ln(1/\beta))$。故这一步至多花 $O(a^{-2}2^K)\le O(a^{-2}L)$。在代表估计同时准确时，选取代表的真实值损失至多 $\gamma/4$。

**为什么第一步不必向每个档分摊失败额度？** 固定真实世界，在分析中事先指定一份真正的最优候选。只需要它所在的档找到近优代表。其他档即使选坏，第二步仍使用新样本比较所有实际代表。前两步总失败概率至多 $\beta/2$，成功时返回的候选距最佳至多 $\gamma/2$。

**独立核验。** 冻结这一个候选，用 (5) 取 $m=1,\eta=\gamma/4,\delta=\min(\alpha,\beta/2)$。新估计至少为 $\gamma/4$ 才接管。对非正候选，误放包含在向上偏差至少 $\gamma/4$ 的事件中，由单侧尾界其概率至多 $\alpha$，包括刚好压线。若真有至少 $\gamma$ 的改善，前两步成功时所选改进至少 $\gamma/2$，核验漏掉它的概率至多 $\beta/2$。最后这次的价格至多 $O(a^{-2}c_*[1+\ln(1/\alpha)+\ln(1/\beta)])$。加总得到定理 1 的自适应上界。

<a id="lower"></a>

## 4　为什么能同时卡住所有自适应程序？

### 4.1　同一批困难世界

零世界为 $\mu=0$，所有候选都亏 $\gamma$。对每个候选 $t$ 再给一个世界 $W_t$，取 $\mu=a f_t$。正交性给出

$$
\Delta_s(W_t)=-\gamma+\lambda a\,\mathbf1_{\{s=t\}} .
$$

只有 $t$ 的改进是 $+\gamma$，其他全为 $-\gamma$。因此令 $F_t$ 为“最终交付 $t$”这个事件，有

$$
\sum_t\Pr_0(F_t)\le\alpha,\qquad \Pr_t(F_t)\ge1-\beta .
\tag{6}
$$

在同一个可行程序上比较这些世界。一个单独世界的最优行动不能事先写进程序。

记 $\operatorname{kl}$ 为伯努利相对熵，令

$$
\kappa_-=\operatorname{kl}(1/2,(1+a)/2)=-\tfrac12\ln(1-a^2),\qquad
\kappa_+=\operatorname{kl}((1+a)/2,1/2).
$$

两者均至多 $a^2$，前者用 $a\le1/2$，后者可由相对熵不超过卡方散度得到。每次试验即使观察到完整出口，两个方向的条件相对熵也分别只有 $\kappa_-,\kappa_+$。隐藏身份只能减小它们。对整个试验记录的相对熵，逐次累加相应世界下的条件信息，再投影到交付事件得到下界。无界停时可先在有限步截断，取“此前已提交 $t$”的事件，最后用几乎必然终止与非负信息和的极限。

### 4.2　非零组中只有本组试验提供信息

设 $t=(h,j)$ 且 $h\ne0$。基准和其他组的 $(Z,Y)$ 分布在 $W_t$ 和零世界完全相同。因为积分时 $\mathbb E_U\chi_h=0$ 且 $\mathbb E_U\chi_h\chi_{h'}=0$。对本组任一选择 $k$，$Z$ 服从参考分布，并且

$$
\mathbb E_t[Y\mid Z=z,(h,k)]=a\,\phi_{hj}(z)\phi_{hk}(z).
$$

令 $V=Y\phi_{hk}(Z)$。即使 $k$ 根据过去选择，变换后的条件均值总是 $a\phi_{hj}(z)$。因 $V$ 是正负一，这也完全确定了它的条件分布。故可在证明中为本组预备一列独立的 $(Z,V)$，每次本组试验取下一条，按所选 $k$ 还原实际的 $Y$。组外的一切试验可用另一份两世界通用的独立随机性生成。本组编号未知，不需要在真实程序中提供这列数据。

### 4.3　每个隐藏组都要支付组内辨认费

在组 $h$ 内，**只抽一次**均匀 $j\in\{1,\ldots,m_h\}$，此后整个程序都运行在同一个 $W_{hj}$。对预备列的前 $n$ 条，备择 $j$ 相对于零世界的似然比为

$$
L_j=\prod_{i=1}^n(1+a V_i\phi_{hj}(Z_i)).
$$

在零世界，各条的 $V_i$ 是独立公平符号。故 $\mathbb E_0 L_j L_{j'}=(1+a^2\mathbf1_{\{j=j'\}})^n$。令 $\overline L$ 为这些似然比的平均，得到

$$
\mathbb E_0(\overline L-1)^2
=\frac{(1+a^2)^n-1}{m_h}.
\tag{7}
$$

取 $\rho=(1-\alpha-\beta)/2\ge1/4$，

$$
n=\left\lfloor\frac{\ln(1+4\rho^2m_h)}{\ln(1+a^2)}\right\rfloor .
$$

混合与零世界前 $n$ 条记录的总变差至多为 (7) 平方根的一半，故至多 $\rho$。这个结论尚未假定自适应程序只取 $n$ 条。

令 $N_h$ 为实际购买的本组条件标注数。考虑事件

> 程序请求第 $n+1$ 次本组标注，或在请求前已经结束并交出本组的某一候选。

它在收到第 $n+1$ 个本组答案之前就能判定。只需本组前 $n$ 条、组外共同的独立随机性以及程序自己的随机带。若程序可能永久绕开本组，可将事件写成有限步内发生的事件的递增并。其在混合世界的概率至少 $1-\beta$，在零世界至多 $\alpha+\Pr_0(N_h>n)$。故

$$
\Pr_0(N_h>n)\ge\rho,\qquad
\mathbb E_0 N_h\ge \rho(n+1)
=\Omega\bigl(a^{-2}(1+\ln m_h)\bigr).
\tag{8}
$$

$n=0$ 时也使用 $n+1$。最后一步用 $\ln(1+a^2)\le a^2$ 和 $\ln(1+m/4)$ 在 $m\ge1$ 上与 $1+\ln m$ 同阶。关键是**所有非零组的必要费用都发生在同一个零世界**，可以直接相加。

### 4.4　两类错误分别收费

对非零组任选一个 $t$。由 (6) 和 §4.2，两个方向的序贯信息界给出

$$
\mathbb E_0 N_h\,\kappa_-\ge\operatorname{kl}(\alpha,1-\beta),\qquad
\mathbb E_t N_h\,\kappa_+\ge\operatorname{kl}(1-\beta,\alpha).
$$

两项右侧分别至少为 $\tfrac14\ln(1/\beta)$、$\tfrac14\ln(1/\alpha)$。例如第一项至少为 $(1-\alpha)\ln(1/\beta)-\ln2$，在给定范围内已足够。前一方向可累加所有非零组，后一方向可取最贵的一组，不能把不同备择世界下的期望次数相加。

若可见组存在，选其中零世界交付概率至多 $\alpha/m_0$ 的候选。用所有标注的单次信息上界和每次价格至少一，得到必要费用至少为

$$
\operatorname{kl}(1-\beta,\alpha/m_0)/\kappa_+ .
$$

反向再得 $\operatorname{kl}(\alpha,1-\beta)/\kappa_-$。可见组信号可能出现在其他组中，因此这一部分只和非零组总下界取最大。两个下界取最大与相加相差至多两倍。结合 (8) 即得定理 1 中自适应程序的最坏期望下界。它自然也是硬预算的下界。

<a id="schedule"></a>

## 5　为什么预排组次序有额外的熵项？

设一个允许早停的预排程序的最坏期望费为 $D<\infty$。费用将超过 $4D$ 之前强制结束并保留基准。由 Markov 不等式，新增遗漏概率至多 $1/4$，误放不会增加。故截断后每个 $W_t$ 中交付 $t$ 的概率仍至少 $1/2$。若 $D=0$，零世界与任一备择在未观测时记录相同，直接违反 (6)。

把预定组次序按费用展开到 $4D$ 能容纳的最长前缀，$K_h$ 为其中组 $h$ 的预定次数。它只与事先的随机化有关，各世界分布相同。实际买到的本组次数不超过 $K_h$。即使早停后不真正购买，也可以用这张表给试验次数作上界。

记 $q_h$ 为截断后零世界交付本组任一候选的概率，$\sum q_h\le\alpha$。每个非零组中都有一名候选 $t$ 的交付概率至多 $q_h/m_h$。备择到零世界的相对熵界迫使

$$
a^2\mathbb E K_h
\ge \operatorname{kl}(1/2,q_h/m_h)
\ge c\,\ln(m_h/q_h)
$$

其中 $c>0$ 为统一常数。若 $q_h=0$，有限记录的绝对连续性已经给出矛盾。最后一式可在 $0<x\le1/4$ 用 $\operatorname{kl}(1/2,x)=-\tfrac12\ln(4x(1-x))$ 分 $x\le1/16$ 和其余情形验证，例如 $c=1/32$ 即可。

设 $C_+=\sum_{h\ne0}c_h$。当非零组存在时，乘价格并求和，以对数和不等式得

$$
\begin{aligned}
4a^2D &\ge c\sum_{h\ne0}c_h\ln(m_h/q_h)\\
&\ge c\left[
\sum_{h\ne0}c_h\ln m_h+
C_+\ln(1/\alpha)+
\sum_{h\ne0} c_h\ln(C_+/c_h)\right].
\end{aligned}
\tag{9}
$$

第二个下界对应按价格占比分配总误放量的松弛最优解 $q_h=\alpha c_h/C_+$。若存在价格一的可见组，把它添入后熵项最多多出 $C\ln2$，由 $L$ 中的线性项覆盖。其余可见组费用和全部 $\ln(1/\beta)$ 项使用未截断的 §4 下界。仅有可见组时，熵项为零，§4.4 已足够。于是预排早停的最坏期望下界与 §3.2 的固定硬预算上界匹配。

**比较。** 若 $g$ 个组每组一份候选、共同价格为 $c$，两种错误额度固定，则 $C=cg$，按结果改组只需 $\Theta(cg/a^2)$，预排即使可早停仍要 $\Theta(cg(1+\ln g)/a^2)$。例如全是非零组且 $c=g$，仅逐组换测度就需要 $\Omega(g^2/a^2)$ 的费用。若各组价格为 $2^k$（$k=0,\ldots,g-1$），价格占比分布的熵有常数上界，且 $C<2c_*$。此时两种最优费只差常数倍。没有利用退化的零费用作分母。

<a id="root"></a>

## 6　从一次条件标注换算到从根启动

**下界。** 用条件接口模拟一次根启动，先用与未知量无关的私有随机性抽取是否进层，进层时才购买标注。每次启动前所选价格可由历史决定，所以下式由逐次条件期望与非负求和得到

$$
\mathbb E_\mu C_{\rm labels}=\lambda\mathbb E_\mu C_{\rm starts}.
$$

预排根组次序的入层指示可以预先抽出，与所有未知数据无关。因此抽稀后的组次序仍可事先确定，不会把预排程序偷换成自适应程序。零结果、未入层的已知回报不另计信息。条件试验的最低最坏期望下界除以 $\lambda$ 即得根启动下界。

**自适应上界。** 先按 $\beta/2$ 设计条件程序，令其硬费用为 $D$，可取 $D\ge c_*\ln(2/\beta)$。每个所需条件样本都用相同方案反复从根尝试，直到进层，不用等待长度调整搜索。设该条件路径的价格为 $d_1,\ldots,d_k$。给定全部条件记录后，等待次数仍是相互独立、参数为 $\lambda$、从 1 起计的几何变量。可用独立的单位指数变量 $E_i$ 耦合为

$$
G_i=\left\lceil E_i/[-\ln(1-\lambda)]\right\rceil
\le1+E_i/\lambda .
$$

取 $t=1/(2c_*)$，则 $\ln\mathbb E\exp(t\sum d_i E_i)=-\sum\ln(1-td_i)\le2tD$。故

$$
\Pr\left(\sum_i d_iG_i>D+\frac{2D+2c_*\ln(2/\beta)}{\lambda}\right)\le\beta/2 .
$$

在下一笔启动将超费之前就回退。新增的遗漏概率至多 $\beta/2$，错误接管概率不增。这给出 $O(D/\lambda)$ 的硬上限。

**固定上界。** §3.2 每组至多需要两种操作各 $n_h$ 次成功。事先为每种操作排好 $\lceil(2n_h+8\ln(4/(\beta w_h)))/\lambda\rceil$ 次启动，若任何一项成功不足就回退。二项式下尾界给出每项短缺概率至多 $\beta w_h/4$。把原来的条件失败额度设为 $\min(\alpha,\beta/2)$，并取每项前 $n_h$ 条有效记录，即可保持 (2)。付价加权的额外对数项仍由第 2 节的预排量级覆盖。这份方案不需要根据结果重排任何根启动。

<a id="revisit"></a>

## 7　看到身份和指定身份，相差多少？

下面固定 $\gamma/\lambda=1/4$，即 $a=1/2$。允许指定本次入层试验的可见身份 $z$，同一身份下能多次独立抽取。只按实际取得的 $Y$ 计价。能否被这样定位，是对实验接口的额外要求。仍不准看 $U$。

**定理 2（可重复定位）。** 记 $J=\max_h c_h(1+\ln m_h)$。在其他条件不变时，允许根据结果改组的最小硬费用和最小最坏期望费用均为

$$
\Theta\!\left(C[1+\ln(1/\beta)]+J+c_*\ln(1/\alpha)\right).
\tag{10}
$$

预排组次序时，即使组内可以根据过去选择身份，定理 1 中对应量级仍成立。

### 7.1　每个组先只估一个数

令 $E_h=\mathbb E_Z[\psi_h(Z)^2]$。对任一候选，Cauchy–Schwarz 不等式及隐藏符号的正交性给出

$$
|\theta_{hj}|^2\le E_h,\qquad
\sum_{h\in\mathcal H}E_h\le\mathbb E_{Z,U}[\mu^2]\le1.
\tag{11}
$$

第二式只用 Bessel 不等式，不要求符号函数构成完备基。若某个候选真实改善至少 $\gamma$，则 $\theta_{hj}\ge1/2$，所在组 $E_h\ge1/4$。而 $E_h>1/8$ 的组最多有七个。

自行从参考分布取一个 $z$。对非零组，给定**同一个** $z$，从某一固定组内候选与基准各取两份独立结果。使用

$$
W_h=(Y_h^{(1)}-Y_0^{(1)})(Y_h^{(2)}-Y_0^{(2)}).
$$

四份在给定 $z$ 后独立，故条件期望是 $(\phi_{hk}(z)\psi_h(z))^2=\psi_h(z)^2$，且 $|W_h|\le4$。对可见组，用同一 $z$ 下两份独立基准结果的乘积即可。每个新 $W_h$ 重新抽 $z$。按 $\eta=1/32$ 的精度和失败概率 $\delta$，取 $\lceil 32\eta^{-2}\ln(2/\delta)\rceil$ 份就够。这里的标注数与组内候选数无关。 每份非零组统计量花 $2c_h+2$，可见组花 2。

**两种精度不能混用。** 取一个非零组、一份候选，$Z$ 恒定，$U$ 为公平符号，$\chi_h=U,\ \phi_{h1}=1,\ \mu=U/2$。令 $\lambda=1/1024,\gamma=1/4096,\alpha=\beta=1/4$，则 $a=1/2$、改善刚好是 $\gamma$。按下一节第 2 步，唯一一档的 $\delta=1/1024$。四个独立符号中，两次候选各以 $3/4$ 取正，基准各以 $1/2$ 取正。若把 (5) 误用到能量上，$m=1,\eta=1/32$ 只取一份。此时能过筛的概率是 $5/32$，远小于必须达到的 $3/4$。按本节能量公式得到的充分份数为 $249844$。这个数只说明该尾界的开销，未证明它是必要的。

~~~python
from fractions import Fraction as Q
from itertools import product
from math import ceil

p = {-4: Q(), 0: Q(), 4: Q()}
for x, y, z, w in product((-1, 1), repeat=4):
    p[(x-y)*(z-w)] += Q(2+x, 4)*Q(2+z, 4)/4
assert sum(p.values()) == 1 and sum(v*t for v, t in p.items()) == Q(1, 4)
assert p[4] == Q(5, 32) < Q(3, 4)
# ln(2048) = 22 atanh(1/3), with a geometric bound for the tail.
u = Q(1, 3)
L = 22*sum(u**(2*i+1)/(2*i+1) for i in range(12))
U = L+22*u**25/(25*(1-u*u))
sizes = []
for c in (8*Q(32, 1024)**2, 32*32**2):
    assert ceil(c*L) == ceil(c*U)
    sizes.append(ceil(c*L))
assert sizes == [1, 249844]
print(*p.values(), *sizes)
print(Q(1, 20)+Q(4726, 200000))
~~~

~~~text
3/32 3/4 5/32 1 249844
7363/100000
~~~

最后一行复核第 1 节门槛例的概率上界。

### 7.2　异价上界

按价格 $2^k\le c_h<2^{k+1}$ 分档。

1. 每档剩余超过 32 组时，估计各组 $E_h$ 并保留前一半，组数取上整。从第 $\ell=0$ 轮起，每组用失败额度 $\delta_\ell=\beta 2^{-\ell}/128$。若存在改善达到 $\gamma$ 的候选，固定其中一份来分析，只需保护其所在组。该组估准时分数至少 $7/32$。任何 $E_h\le1/8$ 的准确组至多 $5/32$。若当前坏组数小于总数的四分之一，能在它之前的数量小于保留数。丢失目标的条件概率至多 $\delta_\ell+4\delta_\ell$。各轮之和小于 $\beta/8$。即使别的档淘汰失败，也不影响这一项保证。逐轮组数减半，总价 $O(C[1+\ln(1/\beta)])$。
2. 每档最多 32 组时，用新样本重测所有剩余组。令 $u_k$ 按非空价格档的 $2^k$ 成比例，每组失败额度 $\beta u_k/256$。并界至多 $\beta/8$，费用由几何和控制在 $O(c_*[1+\ln(1/\beta)])$。留下估计至少 $3/16$ 的组。若全部准确，则目标组仍在，留下的组都满足 $E_h>1/8$。若留下超过七组或无组，直接回退，防止极端错误记录突破硬预算。
3. 对至多七个组，沿用 (4) 的普通随机标注，估准全组到 $\gamma/4$，每组失败额度 $\beta/56$。至多花 $O(J+c_*\ln(1/\beta))$。若前述步骤成功并有足够改进，按估计择优得到至少 $\gamma/2$ 的真实改进。最后按 §3.4 独立核验，安全失败至多 $\alpha$，所有功效失败合计小于 $\beta$。

各步骤的费用限制对所有记录成立。第 1 步句中的“保护”只用于证明，程序并不知道哪个是目标组。

### 7.3　下界与接口反例

即使指定 $z$，同一批困难世界下，每个非零组仍只有自己的实验能带来信息。每一标签的两个方向相对熵仍受 $\kappa_-,\kappa_+$ 控制。§4.4 的反向下界逐组相加得到 $\Omega(C\ln(1/\beta))$，含可见组时仍按前述取最大处理。对每个非零组找一个零世界下交付概率至多 $\alpha/m_h$ 的候选，沿正向换测度，得到必要费用 $\Omega(c_h[\ln m_h+\ln(1/\alpha)])$。可见组同理使用全部样本。取各组最大，与反向下界结合即得 (10)。预排组的下界 (9) 从未要求 $Z$ 随机，只用每次信息上界和不能按结果改组。预排的上界则可自行生成随机 $Z$。

同价、固定错误额度、每个非零组有 $P=2^b$ 个候选，取 $G-1=2^b-1$ 个非零组和一个有 $P-1$ 个候选的可见组。随机到达时，按结果改组的最低标注数为 $\Theta(2^b(1+b))$。能重复指定身份时为 $\Theta(2^b+b)$。两个模型都只看到 $b$ 个身份位和一个收益符号。若靠反复生成再筛选来获得同一身份，在原接口中被丢弃的结果也要收费。不能用后一个模型替前一个模型报成本。

<a id="numbers"></a>

## 8　可以从零核对的有限分离

### 8.1　八个选择位

取 §2.1 的全体索引，$r=8,\ M=255,\ \lambda=1/8,\ \gamma=1/64,\ a=1/4,\ \alpha=\beta=1/20$。每次价格一。比较两端 $b=8$ 与 $b=0$。

| 每次能看到的身份 | 条件标注必要硬预算 | 条件标注可行硬预算 | 根启动必要硬预算 | 根启动可行硬预算 |
|---|---:|---:|---:|---:|
| 全部 8 位 | 251 | 4,726 | 2,004 | 42,000 |
| 0 位 | 20,941 | 本表未求 | 167,528 | 本表未求 |

必要项是最坏期望下界取整后对整数硬预算的限制，不表示每种输入、每条轨迹都要花掉这些次数。

**必要数。** 完全可见时，至少一人零世界的交付概率至多 $\alpha/M$。条件下界是 $\operatorname{kl}(1-\beta,\alpha/M)/\kappa_+$。完全隐藏时每名候选独占一个非零组，下界为 $M\operatorname{kl}(\alpha,1-\beta)/\kappa_-$。两式各自除以 $\lambda$ 后再取整得到根启动必要数。不要先把条件次数取整再相除。

**充分数。** 全部可见只用基准的独立结果。对每名候选估计 $-\gamma+\lambda f_s(Z)Y$ 的平均，最大者估值至少 $\gamma/2$ 才放行。单人任一指定方向偏差至少 $\gamma/2$ 的概率至多 $\exp(-n/512)$。取 $n=\lceil512\ln(40M)\rceil$，误放概率至多 $M$ 倍这个尾界。漏掉足够改善的失败概率至多再加一份尾界，因为固定一名最好的候选，若它过线而没有任何非正候选过线，则必交出正改进。

42,000 次基准根启动平均得到 5,250 个标注。少于 4,726 个就回退，否则取前 4,726 个。短缺概率至多 $\exp(-(5250-4726)^2/(2\cdot5250))<10^{-11}$。加上前面的概率仍满足 (2)。这里没有根据结果挑选成功样本。

下面用有理上下界计算所有涉及取整的对数。把 $x$ 缩放到 $[1,2]$ 后，令 $z=(x-1)/(x+1)$，展开 $\ln x=2\sum_{j\ge0} z^{2j+1}/(2j+1)$。用几何级数界住未算部分，两端分别上取整，并要求结果完全相同。三个程序均可独立用 Python 3.10+ 标准库执行。

~~~python
from fractions import Fraction as F
from math import ceil

def log_unit(x):
    # 1 <= x <= 2, bound the tail by a geometric series.
    z = (x-1)/(x+1)
    L = 20
    u = 2*sum(z**(2*i+1)/(2*i+1) for i in range(L))
    return u,u+2*z**(2*L+1)/((2*L+1)*(1-z*z))

def ln(x):
    x = F(x)
    assert x>0
    if x<1:
        l,u = ln(1/x)
        return -u,-l
    k = 0
    while x>=2:
        k += 1
        x /= 2
    return tuple(k*u+v for u,v in zip(log_unit(F(2)),log_unit(x)))

def kl(p,q):
    return tuple(p*x+(1-p)*y for x,y in
                 zip(ln(p/q),ln((1-p)/(1-q))))

def quotient(x,y):
    assert x[0]>0 and y[0]>0
    return x[0]/y[1], x[1]/y[0]

def units(I,k=1):
    u = ceil(k*I[0])
    assert u==ceil(k*I[1])
    return u

H = F(1,2)
A = B = F(1,20)
M = 255
lam = F(1,8)
gap = F(1,64)
p = (1+2*gap/lam)/2
seen = quotient(kl(1-B,A/M),kl(p,H))
blind = quotient(kl(A,1-B),kl(H,p))
N = units(ln(2*M/A),8*(lam/gap)**2)
T = 42000
assert N==4726 and T*lam>N
# Each one-sided error < 1/(40M). The root shortage < 1/10^11.
assert N*gap**2/(8*lam**2)>ln(40*M)[1]
assert (T*lam-N)**2/(2*T*lam)>ln(10**11)[1]
assert F(M+1,40*M)+F(1,10**11)<B
print('visible necessary/sufficient',units(seen),N,units(seen,1/lam),T)
print('hidden necessary',units(blind,M),units(blind,M/lam))
assert N<units(blind,M) and T<units(blind,M/lam)
~~~

~~~text
visible necessary/sufficient 251 4726 2004 42000
hidden necessary 20941 167528
~~~

### 8.2　对数下界中的混合和自适应截断

取 $r=4,b=2,\lambda=1/2,\gamma=1/8$。下面的索引顺序为 $(p,h)$。用 16 种操作、零世界、15 个单一改善世界和一个混合均值表，直接从全概率公式复算可见分布及全组估计。再枚举组内长度为 0 至 3 的全部观测。截断事件先借另一组的可见坐标选本组第一次操作，再按上次坐标改选。前两个变换符号全正便提交本组，全负就回退，一正一负则再看第三个。第三个为正就请求第四次，否则回退。这个小程序只检验 §4.3 的事件，并非合格的安全程序。

最后枚举三位系统的全部确定收益表与四种可见性，核验 (11) 和重复定位的乘积恒等式。费用例取三个非零组，价格 $(1,2,5)$、人数 $(1,3,4)$，总误放额度 $1/8$。在步长 $1/64$ 的正额度网格上验证 (9) 的等号比例，枚举检查的是对数和式的最小化，不把这张概率表当成可行的决策程序。

~~~python
from fractions import Fraction as F
from itertools import product
from math import prod

def chi(x,y):
    return 1-2*((x&y).bit_count() % 2)

P = G = 4
grp = range(G)
ids = range(P)
signs = (-1,1)
A = list(product(ids,grp))
base = (0,0)
C = A[1:]
a = F(1,2)
def model(t):
    if t is None:
        return {(z,u):F((5*z+3*u)%9-4,4) for z,u in A}
    p,h = t
    return {(z,u):(a if t!=base else 0)*chi(p,z)*chi(h,u)
            for z,u in A}

def distribution(s,mu):
    p,h = s
    D = {}
    for z,y in product(ids,signs):
        D[z,y] = sum((1+(s!=base)*chi(p,z)*chi(h,u))
                      *(1+y*mu[z,u]) for u in grp)/F(2*P*G)
    assert sum(D.values())==1 and min(D.values())>=0
    return D

def coeff(mu,p,h):
    return sum(chi(p,z)*chi(h,u)*mu[z,u] for z,u in A)/F(P*G)

def moment(D,p):
    return sum(q*chi(p,z)*y for (z,y),q in D.items())

laws = {}
tests = pos = neg = 0
for t in A+[None]:
    mu = model(t)
    D = {s:distribution(s,mu) for s in A}
    laws[t] = D
    for p,h in C:
        x = coeff(mu,p,h)
        if h:
            for j in ids:
                # phi_p phi_j = phi_(p xor j) in this example.
                y = moment(D[j,h],p^j)-moment(D[base],p^j)
                assert x==y
                tests += 1
        else:
            assert x==moment(D[base],p)
            tests += 1
        if t in C:
            assert x == a*int((p,h)==t)
            pos += int((p,h)==t)
            neg += int((p,h)!=t)
    if t in C and t[1]!=0:
        p,h = t
        for s in A:
            if s[1]!=h:
                assert D[s]==laws[base][s]
            else:
                for (z,y),q in D[s].items():
                    assert q==(1+y*a*chi(p,z)*chi(s[0],z))/(2*P)
print('laws, estimates, positive, negative',len(laws)*len(A),tests,pos,neg)

# One fixed unknown p for the entire tape.
obs = list(product(ids,signs))
for n in range(4):
    sq = ab = F(0)
    for tape in product(obs,repeat=n):
        pbar = sum(prod(1+a*v*chi(p,z) for z,v in tape)
                   for p in ids)/F(P)
        sq += (pbar-1)**2
        ab += abs(pbar-1)
    sq /= len(obs)**n
    tv = ab/(2*len(obs)**n)
    assert sq==((1+a*a)**n-1)/P and 4*tv*tv<=sq
    print('tape',n,len(obs)**n,sq,tv)

def before_four(D):
    def step(j,n,hits):
        if n==2 and hits in (0,2):
            return int(hits==2)
        if n==3:
            return int(hits==2)
        return sum(q*step(z,n+1,hits+(y*chi(j,z)==1))
                   for (z,y),q in D[j,1].items())
    return sum(q*step(z,0,0) for (z,_),q in D[0,2].items())

q0 = before_four(laws[base])
qt = [before_four(laws[p,1]) for p in ids]
qm = sum(qt)/P
assert (q0,qm)==(F(1,2),F(75,128)) and abs(qm-q0)<=tv
print('stopping',q0,*qt,qm)

# Arbitrary means on the cube, no randomness in the sign enumeration.
checked = 0
for b in range(4):
    P,G = 2**b,2**(3-b)
    for table in product(signs,repeat=8):
        E = []
        for h in range(G):
            g = [sum(chi(h,u)*table[z*G+u] for u in range(G))
                 for z in range(P)]
            E.append(F(sum(x*x for x in g),P*G**2))
            for p in range(P):
                t = F(sum(chi(p,z)*g[z] for z in range(P)),P*G)
                assert t*t<=E[h]
        assert sum(E)==1
        checked += 1
vals = [F(j,2) for j in range(-2,3)]
for r,s in product(vals,repeat=2):
    v = sum((x-y)*(u-w)*(1+r*x)*(1+s*y)*(1+r*u)*(1+s*w)
            for x,y,u,w in product(signs,repeat=4))/16
    assert v==(r-s)**2
print('energy',checked,len(vals)**2)

# Nonlinear allocation check on a finite grid, q_h=k_h/64.
cost = (1,2,5)
size = (1,3,4)
def score(k):
    return prod(F(u,64*m)**c for u,m,c in zip(k,size,cost))
all_k = [x for x in product(range(1,9),repeat=3) if sum(x)==8]
opt = [x for x in all_k if score(x)==max(map(score,all_k))]
assert opt==[(1,2,5)]
print('costs',len(all_k),opt)
~~~

~~~text
laws, estimates, positive, negative 272 867 15 210
tape 0 1 0 0
tape 1 8 1/16 1/16
tape 2 64 9/64 35/256
tape 3 512 61/256 419/2048
stopping 1/2 27/32 1/2 1/2 1/2 75/128
energy 1024 25
costs 21 [(1, 2, 5)]
~~~

### 8.3　参考分布不均匀时

$Z,U$ 各有三个正负一坐标，前两个独立公平，第三个取正的概率分别为 $3/4,2/3$。所有坐标独立。采用四个大小为 $2,1,3,4$ 的组，包含在非零组中均值不为零的可见函数和跨组重复使用的函数。程序从原始条件律出发核对 (4)，对三个非零组逐记录复算长度二的 (7)。

~~~python
from fractions import Fraction as F
from itertools import product
from math import prod

D = tuple(product((-1,1),repeat=3))
pz = {(a,b,c):F(2+c,16) for a,b,c in D}
pu = {(a,b,c):F(3+c,24) for a,b,c in D}
assert sum(pz.values())==sum(pu.values())==1
def H(h,u):
    x,y,z = u
    return (1,x,y*z,x*y)[h]

def phi(s,z):
    x,y,w = z
    h,j = s
    return ((x,y),(1,),(w,x,y),(1,x,y,x*y))[h][j]

sizes = (2,1,3,4)
candidates = [(h,j) for h,m in enumerate(sizes) for j in range(m)]
def f(s,z,u):
    return phi(s,z)*H(s[0],u)

def law(s,mu):
    def mass(z,u):
        return pz[z]*pu[u]*(1 if s is None else 1+f(s,z,u))
    d = {(z,y):sum(mass(z,u)*(1+y*mu[z,u])/2 for u in D)
         for z,y in product(D,(-1,1))}
    assert min(d.values())>=0 and sum(d.values())==1
    return d

checks = signals = 0
for t in [None]+candidates+['mixed']:
    mu = {(z,u):(F(sum(z)+sum(u),6) if t=='mixed' else
                 F(f(t,z,u),2) if t is not None else F(0))
          for z,u in product(D,D)}
    b = law(None,mu)
    for s in candidates:
        v = sum(pz[z]*pu[u]*f(s,z,u)*mu[z,u] for z,u in product(D,D))
        if t in candidates:
            assert v==F(int(t==s),2)
            signals += 1
        if s[0]==0:
            assert v==sum(p*y*phi(s,z) for (z,y),p in b.items())
            checks += 1
        else:
            for k in range(sizes[s[0]]):
                ref = (s[0],k)
                q = law(ref,mu)
                assert v==sum((q[z,y]-b[z,y])*y*phi(s,z)*phi(ref,z)
                              for z,y in b)
                checks += 1
print('nonuniform',checks,signals)

ab = F(1,2)
for h in (1,2,3):
    m = sizes[h]
    obs = tuple(product(D,(-1,1)))
    cs = F(0)
    for pair in product(obs,repeat=2):
        p0 = prod(pz[z]/2 for z,y in pair)
        L = sum(prod(1+ab*y*phi((h,j),z) for z,y in pair)
                for j in range(m))/m
        cs += p0*(L-1)**2
    assert cs==((1+ab**2)**2-1)/m
    print('group, chi2',h,cs)
~~~

~~~text
nonuniform 336 100
group, chi2 1 9/16
group, chi2 2 3/16
group, chi2 3 9/64
~~~

<a id="scope"></a>

## 9　移植时必须保留的条件

### 9.1　执行和核证

给出参考分布、每个符号函数、候选对应的完整规则、价格、错误额度、入层率、真实改善门槛以及可用的访问方式。输出一套冻结规则或保留基准的决定，同时记录样本归属、各轮使用的失败额度、查询价和是否超限。

1. 先核对参考分布是乘积分布，候选密度确实是 $1+f_s$，符号函数和内积按该参考测度计算，出口之后的条件律能够共用。任意近似正交不能直接代入等式。
2. 按实际权限选 §3.2、§3.4 或 §7。收益差估计与最终独立核验按 (5) 取整。§7.2 前两步估计能量，按 §7.1 的 $\lceil 32\eta^{-2}\ln(2/\delta)\rceil$ 安排统计量份数，分别计入每份四个或两个条件结果。只对根启动可合法生成的实验用 §6 换算，乘上 $1/\lambda$ 不能取得指定并重访 $z$ 的权限。若对数取整不便，对本篇样本式中的 $x\ge2$ 可用 $\lceil\log_2 x\rceil$ 上界 $\ln x$，保持常数倍。预算表需按每轮可能存活的组数和该档的价格、规模联合上界计算，不能假定便宜组会获胜。
3. 给定硬预算低于这份构造的充分预算时，这项充分性证明不再提供保证。只有违反已证必要下界才可判“该接口不可能”。预算不够可以回退，但不得把回退计为成功发现。
4. 每次正式交付只核验选出的整套控制器。在测试结果影响未来状态时，还须按[第五篇的条件律要求](./05-errors-and-fallback.md#procedure)另行检查实施。式 (2) 约束对固定真实世界的选答事件，没有承诺后续每次实施都赢。

### 9.2　真实计算和存储

一次组标注复用于 $m_h$ 个候选，只代表一次购买。最直接的实现每对样本仍需计算 $O(m_h)$ 个函数值及累加项。一个组一个组处理时，可只保留当前各候选的计数、各存活组分数和代表编号，再另算函数表、记录及标识的空间。第 2.1 节的二元符号表可先按 $z$ 统计，再以快速 Walsh–Hadamard 变换求出全部系数。一个含 $P$ 个可见索引的组，按 $z$ 可直接定位时需 $O(n+P(1+b))$ 次加减或计数操作、$O(P)$ 个计数单元，另计生成标识和读写位成本。对一般给定函数族没有自动得到这条计算上界。

因此试验费用降低并不直接推出总耗时降低。若候选表已经很大，找出其分组并核实正交性也可能超过标注费。若只是拟合获得的分类，需从近似误差和合法观测重新推导保证。

### 9.3　已有研究与本篇问题的区别

- [Even-Dar、Mannor 与 Mansour，算法 4](https://www.jmlr.org/papers/volume7/evendar06a/evendar06a.pdf#page=10)给出经典中位淘汰。[Wu、György 与 Szepesvári，算法 2 和定理 3](https://proceedings.mlr.press/v37/wub15.pdf#page=6)已有按探测组的经验最大值淘汰、再在胜出组内选答的上界。其[实验假设](https://proceedings.mlr.press/v37/wub15.pdf#page=2)和本篇从一个可见坐标与一个结果构造多项相关估计的方式不同。§3.3 只用每组的集中和坏组数的条件期望。
- [Zhou 与 Tian，式 (6) 及引理 5.1](https://proceedings.mlr.press/v151/zhou22c/zhou22c.pdf#page=4)已在异方差识别中使用按比例分配置信额度及归一化权重的熵，[算法 2](https://proceedings.mlr.press/v151/zhou22c/zhou22c.pdf#page=6)按方差分档再淘汰。这里的权重是标注价格，不同组能共享的候选数也不同。§5 还要对预排但允许早停的所有程序给出相应必要费用。
- [Kaufmann、Cappé 与 Garivier，引理 1](https://jmlr.org/papers/volume17/kaufman16a/kaufman16a.pdf#page=7)给出序贯换测度方法。[Simchowitz、Jamieson 与 Recht，定义 3 和命题 4](https://arxiv.org/pdf/1702.05186#page=12)研究用模拟限制自适应程序可获取的信息。这里的组内混合、有限记录的卡方公式和请求下一次前的截断事件用于同时下界每个隐藏组的费用。
- 选答标准可比较[固定置信最佳选择](https://proceedings.mlr.press/v49/garivier16a.html)、[多种正确答案](https://arxiv.org/abs/1902.03475)及[随时给出合格选择](https://arxiv.org/abs/2310.10359)。本文分设误放和遗漏两个统一额度，任务允许保留基准，同时禁止以永久不接管绕开功效要求。
- 费用和反馈可比较[有价格的最佳臂识别](https://rlj.org/papers/kanarios2024cost)、[受资源限制的最佳臂识别](https://proceedings.mlr.press/v238/li24c/li24c.pdf)、[反馈图上的纯探索](https://proceedings.mlr.press/v258/russo25a.html)以及[线性行动集中自适应的价值](https://proceedings.mlr.press/v336/maiti26a.html)。这些模型的反馈、参数集、交付标准或费用单位不同。这里证明的是明确给定的共享出口实验，不能将本篇匹配界直接移到所有线性识别、反馈图或神经网络上。

文中结果按本篇给出的实验与证明理解，不作优先权声明。仍待解决的一个问题是，若每次定位同一出口本身也有一个介于零和重新整次运行之间的价格，最低费用怎样在定理 1 与定理 2 之间变化。另一个问题是怎样从实际给定的过程识别可复用的方向，同时控制识别费和近似偏差。
