# 第 10 篇　只换两个开关，为什么至少要走十步？

**保护关系、算术实现和一项变化后的最低修复费**

研究稿 v0.1 · 2026-12-27 · [研究目录](./README.md) · [带编号恢复](./09-labelled-recovery.md) · [观察与价格](./11-observation-and-prices.md)

有一排标着素数的开关。一盏灯的编号如果能写成两个已开素数之和，灯就亮。现在要把 5 换成 31。中途 36 必须始终熄灭，114、84、144 必须始终点亮。每次只能切换一个开关。

在下面列出的 20 个素数里，最少要走 **10 步**。添入一个初末关闭、中间可用的 61，最短路缩至 **4 步**。若 61 本来就开着，只需 **2 步**。真正的代价来自切换时刻必须同时成立的关系。

本文先证明一类最短路恰好等于一次部分集合覆盖的价格，再问如何把这种关系准确写成整数或素数相加。最后研究旧方案已在执行、保护规则只改一项时，可以保留哪些工作。在一种系统中，补一个备用组就能修好。在另一种系统中，旧最短路即使只有六步，改后能否到达仍可成为 PSPACE 完全问题。

[四灯例](#example) · [精确距离](#gate) · [价格与中途状态](#cost) · [算术实现](#prime) · [完整素数窗口](#window) · [修复算法](#repair) · [持续约束](#hard) · [共享与时序](#sharing) · [复算](#verify) · [边界](#scope)

<a id="example"></a>

## 1　先把可用资源列全

只计四盏指定的灯。无序和允许同数配对，此时只须这个开关开着。允许的八个可动素数为 $5,31,7,29,13,23,17,19$。另有十二个常开素数 $109,83,107,101,79,53,71,67,139,113,137,127$。在这个池内逐对相加，得到全部实现。

| 灯 | 全部实现 |
|---|---|
| 36 | $5+31,\ 7+29,\ 13+23,\ 17+19$ |
| 114 | $5+109,\ 31+83,\ 7+107,\ 13+101$ |
| 84 | $5+79,\ 31+53,\ 13+71,\ 17+67$ |
| 144 | $5+139,\ 31+113,\ 7+137,\ 17+127$ |

初态开启 $5,29,23,19$ 及常开端。终态把 5 换成 31，其他开关必须恢复。下面的路径中，负号表示关闭，正号表示开启。

由于 $5+31=36$，要先关 5 才能开 31。两者都关时，7 可以保护 114、144，13 可以保护 114、84，17 可以保护 84、144。需要其中两个。每用一个，比如 7，就得先关 29、开 7，用完还要关 7、开 29。于是至少需要 $2+2\times4=10$ 步。以下次序逐步合法，达到下界。

$$
-29,\ +7,\ -23,\ +13,\ -5,\ +31,\ -7,\ +29,\ -13,\ +23.
$$

若再允许 61，则 $114=53+61,\ 84=23+61,\ 144=61+83$。临时使用时， $+61,-5,+31,-61$ 就行。两步做不到，且每个初末相同的开关必须切换偶数次，故四步最短。若 61 初末均开，两步即达。扩大到 144 以内全部素数且其余新增资源初末关闭时，四步路线仍然合法，两步仍不行。

<a id="gate"></a>

## 2　什么时候只需检查一个必经状态？

先抽取关系。这里的 $x+y$ 表示两个开关同时开启就能实现某盏灯，一盏灯有至少一种实现就亮。第 4 节再把符号代成实际数值。

- 有一对主开关 $u,v$ 和 $m$ 对备用开关 $p_j,q_j$。这些开关各自不同。
- 永久禁灯 $S$ 的全部实现为 $u+v$ 及各 $p_j+q_j$，要求始终熄灭。
- 保护灯按 $[L]$ 编号。灯 $T_i$ 有主实现 $u+a_i,v+b_i$，以及对每个 $i\in F_j$ 的备用实现 $p_j+c_{ij}$。没有其他实现。所有辅助端 $a_i,b_i,c_{ij}$ 常开，不参与禁灯。
- 初态主开关只开 $u$，备用只开全部 $q_j$。终态主开关只开 $v$，备用恢复。任何一步仅翻转一个开关。初态、终态和每个中间态都要合法。
- 熄灭灯总数不超过整数 $b\ge1$，其中禁灯也占一个名额。以全部操作次数计费。

记 $`r=\max\{0,L-b+1\}`$。覆盖至少 $r$ 个位置所需的最少组数是

~~~math
\tau_r=\min\left\{|J|:J\subseteq[m],\ \left|\bigcup_{j\in J}F_j\right|\ge r\right\}.
~~~

约定 $\tau_0=0$，可行集合为空时最小值为 $+\infty$。

**定理 1（最低执行费）。** 在上述模型中，

$$
\boxed{D^*=2+4\tau_r.}
\tag{1}
$$

**下界。** 先后两个主开关不能同时开启，且不能在同一步交换，所以必经 $u=v=0$。记该时刻已开的 $p_j$ 的编号集为 $J$。此时全部保护都要由它们提供，故 $|\bigcup_{j\in J}F_j|\ge r$。对每个 $j\in J$，从初态到该时刻至少关过 $q_j$、开过 $p_j$。从该时刻到终态又至少关一次 $p_j$、开一次 $q_j$。这些操作彼此不同，还要关 $u$、开 $v$。下界成立。

**达到。** 保留 $u$，为最小覆盖中的每个成员先关 $q_j$ 再开 $p_j$。然后关 $u$、开 $v$，最后逐组先关 $p_j$ 再开 $q_j$。只在两主开关都关的一刻依靠备用组，其余时间主实现保护所有灯。故一份覆盖就能构造完整路径。

当 $b=0$ 时初态已非法。 $b\ge L+1$ 时直接两步。对 $b\ge1$，不可达等价于至少 $b$ 盏保护灯没有任何备用实现，列出它们和完整目录即可核证。初末不同的开关数始终是 2，但若 $`F_j=\{j\},m=L,b=1`$，执行费为 $2+4L$。允许一步同时交换两个开关会删除证明中的必经状态。

### 2.1　两个不用跑搜索的计数

在单位费用且 $\tau_r=t\lt \infty$ 时，令 $N_r$ 为大小恰为 $t$ 的达标集合数。则

~~~math
\#\text{最短路径}=N_r\left(\frac{(2t)!}{2^t}\right)^2.
\tag{2}
~~~

最短路径上额外使用任何备用组都会超过下界。两主开关均关时，每个选中的 $p_j$ 都必须保持开启，否则不足 $t$ 项。在下界取等的路径上，准备工作必须先全部完成，主开关的两步相邻。准备阶段只有 $t$ 对互不干涉的先后限制，故有 $(2t)!/2^t$ 种次序，恢复阶段同理。

不要求路径存在时也能数合法状态。开一个主开关时，各对都有三种合法状态。主开关全关时，固定已开的 $p_j$ 集合，未使用的每对可开 $q_j$ 或全关。因此

$$
|\Omega_b|=2\cdot3^m+
\sum_{J:\ |\cup_{j\in J}F_j|\ge r}2^{m-|J|}.
\tag{3}
$$

| 第 1 节的 $b$ | 合法状态 | 从初态可达 | 无向边 | 最短距离 | 最短路径数 |
|---:|---:|---:|---:|---:|---:|
| 1 | 61 | 61 | 128 | 10 | 108 |
| 2 | 73 | 73 | 176 | 6 | 3 |
| 3 | 73 | 73 | 176 | 6 | 3 |
| 4 | 81 | 81 | 216 | 2 | 1 |

第一行有三种最小覆盖，每种有六种准备顺序和六种恢复顺序。第 9 节还会从原始素数逐项生成状态图，不预先使用这些计数。

<a id="cost"></a>

## 3　不同方向的价格，以及执行到一半的状态

开启、关闭开关 $z$ 的非负固定价格分别为 $c_z^+,c_z^-$。一份备用组的往返费用为

$$
w_j=c_{q_j}^{-}+c_{p_j}^{+}+c_{p_j}^{-}+c_{q_j}^+ .
$$

与定理 1 相同的证明给出

$$
D^*=c_u^{-}+c_v^{+}+
\min_{|\cup_{j\in J}F_j|\ge r}\sum_{j\in J}w_j .
\tag{4}
$$

价格允许为零时，最优费用仍由 (4) 给出，额外的零价操作可能使最优路径数量增加，(2) 只用于单位费。

### 3.1　从当前状态重新计价

规则可以已变为 $F'_j,r'$ 和新的非负方向价格。以下假设主保护与禁灯结构保留，当前状态 $x$ 在新规则下合法，终态仍是原目标。记 $D_0(x)$ 为只对每个与终态不同的开关支付一次相应方向价格。

若 $v=1$，在主保护下先关剩余 $p_j$，再补开各 $q_j$，达到 $D_0(x)$。若 $u=v=0$，因为状态已合法，先开 $v$ 即可，同样达到 $D_0(x)$。

若 $u=1$，对每组规定如下**额外**费用，表中均用当前价格。

| 当前 $(p_j,q_j)$ | 计入 $D_0$ 的费用 | 作为后续保护组还须补付 $\widetilde w_j(x)$ |
|---|---:|---:|
| $(0,1)$ | 0 | $w_j$ |
| $(0,0)$ | $c_{q_j}^+$ | $c_{p_j}^{+}+c_{p_j}^-$ |
| $(1,0)$ | $c_{p_j}^{-}+c_{q_j}^+$ | 0 |

**定理 2（中途接续）。** 此时剩余最低费用为

~~~math
D(x,\mathrm{goal})=D_0(x)+
\min_{|\cup_{j\in J}F'_j|\ge r'}\sum_{j\in J}\widetilde w_j(x).
\tag{5}
~~~

终态要求的直接改变必须支付。后续还要经过两个主开关都关闭的状态，凡该时刻使用的一组，比较其当前状态、必经状态与终态，逐对得到表中额外费用下界。已开的 $p_j$ 可以一直保留，在 $u$ 保护下补齐所选组，交换主开关后统一恢复，恰好达到下界。已付的准备费用不再收第二次。

若规则变动立刻使当前状态违法，则全程合法模型下无法从此处合法出发。允许紧急恢复、回滚或延迟生效时须先给出相应操作。

### 3.2　辅助端能不能免费保持开启？

若辅助端初末都开且不参与禁灯，允许中途改变它也不会降低最小费用。把它一直保持开启，所有保护关系只会增多，禁灯不受影响。

若主保护辅助端仍然常开，某些备用辅助端初末都关，且不参与其他冲突，必须连同选中的备用组共同计价。对临时使用的辅助端集合 $C$ 再加 $\sum_{z\in C}(c_z^{+}+c_z^-)$，只在 $p_j$ 和相应辅助端均已准备时计算保护，可在主保护下共同准备和恢复。相同端只计一次。例如唯一备用组还须临时打开一个辅助端，最低单位费由 6 增至 8。若辅助端还参与禁灯、互斥或持有上限，这一简化没有保证。

<a id="prime"></a>

## 4　能否真的用加法实现给定目录？

抽象关系可以直接指定谁与谁配对。换成算术，池里可用的两个数只要加出某个目标，就会产生一条实现。归约需要证明所有多余的加法或者被排除，或者不可能带来更短路径。

### 4.1　选定正整数池

取 $S=2m+3$，以 $1,\ldots,2m+2$ 中和为 $S$ 的互补数对作为主对与 $m$ 个备用对。取

$$
T_i=(L+i+1)S,\qquad 1\le i\le L .
$$

对每个指定低端点 $x$，加入辅助数 $T_i-x$。这里 $x$ 为主端点之一或满足 $i\in F_j$ 的 $p_j$。低端点的两两和小于最小保护目标，两个辅助数之和大于最大保护目标。若另一个低端点 $y$ 与某个辅助数相加得到 $T_i$，就有 $T_i-T_j=y-x$。左边是 $S$ 的整数倍，右边绝对值小于 $S$，故 $i=j,x=y$。禁灯的辅助分解也被数值范围排除。

当 $L\ge1$ 时，标签大小为 $O((m+1)(L+1))$，辅助端数为所列实现数。没有保护目标时只需要互补对。

### 4.2　选定素数池

**定理 3（固定每灯关联数的算术实现）。** 禁灯由一对或多对互补开关实现。每盏指定保护灯列出若干开关，每个列出的开关都配一个常开辅助端。若每盏灯涉及的不同互补对数至多为固定常数 $a\ge1$，则可以确定性地在显式输入规模的多项式时间内，选出素数开关、素数辅助端、共同禁灯和不同的保护目标和数，恰好实现全部指定关系。

这里可以只用一对的一个端点，也可以用两个。第 2 节的结构是一个特例。证明不要求预先指定某个素数间隔有多少实现。

**第一步，按互补和分组。** 取充分大的正整数 $N$，低端候选为 $[N,2N]$ 中的素数，高端候选为 $[10N,12N]$ 中的素数。目标候选 $Y$ 取 $[11N,14N]$ 中的所有整数。以 $r_T$ 表示低端素数 $x$ 中有多少使 $T-x$ 为高端素数。由[素数定理](https://dlmf.nist.gov/27.2#E3)，两段素数数量都是 $\Theta(N/\ln N)$。所以

$$
\sum_{T\in Y}r_T=\Theta(N^2/\ln^2N),\qquad
\sum_{T\in Y}\binom{r_T}{2}=\Omega(N^3/\ln^4N).
$$

第二式用柯西不等式后减去一次项。每一对不同的低端素数 $x,y$ 由共同和 $S=x+y$ 分组。可能和数只有 $O(N)$ 种。某个 $S$ 的互补对与目标之间至少有 $\Omega(N^2/\ln^4N)$ 条边。一条边要求该对的**两个**低端点都有所需的高端素数。固定 $S$ 后，不同的互补对自动不共用端点。

**第二步，给任意所需的至多 $a$ 对留足目标。** 将上述互补对作左部， $Y$ 作右部。左部大小 $n_0\le 2N$，右部大小 $3N+1$，边数记为 $E$。从右部独立均匀有放回抽取 $b_0=2a+2$ 次。令 $X$ 为共同的左邻居，凸性给出

$$
\mathbb E|X|=\sum_x(\deg(x)/|Y|)^{b_0}
\ge n_0\left(\frac{E}{n_0|Y|}\right)^{b_0}
=\Omega\left(\frac{N}{\ln^{4b_0}N}\right).
$$

共同右邻居数小于 $\sqrt N$ 的左部 $a$ 元组称为坏组。落在 $X$ 中的坏组期望数至多

$$
\binom{n_0}{a}\left(\frac{\sqrt N}{|Y|}\right)^{b_0}=O(1/N).
$$

所以存在一次抽样，使 $|X|$ 减去坏组数仍至少为 $N/\ln^{4b_0}N$ 的某个固定正倍数。逐个从残留坏组中删一个成员即可。保留至少 $a$ 对时，更小的组也能扩成 $a$ 对，从而有足够多的共同目标。这个计数采用了 [Fox 与 Sudakov 的依赖随机选择方法](https://arxiv.org/pdf/0909.3271#page=2)。

**第三步，禁止额外分解。** 从留下的互补对中取够所需对数，记选定的全部低端点为 $W$。依次为每盏灯选一个合适的共同目标 $T_i$，要求

$$
T_i-T_j\notin W-W\quad(j<i).
\tag{6}
$$

每个旧目标至多排除 $|W|^2$ 个值。取 $\sqrt N\gt L|W|^2$ 即足够。若一盏灯没有指定端点，可以任选满足 (6) 的目标。最后只加入实际需要的辅助端 $T_i-x$。低低配对只能产生小于保护目标的数，高高配对超过全部目标，跨目标的低高配对被 (6) 排除。辅助端均大于 $S$。即使某个未采用的补数也是素数，它仍在本节的选定池之外。

**第四步，构造费用。** 从小到大按倍增搜索 $N$。筛素数，选最大边数的 $S$，枚举 $|Y|^{b_0}$ 个有序抽样并检查坏组，找到满足规模的集合后顺次挑选目标。固定 $a$ 时这些步骤各是 $N$ 的固定次多项式。所需左部规模和第三步的排除数均为输入规模的多项式， $N/\ln^{4b_0}N$ 最终超过 $\sqrt N$，故倍增到输入规模的某个固定次多项式就足够。证毕。

这个构造主要说明存在有效归约，指数和隐含常数可以很大。若 $a$ 随输入增长，同一论证给出有限存在性，不给出统一多项式时间。

<a id="window"></a>

## 5　窗口内所有素数都能动，会不会有捷径？

现在允许设计清单以外的素数临时参与。要分清**可动资源清单**和**必须保护的目标清单**。本节的资源为某个上界以内的全部素数，只计指定的禁灯和列明的保护目标。初末状态由输入指定。选定的辅助素数初末开启，额外素数初末关闭。每次操作的单位费用相同。

### 5.1　复制保护目标并限制额外配对

**定理 4。** 在上述完整资源窗口内，仅有一盏永久禁灯、 $b=1$，判定是否存在长度不超过给定上限的路径，已包含顶点覆盖的困难性。以一元长度上限和显式资源窗口为输入时，此判定问题是 NP 完全的。

**证明。** 从有 $m$ 个顶点、至少一条边的简单图出发。顶点对应备用组，边对应保护灯。每条边的主实现来自 $u,v$，备用实现来自两个端点对应的 $p_j$。它只涉及三对互补开关。由定理 1，在没有额外资源时距离为 $2+4\tau$，其中 $\tau$ 为最小顶点覆盖大小。

令 $w=|W|=2m+2$。把每条边复制成

$$
R_c=4mw+m(2m+1)+1
$$

个不同的保护目标和数，每个都用该边相同的指定低端点。用定理 3 的构造，除 (6) 外，再要求所有**非零有序目标差**互不相同。已有 $M_0$ 个目标时，禁止新差与旧差相等只需排除 $O(M_0^3)$ 个数。两个新差方向相反时，要排除至多 $O(M_0^2)$ 个中点。同向新差相等会要求两个旧目标相同。连同 (6)，总排除数仍是输入规模的多项式。增加 $N$ 使 $\sqrt N$ 超过它即可。

允许 $14N$ 以内全部素数参与。原有设计路径仍合法，因为它不使用任何额外素数。考虑费用至多 $2+4m$ 的任意合法路径，在一次 $u=v=0$ 时，令 $e$ 为开启的额外素数数。额外素数初末均关，每个至少消耗两步，主交换也要两步，故 $e\le2m$。

假设某条原边未被该时刻的设计备用组覆盖。它的 $R_c$ 个目标现在都须由涉及额外素数的配对保护。即使允许所有原辅助端和所有低端点配合额外资源，也只有以下三种来源。

1. 一个额外素数与低端点配对，至多覆盖 $w$ 盏。
2. 一个额外素数 $z$ 配上辅助端 $T_j-x$ 得到 $T_i$，则 $T_i-T_j=z-x$。因 $z\notin W$，右边非零。固定 $x$ 后至多一个有序目标对能满足，故每个 $z$ 至多覆盖 $w$ 盏。
3. 两个额外素数配对，包括同数配对，总共至多 $e(e+1)/2$ 盏。

额外覆盖总数至多

$$
2ew+e(e+1)/2\le4mw+m(2m+1)<R_c .
$$

矛盾。因此任何这么短的合法路径都在两个主开关都关闭的时刻给出一份原图顶点覆盖，且每个设计备用对依然受禁灯约束，各需四步。更长的路径不会击败原构造的上界。最短距离恰为 $2+4\tau$。取阈值 $2+4t$ 即得归约，可把 $t$ 截至 $m$。一元上限下，一条路径可逐步核对所有分解，证书长度为多项式。证毕。

此处使用顶点覆盖判定的经典 NP 完全性，见 [Richard M. Karp，Reducibility Among Combinatorial Problems，原论文重印本](https://www.cs.umd.edu/~gasarch/BLOGPAPERS/Karp.pdf)。归约没有把所有偶数都设成保护灯，也没有假定所有未采用素数在开始时都开启。

### 5.2　一个小得多的完整窗口

保留第 1 节的 $S=36$ 和八个低端点。改用六个保护目标。各行中每个目标 $T$ 配上四个低端点，加入相应的 $T-x$ 为初末均开的辅助素数。

| 两个保护目标 | 指定低端点 |
|---|---|
| 5874、7134 | 5、31、7、13 |
| 5184、6234 | 5、31、13、17 |
| 5424、7314 | 5、31、7、17 |

允许 7314 以内全部 932 个素数操作。除八个低端点和 24 个指定辅助端外，还有 900 个额外素数。第 9 节逐项核查以下上界。在两个主开关都关时，不用原备用组，一个额外素数配原来可开的端点至多覆盖一盏，两个合用至多覆盖两盏。用一个原备用组再加一个额外素数，合计至多覆盖五盏。

任何少于十步的路径至多八步。若用一个原备用组，至多还可用一个额外素数，不够六盏。若不用原备用组，最多能有三个额外素数。没有目标为素数的两倍。要补齐六盏，三个额外素数的三组两两和必须全是目标。但六个目标都被 3 整除，三组两两和同时为 3 的倍数迫使三者都被 3 整除，不可能有三个这样的互异素数。用原设计的两个备用组则十步足够。

### 5.3　另一个窗口，直接用配对计数

同一低端点集和辅助端生成规则，改用下列十二个目标。

| 备用端点 | 目标，另配 5 和 31 |
|---|---|
| 7、13 | 51444、55344、59364、62934 |
| 13、17 | 52194、52584、70254、71724 |
| 7、17 | 48414、53178、54018、56718 |

71724 以内有 7101 个素数，7045 个额外资源。这里不同的有序非零目标差彼此相减也避开 $W-W$。逐个检查额外素数与所有设计资源的配对，每个最多覆盖一个目标。若不用设计备用，至多三个额外素数连同自配和两两配对最多覆盖 $3+6=9$ 盏。若用一组，最多再用一个额外素数，合计至多 $8+1+1=10$ 盏。都不足十二盏。原十步路径仍可行。

这两例只检查短路径必须满足的覆盖条件和一条实际路线。无须枚举 $2^{932}$ 或 $2^{7101}$ 个状态。

<a id="repair"></a>

## 6　原方案还能用吗？保留多少工作才最便宜？

先留在第 2 节的结构里，假定可用备用组之间没有新增互斥。区分保留一份**可行**证书、保留一份**最优**证书，以及从已执行的具体状态继续。最后一项按 (5) 计费。

### 6.1　局部更新与最优性的复用

一份旧覆盖 $J_0$ 可以保存各位置的覆盖次数 $d_i=\sum_{j\in J_0}{\bf1}_{i\in F_j}$。单条关联的删改至多改变一个 $d_i$。维护正数的个数，只须检验它是否仍达到新门槛。若费用不变、可行域缩小而旧最优方案仍然可行，旧下界也仍有效。若只提高未用组的价格或只降低已用组的价格，其他价格与可行域不变，旧最优性也可保留。

设旧选择原本可行，变化后仍允许使用的旧成员组成 $J_0$，可用组集为 $E'$。记

$$
U_0=\bigcup_{j\in J_0}F'_j,\qquad \rho=(r'-|U_0|)_+ .
$$

必须保留 $J_0$ 时，最低新增组费为

~~~math
\min_{A\subseteq E'\setminus J_0}
\left\{\sum_{j\in A}w'_j:
\left|\bigcup_{j\in A}(F'_j\setminus U_0)\right|\ge\rho\right\}.
\tag{7}
~~~

这是把已覆盖位置删去后重新写出的必要充分条件。若只删除一条保护关联、增加一盏同样有双主保护的灯，或把 $b$ 收紧一级，且新问题仍可行，则 $\rho\le1$。缺一处时一定存在一个能补进新位置的可用组，单位操作下只须多四步。删除一整个备用组可同时造成很多缺口。

### 6.2　恢复可行只加一个成员，保持最优要换掉全部

取 $s\times s$ 个位置。每个行资源 $L_i$ 覆盖该行，每个列资源 $R_j$ 覆盖该列。另有一个位置 $z$ 由 $L_1,R_1$ 共同覆盖。所有资源同价，要求全覆盖。旧最优选择为全部行。

删去 $L_1$ 与 $z$ 的关联。保留旧方案时，只须再加 $R_1$。但覆盖整张网格必须选齐全部行或选齐全部列，否则缺少的一行与一列相交处无人保护。于是变化后唯一的大小 $s$ 的方案为全部列。原方案与新最优方案对称差为 $2s$，最短执行费用却都为 $2+4s$。

这里旧问题本来有两份最优方案，所证的是从一份已经给定的旧方案出发的修改量。若早知道哪一条关系会消失，可以预先选中另一边。

### 6.3　位置数少时，复用排除某一组的表

对指定必须覆盖的位置集合 $B$，记最低组费为 $D(B)$。取 $D(\varnothing)=0$。对任意 $i\in B$，

~~~math
D(B)=\min_{j:i\in F_j}\{w_j+D(B\setminus F_j)\},\qquad
\tau_r^w=\min_{|B|=r}D(B).
~~~

第一式按保护 $i$ 的一组分类。第二式从任一达标覆盖内选 $r$ 个位置即可。使用位集合，表有 $2^L$ 项，转移至多 $O(m2^L)$ 次，位运算另计。

假设已存有排除组 $j$ 的表 $D_{-j}$。只修改第 $j$ 组的价格或保护集合时，

~~~math
D'(B)=\min\{D_{-j}(B),\ w'_j+D_{-j}(B\setminus F'_j)\}.
\tag{8}
~~~

删除该组只取第一项。排除表要事先计算并存储。若只存前缀和后缀表，可对 $T\subseteq B$ 取 $D_{\lt j}(T)+D_{\gt j}(B\setminus T)$ 的最小值来合并。对全部 $B$ 直接做这一步可需 $3^L$ 次枚举。旧表是否划算取决于真实复用次数。

### 6.4　一条区间改成任意集合

给位置固定线性顺序，原保护集都是区间 $[\ell_j,r_j]$，价格非负。记 $H(i,t)$ 为在第 $i$ 个位置及其右侧至少覆盖 $t$ 个位置的最低费用。

~~~math
H(i,t)=\min\left\{
H(i+1,t),\ \min_{\ell_j\le i\le r_j}
\bigl[w_j+H(r_j+1,(t-(r_j-i+1))_+)\bigr]
\right\}.
\tag{9}
~~~

$H(i,0)=0$，没有位置而仍有正需求时为 $+\infty$。若最优解不覆盖 $i$，可以跳过。若覆盖 $i$，从其中任选一条覆盖它的区间。该区间解决从 $i$ 到其右端的全部位置，其余区间足以完成右侧的剩余需求。反向合并给出可行解。逐项求值的简单实现用 $O(mLr)$ 次区间检查，另计边界及建表。

只让某一组改成任意集合 $B$。删去它的旧区间，对其余实例作两次计算。记 $H_{\rm int}(V,t)$ 为只在有序子集 $V$ 上要求覆盖 $t$ 个位置的最优值，则新最优值为

~~~math
\min\{H_{\rm int}([L],r),\ w_B+H_{\rm int}([L]\setminus B,(r-|B|)_+)\}.
~~~

第二项将已经覆盖的位置删去再按原顺序编号。每个原区间与剩余位置的交在新顺序下仍是区间或空集。第 3 节的剩余价格也能直接用于此算法。

### 6.5　若更新方案本身也收费

若要同时计执行费和修改已有组清单的费用，可最小化

$$
\sum_{j\in J}w'_j+\lambda\sum_{j\in J\triangle J_0}d_j,\qquad \lambda,d_j\ge0 .
$$

展开后，旧成员的有效价格为 $w'_j-\lambda d_j$，新成员为 $w'_j+\lambda d_j$，再加一个固定项。可行性向上封闭时，负有效价格的可用组全选总不吃亏，删去其已覆盖的位置后再解非负价格问题。若修改动作本身就是第 3 节已经计费的同一物理操作，需要去重。

<a id="hard"></a>

## 7　若准备时也必须一直维持其他关系

**定理 5。** 允许保护灯缺少主实现，其他操作仍然是每次翻转一个开关。即使给出旧最短路及其六步最优性证明，新增一盏保护灯后的可达性也可以是 PSPACE 完全的。在下述构造中，新距离也有精确表达式。

**起点。** 给定 3-CNF 公式 $\varphi$ 的两个满足赋值 $s,t$，问能否通过每次翻转一位且始终满足公式，从 $s$ 到 $t$。这是 [Gopalan 等第 3.3 节引理 3.6](https://arxiv.org/pdf/cs/0609072#page=13) 的指定两端可达性问题。删去重言式子句不改变满足赋值图。记原图距离为 $d_{\rm orig}$，不连通时为 $+\infty$。

可加入 $h$ 个自由变量，在两端取相反值，使增广端点至少有两处不同。仍用 $s,t$ 指增广端点。由于新增位不出现在任何原子句，投影旧变量与逐个修改新增变量给出

$$
d_{\rm pad}=d_{\rm orig}+h.
$$

**构造。** 主对为 $u,v$，备用对为 $p,q$。另为每个变量给一对文字开关 $x_i^0,x_i^1$。全部互补对的两端同时开都是禁灯 $S$ 的实现。预算 $b=1$，禁灯以外须全部点亮。以下把“开关加常开辅助端”简写为对应开关。

- 每个原子句给一盏灯，由该子句的任一满足文字点亮。
- 每个变量再给一盏灯 $G_i=u\lor v\lor p\lor x_i^{t_i}$。
- 初态和终态均开赋值 $s$ 对应的全部文字，开 $q$、关 $p$。两端只把 $u$ 换成 $v$。

**旧最优证书。** 保持赋值 $s$，走 $-q,+p,-u,+v,-p,+q$。若少于六步，只可能为两步或四步。除主交换外，至多一个其他开关能临时改变再复原。既不能开备用 $p$，也不能把一个变量的文字从一端换到另一端再还原。当两个主开关都关闭时，至少两盏 $G_i$ 熄灭，故六步最短。

**只加一盏灯。** 新增必须点亮的 $K=q$。于是 $p$ 始终不能开。两主开关均关时，全部 $G_i$ 迫使文字取完整赋值 $t$。新距离为

$$
\boxed{D_{\rm new}=4d_{\rm pad}+2=4(d_{\rm orig}+h)+2.}
\tag{10}
$$

沿最短满足赋值路径从 $s$ 到 $t$，每次先关旧文字再开新文字。两个端点赋值都满足公式，子句不含一对相反文字，故在双文字都关的间隙，涉及这一位的每个子句都仍有其他文字满足。主开关保障 $G_i$。达到 $t$ 后交换主开关，沿原路把文字送回 $s$，得到上界。

反向，合法开关状态中每个子句都已有一个开启的满足文字。暂时没有开文字的变量可以任意补足。沿路径维护完整赋值，关文字时保留旧值，开相反文字时才更新。得到的每一步仍满足公式。把路径在必经的完整赋值 $t$ 处分开，每段的每次布尔改变都要付关旧、开新两步。去程和回程各至少 $2d_{\rm pad}$ 个文字操作，再加主交换，得到下界，亦保持不可达性。

若原端点相同而加入两个相反自由位， $d_{\rm orig}=0$，新距离为 10。若原端点已至少相差两位且未加变量，可直接使用 $4d_{\rm orig}+2$。

一个状态只需线性个开关位描述，邻接和合法性可多项式时间检查。若可达，存在长度小于状态数的简单路径。用二进制计步、逐个猜相邻状态可在非确定性多项式空间内检查，因 $\mathrm{NPSPACE}=\mathrm{PSPACE}$ 得到成员性。归约给出困难性。等价变体包括本已有 $K$ 时将 $b$ 从 2 收紧到 1，或无 $K$ 时直接禁用 $p$。前一变体的旧六步路径只会额外熄灭 $K$，旧短路反证用到两处不同。

这些保护灯都只涉及常数个互补对，故第 4 节的选定池构造可实现。新增灯要用的独立辅助端也可在旧池中事先常开，只在更新时把其目标列入清单。第 5 节的完整窗口复制法依赖多项式短路上限，这里没有该保证。

<a id="sharing"></a>

## 8　多次交换，信息到达的时刻值多少钱？

连续执行 $K$ 次主开关交替交换，每次要求自己的覆盖 $(F_j^{(t)},r_t)$。状态中有主开关开启时，所有该阶段必要保护都满足。各阶段共用备用资源，可以随时新增，已有备用保持开启不产生持有费，也不妨碍后续任务。全部结束时统一恢复备用。

若任务清单预先给定，最低总费用为

~~~math
\boxed{
2K+4\min_J\left\{|J|:
\forall t,\ \left|\bigcup_{j\in J}F_j^{(t)}\right|\ge r_t\right\}.
}
\tag{11}
~~~

必要性取实际路径中曾经使用的备用组并集。在每次交换中，两个主开关都关时的备用组满足当次要求。各组都要从初始状态准备好，最终恢复，至少四步。反向可在首次交换前一次备齐，最后统一恢复。

若任务逐次揭晓，首次需要时启用、之后一直保留就够。给定每次实际选择的组，依此执行只需 $2K+4|J_{\rm used}|$ 步。迟到的信息可能迫使程序启用**更多不同的组**。在最终使用并集相同的条件下，当前规则下没有重复切换同一备用组的必要。若资源有容量限制、互斥、持有费或阶段清空，再另计切换。

例如第一次可以任用 A、B 中一组，第二次在第一次交换完成后才揭晓必须用哪一组。

| 可见信息和费用口径 | 最低费用 | 理由 |
|---|---:|---|
| 事前知道两次要求 | 8 | 只备第二次所需的组 |
| 事后揭晓，确定性最坏 | 12 | 先备一组可能选错，同时备两组也要付两组费 |
| 事后揭晓，第二次独立等概率，期望 | 10 | 先备一组，以一半概率再备另一组 |

这里第一次的承诺已执行。若允许看见第二次要求后再决定第一次，就换了问题。

<a id="verify"></a>

## 9　独立复算

以下各段可分开运行，使用 Python 3.10+ 标准库，保留断言。之后给出预期标准输出。程序检查有限实例，数值核对不承担一般性证明。

### 9.1　从素数本身生成关系和全部状态

正负号分别表示开、关。先按四个目标重新生成所有配对，不把抽象覆盖关系当作搜索输入。四档预算从必须保护全部目标，一直到可以不用备用组。

~~~python
from collections import deque
from itertools import combinations_with_replacement
from math import isqrt

mov = (5,31,7,29,13,23,17,19)
fixed = {109,83,107,101,79,53,71,67,139,113,137,127}
pool = set(mov) | fixed
assert len(pool) == 20
assert all(all(x % j for j in range(2,isqrt(x)+1)) for x in pool)
targets = (36,114,84,144)
def pairs(values):
    return {t: [(a,b) for a,b in combinations_with_replacement(sorted(values),2)
                if a+b == t] for t in targets}

def active(on, E):
    return {t for t in targets if any(a in on and b in on for a,b in E[t])}

initial, goal = 1+8+32+128, 2+8+32+128
def board(allowed, always, moving):
    E = pairs(allowed)
    return {s: active(always | {x for i,x in enumerate(moving) if s >> i & 1}, E)
            for s in range(1 << len(moving))}

def bfs(table, n, b):
    ok = {s for s,t in table.items() if 36 not in t and 4-len(t) <= b}
    dist, paths = {initial: 0}, {initial: 1}
    queue, edges = deque([initial]), 0
    while queue:
        x = queue.popleft()
        for i in range(n):
            y = x ^ (1 << i)
            if y not in ok:
                continue
            edges += 1
            if y not in dist:
                dist[y], paths[y] = dist[x]+1, 0
                queue.append(y)
            if dist[y] == dist[x]+1:
                paths[y] += paths[x]
    return len(ok),len(dist),edges//2,dist[goal],paths[goal]

for t,ps in pairs(pool).items():
    print(t,ps)
for extra in ("absent", "movable", "always"):
    digits = mov + ((61,) if extra == "movable" else ())
    on = fixed | ({61} if extra == "always" else set())
    table = board(set(digits) | on, on, digits)
    result = [bfs(table,len(digits),b) for b in range(1,5)]
    if extra == "absent":
        for row in result:
            print(*row)
        s = initial
        for d in (-29,7,-23,13,-5,31,-7,29,-13,23):
            j = mov.index(abs(d))
            assert (s >> j & 1) == (d < 0)
            s ^= 1 << j
            assert table[s] == {114,84,144}
        assert s == goal
    else:
        print(extra,[row[-2] for row in result])
~~~

~~~text
36 [(5, 31), (7, 29), (13, 23), (17, 19)]
114 [(5, 109), (7, 107), (13, 101), (31, 83)]
84 [(5, 79), (13, 71), (17, 67), (31, 53)]
144 [(5, 139), (7, 137), (17, 127), (31, 113)]
61 61 128 10 108
73 73 176 6 3
73 73 176 6 3
81 81 216 2 1
movable [4, 4, 4, 2]
always [2, 2, 2, 2]
~~~

### 9.2　完整素数窗口的额外配对

先检查指定低端点与辅助端之间的**全部**目标配对，再对每个额外资源枚举其与设计资源的配对。第一例对额外资源两两求和，单独检查一个设计备用组加一个额外资源。第二例用更强的单资源上界。所有上界都允许原辅助端继续开着。忽略额外资源可能造成的禁灯冲突只会放宽上界。

~~~python
from itertools import combinations, combinations_with_replacement
from math import isqrt

W = {5,31,7,29,13,23,17,19}
Q = {29,23,19}
base = ({7,13}, {13,17}, {7,17})
for blocks in (((5874,7134), (5184,6234), (5424,7314)),
               ((51444,55344,59364,62934), (52194,52584,70254,71724),
                (48414,53178,54018,56718))):
    design = {t: {5,31} | g for line,g in zip(blocks,base) for t in line}
    T = set(design)
    H = {t-x for t,endpoints in design.items() for x in endpoints}
    P = {x for x in range(2,max(T)+1)
         if all(x % i for i in range(2,isqrt(x)+1))}
    assert len(H) == len(T)*4 and W | H <= P
    B = W | H
    sums = list(combinations_with_replacement(sorted(B),2))
    assert {(x,y) for x,y in sums if x+y == 36} == {(5,31),(7,29),(13,23),(17,19)}
    for t,X in design.items():
        assert {(x,y) for x,y in sums if x+y == t} == {(x,t-x) for x in X}
    O = P - B
    def front(on):
        return {t for t in T if any(t-x in on for x in on)}
    on = H | Q | {5}
    for d in (0,-29,7,-23,13,-5,31,-7,29,-13,23):
        if d > 0:
            assert d not in on
            on.add(d)
        elif d < 0:
            on.remove(-d)
        assert not any(36-x in on for x in on) and front(on) == T
    assert on == H | Q | {31}
    print(max(T),len(P),len(O),len(H))
    if len(T) == 6:
        assert all(t % 3 == 0 and t//2 not in P for t in T)
        one = {x: front(H | Q | {x}) for x in O}
        two = max(len(one[x] | one[y] | (T & {x+y})) for x,y in combinations(O,2))
        both = max(len(front(H | (Q-{36-p}) | {p,x}))
                   for p in (7,13,17) for x in O)
        print("one, two, prepared+one",max(map(len,one.values())),two,both)
    else:
        diffs = {i-j for i in T for j in T}
        assert len(diffs) == 1+len(T)*(len(T)-1)
        bad = {i-j for i in W for j in W}
        assert all(i-j not in bad for i,j in combinations(diffs,2))
        assert max(sum(t-x in B for t in T) for x in O) == 1
        for used in (0,1):
            e = 3 - 2*used
            upper = 8*used + e + e*(e+1)//2
            assert upper < len(T)
            print("prepared, upper",used,upper)
~~~

~~~text
7314 932 900 24
one, two, prepared+one 1 2 5
71724 7101 7045 48
prepared, upper 0 9
prepared, upper 1 10
~~~

### 9.3　中途状态与方向费用

三个备用组各保护三盏灯的任意子集，共 $8^3$ 种。每对开关用两位编码，低位为主开关 $u$ 或备用 $p$，高位为 $v$ 或 $q$。只取 00、01、10 三种状态。价格元组依次给开启、关闭费用。以终态为源跑反向最短路，每条反向边用其**原方向**价格。第一行汇总全部合法状态费用组合和其中的不可达数。

~~~python
from heapq import heappop, heappush
from itertools import product
from math import inf

states = {sum(v << (2*i) for i,v in enumerate(a))
          for a in product((0,1,2), repeat=4)}
goal = sum(2 << (2*i) for i in range(4))
def chosen(x):
    return sum(((x >> (2*i)) & 1) << (i-1) for i in range(1,4))

def extra(x,j,c):
    a = x >> (2*j) & 3
    if a == 1:
        return 0
    return sum(c[2*j]) + (sum(c[2*j+1]) if a == 2 else 0)

tests = impossible = 0
for cost in ([(1,1)]*8, [(i%3, (2*i+1)%5) for i in range(8)]):
    direct = {x: sum(cost[i][x >> i & 1] for i in range(8) if (x^goal) >> i & 1)
              for x in states}
    price = {(x,j): sum(extra(x,i+1,cost) for i in range(3) if j >> i & 1)
             for x in states for j in range(8)}
    reverse = {x: [(x^(1 << i), cost[i][1-(x >> i & 1)])
                   for i in range(8) if x^(1 << i) in states] for x in states}
    for a,b,c in product(range(8), repeat=3):
        cover = (0,a,b,a|b,c,c|a,c|b,a|b|c)
        for r in range(4):
            enough = {j for j,v in enumerate(cover) if v.bit_count() >= r}
            ok = {x for x in states if x & 3 or chosen(x) in enough}
            dist, queue = {goal: 0}, [(0,goal)]
            while queue:
                d,x = heappop(queue)
                if d > dist[x]:
                    continue
                for y,w in reverse[x]:
                    if y in ok and dist.get(y,inf) > d+w:
                        dist[y] = d+w
                        heappush(queue, (d+w,y))
            for x in ok:
                v = direct[x]
                if x & 1:
                    v += min((price[x,j] for j in enough), default=inf)
                assert dist.get(x,inf) == v
                tests += 1
                impossible += v == inf
print("states tested, unreachable",tests,impossible)
~~~

~~~text
states tested, unreachable 283776 10368
~~~

### 9.4　异常区间、网格修改量与两次交换

对四个位置，从十个非空区间选三条，加入一个任意子集，共用价格 $2,0,5,3$。从零到四的门槛分别比较两次区间递推与完整子集枚举。再列出网格的旧方案到新最优方案的对称差，最后枚举两次交换的第一次选择及两种后续要求。

~~~python
from functools import lru_cache
from itertools import combinations,product
from math import inf

def solve(rest, intervals, cost):
    line = sorted(rest)
    @lru_cache(None)
    def h(i, t):
        if t <= 0:
            return 0
        if i == len(line):
            return inf
        best = h(i+1,t)
        for j,a in enumerate(intervals):
            if line[i] in a:
                r = max(v for v in range(i,len(line)) if line[v] in a)
                best = min(best, cost[j]+h(r+1,t-(r-i+1)))
        return best
    return h

positions = set(range(4))
intervals = [set(range(i,j+1)) for i in range(4) for j in range(i,4)]
subsets = [{j for j in positions if v >> j & 1} for v in range(16)]
w, cases = (2,0,5,3), 0
for e in combinations(intervals,3):
    a = solve(positions,e,w)
    for x in subsets:
        b = solve(positions-x,e,w)
        f = e+(x,)
        items = [(len(set().union(*(f[i] for i in j))), sum(w[i] for i in j))
                 for j in subsets]
        for t in range(5):
            opt = min((v for u,v in items if u >= t),default=inf)
            assert min(a(0,t), w[-1]+b(0,t-len(x))) == opt
            cases += 1
print("interval cases", cases)

for s in (1,2,3,4):
    old = (1 << s)-1
    valid = [z for z in range(1 << (2*s)) if z >> s & 1 and
             all((z >> i & 1) or (z >> (s+j) & 1)
                 for i,j in product(range(s),repeat=2))]
    keep = min((old^z).bit_count() for z in valid if old & z == old)
    opt = min((z.bit_count(),(old^z).bit_count()) for z in valid)
    assert keep == 1 and opt == (s,2*s)
    print("side, keep, optimal edits", s, keep, opt[1])

rows = [[4+4*(first | second).bit_count() for second in (1,2)] for first in (1,2,3)]
print("known, worst, fair",max(map(min,zip(*rows))),min(map(max,rows)),
      min(sum(row) for row in rows)//2)
~~~

~~~text
interval cases 9600
side, keep, optimal edits 1 1 2
side, keep, optimal edits 2 1 4
side, keep, optimal edits 3 1 6
side, keep, optimal edits 4 1 8
known, worst, fair 8 12 10
~~~

### 9.5　旧距离为六，新增一盏灯以后

遍历三变量所有满足集合。每个被排除的完整赋值给一条恰好排除它的三文字子句。于是一个部分赋值点亮全部子句灯，当且仅当它的**全部**完整扩展都在满足集合中。以下程序独立建立布尔赋值图、旧开关图和新增 $K$ 后的开关图。另用一个没有限制的原变量和两个相反自由位检查补位费用。

~~~python
from collections import Counter,deque
from itertools import combinations,product
from math import inf

def distance(valid, start, goal, bits):
    queue, cost = deque([start]), {start:0}
    while queue:
        x = queue.popleft()
        if x == goal:
            return cost[x]
        for i in range(bits):
            y = x ^ (1 << i)
            if y in valid and y not in cost:
                queue.append(y)
                cost[y] = cost[x]+1
    return inf

def full(v):
    return sum(1 << (2*i+((v >> i)&1)) for i in range(3))

partial = [sum(z) for z in product((0,1,2),(0,4,8),(0,16,32))]
extend = {x:{v for v in range(8) if x & full(v) == x} for x in partial}

def switch(W, s, t):
    # Bits 6,7 are u,v. Bits 8,9 are p,q.
    lit = [x for x in partial if extend[x] <= W]
    old = {x+uv+pq for x in lit for uv in (0,64,128) for pq in (0,256,512)
           if uv or pq == 256 or x == full(t)}
    new = {x for x in old if x & 512}
    a,b = full(s)+64+512, full(s)+128+512
    return distance(old,a,b,10),distance(new,a,b,10)

counts = Counter()
for mask in range(256):
    W = {j for j in range(8) if mask >> j & 1}
    for s,t in combinations(sorted(W),2):
        if (s^t).bit_count() < 2:
            continue
        d = distance(W,s,t,3)
        old,new = switch(W,s,t)
        assert old == 6 and new == 4*d+2
        counts[d,new] += 1
print("total",sum(counts.values()))
for pair in sorted(counts):
    print(*pair,counts[pair])
print("padded equal endpoints",switch(set(range(8)),0,6))
~~~

~~~text
total 1024
2 10 576
3 14 184
4 18 36
inf inf 228
padded equal endpoints (6, 10)
~~~

<a id="scope"></a>

## 10　哪些结论可以带到另一种系统？

- [Gandhi、Khuller 与 Srinivasan 的部分覆盖研究](https://www.sciencedirect.com/science/article/abs/pii/S0196677404000689)与本文都要选择一些集合满足最低覆盖要求。本文使用显式开关关系推导覆盖费恰等于路径费的可变部分，覆盖求解器收费另计。
- [集合覆盖重构中的最小峰值问题](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.ICALP.2024.85)要求逐步从一份覆盖改为另一份并控制中间集合数。这里控制的是熄灭灯数，求的是实际翻转总费。两种限制会给出不同的状态图。
- [Mouawad 等关于满足赋值最短重构的研究](https://arxiv.org/abs/1404.3801)区分了可达性与最短路的复杂性。第 7 节的转换额外给出了已知旧六步最优证书和一次约束变化。
- 本文对算术实例的验证只使用指定资源域、指定目标灯和指定初末条件。第 5 节证明允许扩大资源窗口时仍能构造困难实例。若改为窗口内所有偶数都必须计入预算、资源初末全开、每灯关联数无界，需分别重做相应的下界、可行路线或构造费用证明。

实际迁移时，先列全能让某个目标成立的操作，给出不可跳过的中间状态。再检查准备和恢复阶段是否始终安全，辅助资源是否独立，报价和执行是否分别计费。如果任务本身只给出了信息恢复表，[第十一篇](./11-observation-and-prices.md#bridge)会说明何时可以据此推出距离。
