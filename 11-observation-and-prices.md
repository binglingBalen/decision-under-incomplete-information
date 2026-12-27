# 第 11 篇　从一份恢复表到最低费用，还要问多少次？

**共同覆盖、带噪检验与离散资源价格**

研究稿 v0.1 · 2026-12-27 · [研究目录](./README.md) · [共享反馈](./06-shared-feedback.md) · [发现与核证](./08-discovery-and-certification.md) · [联合恢复](./09-labelled-recovery.md) · [实际操作](./10-reconfiguration-and-repair.md)

给两套系统同样的操作单价，并对未保护的部分按比例罚款。无论把两项价格调到多高，两套系统的最低总报价始终相同。现在改成硬性要求，500 个位置至少要保护 486 个。一套要走 **14 步**，另一套只要 **10 步**。[第 3 节](#prices)给出全部数字。

缺失的结构能否从别的接口补回来？若能给每种资源单独定价，只看满足硬门槛的最低报价，就能恢复全部可行集合。已知任意至少 $k$ 份消息的带编号恢复表，固定 $m,k$，在表与门槛上取最坏情况，恰好需要

~~~math
\binom m{\min\{k-1,\lfloor m/2\rfloor\}}
~~~

次精确询价。只返回某一组的一次随机命中结果时，问题又改变了。即使预排查询也可以提前停止，允许根据已有结果改选下一组仍然可以节省一整个对数因子。

本文分别计算执行一次转换的步数、获取遗漏信息的费用和询问最优价格的次数。产生一次最优报价本身可能已经是一个困难的计算任务。

[操作模型](#bridge) · [门槛和共同承诺](#completion) · [统一价格的盲点](#prices) · [独立扰动](#hidden) · [精确询价](#quotes) · [已知格距](#grid) · [带噪检验](#tests) · [计算与矩阵秩](#rank) · [复算](#verify) · [来源与边界](#scope)

<a id="bridge"></a>

## 1　一个可以同时从信息侧和操作侧定义的对象

### 1.1　信息侧

沿用[第九篇定理 1](./09-labelled-recovery.md#criterion)的有限精确模型。原文是独立公平比特，写出 $m$ 份等率确定消息， $M=[m]$， $m\ge k\ge2$， $kR=1-d$。任意 $k$ 份无错填，期望擦除比例不超过 $d$。接收者总是报告能确定的全部原位。

随机均匀取原文和独立均匀的一位，翻转它，令 $q_A$ 为恰好改变编号集合 $A$ 的概率。定义

$$
F_q(J)=\sum_{A\cap J\ne\varnothing}q_A,\qquad
U_q(J)=1-F_q(J).
$$

$F_q$ 是覆盖量， $U_q$ 是未覆盖量。已知表 $h(D)$ 记录失去 $D$ 后的规范擦除比例， $|D|\le m-k$。实际收到 $J$ 时，

$$
F_q(J)=1-h(M\setminus J)\quad (|J|\ge k),\qquad
F_q(J)\ge |J|R\quad (|J|\le k).
\tag{1}
$$

$|J|=k$ 时两式均取等。任一有理概率分布满足 (1) 和顶层等式 $h(D)=d$（ $|D|=m-k$），都可由同一套有限精确编码实现。小组的真实读出比例至多为 $|J|R$，它和 $F_q(J)$ 可以不同。

### 1.2　操作侧

沿用[第十篇定理 1](./10-reconfiguration-and-repair.md#gate)。每个正质量的 $A$ 是一个保护对象，重 $q_A$。每个编号 $j$ 有一对互斥备用开关 $p_j,q'_j$，初末都只开 $q'_j$。准备时先关 $q'_j$ 再开 $p_j$，恢复时反过来。 $p_j$ 保护所有含 $j$ 的对象。互斥的两主开关 $u,v$ 各能单独保护全部对象。初态只开 $u$，终态只开 $v$，每步只改一个开关。禁止同时开启互斥两端。允许未保护对象的总质量至多为 $\varepsilon\in[0,1]$。

每条路径必经 $u=v=0$。此刻若准备了集合 $J$，未保护质量正好是 $U_q(J)$。每个准备过的组至少四步，另有主开关两步。保持一个主开关开启即可准备或收尾。故

~~~math
\boxed{
\ell_q(\varepsilon)=\min\{|J|:F_q(J)\ge1-\varepsilon\},\qquad
D_q(\varepsilon)=2+4\ell_q(\varepsilon).
}
\tag{2}
~~~

空可行族记为 $+\infty$。有理权重的共同分母为 $B$ 时，可复制为 $B$ 盏保护灯，连同必灭的禁灯，最多允许 $1+\lfloor B\varepsilon\rfloor$ 盏熄灭。展开成实体灯的费用取决于 $B$。

这是按翻转影响**专门建造**的保护系统。这里没有定义重写原消息的操作或通信价格。若任务改成真实读出原文，必须回到消息原像。

<a id="completion"></a>

## 2　哪些费用可以从表中直接读出？

### 2.1　三个门槛

记 $c_0=h(\varnothing)=q_\varnothing$。

| 允许漏保质量 | 可推出的最少备用组数 |
|---|---|
| $0\le\varepsilon\lt c_0$ | 不可达 |
| $c_0\le\varepsilon\lt d$ | 严格超过 $k$，整张高层表已经足够 |
| $\varepsilon=d$ 且 $c_0\lt d$ | 恰好 $k$ |
| $\varepsilon=d=c_0\lt 1$ | 同一张表可以分别需要 $1,\ldots,k$ 项 |
| $d\lt \varepsilon\lt 1$ | 至多 $k$，一般还须了解未知权重 |
| $\varepsilon=1$ | 零项，实际两步 |

当 $d=1$ 时所有质量都在空集，只有最后一行可达。 $d=0$ 时没有严格低于 $d$ 的合法门槛。

**证明。** 空集权重不能由备用组保护。若 $\varepsilon\lt d$，任意至多 $k$ 项可扩成 $k$ 项，覆盖不超过 $1-d$。达标组只能在高层查找，所以可达时

~~~math
\ell_q(\varepsilon)
=m-\max\{|D|:|D|\le m-k,\ h(D)\le\varepsilon\}.
~~~

在 $\varepsilon=d$ 处，若某个小组 $J$ 已覆盖 $1-d$，还有一个未被命中的非空正权对象，就从它选一项加入 $J$，再扩到 $k$ 项。覆盖会严格超过 $1-d$，违反 (1)。所以小组可达时必有 $c_0=d$。此时 $h$ 必在全部可见位置恒等于 $d$。要让最少组数恰为 $j\in[1,k]$，把非空质量 $1-d$ 均匀放在全部大小 $m-j+1$ 的支撑上。任意 $j$ 项命中全部，任意 $j-1$ 项漏掉一个。下一小节说明其容量也合格。其余各行由空集和 $k$ 元组的覆盖量直接得到。

### 2.2　平坦表的最坏合法实现

若 $h(D)\equiv d\lt 1$，任一非空正质量支撑的大小至少为 $m-k+1$。在大小恰为 $s$ 的组中均匀选取一个，它漏掉给定非空支撑的概率至多为 $\binom{k-1}{s}/\binom ms$，上指标小于下指标时二项式系数为零。因此

$$
\max_{|J|=s}F_q(J)\ge
(1-d)\left(1-\frac{\binom{k-1}{s}}{\binom ms}\right).
$$

将所有非空质量均匀放在大小为 $m-k+1$ 的支撑上，所有 $s$ 同时取等。此分布和上一节的构造都满足容量。对大小固定为 $a$ 的均匀支撑，依次加入不同资源，第 $i$ 项首次命中的概率为 $\binom{m-i}{a-1}/\binom ma$，随 $i$ 非增。因此覆盖率为离散凹函数，在 0 与 $k$ 处取 0 与 $1-d$，中间至少为 $sR$。

允许了解实际权重再选组，取最坏补全，得到精确公式

~~~math
\boxed{
\max_{q\text{ 补全 }h}\ell_q(\varepsilon)=
\min\left\{s:
d+(1-d)\frac{\binom{k-1}{s}}{\binom ms}\le\varepsilon
\right\}.
}
\tag{3}
~~~

最好补全只需把 $1-d$ 放在全集，于 $d\le\varepsilon\lt 1$ 时只需一项。在 $m=3,k=2,d=0$ 的同一张表上，覆盖全部可分别需要 1 项和 2 项，执行费为 6 与 10。

### 2.3　每种实现各有办法，和提前选好同一组

令 $t=m-k$，反演 $p_A=\sum_{D\subseteq A}(-1)^{|A|-|D|}h(D)$， $|A|\le t$，令 $Q=1-\sum_{|A|\le t}p_A$。以下假定表已经通过[第九篇的可实现性判据](./09-labelled-recovery.md#criterion)。把余量 $Q$ 集中到全集时的覆盖记为 $`F^*`$，特别规定 $`F^*(\varnothing)=0`$。全部合法补全 $\mathcal Q(h)$ 由小支撑 $p_A$ 和变量 $y_B=q_{M\setminus B}$ 表示，见[补全证明](./09-labelled-recovery.md#representation)。

$$
\begin{aligned}
&y_B\ge0\quad (|B|<k),\qquad \sum_B y_B=Q,\\
&\sum_{B\supseteq J}y_B\le F^*(J)-|J|R
\qquad(1\le |J|<k).
\end{aligned}
\tag{4}
$$

对非空 $J$，$`F_q(J)=F^*(J)-\sum_{B\supseteq J}y_B`$。对 $J=\varnothing$ 直接置 $F_q=0$。令 $\theta=1-\varepsilon$。给定最多 $s$ 项的预算，以下各式分别与 $\theta$ 比较，大于或等于就能达标。

| 哪些信息在选择时可用 | 应比较的覆盖量 | 求法 |
|---|---|---|
| 至少一种实现有解 | $\max_q\max_{\lvert J\rvert\le s} F_q(J)$ | 所有非空组同时用 $`F^*`$ |
| 每种实现都允许按其内容另选 | $\min_q\max_{\lvert J\rvert\le s}F_q(J)$ | 取 (4)，最小化 $z$，对所有候选加 $F_q(J)\le z$ |
| 必须预先固定同一个集合 | $\max_{\lvert J\rvert\le s}\min_q F_q(J)$ | 对每个非空小组使用第九篇 (12)，高层用已知值 |

$s=0$ 时三者均为零。第二行会产生许多集合约束，没有作多项式求解承诺。连续补全多面体有理，前两行的极值有有理见证，第三行逐个集合也有有理最小点，因此这些式子可直接用于可选有限块长的精确模型。

取 $m=3,k=2,d=0$ 的平坦表， $s=1$。第一行是 1，第二行是 $2/3$，第三行是 $1/2$。第三行的每个预选单点都可被针对。将一半质量放在其补集，另一半放在全集即可。三者只用了同一张表。

### 2.4　影响相同，实际读出仍可不同

下面每个数字表示六位二进制掩码，输出对应原文位的异或。取 $m=3,k=2,n=6,d=0$。

| 编码 | 第一份三行 | 第二份三行 | 第三份三行 |
|---|---|---|---|
| 甲 | 1、14、48 | 18、36、47 | 19、42、31 |
| 乙 | 3、12、48 | 17、36、47 | 18、40、31 |

两者任意两份都恢复全部，每一位都影响全部三份，即 $q_{123}=1$。两套单份可单独读出的位数分别为 $(1,0,0)$ 与 $(0,0,0)$。要求读出至少一位时，最少消息数为 1 与 2。第 9 节直接从原像核对。

一般地，若 $d\le\varepsilon\lt d+R$，小组最多能读出 $(k-1)R=1-d-R\lt 1-\varepsilon$。真实读出至少 $1-\varepsilon$ 所需消息数恰为 $k$。此时保护系统却可能只需一组。

<a id="prices"></a>

## 3　把每次操作都定成同一个价，会丢掉什么？

设 $f_\ell=\max_{|J|=\ell} F_q(J)$， $w_\ell=1-f_\ell$。固定主交换费和备用组的四次切换折算以后，把每组费用与单位漏保罚款之比记作 $\lambda\ge0$。只能观察

~~~math
\Phi(\lambda)=\min_{0\le\ell\le m}\{w_\ell+\lambda\ell\}.
~~~

**命题 1。** 全部这样的精确价格只能恢复点列 $(\ell,w_\ell)$ 的下凸包边界。若 $f_\ell$ 的边际增益非增，能恢复每个最优覆盖值。

对每个 $\lambda$，直线 $y=\Phi(\lambda)-\lambda x$ 在点列下方且碰到点列。反过来，由于 $w_\ell$ 非增，下凸包各线段的斜率都非正，每条这样的边都有相应的 $\lambda$。端点也可用极端价格支持。所以取上确界得到下凸包边界。若 $f_\ell$ 离散凹，点列中的每一点都在边界上。一个充分条件是 $q_A$ 只依赖 $|A|$，沿用第 2.2 节首次命中概率的计算即可。即使恢复了最优值序列，也未必知道具体哪几个编号可行。

### 3.1　同表、同统一报价，最短路不同

取 $m=6,k=5,d=0,R=1/5$。以下整数均除以 500，未列支撑权重为零。

| 支撑 | 系统一 | 系统二 |
|---|---:|---:|
| ABCDEF | 400 | 400 |
| AB、AC、AD 各 | 25 | 25 |
| BE | 5 | 6 |
| CE | 5 | 4 |
| CF、DF、BD 各 | 5 | 5 |

每个非空组至少覆盖 $400/500$，任意五份命中全部支撑，故 (1) 成立。高层表全部为零。枚举六个编号的 64 个子集，最高覆盖量如下。

| 项数 | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---:|---:|---:|---:|---:|---:|---:|
| 系统一 | 0 | 475 | 485 | 500 | 500 | 500 | 500 |
| 系统二 | 0 | 475 | 486 | 500 | 500 | 500 | 500 |

在两项处，漏保量为 15 和 14，连接一项与三项的线段在这里却只有 $25/2$。两点都严格在线段上方，故任何非负统一线性价格的最低值都相同。若允许漏保至多 $14/500$，第一套至少三项，第二套两项即够，得到

$$
D_1(14/500)=14,\qquad D_2(14/500)=10.
\tag{5}
$$

### 3.2　四个编号也足够

取 $m=k=4,d=0$，以 150 为分母。两套中 $12,13,14$ 各重 30，单点 $2,3,4$ 的质量分别为 $(20,20,20)$ 和 $(18,18,24)$。最高覆盖序列为 $(0,90,110,150,150)$ 与 $(0,90,114,150,150)$。两项位置的覆盖都严格低于一项、三项间的弦，全部统一报价相同。要求覆盖至少 $3/4$ 时最低执行费仍为 14 与 10。

<a id="hidden"></a>

## 4　同一张表，整层小组可以独立改变

接下来固定 $m,k$。高层表免费给出，未知实现符合 (1)。观察接口只回答所问的量，不附送编码矩阵、支撑清单、最优解编号或内部计算轨迹。查询次数与实现接口的运算量分开计。

**引理 2（单层独立扰动）。** 对任一 $1\le s\lt k$，有一张平坦表，大小为 $s$ 的所有组的覆盖量可在 $1/2$ 附近各自独立地取有理值，所有其他大小的覆盖量同时不变。更小的组均低于 $1/2$，更大的组均高于 $1/2$。

**构造。** 记 $\mathcal H$ 为全部 $s$ 元组，取

$$
N=\binom ms,\quad
\rho=\frac{1}{8kN2^s},\quad d=\frac12-2\rho,\quad R=\frac{1-d}{k},\quad
h(D)\equiv d .
$$

固定 $q_\varnothing=d$。仍以 $y_B$ 记补集为 $B$ 的权重。只在 $|B|\le s$ 上分配其余 $1-d$。先令

~~~math
y_B^0=2\rho\,\#\{H\in\mathcal H:H\supseteq B\}
\quad (1\le |B|\le s),\qquad
y_\varnothing^0=1-d-\sum_{B\ne\varnothing}y_B^0.
~~~

每一组任选有理数 $u_H\in[-\rho,\rho]$，对包括空集在内的所有 $|B|\le s$ 置

$$
y_B=y_B^0-\sum_{H\supseteq B,\ H\in\mathcal H}(-1)^{s-|B|}u_H .
\tag{6}
$$

**核验。** 每个 $H$ 对总和的改变量为零。非空 $B$ 的每份初始贡献 $2\rho$ 变为至少 $\rho$、至多 $3\rho$。它们的总质量不超过 $3\rho N(2^s-1)\lt 3/(8k)\lt 1-d$，故空补集也有正质量。任意非空 $J$ 漏掉的非空支撑总质量至多为 $3\rho N2^{s-1}=3/(16k)\lt R$。因此 $1\le |J|\lt k$ 时至少覆盖 $(k-1)R$。任意 $k$ 元组必命中全部非空支撑。

对非空 $J$，每个 $u_H$ 在 $F_q(J)$ 前的系数是

~~~math
\sum_{J\subseteq B\subseteq H}(-1)^{s-|B|}=\mathbf 1_{\{J=H\}} .
~~~

于是 $F_q(H)=1/2+u_H$。若 $0\lt |J|\lt s$，覆盖量为

$$
1-d-2\rho\binom{m-|J|}{s-|J|}2^{s-|J|}<1/2 .
$$

空组覆盖零，超过 $s$ 项全部覆盖 $1-d$。由第九篇的充分性，这些变化可由真实有限编码的翻转影响实现。有限批有理参数还能用共同分母和共同扩域上界，取相同块长。

**推论。** 若只能精确查看一个指定组的覆盖量，区分“所有 $u_H=-g$”与“恰有一处为 $+g$、其余为 $-g$”，其中 $0\lt g\le\rho$ 有理，最坏需要且只需 $N$ 次。全负输入上，漏掉一处即可换成同记录异答案的世界。即使允许提前停止，这条路径仍须查全。门槛 $1/2$ 下，两种情形的最少项数分别为 $s+1$ 和 $s$。只允许查高层表则永远无法区分它们。

<a id="quotes"></a>

## 5　每种资源可单独定价，固定一个硬门槛

给定 $\varepsilon$，本节要恢复整个可行族

~~~math
\mathcal A=\{J\subseteq M:F_q(J)\ge1-\varepsilon\}.
~~~

每次可指定严格正的有理单价 $p=(p_1,\ldots,p_m)$，只收到一个数

$$
P_\varepsilon(p)=2+4\min_{J\in\mathcal A}\sum_{j\in J}p_j.
\tag{7}
$$

不可达返回 $+\infty$。每种备用开关的四次切换按该种单价收费，主交换费仍为 2。第 1.2 节的上下界证明对这些费用逐项成立。

**定理 3（硬门槛的精确询价数）。** 已知高层表，允许任取合法表、门槛和实现作最坏输入。对固定 $m,k$，精确识别 $\mathcal A$ 的确定性最坏询价数为

~~~math
\boxed{W=\binom mr,\qquad r=\min\{k-1,\lfloor m/2\rfloor\}.}
\tag{8}
~~~

预排全部价格也能达到这个数。允许看过回答再定价时，整数单价只需取自 $`\{1,m+1,2m+1\}`$。这条价格限制下的预排最优值另计。

### 5.1　下界只用一个门槛

在引理 2 取 $s=r$，门槛 $1/2$，令所有 $u_H=+\rho$。每个备择只把一个 $u_H$ 改成 $-\rho$，于是在原可行族中只删除 $H$。一次报价只有在 $H$ 是原来**唯一**的最小费用解时才会改变。沿全正世界的回答走，少于 $W$ 次就有一个删除从未被发现。此论证也覆盖对答案自适应的价格。若允许零错误随机化，由于这批世界有限，删去对其中任一输入会出错的零测随机种子即可得到同一下界。

### 5.2　预排上界

把布尔格拆成对称饱和链。每条链从大小 $a$ 开始，每次加一个元素，到大小 $m-a$ 为止。具体分解见下一节。一条链包含大小低于 $k$ 的组，当且仅当它包含恰好一个大小 $r$ 的组。故恰有 $W$ 条这样的链。其他链全部已知，空组也已知。

沿一条待查链，将最小组的元素排在最前面，再按加入顺序排，最后排链外元素。按该序赋单价 $1,2,4,\ldots,2^{m-1}$。链上的每个组都是前缀 $A$。任一不含于 $A$ 的组，费用严格大于 $A$ 的费用。可行族向上封闭，因此

$$
A\in\mathcal A
\quad\Longleftrightarrow\quad
(P_\varepsilon(p)-2)/4\le \sum_{j\in A}p_j .
$$

一次就能读完整条链。各单价数值可随 $m$ 指数增长，每个数用至多 $m$ 位二进制表示。这里仅按询价次数计费。

### 5.3　看回答后改价，可以使用很小的整数

对二进制串从左到右扫描。见 1 压栈，见 0 且栈非空就与栈顶 1 配对并弹出。固定所有已配对的位置，剩下的位置从左到右只能是若干个 0 后接若干个 1。反过来，这些未配对位置之间的已配对段都是平衡括号串，不会改变栈底。把自由位置依次从右向左改为 1，就得到一条对称饱和链。每串有唯一的配对记录，因此这些链正好划分布尔格。

按链长从短到长处理。沿同一链连续三项 $A\subset B\subset C$，两个变化位置按原串顺序为 $00,01,11$。将中间项改为 $10$ 得到另一中间组 $B'$。隔开的平衡段不影响这对新配对，故 $B'$ 所在链短两项，真值已经知道。若 $B'$ 可行，则 $C$ 可行。若 $B'$ 不可行，则 $A$ 不可行。沿包含关系传播已知答案，当前链的未知位置连续且至多两个。

若剩 $`A\subset B=A\cup\{x\}`$，给 $A$ 内项目价 1，给 $x$ 价 $m+1$，给 $B$ 外项目价 $2m+1$。记 $v=(P_\varepsilon(p)-2)/4$。

| 观察 | 可行性 |
|---|---|
| $v\le m$ | 两者都可行 |
| $m\lt v\le 2m$ | 只有 $B$ 可行 |
| $v\gt 2m$，含无穷 | 两者都不可行 |

原因是 $A$ 内任意组至多花 $m$， $B$ 内任意组至多花 $2m$，碰到外部一定更贵。只剩一个组时，内部价 1、外部价 $2m+1$ 即可。每条相关链至多询价一次。

这里用到了 [Greene–Kleitman 对称链的括号构造](https://tmuetze.de/papers/oscd.pdf#page=10)和 [Hansel 链的单调传播论证](https://math.mit.edu/~djk/18.310/Lecture-Notes/parentheses.pdf#page=9)。链分解和三项传播都有既有来源。由一次最优报价同时读出多个嵌套集合，以及受 (1) 约束时仍然成立的下界，须另行证明。

<a id="grid"></a>

## 6　只问最低罚款加费用，知道格距有什么用？

现在仍能单独定价，却没有硬门槛。每次只得到

~~~math
\Psi(p)=\min_{J\subseteq M}\left\{1-F_q(J)+\sum_{j\in J}p_j\right\},\qquad p_j>0 .
\tag{9}
~~~

恢复目标改为覆盖量的全部精确数值及其对应的权重分布。记 $T=\sum_{i=1}^{k-1}\binom mi$。

**定理 4（有格距与无格距）。**

1. 若已知正整数 $D$ 使所有 $DF_q(J)$ 为整数，至多 $T$ 次询价即可。对每个 $m,k$，在 $D=4k(T+1)$ 上最坏恰须 $T$ 次。
2. 若没有统一的分母上界，也没有其他能透露精度的接口，存在 $m=k=3$ 的表，使确定性程序不可能在每个有理输入上都经有限次正价询问精确恢复。

这里不能允许 $D=0$。取零时任何覆盖表都满足整性条件，对下文两张无法有限区分的表也一样，且用于解码的单价没有定义。

**上界。** 对一个未知小组 $S$，令内部单价为 $1/[D(|S|+1)]$，外部价为 2。空组保证最小值至多 1，故不会买外部资源。内部任何子组的漏保量至少为 $1-F_q(S)$，买齐内部也只多付严格小于 $1/D$。于是

$$
\lfloor D\Psi(p)\rfloor=D(1-F_q(S)).
$$

各组可以并行预排。恢复全部 $F_q$ 后，对每个编号集合 $E\subseteq M$ 都已知 $1-F_q(M\setminus E)=\sum_{A\subseteq E}q_A$，按第九篇 (2) 的包含反演就能恢复整个 $q$。若只要求各覆盖量的绝对误差小于给定的 $\eta\gt 0$，把组内总价压到 $\eta$ 以下即可，无需格距。若连每个权重的绝对误差也须小于 $\eta$，把覆盖误差压到 $\eta/2^m$ 以下就够，因为反演每项至多相加减 $2^m$ 个数。

**匹配下界。** 取 $d=0$，表恒为零。对每个 $0\lt |B|\lt k$ 置 $y_B=2/D$，其余质量放在 $y_\varnothing$。任取一个非空小组 $H$，对每个 $B\subseteq H$（含空集）增加

$$
\Delta y_B=(-1)^{|H|-|B|}/D.
$$

质量仍非负且总和不变。非空补集总质量至多为 $3T/D\lt 1/k$，各容量均成立。与 (6) 同样的求和说明只有 $F_q(H)$ 降低 $1/D$。若 $H$ 并非原报价的唯一最优组，这个改动不影响报价。原世界的每次询问排除至多一个备择，故至少需要 $T$ 次。这里用的是覆盖量的公共分母，未要求第九篇构造的二元块长恰为 $D$。

**没有格距。** 取 $m=k=3,d=0$。基准权重为 $q_{123}=3/4,q_3=1/4$。从两项各取走 $\delta$，向 $q_{13},q_{23}$ 各加 $\delta$， $0\lt \delta\lt 1/4$ 有理。两者都满足 (1)。只有 $F_q(12)$ 从 $3/4$ 增加到 $3/4+\delta$。基准中组 $12$ 比单项 1 多付 $p_2$，覆盖相同。程序若在基准上有限停止，取 $\delta$ 小于这条路径中所有的 $p_2$（无询问则任取），所有报价和决策路径不变。故它无法精确报告两种答案。

这个障碍来自每一次报出的单价都必须**严格为正**且要求精确值。若可把目标组内价格全设为零，外部价格仍取 2，一次便精确得到该组的漏保量。上述两种询价定理均假定返回值精确，没有计入报价舍入和通信位数。

<a id="tests"></a>

## 7　从随机命中中找一组可执行方案

### 7.1　同一批实现，改变观察方式

沿用引理 2，固定 $s=k-1$， $N=\binom m{k-1}$。每个 $u_H$ 是区间 $[-\rho,\rho]$ 中未知的有理数。参数只通过下列回答显露。

- 付 1，指定一个组 $H$，得到一次独立新抽取的命中位，均值 $\mu_H=F_q(H)$。给定实际实现，每次均使用独立的新原文及位置。只返回是否命中，不返回翻转编号集，不能一抽多用。
- 若目录允许，付 $c\gt 0$ 查看一个指定 $\mu_H$ 的精确值，此后可免费复用。没有这项权限时记 $c=+\infty$。

仅需查看 $s$ 元组，其余层的覆盖在这批实现中已知。程序输出一个 $s$ 元组或“未决”。设 $0\lt \alpha,\beta\le1/4$， $0\lt g\le\rho$ 有理。在每个世界要求

$$
\begin{aligned}
\Pr(\text{交付某个 }\mu_H<1/2\text{ 的组})&\le\alpha,\\
\max_H\mu_H\ge1/2+g
\quad\Longrightarrow\quad
\Pr(\text{交付某个 }\mu_H\ge1/2\text{ 的组})&\ge1-\beta .
\end{aligned}
\tag{10}
$$

在灰区内允许未决，误交付限制仍然有效。未决时若要继续执行，可直接使用任意一个 $k$ 元组，执行费多出的部分按 (2) 考核。

允许独立随机化。预排程序必须在看结果前确定查询位置及类型的整个序列（确定值复用按零费读缓存处理），可根据回答终止并输出，继续就要支付下一项。不能跳过中间项而改查别处。自适应程序还可以根据回答改选下一项。程序须终止。分别最小化所有世界及运行路径的硬费用上限，以及所有世界中期望费用的上确界。后者也包括灰区。这里只计观察费。

### 7.2　匹配上下界

写 $A_x=g^{-2}\ln(1/x)$。

**定理 5。** 对上述两种费用准则分别取最优，所得量级相同。下列常数可取为与所有参数无关的绝对常数。

| 程序权限 | 最优费用的量级 |
|---|---|
| 根据结果改选 | $`\Theta\big(N\min\{c,A_\beta\}+\min\{c,A_\alpha\}\big)`$ |
| 预排，允许早停 | $`\Theta\big(N\min\{c,A_{\alpha/N}+A_\beta\}\big)`$ |

固定两项误差额度，若只能看随机命中，前者为 $\Theta(Ng^{-2})$，后者为 $\Theta(Ng^{-2}\ln N)$。若 $c$ 足够小，两者同为 $\Theta(Nc)$。本构造的 $g$ 受 $\rho$ 限制，随规模增长可能很小，不能把 $g^{-2}$ 当作与规模无关的固定开销。

### 7.3　达到上界的程序

预排可以选全量精确查看。也可以给每组分配相同的样本数

~~~math
n=\left\lceil 2g^{-2}\ln\max\{N/\alpha,2N/\beta\}\right\rceil .
~~~

在样本均值最高的组达到 $1/2+g/2$ 时交付它，否则未决。由 Hoeffding 界，任一不合格组过线的总概率至多 $\min(\alpha,\beta/2)$。存在强合格组时，固定这样一个组不过线的概率至多 $\beta/2$。据此选两个方案中便宜的一个。

自适应时若 $c\le A_\beta$，直接查全。否则分两段。

1. 以至多 $\beta/2$ 的失败概率找一个距最高均值不超过 $g/2$ 的组。可用 [Even-Dar、Mannor、Mansour 的中位淘汰，算法 4、定理 10](https://www.jmlr.org/papers/volume7/evendar06a/evendar06a.pdf#page=10)。费用有确定上限 $O(NA_\beta)$。
2. 冻结这个组。选精确查看或另取 $`\lceil 8g^{-2}\ln\max\{1/\alpha,2/\beta\}\rceil`$ 个**全新**样本中较便宜的方式。精确值达到 $1/2$ 或新均值达到 $1/2+g/4$ 才交付。给定搜索记录，新样本的条件均值仍为所选组的真实均值。

为说明第一步的费用，可以把第 $l=1,2,\ldots$ 轮的容差与失败额度取为 $e_l=(g/8)(3/4)^{l-1}$、 $b_l=\beta/2^{l+1}$。对每个尚存的组取 $\lceil 2e_l^{-2}\ln(3/b_l)\rceil$ 份新样本，按样本均值保留较高的一半，组数向上取整，平局规则预先固定。当前最好组被低估超过 $e_l/2$ 的概率至多 $b_l/3$。均值被高估超过 $e_l/2$ 的组期望不超过当轮组数的 $b_l/3$ 倍，达到半数的概率至多 $2b_l/3$。除去这两个事件，保留者中至少有一项距当轮最好不超过 $e_l$。求和得 $\sum_l e_l=g/2$、 $\sum_l b_l=\beta/2$。淘汰结束前，组数至多 $2N/2^{l-1}$，总样本数受公比 $8/9$ 的几何级数乘线性因子控制。第二段只需核验一项，费用为 $`O(\min\{c,A_\alpha+A_\beta\})`$。这给出表内硬预算上界。

### 7.4　改选也不能省掉的部分

令 $W_0$ 的全部均值为 $1/2-g$， $W_i$ 只将第 $i$ 处改成 $1/2+g$。只有第 $i$ 处能区分这对世界。一次带噪观察的双向相对熵均为

$$
2g\ln\frac{1+2g}{1-2g}\le Cg^2
$$

其中 $C$ 为绝对常数。比较两个记录分布时，在**首次要求精确查看第 $i$ 项之后、返回数值之前**截断，保留请求标志。其他精确值在两个世界相同。对记录逐次用相对熵链式法则，再投影到任一记录事件 $E$，有

~~~math
Cg^2\,\mathbb E_0 n_i\ge
\operatorname{kl}(\Pr_0(E),\Pr_i(E)).
\tag{11}
~~~

$n_i$ 只数截断前该处的随机抽取， $\operatorname{kl}$ 为二元相对熵。取反向亦然。对无界停时可先截到有限步，以当前已终止且满足事件为近似，再取极限。若期望费用无穷，所求下界已成立。此换测度方法可对照 [Kaufmann、Cappé、Garivier 引理 1](https://arxiv.org/pdf/1407.4443#page=7)。

若在 $W_0$ 中请求精确查看 $i$ 的概率至少 $1/8$，该处已付至少 $c/8$ 的期望费用。否则取 $E$ 为“从未请求精确查看 $i$，并且结束时未交付 $i$”。其在 $W_0$ 中概率至少 $5/8$，在 $W_i$ 中至多 $\beta$。于是该处的带噪期望费用至少为常数倍 $A_\beta$。这里用到 $\operatorname{kl}(5/8,x)=\Omega(\ln(1/x))$ 对 $0\lt x\le1/4$ 一致成立，可由两者之比在 0 的极限和紧区间上的正性得到。对 $i$ 求和，在同一个 $W_0$ 上得到 $`\Omega(N\min\{c,A_\beta\})`$。

反向在 $W_i$ 考察请求概率。若不满 $1/8$，则事件“没有精确请求 $i$ 且交付 $i$”在 $W_i$ 中概率至少 $5/8$，在 $W_0$ 中至多 $\alpha$。得到最坏期望费用至少为 $`\Omega(\min\{c,A_\alpha\})`$。两项取大与求和相差至多两倍。

### 7.5　为什么预排后早停仍有额外费用

有硬预算时记其为 $B$。若只有最坏期望费用上限 $L$，取 $B=8L$，在下一笔将超出 $B$ 之前终止为未决。由 Markov 界，每个 $W_i$ 的发现概率至多再损失 $1/8$，误交付不增加。

固定事前随机种子，沿预排表补足预算内可查询的前缀。提前停止之后的结果只作证明辅助，输出仍按原停止决定。若 $B\ge Nc/16$，已有精确费一侧的下界。否则，能在前缀内精确查看的位置少于 $N/16$，被分配超过 $16B/N$ 份新样本的位置也少于 $N/16$。将两类位置标为特殊。

等概率选一个 $i$ 作为单缺陷世界。条件于种子，将所有特殊位置对应的备择分布替换为 $W_0$，这使混合分布中的交付概率至多损失 $1/8$。在补足的记录上，记替换后第 $i$ 种分布相对零缺陷分布的似然比为 $L_i$。特殊位置取 1。其余位置的精确观察分量完全相同，随机观察在不同位置相互独立，故

$$
\mathbb E_0 L_iL_j=1\quad(i\ne j),\qquad
\mathbb E_0 L_i^2\le
\left(1+\frac{4g^2}{1/4-g^2}\right)^{16B/N}
\le\exp(C'g^2B/N).
$$

把事前种子本身保留在补足的记录中。它在两种分布下具有相同的边缘分布，故联合记录的似然比就是给定种子后的似然比。对种子平均，替换后混合分布 $\widetilde P$ 与零缺陷分布 $P_0$ 满足

$$
\chi^2(\widetilde P,P_0)=
\mathbb E_0\left(\frac1N\sum_i L_i-1\right)^2
\le\frac{\exp(C'g^2B/N)-1}{N}.
$$

“交付任何组”在混合分布中的概率至少为 $1-\beta-1/8-1/8\ge1/2$，在 $P_0$ 中至多为 $\alpha$。将似然比减 1 后与事件指示函数应用 Cauchy–Schwarz，左侧至少为 $(1/2-\alpha)^2/\alpha\ge1/(16\alpha)$。解得

~~~math
B=\Omega\big(N\min\{c,g^{-2}\ln(N/\alpha)\}\big).
~~~

再合并第 7.4 节的漏报下界，即得预排下界。若费用为零则两种世界交付概率相同，直接违反 (10)。

带噪逻辑或的自适应分离已有系统研究，见 [Zhu 等，定理 II.1、II.3](https://arxiv.org/pdf/2306.11951#page=5)。这里需要验证同一恢复表容得下这些备择，同时处理两种询问共同收费、交付具体位置及随机预排可早停。

### 7.6　没有间隔时

若去掉精确查看，又要求一项恰为 $1/2$、其余均低于门槛时也高概率交付，将这一项改成 $1/2-\xi$。共同均匀随机数耦合下，前 $n$ 次记录分离的概率至多 $n\xi$。即使只要求在边界世界几乎必然终止，也可先选 $n$ 让尚未终止概率小于 $(1-\alpha-\beta)/2$，再取足够小的有理 $\xi$，得到矛盾。若公开了离散格距或允许精确查看，应使用相应的新接口重新计价。

<a id="rank"></a>

## 8　实现报价的代价，和张量能告诉我们的事

### 8.1　生成一个数字本身可能很难

**命题 6。** 输入显式列出的 $m$ 个编号、正权支撑及有理权重，承诺满足 (1)。即使 $k=m-1,d=0$ 且高层表恒零，判定 $D_q(0)\le 2+4a$ 仍可编码任意非空简单图的顶点覆盖判定。把不合规输入也判为否时，这个受限语言是 NP 完全的。

**证明。** 取顶点数 $m\ge3$、边数 $L\ge1$，令

$$
q_M=1-\frac1k,\qquad q_e=\frac{1}{kL}\quad(e\text{ 为边}).
\tag{12}
$$

任一非空小组已覆盖至少 $(k-1)/k$，任意 $m-1$ 项命中全部边。故容量约束成立。覆盖全部权重当且仅当命中每一条边。分母 $kL$ 足以展开出多项式个等权对象。由 (2) 和[顶点覆盖判定的 NP 完全性](https://www.cs.umd.edu/~gasarch/BLOGPAPERS/Karp.pdf)得到下界。

在承诺模型下，直接给出 $J$ 就能核验。若还要判定输入是否合规，在 $k=m-1,d=0$ 下先检查非负归一、空集及单点权重为零。这保证所有 $k$ 元组覆盖全部。其余容量不等式可以分成 $m$ 个最大流问题核验。源点到每个编号的容量取 $1/k$，编号到包含它的支撑容量取 2，支撑到汇点容量取 $q_A$。若检验全部编号，总需求为 $m/k\gt 1$，会误拒合法表。实际依次删去一个编号，每次只在余下 $k$ 个编号上要求总流量 1。由最小割，这恰好检查该组全部子集的容量。每个待查组都包含在某一次检查中，故共 $m$ 次有理最大流即可。证毕。

本节计算的是**给出权重表之后**的判定复杂度。由这些权重构造实现编码与读取隐藏权重是另外两个问题。第 5 节假定能问到的标量报价，已经内含此类最优化。

### 8.2　知道每个切分的秩，也不能估出步数

把未覆盖量写成二元输入的实张量

~~~math
U(z_1,\ldots,z_m)=\sum_A q_A\prod_{j\in A}(1-z_j),\qquad z_j=\mathbf 1_{\{j\in J\}} .
~~~

沿任意非平凡二分把一边的输入合为行，另一边合为列。这里的秩指所得实矩阵的普通秩。

**命题 7。** 对每个偶数 $m\ge4$，有两个同表实例，所有这些矩阵的秩都等于 2，零漏保的最低执行费却分别为 $10$ 和 $2+4m$。

取 $k=m,d=0$，把 $M$ 等分为 $A,B$。第一套在 $A,B$ 上各放 $1/2$。只碰到一半的集合至多含 $m/2$ 个编号，容量成立。第二套在 $m$ 个单点上各放 $1/m$，容量取等。两套均有 $h(\varnothing)=0$。要命中全部支撑，第一套必须且只需在两半各选一个，第二套必须全选。

第一套在任一切分的两侧各得到两个限制单项式，分别对应 $A,B$ 与该侧的交集。它们在全零处都为 1，且至少一个变量能区分它们，所以在每一侧都线性独立，两个外积相加的秩恰为 2。第二套是两侧各一个非常数函数的和，同样秩为 2。于是，仅给这些秩、 $m,k$ 和高层表，无法用统一常数倍估计执行费。若同一估计同时在两种真值的 $C$ 倍之内，两真值之比至多 $C^2$，与无界比值矛盾。

保留张量的实际因子、可查询条目或支撑目录会改变输入。命题没有排除利用这些数据求解，也没有把运算次数等同于开关步数。

<a id="verify"></a>

## 9　从零复算

以下各段在 Python 3.10 及以上独立运行，只用标准库。用整数分子做精确比较，运行时保留断言。程序核对小实例和构造，不承担一般性证明。

### 9.1　从原像和翻转分别核对两种覆盖

~~~python
from collections import Counter, defaultdict
from itertools import combinations

def inspect(rows):
    def encode(x):
        return tuple(tuple((x & r).bit_count() % 2 for r in block)
                     for block in rows)

    words = [encode(x) for x in range(64)]
    changes = Counter()
    for x, w in enumerate(words):
        for j in range(6):
            t = words[x ^ (1 << j)]
            changes[tuple(i for i in range(3) if w[i] != t[i])] += 1
    assert changes == {(0, 1, 2): 384}
    readable = []
    for size in (1, 2, 3):
        for J in combinations(range(3), size):
            fibers = defaultdict(list)
            for x, w in enumerate(words):
                fibers[tuple(w[i] for i in J)].append(x)
            counts = set()
            for xs in fibers.values():
                varied = 0
                for x in xs:
                    varied |= xs[0] ^ x
                counts.add(6 - varied.bit_count())
            assert len(counts) == 1
            if size > 1:
                assert counts == {6}
            else:
                readable.append(counts.pop())
    return list(changes.values())[0], readable

for rows, expected in (
    (((1, 14, 48), (18, 36, 47), (19, 42, 31)), [1, 0, 0]),
    (((3, 12, 48), (17, 36, 47), (18, 40, 31)), [0, 0, 0]),
):
    flips, bits = inspect(rows)
    assert bits == expected
    print(flips, bits, 1 if any(bits) else 2)
~~~

~~~text
384 [1, 0, 0] 1
384 [0, 0, 0] 2
~~~

### 9.2　统一价格的两个反例

最后一列另用组内价 1、组外价 $m+1$，对每种出现过的门槛和每个指定组核对硬询价。四编号例中 $3/4$ 对应至少 113 个单位。

~~~python
from itertools import combinations

def check(labels, k, q, target, expected):
    m, D = len(labels), sum(q.values())
    f = {}
    for i in range(m + 1):
        for J in combinations(labels, i):
            x = frozenset(J)
            f[x] = sum(w for A, w in q.items() if x.intersection(A))
            assert k * f[x] >= D * min(k, i)
    best = [max(v for J, v in f.items() if len(J) == i)
            for i in range(m + 1)]
    assert best == expected and 2 * best[2] < best[1] + best[3]
    steps = min(2 + 4 * len(J) for J, v in f.items() if v >= target)
    checks = 0
    for J, v in f.items():
        for t in set(f.values()):
            cost = min(len(I) + m * len(I - J)
                       for I, w in f.items() if w >= t)
            assert (cost <= len(J)) == (v >= t)
            checks += 1
    print(m, D, best, steps, checks)
    return steps

for b in (0, 1):
    q = dict(zip("ABCDEF AB AC AD BE CE CF DF BD".split(),
                 (400, 25, 25, 25, 5 + b, 5 - b, 5, 5, 5)))
    assert check("ABCDEF", 5, q, 486, [0, 475, 485+b, 500, 500, 500, 500]) == 14-4*b
    q = {"12": 30, "13": 30, "14": 30, "2": 20-2*b, "3": 20-2*b, "4": 20+4*b}
    assert check("1234", 4, q, 113, [0, 90, 110+4*b, 150, 150]) == 14-4*b
~~~

~~~text
6 500 [0, 475, 485, 500, 500, 500, 500] 14 896
4 150 [0, 90, 110, 150, 150] 14 112
6 500 [0, 475, 486, 500, 500, 500, 500] 10 1664
4 150 [0, 90, 114, 150, 150] 10 176
~~~

### 9.3　每个符号世界的所有组

依次输出 $m,k,s,1/\rho$、最少组数的频次及逐组断言次数。先合计四个 $s=k-1$ 的例子，再单列一个更低的可变层。

~~~python
from collections import Counter
from itertools import product

def block(m, k, s):
    sets = range(1 << m)
    layer = [h for h in sets if h.bit_count() == s]
    small = [b for b in sets if b.bit_count() <= s]
    N = len(layer)
    D = 8 * k * N * 2**s
    result = Counter()
    checks = 0
    for signs in product((-1, 1), repeat=N):
        u = dict(zip(layer, signs))
        y = {b: sum(2 - (-1)**(s-b.bit_count()) * u[h]
                    for h in layer if b & h == b) for b in small}
        y[0] += D//2 + 2 - 2*N*2**s
        assert min(y.values()) >= 0 and sum(y.values()) == D//2 + 2
        size = m + 1
        for j in sets:
            v = sum(a for b, a in y.items() if j & b != j)
            i = j.bit_count()
            if i < s:
                assert v < D//2
            elif i == s:
                assert v == D//2 + u[j]
            else:
                assert v == D//2 + 2
            if i <= k:
                assert v*k >= (D//2 + 2)*i
            if v >= D//2:
                size = min(size, i)
            checks += 1
        assert size == s + int(1 not in signs)
        result[size] += 1
    assert result == {s+1: 1, s: 2**N-1}
    print(m, k, s, D, sorted(result.items()), checks)
    return sum(result.values()), checks

rows = [block(m, k, k-1) for m, k in ((3, 2), (4, 3), (5, 3), (5, 4))]
print(*map(sum, zip(*rows)))
block(5, 4, 2)
~~~

~~~text
3 2 1 96 [(1, 7), (2, 1)] 64
4 3 2 576 [(2, 63), (3, 1)] 1024
5 3 2 960 [(2, 1023), (3, 1)] 32768
5 4 3 2560 [(3, 1023), (4, 1)] 32768
2120 66624
5 4 2 1280 [(2, 1023), (3, 1)] 32768
~~~

### 9.4　两类硬门槛询价

对 $2\le m\le9$ 检查链结构。对 $2\le m\le4$ 枚举所有空组不可行、至少 $k$ 项均可行的向上封闭族，包含未必能由 (1) 实现的族。输出 $m,k$、族数、改价最大次数及 $W$。一般的空可行族和空组可行情形可直接从已知层或门槛识别。

~~~python
from collections import defaultdict
from math import comb

def chains(m):
    parts = defaultdict(list)
    for x in range(1 << m):
        stack, pairs = [], []
        for j in range(m):
            if x >> j & 1:
                stack.append(j)
            elif stack:
                pairs.append((stack.pop(), j))
        parts[tuple(pairs)].append(x)
    return sorted((sorted(c, key=int.bit_count) for c in parts.values()), key=len)

def sub(x, y):
    return x & ~y == 0

def recover(m, k, yes, adaptive):
    M = (1 << m) - 1
    known = {j: j in yes for j in range(M+1) if not j or j.bit_count() >= k}
    def infer(x):
        if any(t and sub(a, x) for a, t in known.items()):
            return True
        if any(not t and sub(x, a) for a, t in known.items()):
            return False
        return None

    count = 0
    for c in chains(m):
        if c[0].bit_count() >= k:
            continue
        if not adaptive:
            order = sorted(range(m), key=lambda i: next(
                (j for j, a in enumerate(c) if a >> i & 1), len(c)))
            def price(x):
                return sum(1 << j for j, i in enumerate(order) if x >> i & 1)
            v = min(price(x) for x in yes)
            for x in c:
                known[x] = v <= price(x)
        else:
            left = [x for x in c if infer(x) is None]
            if not left:
                continue
            assert len(left) <= 2
            a, b = left[0], left[-1]
            def price(x):
                return ((x & a).bit_count() + (m+1)*(x & b & ~a).bit_count()
                        + (2*m+1)*(x & ~b).bit_count())
            v = min(price(x) for x in yes)
            known[a] = v <= m
            if b != a:
                known[b] = v <= 2*m
        count += 1
    assert all(infer(x) == (x in yes) for x in range(M+1))
    return count

for m in range(2, 10):
    chains_m = chains(m)
    lengths = {x: len(c) for c in chains_m for x in c}
    assert len(chains_m) == comb(m, m//2)
    for c in chains_m:
        assert c[0].bit_count() + c[-1].bit_count() == m
        assert all(sub(a, b) and (b ^ a).bit_count() == 1 for a, b in zip(c, c[1:]))
        for a, b, d in zip(c, c[1:], c[2:]):
            assert lengths[a ^ b ^ d] == len(c) - 2
    for k in range(2, m+1):
        W = comb(m, min(k-1, m//2))
        assert sum(c[0].bit_count() < k for c in chains_m) == W
        if m > 4:
            continue
        low = [x for x in range(1, 1 << m) if x.bit_count() < k]
        high = {x for x in range(1 << m) if x.bit_count() >= k}
        total = peak = 0
        for mask in range(1 << len(low)):
            yes = high | {x for i, x in enumerate(low) if mask >> i & 1}
            if any(sub(x, y) and y not in yes for x in yes for y in low):
                continue
            assert recover(m, k, yes, False) == W
            peak = max(peak, recover(m, k, yes, True))
            total += 1
        assert peak == W
        print(m, k, total, peak, W)
~~~

~~~text
2 2 4 2 2
3 2 8 3 3
3 3 18 3 3
4 2 16 4 4
4 3 113 6 6
4 4 166 6 6
~~~

### 9.5　格距、逐组扰动与小幅隐蔽变化

首行依次为备择数、逐组核对数、正价解码次数。最后两表用 400 作分母，按集合掩码顺序列出。只改变组 $12$ 一个单位，在三种单价 $2/400,5/400,10/400$ 的全部组合下核对报价相同。

~~~python
from itertools import product

alts = values = decodes = 0
for m in range(2, 8):
    sets = range(1 << m)
    for k in range(2, m+1):
        low = [j for j in sets if 0 < j.bit_count() < k]
        D = 4*k*(len(low)+1)
        y = {j: 2 for j in low}
        y[0] = D-2*len(low)
        def table(mass):
            return [sum(w for b, w in mass.items() if b & j != j) for j in sets]
        base = table(y)
        for h in low:
            z = {b: w + ((-1)**(h ^ b).bit_count() if b & h == b else 0)
                 for b, w in y.items()}
            assert min(z.values()) >= 0 and sum(z.values()) == D
            vf = table(z)
            for j in sets:
                assert vf[j] == base[j] - int(j == h)
                assert k*vf[j] >= D*min(k, j.bit_count())
                values += 1
            a = h.bit_count()+1
            # Scale all terms by D*a. Outside items cost 2 each.
            for f in (base, vf):
                quote = min((D-f[j])*a + (j & h).bit_count()
                            + 2*D*a*(j & ~h).bit_count() for j in sets)
                assert quote//a == D-f[h]
                decodes += 1
            alts += 1
print(alts, values, decodes)

for b in (0, 1):
    q = {7: 300-b, 4: 100-b, 5: b, 6: b}
    f = [sum(w for a, w in q.items() if a & j) for j in range(8)]
    assert f == [0, 300, 300, 300+b, 400, 400, 400, 400]
    assert all(3*f[j] >= 400*j.bit_count() for j in range(8))
    print(f)
    prices = [sum(p[j] for j in range(3) if s >> j & 1)
              for p in product((2, 5, 10), repeat=3) for s in range(8)]
    quotes = [min(400-f[j]+prices[n+j] for j in range(8))
              for n in range(0, len(prices), 8)]
    if b == 0:
        reference = quotes
    else:
        assert quotes == reference
        print(len(quotes))
~~~

~~~text
741 71280 1482
[0, 300, 300, 300, 400, 400, 400, 400]
[0, 300, 300, 301, 400, 400, 400, 400]
27
~~~

### 9.6　逐图检查和每种切分的非零子式

先列非空图数与集合数，再列 $m$、正权支撑数、步数和检查过的有向切分数。秩的上界由第 8.2 节的分解给出，下界逐切分寻找非零二阶子式。

~~~python
from itertools import combinations

graphs = checks = 0
for m in (3, 4, 5):
    k = m-1
    edges = [(1 << i) | (1 << j) for i, j in combinations(range(m), 2)]
    for mask in range(1, 1 << len(edges)):
        G = [e for i, e in enumerate(edges) if mask >> i & 1]
        L = len(G)
        for j in range(1 << m):
            hits = sum(bool(e & j) for e in G)
            f = ((k-1)*L if j else 0) + hits
            assert f >= min(k, j.bit_count()) * L
            assert (f == k*L) == (hits == L)
            checks += 1
        graphs += 1
print(graphs, checks)

for m in (4, 6, 8):
    M = (1 << m)-1
    A = (1 << (m//2))-1
    for q in ({A: m//2, M ^ A: m//2}, {1 << i: 1 for i in range(m)}):
        U = [sum(w for b, w in q.items() if not (b & x)) for x in range(M+1)]
        assert all(m-v >= j.bit_count() for j, v in enumerate(U))
        steps = 2 + 4*min(x.bit_count() for x, v in enumerate(U) if v == 0)
        assert steps == (10 if len(q) == 2 else 2+4*m)
        cuts = 0
        for x in range(1, M):
            rows = [1 << i for i in range(m) if x >> i & 1]
            cols = [1 << i for i in range(m) if not (x >> i & 1)]
            assert any(U[0]*U[i | j] != U[i]*U[j] for i in rows for j in cols)
            cuts += 1
        print(m, len(q), steps, cuts)
~~~

~~~text
1093 33800
4 2 10 14
4 4 18 14
6 2 10 62
6 6 26 62
8 2 10 254
8 8 34 254
~~~

<a id="scope"></a>

## 10　来源、适用范围与待解问题

统一线性价格只能看到支持点，是离散多目标优化中的已知现象。可对照[关于支持解定义及非支持点的研究](https://arxiv.org/pdf/2501.13842#page=5)。第 3 节给出了同一高层恢复表、相同统一报价、不同硬约束最优值的相容实例。第 5 节用对称链，第 7 节用带噪搜索和换测度，各自使用的既有工具已在证明处注明。本稿未做优先权认定。

| 实际交付目标 | 可使用的结论 | 需要另计的工作 |
|---|---|---|
| 从信息侧推断保护步数 | 第 2 节的门槛与补全 | 确认操作目录确实实现了 (2) |
| 知道固定门槛下所有可行组 | 定理 3 | 每次硬门槛优化、价格精度和通信 |
| 知道每组的覆盖量 | 定理 4 | 公共格距或允许的数值误差 |
| 带噪观察后交付一个组 | 定理 5 | 提供新鲜独立抽取及精确观察的实际费用 |
| 准备恢复原文 | 第九篇的真实读出界 | 低层原像或实际解码操作 |

同样一份恢复表，提前固定一个组、允许获知实现再选择和按需向接口购买信息，会得到三个不同的问题。本文给出的界需要逐项匹配目标与可见数据。仍可继续问，若返回值只保留有限位，或能共享一次翻转去观察多个组，第 5 至 7 节的最优费用将怎样变化？若必须把生成报价所需的运算也计入，除了切分秩，还要知道哪些足以构造合法路径的数据？
