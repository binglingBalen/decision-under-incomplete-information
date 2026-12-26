# 第 2 篇　同一份信息，要为多少种用途付费？

**单份可读、成组恢复与共同编码的最低代价**

研究稿 v0.1 · 2026-12-26 · [研究目录](./README.md) · [第 1 篇](./01-memory-and-recall.md)

> 有 12 位原始记录，要做成三份摘要。每份单拿出来，能准确读出指定的 6 位。任意两份放在一起，必须准确还原全部 12 位。分开算，每份 6 位似乎刚好。为什么三份合计至少要写 21 位？

两份摘要可能都被要求保留同一条事实。单独看，每份都值得存。合用时，重复部分却只能解释原文一次。真正要计算的是**同一套编码同时满足所有交付方式的代价**。

本文从三个编码问题出发，再把目标放宽到只须交付合格答案。第 6 节提供用整数和二元线性方程完成的构造工具。

| 读者知道什么 | 要求什么 | 能推出什么 |
|---|---|---|
| 指定每份能读的位置，给出可合并的摘要组 | 每个指定组无错恢复原文 | 一族必要不等式。每份多给至多对数级位数即可一次满足全部组。重复打包时可消去附加量 |
| 只规定每份至少能读多大比例，位置事先选定 | 任意 $k$ 份无错恢复 | 最低渐近总位率的分段线性公式及取等构造 |
| 位置可以由摘要内容决定 | 各份均须达到同一平均读出比例，任意 $k$ 份无错恢复 | 当 $m>k\ge2$，总位率趋近 $m/k$ 时，单份共同保证的最大比例恰为 $1/m$。超过门槛有显式冗余下界 |

第 4.4 至 4.6 节还证明，如果接收者只需一份误差合格的答案，在三条线路上写摘要之前多知道一位任务信息，可以把所需总通信量从至少 1455 位降到至多 1414 位。这里已计入这一位的费用。

第一篇允许看到任务后再花钱回查。这里把付费回查关掉，允许不同接收者组合已有摘要。我们要检验的是各项任务的最低信息量能否由同一套编码同时达到。

[先算 12 位](#example) · [一般下界与构造](#fixed) · [对称公式](#symmetric) · [内容决定位置](#adaptive) · [合格答案](#goals) · [何时点名](#timing) · [构造算法](#algorithm) · [代码与输出](#verification) · [来源和边界](#sources)

<a id="example"></a>

## 1　先把 12 位的账算清

### 1.1　为什么 18 位不够

令 $X$ 在所有 12 位串上均匀。任何对所有输入无错的方案也必须适用于这个分布。三份摘要 $U_i$ 由 $X$ 确定，各用固定长度 $L_i$。第 $i$ 份保证读出事先指定的六个位置 $D_i$，位置由设计者任选。单个接收者只拿到自己的摘要。合用时只拿到被点名的两份。没有其他免费信息。

任意两份合起来可以恢复 $X$，故 $H(U_i,U_j)=12$。两份都能准确给出交集上的原始位，共同知道的这些位至少贡献 $|D_i\cap D_j|$ 位互信息。于是

$$
L_i+L_j\ \ge\ H(U_i)+H(U_j)
=12+I(U_i;U_j)\ \ge\ 12+|D_i\cap D_j|.
$$

一共要求直接读出 $3\times 6=18$ 个位置，原文只有 12 个位置。三个交集的大小之和至少为 6。因为一个被读出 $r$ 次的位置贡献 $\binom r2\ge r-1$。把三对不等式相加，

$$
2(L_1+L_2+L_3)\ge 36+6=42.
$$

所以至少要写 **21 位**。单份可读这个要求造成的重复，无法靠对其他位置更聪明地改名来消掉。

### 1.2　怎样刚好写 21 位

把原文按顺序分成六组，每组两位，记作 $A_1,A_2,A_3,B_{12},B_{13},B_{23}$。写 $A_i=(a_i,b_i)$。异或记为 $\oplus$。

| 摘要 | 直接存下的三组 | 再存一位 |
|---|---|---|
| 1 | $A_1,B_{12},B_{13}$ | $a_2\oplus a_3$ |
| 2 | $A_2,B_{12},B_{23}$ | $a_1\oplus b_3$ |
| 3 | $A_3,B_{13},B_{23}$ | $b_1\oplus b_2$ |

只拿第 1、2 份，三组 $B$ 已经齐全。用已知的 $a_2$ 解出 $a_3$，用 $a_1$ 解出 $b_3$。第 1、3 份可解出 $a_2,b_2$，第 2、3 份可解出 $a_1,b_1$。每份正好 7 位。这里计算的是三份摘要各生成一次的总长度。复制给多少人、走多远、存多久，另按系统计价。

如果外部规定每份必须单独读出同样的 6 位，每对都至少重复知道这 6 位，三份总长至少为 $3(12+6)/2=27$。让三份都写上这 6 位，余下 6 位分成两个三位段，三份分别追加第一段、第二段和两段的异或即可达到。设计者能否选择位置，是这两题的区别。

<a id="fixed"></a>

## 2　从目标本身列出不等式

### 2.1　有限模型与资源

原文 $X\in\{0,1\}^n$，全体输入合法。$m$ 个编码器都能取得完整原文，或由一个源一次生成 $m$ 份。摘要 $U_i$ 为确定函数，长度 $L_i$ 固定。接收者知道编码表和任务，不能靠长度变化、发送时刻或另存的日志传信。

- **单份交付。** 给定 $D_i\subseteq[n]$，单看 $U_i$ 必须读出 $X_{D_i}$，允许额外知道其他事实。这里的“读出”不要求这些位原样放在摘要中。
- **成组交付。** 给定非空集合族 $\mathcal H$，每个 $S\in\mathcal H$ 是非空的摘要编号集。只拿到 $(U_i)_{i\in S}$ 就必须恢复 $X$。没有规定的组合不作要求。全部约束由同一套编码满足。
- **质量。** 对每个输入无错，组合和读者的要求可在编码完成后才揭晓。均匀独立比特是下界证明的检验分布。第 4 节才把它用于定义平均交付要求。
- **价格。** 先求定长位数的可行区域，再给不同摘要附加非负单价。表格、操作次数、瞬时空间及调用次数各有自己的单位，见第 5 节。全文熵和互信息以位计，$\ln$ 为自然对数。

记

$$
d_i=|D_i|,\qquad t_i=L_i-d_i,\qquad
u_S=n-\left|\bigcup_{i\in S} D_i\right|.
$$

$t_i$ 衡量比单份最低读出要求多付的长度。$u_S$ 是这一组读者已能直接看到的位置之外，还缺多少原始位。

### 2.2　定理 1　任意接收组的必要条件与统一构造

所有无错方案都满足

$$
t_i\ge0,\qquad
\sum_{i\in S}t_i\ge u_S\quad(S\in\mathcal H).
\tag{1}
$$

反过来，给定满足 (1) 的整数 $t_i$，令 $b=\lceil\log_2(|\mathcal H|+1)\rceil$。

1. 对一份原文，每个摘要用 $d_i+t_i+b$ 位足够。第 5 节给出确定的构造和验证办法。
2. 把 $b$ 份任意原文一起编码，每份原文都要求读出相同的指定位置。第 $i$ 个摘要只需 $b(d_i+t_i)$ 位就能满足所有组合。因此按相同任务重复打包，(1) 精确刻画可达平均长度的闭包。
3. 对单份原文，(1) 一般不能单独保证原价可行。第 2.5 节给出只有两位原文的反例。

**必要性。** 单独恢复 $X_{D_i}$ 给出 $H(U_i)\ge d_i$，从而 $t_i\ge0$。令 $D_S=\bigcup_{i\in S}D_i$。单份能够恢复指定位置，故

$$
H(U_i\mid X_{D_i})=H(U_i)-d_i\le t_i.
$$

即使把 $X_{D_S}$ 免费交给这一组，还必须从它们的摘要中恢复剩下的 $u_S$ 个独立比特。所以

$$
u_S\le H(U_S\mid X_{D_S})
\le\sum_{i\in S}H(U_i\mid X_{D_i})
\le\sum_{i\in S}t_i.
$$

这一步没有预设线性编码。对多份独立公平原文作检验时，右侧和已读数量按份数同步缩放，故同一界对打包也成立。

### 2.3　为什么每组都能用同一批补充位

先在每份中直接写下 $X_{D_i}$，再写 $t_i+b$ 个异或值。生成每个异或值时，对原文每一位独立掷公平硬币，决定是否参加。随机性只用来设计，选定以后所有输入都用同一份表。

一组 $S$ 已读出 $D_S$。若两条可能原文有相同摘要，它们的非零异或差向量必须在 $D_S$ 上全零，且被这个组的全部异或行消去。记这组拥有的异或行数为 $r_S$。任一非零候选差向量被全部消去的概率为 $2^{-r_S}$。把各组仍可能混淆的非零向量数相加，期望为

$$
\Phi=\sum_{S\in\mathcal H}(2^{u_S}-1)2^{-r_S}.
\tag{2}
$$

由 (1)，$r_S\ge u_S+b$，所以 $\Phi\le |\mathcal H|2^{-b}<1$。非负整数如果平均不到 1，必有一种取法等于 0。于是存在一张同时保证每组恢复的异或表。更细地看，任何给定的行数只要使式 (2) 小于 1，就有同样的保证。

### 2.4　怎样把附加位消掉

将 $b$ 份原文同一位置的 $b$ 个比特视为有限域 $\mathbb F_q$ 的一个元素，$q=2^b$。逐份直读位置的并集照旧，其余每份摘要只附加 $t_i$ 个域元素。系数在域上独立均匀选择。

对 $S$，只需排除未读子空间里被全部消去的一维方向。每个方向上的 $q-1$ 个非零向量同时被消去或同时不被消去。故失败方向的期望总数至多

$$
\sum_{S\in\mathcal H}\frac{q^{u_S}-1}{q-1}
        q^{-\sum_{i\in S}t_i}
<\frac{|\mathcal H|}{q-1}\le1 .
$$

同样得到一份所有输入、所有接收组都能用的固定编码。有限域的加法和乘法费用并未消失，此处只计算位长。对有理 $t_i$ 先取公分母 $a$，将 $a$ 份并成一次任务，相应取 $a t_i$ 个补充单位，再用上述构造。实数预算可从上方用有理数逼近。闭包的说法只涉及每份原文的平均长度。

### 2.5　为什么不能把打包结论搬回一次

取 $n=2,m=4$，不指定任何单份位置，要求任意两份完整恢复。每份一位满足 (1)。如果可行，每一对输出都要把四个输入分成四个不同的二元组。因此每份必须将四个输入二对二等分，且任意两份不能使用同一个无标号划分。这样的划分只有三种，第四份无处可选。

若原文为 $(x,y)$，四份分别发 $x,y,x\oplus y,(x,y)$ 共用 5 位，任意两份都能恢复。将 (1) 的六个两两约束相加得总长至少 4，取等要求每份恰 1 位。故单次最优恰为 5 位。即使式 (1) 已有整数解，短消息之间的相容性仍可能增加成本。

<a id="symmetric"></a>

## 3　每份都要有用，任意几份又能合用

### 3.1　定理 2　固定位置的最低总位率

现在取 $\mathcal H=\binom{[m]}k$，$1\le k\le m$。要求任意 $k$ 份都能完整恢复，**不额外要求任何更小的组完整恢复**。更大的组自然也能恢复。允许设计者预先选择各 $D_i$，要求 $d_i\ge \rho n$，$0\le\rho\le1$。在编码前确定位置，所有原文沿用。总位率是 $\sum_i L_i/n$，并不要求各份等长。

在整数 $r=0,\ldots,m$ 上定义

$$
h(r)=r+\frac{m}{k}\frac{\binom{m-r}{k}}{\binom{m}{k}}.
\tag{3}
$$

上标小于下标的二项式系数取 0。相邻整数点之间线性插值。固定 $m,k,\rho$，则

$$
\lim_{n\to\infty}\frac1n\min\sum_i L_i=h(m\rho).
\tag{4}
$$

更具体地，每个长度的下界都是 $n h(m\rho)$，而存在总长不超过 $n h(m\rho)+O_{m,k}(1)$ 的二元方案。

**下界。** 设第 $j$ 位被 $r_j$ 份摘要指定为单份可读。它被全部 $k$ 元组中的 $\binom{m-r_j}{k}$ 个组漏掉。对 (1) 在所有 $k$ 元组上求和，每份的 $t_i$ 恰出现 $\binom{m-1}{k-1}$ 次。因此

$$
\sum_i L_i \ge \sum_{j=1}^n
\left(r_j+\frac{\binom{m-r_j}{k}}{\binom{m-1}{k-1}}\right)
=\sum_j h(r_j).
$$

相邻差 $h(r+1)-h(r)=1-\binom{m-r-1}{k-1}/\binom{m-1}{k-1}$ 非负且不减。故插值函数凸且不降。又有 $\sum_j r_j=\sum_i d_i\ge mn\rho$，应用 Jensen 不等式即得下界。

**达到下界的一阶项。** 令 $x=m\rho$。取只支持 $\lfloor x\rfloor,\lceil x\rceil$、均值为 $x$ 的分布。每个位置先按这个分布分配覆盖次数 $r$，再将这部分名额平均分给所有 $r$ 元接收者子集。这里分配的是比例，实际位置事先排定。每个接收者的直读比例同为 $\rho$，每个 $k$ 元组未覆盖的比例同为

$$
p=\mathbb E_r\left[\binom{m-r}{k}/\binom{m}{k}\right].
$$

给每份再分配 $np/k$ 个补充位，所有组约束同时取等。为得到实际整数方案，将每个子集的名额向下取整，把未分配的位置设为所有人直读。这相当于将不足一格的份额全换成全员覆盖，直读数只增不减，各组未覆盖数只减不增。余数小于等于 $2^m$，每份再取 $t_i=\lceil np/k\rceil$，用定理 1 的二元构造。增加总长不超过 $m(2^m+1+b)$ 位。若 $m$ 随 $n$ 增长，不能把此项视为统一常数。证毕。

**为什么必须说明组族。** 取 $m=3,k=2,\rho=1/3$，若再要求第一份独自恢复原文，就必须有 $L_1\ge n$ 且 $L_2+L_3\ge n$。第一份存原文，另外两份各存一半，偶数长度可达 $2n$。此时最低渐近总位率是 2，式 (4) 给出的 $3/2$ 只适用于没有该额外要求时。

### 3.2　三份摘要的全部价格

取 $m=3,k=2$。将 $\rho$ 从零调到一，最低渐近总位率为

$$
h(3\rho)=
\begin{cases}
3/2,&0\le\rho\le1/3,\\
1+3\rho/2,&1/3\le\rho\le2/3,\\
3\rho,&2/3\le\rho\le1.
\end{cases}
$$

低于三分之一时，可以把单份要读的位置分开放，整体仍只需为任意两份能恢复付费。超过三分之一后，三份开始重复保留位置，代价逐渐上升。超过三分之二后，可让每一位至少由两份直接保存，任意两份自然读全。第 1 节是中间区间的精确有限实例。

### 3.3　价格不同，或只指定某些组

设每份每位的收费为 $c_i\ge0$，单份读出要求为 $\rho_i$。给每个 $A\subseteq[m]$ 分配位置比例 $p_A$，表示恰由 $A$ 中成员直接保留。令 $z_i$ 为第 $i$ 份的补充位率。以下线性规划求出固定位置下的最低渐近单价总和。

$$
\begin{aligned}
\min\quad &\sum_i c_i\left(z_i+\sum_{A\ni i}p_A\right)\\
\text{约束}\quad &p_A,z_i\ge0,\qquad \sum_Ap_A=1,\\
&\sum_{A\ni i}p_A\ge\rho_i \quad (i=1,\ldots,m),\\
&\sum_{i\in S}z_i\ge\sum_{A:\ A\cap S=\varnothing}p_A
       \quad (S\in\mathcal H).
\end{aligned}
\tag{5}
$$

必要性来自把实际位置按覆盖子集计数，再用 (1)。反向使用同一种向下取整及剩余全员直读的方法，各 $nz_i$ 向上取整。固定 $m,\mathcal H,c$ 时，附加总费用有与 $n$ 无关的上界。若要同时约束各份长度而不标价，保留同一组变量，分别上界 $z_i+\sum_{A\ni i}p_A$ 即得渐近闭区域。

例如 $m=3,k=2$，只要求两份合用，不要求单份可读。若每位收费为 $(1,1,3)$，直接给前两处各存一份原文，第三处存空串，实际费用为每原文位 2。由第一、第三以及第二、第三这两组约束相加，$L_1+L_2+2L_3\ge2n$，已知没有更低价。此时等长且总位数渐近最少的方案，每原文位付费趋于 $5/2$。偶数 $n$ 时可用两个半段及其异或精确达到。位数与按地点计价的最优解可以不同。

<a id="adaptive"></a>

## 4　如果每份能读出哪些位置，也由内容决定

### 4.1　固定位置的证明在哪里失效

还是全部二元输入合法。现在第 $i$ 个接收者仅用自己的摘要 $U_i$ 输出一个带位置的子串，位置集为 $D_i(U_i)$。对每个输入，凡给出的位都必须准确。位置由该摘要本身确定，不能从外界免费取得。以独立公平原文计费，要求 $\mathbb E|D_i|\ge \rho n$。任意 $k$ 份仍须对全部输入无错恢复原文。第 4.1 至 4.3 节的可达结论均沿用定理 2 的组族，不附加更小组的完整恢复义务。

两份有时同时读出了同一个位置，未必意味着它们都知道对方也读出了这个位置。因此不能直接把固定交集长度替换成期望交集。

**反例。** 将三位串按 000 到 111 排列，两份摘要分别给出以下标签。

| 原文 | 000 | 001 | 010 | 011 | 100 | 101 | 110 | 111 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 第一份 | 0 | 0 | 0 | 1 | 2 | 1 | 2 | 1 |
| 第二份 | 0 | 1 | 2 | 1 | 0 | 0 | 2 | 2 |

标签对都不同。对每份和每个标签，读出其原像中所有恒定的位置。逐列可得平均重合 $1/4$ 位，而互信息只有 $2H(3/8,3/8,2/8)-3\approx0.122556$ 位。这个反例否定一种证明法，没有给出三份摘要的改进编码。

### 4.2　定理 3　什么时候一定要多付一阶费用

记 $R=\sum_i L_i/n$。以下 $m>k\ge2$。仅由每个 $k$ 元组都能恢复就有 $R\ge m/k$。定义

$$
F(q)=1-h_2\left(\frac{1+q}{2}\right),\qquad
h_2(p)=-p\log_2p-(1-p)\log_2(1-p)
$$

并用连续性定义端点。若 $\rho>1/m$，令 $x=\min(m\rho,m/k)$，$q=(x-1)/(m-1)$。对每个 $n$ 都有

$$
R\ \ge\ \frac{m}{k}
  +\frac{x(k-1)}{k} F(q)
\ >\ \frac{m}{k}.
\tag{6}
$$

反过来，若 $0\le\rho\le1/m$，定理 2 中的固定位置构造已经能以趋近 $m/k$ 的总位率满足要求。因此，**若总位率要趋近 $m/k$，即使允许按内容挑选位置，各份能够同时保证的平均读出比例也最多为 $1/m$，并且可以达到。** 这是一项共同保证。单独提高某一份的读出比例而降低其他份属于另一个问题。这里允许取长度趋于无穷的序列。式 (6) 对更高的比例给出严格下界，没有断言它处处取等。

#### 第一步　各份之间有多少冗余

写 $h_i=H(U_i)$，$I_{ij}=I(U_i;U_j)$。令

$$
Z=\sum_i h_i-\frac{mn}{k},\qquad C=\frac{k(m-1)}{k-1}.
$$

任意 $k$ 元组 $S$ 的联合熵为 $n$，所以 $T_S=\sum_{i\in S}h_i-n\ge0$，相加即有 $Z\ge0$。固定其中一份 $i$，由条件熵的次可加性，

$$
\sum_{j\in S\setminus\{i\}} I_{ij}
=\sum_{j\in S\setminus\{i\}}[h_j-H(U_j\mid U_i)]
\le T_S.
$$

对 $i$ 求和再对 $S$ 求和，每个有序对出现 $\binom{m-2}{k-2}$ 次。因此

$$
\sum_{i\ne j} I_{ij}\le C Z .
\tag{7}
$$

#### 第二步　读出越多，不同摘要对原文的预测就越相关

把比特改写为独立公平的 $\pm1$ 符号。设 $v_i=\mathbb E[X\mid U_i]$ 为一份摘要对各位的后验均值，置

$$
D=\sum_i\mathbb E|D_i|,\qquad B=\sum_i\mathbb E\|v_i\|^2 .
$$

在能直接读出的位置上，后验均值就是真值。故 $B\ge D\ge nx$。又有 $\mathbb E\langle X,v_i\rangle=\mathbb E\|v_i\|^2$，由 Cauchy–Schwarz 不等式，

$$
\sum_{i\ne j}\mathbb E\langle v_i,v_j\rangle
=\mathbb E\left\|\sum_i v_i\right\|^2-B
\ge B^2/n-B.
\tag{8}
$$

这一步保留了摘要在未读出位置上所含的部分信息。

#### 第三步　用相关性证明信息代价

固定向量 $w$ 和实数 $t>0$。对 $U_j$ 的边缘律，先按 $U_j$ 条件化并用 Jensen 不等式，再用符号独立性，

$$
\mathbb E\exp(t\langle w,v_j\rangle)
\le\mathbb E\exp(t\langle w,X\rangle)
=\prod_{\ell=1}^n\cosh(tw_\ell).
$$

对每个 $U_i=u$，令 $w=w_i(u)$，比较 $U_j\mid U_i=u$ 与 $U_j$ 的边缘律。利用相对熵变分不等式并平均，得到

$$
t\mathbb E\langle w_i,v_j\rangle
\le(\ln2)I_{ij}
  +\mathbb E\sum_{\ell=1}^n\ln\cosh(tw_{i\ell}).
\tag{9}
$$

此处使用的不等式为 $\mathbb E_P f\le(\ln2)D_{\rm KL}(P\Vert Q)+\ln\mathbb E_Q e^f$，其中 KL 以位计。把 $Q$ 按 $e^f$ 加权归一化，由 $P$ 对该分布的相对熵非负即得。

取 $w_i=v_i$。可直接读出的位贡献 $\ln\cosh t$，其他位用 $\ln\cosh u\le u^2/2$，后者由 $\tanh u\le u$ 在 $u\ge0$ 上积分并用偶性得到。合并 (7) 至 (9)，

$$
(\ln2) C Z
\ge t(B^2/n-B)
-(m-1)\left[D\ln\cosh t+(B-D)t^2/2\right].
\tag{10}
$$

取 $t=\operatorname{arctanh} q=\tfrac12\ln((1+q)/(1-q))$。有 $0<q<1/2$，于是 $t\le4q/3$。在 $B\ge nx$ 的范围内，右侧对 $B$ 的偏导至少为 $t(2x-1)-(m-1)t^2/2>0$，对 $D$ 的偏导非负。可以依次用 $D=nx$ 和 $B=nx$ 得到下界。利用

$$
tq-\ln\cosh t=(\ln2)F(q)
$$

并注意 $L_i\ge h_i$，即得式 (6)。证明仅用了合计读出量 $D\ge nx$，无需对位置选择另加独立性假设。

### 4.3　三份取两份时，利用整数结构再收紧

令 $m=3,k=2,\rho=1/2$。把第 $i$ 份读出的位置保留真实符号，其余设为零，得向量 $a_i$。只看 $a_i$ 会忽略未读位置上的弱预测。对式 (9) 改用下面这个仍由 $U_i$ 完全确定的向量，

$$
w_i=a_i-\tfrac14(v_i-a_i).
$$

检验时给未读位置一个小的负系数，方便下方配方。它不替换实际输出。固定原文位置 $\ell$，记 $r$ 为读出该位的份数，对没读出这位的摘要记 $Y_i=X_\ell v_{i\ell}$。令 $s$ 为这些 $Y_i$ 之和，$b$ 为它们的平方和。对全部有序对展开，得到

$$
\sum_{i\ne j} w_{i\ell}v_{j\ell}
=r(r-1)+\tfrac34 rs-\tfrac14(s^2-b).
$$

从式 (7)、(9) 及 $2\ln\cosh(tv/4)\le t^2v^2/16$ 得

$$
4(\ln2) Z
\ge t\sum_{\ell}\mathbb E\left[
r(r-1)+\tfrac34 rs-\tfrac14(s^2-b)-\tfrac{t}{16}b
\right]-2D\ln\cosh t.
$$

“未读出这一位”由各自的 $U_i$ 决定。因此在这个指示下，$X_\ell v_{i\ell}$ 与 $v_{i\ell}^2$ 的期望相等。即 $\mathbb E(b-s)=0$。这个等式不要求在给定 $r$ 后仍成立。

在方括号内加入 $b-s$。取 $0<t\le1/3$，用 $s^2\le(3-r)b$，令 $c_r=1-(2-r)/4-1/48>0$。对每个未读位置的 $Y_i$ 配方，方括号加上 $b-s$ 后至少为

$$
r(r-1)+(3r/4-1)s+c_r b
\ge G(r):=r(r-1)-\frac{(3-r)(3r/4-1)^2}{4c_r}.
$$

只有四种覆盖次数。令 $L(r)=G(1)+(r-1)[G(2)-G(1)]$。

| $r$ | $G(r)$ | $G(r)-L(r)$ |
|---:|---:|---:|
| 0 | $-36/23$ | $17278/37835$ |
| 1 | $-3/70$ | $0$ |
| 2 | $91/47$ | $0$ |
| 3 | $6$ | $6859/3290$ |

直线 $L$ 的截距为负，且 $D\ge 3n/2$，故

$$
\sum_\ell\mathbb E G(r_\ell)
\ge nL(0)+D[G(2)-G(1)]\ge2Dq_*,
\qquad
q_*=\frac{G(1)+G(2)}6=\frac{6229}{19740}.
$$

取 $t=\operatorname{arctanh}q_*$。由 $0\le\tanh u\le u$ 得 $(\tanh u)'\ge1-u^2$，故 $\tanh(1/3)\ge26/81>q_*$，参数合法。于是 $4(\ln2) Z\ge 2D[tq_*-\ln\cosh t]$。结合第 1 节可重复的固定位置方案，内容决定位置时的渐近最低总位率 $R_*$ 满足

$$
\underbrace{\frac32+\frac34 F(q_*)}_{\approx\,1.554801785229}
\ \le R_*\le\ \frac74 .
\tag{11}
$$

此处可把渐近最低总位率定义为各长度最小总位率的下确界。拼接两个独立编码，各份平均读出量相加，恢复义务仍成立，故最短总长度次可加，归一化极限与该下确界相等。**我们还不知道允许按内容选位置能否把 $7/4$ 严格降低。**

对照式 (6)，以下小数只用于阅读，严格界以公式为准。

| $m$ | $k$ | $\rho$ | 式 (6) 的下界近似 | 固定位置给出的上界 |
|---:|---:|---:|---:|---:|
| 3 | 2 | $1/2$ | 1.53417450 | $7/4$ |
| 4 | 2 | $1/2$ | 2.08170417 | $7/3$ |
| 5 | 3 | $1/3$ | 1.68903471 | $2$ |
| 6 | 3 | $1/3$ | 2.03873254 | $12/5$ |

<a id="goals"></a>

### 4.4　从恢复原文推广到只需完成任务

现在可以去掉“联合读者必须认出原文”这项要求。设世界 $W$ 取有限值，赋予每个合法世界正概率。每份摘要独自要交一份合格答案，任意 $k$ 份合起来也各有一项任务。任务可以不同，每个世界可以有多个合格答案。仍要求全输入无错，$m>k\ge2$，定长确定编码和解码，不给额外线索。

用 $B_{i,a}$ 表示第 $i$ 个单独任务接受答案 $a$ 的世界集，$B_{S,a}$ 表示组 $S$ 接受答案 $a$ 的世界集。假定答案集有限，每个世界对每项任务至少有一个答案。空列略去。定义

$$
K_S=-\log_2\max_a\Pr(W\in B_{S,a}),\qquad
\bar K=\binom{m}{k}^{-1}\sum_{|S|=k} K_S.
$$

这是联合交付本身要求透露的信息。因为给定 $U_S$，世界的条件分布支撑在一个合格列内。该条件分布相对原分布的 KL 至少为该列概率的负对数，按列内条件分布分解 KL 即得。故 $H(U_S)\ge I(W;U_S)\ge K_S$。

再给世界选一个均值为零的实向量 $\phi(W)$。记 $s=\mathbb E\|\phi\|^2>0$，要求有已证明的 $\sigma^2>0$ 满足

$$
\mathbb E e^{\langle w,\phi\rangle}
\le e^{\sigma^2\|w\|^2/2}
\quad\text{对全部实向量 }w.
$$

可以取 $\sigma^2=\max_\omega\|\phi(\omega)\|^2$。这是因为均值为零且落在 $[-b,b]$ 内的标量，其指数期望由弦线界在 $\cosh b$ 以下。独立公平符号组成的向量可以用更好的 $\sigma^2=1$。对各单独任务计算

$$
G_i=\min_a\operatorname{dist}^2
\left(0,\operatorname{conv}\{\phi(\omega):\omega\in B_{i,a}\}\right),
\qquad G=\sum_i G_i .
$$

距离是到凸包的欧氏距离，可在该列上以非负、和为一的权重最小化加权向量的平方范数。若一个合格答案允许许多相互抵消的特征，该项可以是零。

**定理 4（共同支付的代价下界）。** 以上数据直接给出

$$
\sum_i L_i
\ge\frac{m}{k}\bar K+
\frac{k-1}{2\sigma^2(\ln2)\,k(m-1)^2}
  G\,\bigl(G/s-1\bigr)_+^2 .
\tag{12}
$$

其中 $(u)_+=\max(u,0)$。两项可以相加的原因是，第二项下界的是各份之间的冗余，第一项只计算组合本身必须携带的信息。

**证明。** 置 $v_i=\mathbb E[\phi\mid U_i]$，$B=\sum_i\mathbb E\|v_i\|^2$。给定一份摘要，后验均值落在相应合格列的凸包内，所以 $B\ge G$。式 (7) 的证明只用到联合熵的下界，改用 $K_S$ 后有

$$
\sum_{i\ne j} I_{ij}\le
C\left(\sum_i H(U_i)-\frac{m}{k}\bar K\right).
$$

式 (8) 中用 $s$ 代替 $n$。式 (9) 中用给定的指数期望界，取 $w_i=v_i$。对所有有序对求和，得到

$$
(\ln2)\sum_{i\ne j}I_{ij}
\ge t(B^2/s-B)-\frac{\sigma^2(m-1)}2 t^2 B .
$$

若 $G>s$，取 $t=(B/s-1)/[\sigma^2(m-1)]$，再用 $u(u/s-1)^2$ 在 $u\ge s$ 上递增。若 $G\le s$，取 $t=0$。两种情况均得 (12)。证毕。

可以换用不同检验，但一次代入的所有量必须使用**同一份**分布和特征。可以比较若干次完整下界取最大，不能把不同检验各自最好的项直接相加。下界很小可能只是所选特征没有捕捉到任务的关键区别。

### 4.5　一个允许回答不完全正确的例子

原文有 200 个公平独立比特，做成三份。每份单独要给出一条与原文相差不超过 25 位的串。任意两份一起要交出相差不超过 2 位的串。对每条原文都要达标。这里“无错”指总能交出满足距离要求的答案。

分别用汉明球体积计数，单份至少要 $200-\log_2\sum_{j=0}^{25}\binom{200}{j}$ 位，向上取整为 95 位。每对至少要 $K=200-\log_2 20101$ 位，向上取整为 186 位。三份各写 95 位满足这些单项下界，合计 285 位。

把原文改写为符号向量 $\phi\in\{-1,1\}^{200}$。单份每个合格列都在一个符号中心 $a$ 的半空间 $\langle a,\phi\rangle\ge150$ 内。故凸包到原点距离的平方至少为 $150^2/200$。取 $s=200,\sigma^2=1,G\ge675/2$，式 (12) 推出

$$
\sum_i L_i \ge
\frac32(200-\log_2 20101)+\frac{81675}{8192\ln 2}>292 .
$$

最后一步只需 $20101^2<2^{29}$ 和 $\ln2<7/10$，后者从指数级数前四项即得。因此至少需要 **293 位**。这个改进完全来自同一批摘要须同时服务两种质量的要求。

**一个 410 位的可执行上界。** 下面用二元汉明码的校验列给一个构造，仅证明可达。把 200 位分成 25 个八位块。每块的第八位直接存。对前七位 $y$，把取值为 1 的位置编号在三位二进制下异或，得综合值 $s_y$。记 $e_j$ 为翻转第 $j$ 位，$e_0=0$。

把三份编号改为 $i=0,1,2$。第 $i$ 份保存中心

$$
c_i=y\oplus e_{s_y\oplus i}.
$$

它的综合值为 $i$，相应校验矩阵的列含三个基向量，故每种综合值恰有 $2^{7-3}=16$ 个中心。按约定顺序用 4 位编号，加上第八位共 5 位。每份独自恢复全部中心，每块最多错一位。

拿到第 $i,j$ 两份时，两个中心的差给出无序对 $\{s_y\oplus i,s_y\oplus j\}$。若只差一位，则补入编号 0。原文恰有两种候选，其综合值相差异或量 $i\oplus j$。令 $a,b$ 为综合值最低两位，依次定义三个一位函数 $a\oplus b,a,b$，记为 $g_0,g_1,g_2$。对每对 $i,j$，两种候选在 $g_i$、$g_j$ 上都取相反值。

前 23 块要精确恢复。各份分别对本份的 23 个 $g_i(s_y)$ 值做以下运算。

- 第 0 份另发前 12 位。
- 第 1 份另发后 11 位。
- 第 2 份另发前 12 位与后 11 位末尾补零的逐位异或。

读者逐块选综合值较小的候选作参照。把两份补充消息分别与参照在各自规则下的消息异或，所得正是**同一条** 23 位候选选择串的两种投影。任意两种都能解出整串。最后两块任选一份的中心即可，每块至多错一位。总长 $3\times25\times5+12+11+12=410$ 位。

因此本例只得到区间 $[293,410]$。285 是比较用的局部下界，未提供可行方案。293 也未证明能达到。

<a id="timing"></a>

### 4.6　只早知道一位，就能严格降低总费用

在这个例子中，消息的内容和合法操作都由任务规定。原文有 $n=1000$ 位，接收者可能单独拿到一份，也可能拿到任意两份。单份必须给出与原文相差至多 125 位的答案，两份合用时至多错 10 位。每个输入都须达标。三条线路的容量事先固定，每次都按三份定长摘要的总位数付费。完整接收组在写完之后才公布，比较两个时序。

- **早。** 编码前可以用一位公开信号告知这次要用一份还是两份。编码者仍然不知道具体组。
- **晚。** 连这一个信号都只能在编码后看到。任何一次只须交付被点名的答案，但同一套摘要必须适应所有可能点名。

**早知上界。** 半径 $j$ 的汉明球体积记为 $V_j$。至多

$$
M_j=\left\lceil (n+1)2^n/V_j \right\rceil
$$

个中心即可覆盖所有输入。若当前有 $u$ 条原文未覆盖，平均一个中心能覆盖其中 $uV_j/2^n$ 条。每次选一个覆盖数量最多的中心，$M_j$ 次后未覆盖数至多 $2^n e^{-(n+1)}<1$。这给出一个可以有限枚举的构造，代价可能极高。

$j=125,10$ 的中心编号分别只需 471、933 位。若只需一份，将同一 471 位编号写到三份中。若会收到两份，则将 933 位编号补一位零，分成两段各 467 位，第三份写两段的异或。各份再补至 471 位。只靠早知任务种类就能做到总长 **1413 位**，回传信号另计 1 位。

**晚知下界。** 式 (12) 给出 $K=1000-\log_2 V_{10}\ge922$。单份各合格列满足 $\langle a,\phi\rangle\ge750$，所以 $G\ge3(750^2/1000)=27n/16$。代入并使用 $\ln 2<7/10$，

$$
\sum_i L_i\ \ge\ \frac32 K+\frac{3267 n}{65536\ln 2}
\ >\ \frac{41695251}{28672}\ >1454 .
$$

故至少 **1455 位**。把提前发送的一位也按同价付费，两个可行域仍至少相差 $1455-1414=41$ 位。这里不要求知道任一边的精确最优值。

**这个差距能随任务数增长。** 复制 $t$ 个独立的 1000 位块，所有块共用一次点名，每块分别验收。早知时仍只需一次信号，逐块编码用 $1413t$ 位。晚知时合格列为直积，联合任务的最大列概率相乘，拼接特征的平方能量与凸包距离下界相加，独立符号仍取 $\sigma^2=1$。因此晚知总长大于 $1454t$。这证明固定长度通信的严格一阶分离。它没有把造表、寻找中心和验证覆盖的计算费同时降下来。

<a id="algorithm"></a>

## 5　把存在性变成可检查的工具

### 5.1　给定一份预算，返回哪种证书？

本工具处理第 2 节的固定位置完整恢复任务。输入原文长度、固定直读位置、接收组与每份允许的补充位数。工具对合法任务分三种情况交付。

| 返回 | 证据 | 可以下的结论 |
|---|---|---|
| lower | 一个接收组与它的补充位缺口 | 式 (1) 已被违反，任何确定编码都无法在本预算内成功 |
| ok | 每份使用的二元系数行 | 逐个接收组验证方程组的列秩为 $n$，得到全部输入上的无错方案 |
| unknown | 本次逐位选系数未找到满秩方案 | 在这个预算下未决。可以换构造、做有限穷举或另求下界 |

代码里的补充位数是**实际允许写的行数**。若愿意付定理 1 的附加量，要在调用前明确加上。程序本身不擅自提高预算。

`design` 和 `check` 都在入口固定组族及每个组，拒绝空组族、空组和非法编号。单次调用可接收组合迭代器。若要跨调用复用，先执行 `G = tuple(combinations(range(m), k))`，再把同一 `G` 交给两者。`check` 的 `caps` 可核定各份补充行数上限，省略时只检验恢复并返回实际长度。它枚举全部输入，仅供小例复验。

### 5.2　确定地选出每个系数

仍用式 (2) 中的混淆向量数。每次试填 0 和 1，选择剩余系数若随机填写时条件期望较小的值。两个分支的均值就是当前条件期望。因此初始 $\Phi<1$ 时，最后的非负整数仍小于 1，必为 0。

具体计算无需列出 $2^n$ 个向量。对包含当前摘要的组，令 $V$ 为直读位及已写完整的方程都不能区分的差向量空间。当前行的前 $j$ 个系数已经填入，余下系数还未写。记

- $d=\dim V$。
- $e$ 为 $V$ 中只在前 $j$ 个位置可能非零的子空间维数。
- $f$ 为上述子空间里再被当前前缀消去的子空间维数。
- $r$ 为该组尚未完成的行数，含当前这一行。

只在已写前缀上非零的向量中，有 $2^f-1$ 个非零向量能通过本行。另有 $2^d-2^e$ 个向量在未写位置还有非零分量，本行以概率 $1/2$ 消去其中每一个。剩余 $r-1$ 行独立。该组的条件期望为

$$
\left(2^f-1+\frac{2^d-2^e}{2}\right)2^{1-r}.
\tag{13}
$$

不包含当前摘要的组，两种试填贡献相同，比较时可略。全部乘以 $2^T$ 即可用整数比较，$T$ 为所有补充行总数。这里的放大不改变哪个分支更好。整张表填完，再独立检查所有组，不能仅凭“贪心已经结束”签发证书。

### 5.3　还应给哪个环节计费？

| 项目 | 本模型可以证明或直接核算的量 | 条件 |
|---|---|---|
| 摘要总长度 | $\sum_i(d_i+t_i)$ 位 | $t_i$ 取实际行数，复制与路由依真实系统增加 |
| 编码器跨步记忆 | 读完才准开始发送时，读过 $j$ 位后恰需 $j$ 位 | 单源、全输入、单遍、无其他记录、至少一个接收组要恢复原文 |
| 离线系数与解码 | 朴素二元系数表占 $nT$ 位，另存直读位置和组合目录 | 不包含语言运行时及索引开销 |
| 在线构造摘要 | 每个权重为 $w>0$ 的行单独计算用 $w-1$ 次二元异或，另计读写和常数输出 | 不跨行复用，故只给实现上界 |
| 验证 | 每组一次二元消元，检查每个输出的直读位置 | 表和组已给出，执行次数可由任务直接计算 |

记忆下界来自同一后缀检验。任何两个不同的 $j$ 位前缀若共用一个状态，再接同一后缀将给出相同的全部摘要，与完整恢复矛盾。直接记下前缀即可达到。因此第 1 节中，源在开始发送前最少保留 12 位，输出合计要 21 位。若边读边发送，已离开的信息也可参与恢复，此记忆证明不再适用。

朴素构造至多比较 $nT$ 个系数。每种试填对每个相关组至多做三次消元，每次至多 $2n+T+1$ 行、$n$ 列。按逐位异或计，一个直接实现的粗上界为 $O(nT|\mathcal H|(2n+T+1)n^2)$ 次消元位操作，另计初始与最终核验、枚举索引及整数运算。条件期望用 $O(n+T+\log_2(|\mathcal H|+1))$ 位整数足够。组合目录本身可能很大，上界按显式给出的组数计。打包的有限域构造需要另外计价。上述计数都没有把数学上的一位自动换算成秒、焦耳或设备吞吐。

<a id="verification"></a>

## 6　可复制的复算程序

复制下面一个代码块，以 Python 3.10 或更新版本运行，保留断言。只用标准库，无需外部数据。程序中各份及各位置从 0 编号，最低有效位为第 0 位。它做以下检查。

1. 将四个输入的所有标签函数按重命名去重。每个新标签第一次出现时取下一个整数，因此恰枚举所有无标号划分。验证两位原文下三份和四份的最低价格。三份的第二种检验要求每一份、每一个标签至少能读一位，允许位置随标签改变。
2. 对第 1 节的 12 位构造，穷举 $4096$ 个输入，逐组核对摘要元组是否一一对应。再让程序从零构造系数。输出 $20,33,10$ 是三条异或行的位掩码。
3. 在原文长 1 至 6、份数 2 至 5、所有允许的组大小下测试定理 1 的保底预算，逐输入检查所得构造。代码还特意留下第 2.5 节的未决返回。它的不可行性由另一个穷举及上文证明给出。
4. 用有理数计算定理 2，浮点数展示式 (6) 和式 (11)。小数不参与判定编码是否无错。
5. 对七位块核对全部 128 条局部输入和三组配对，再用三次秩检验核对 23 位选择向量的可恢复性。200 位的结论来自分块证明，不需展开全部原文。
6. 用整数和有理数核对第 4.6 节早知和晚知的严格分离。程序计算覆盖数上界，没有实体化巨大的覆盖表。

~~~python
from fractions import Fraction as F
from itertools import combinations, product
from math import comb, log2, sqrt

# Bits and positions start at 0. Each integer is a binary row.
def mask(*pos):
    return sum(1 << j for j in set(pos))

def rank(rows):
    basis = {}
    for row in rows:
        while row:
            j = row.bit_length() - 1
            if j not in basis:
                basis[j] = row
                break
            row ^= basis[j]
    return len(basis)

def equations(n, D, rows, S):
    seen = 0
    for i in S:
        seen |= D[i]
    return ([1 << j for j in range(n) if (seen >> j) & 1]
            + [a for i in S for a in rows[i]])

def task(n, D, groups):
    D = tuple(D)
    groups = tuple(tuple(S) for S in groups)
    if type(n) is not int or n < 1 or not D or not groups:
        raise ValueError("need a positive length, descriptions and groups")
    if any(type(d) is not int or not 0 <= d < (1 << n) for d in D):
        raise ValueError("invalid position mask")
    for S in groups:
        if (not S or any(type(i) is not int or not 0 <= i < len(D) for i in S)
                or len(S) != len(set(S))):
            raise ValueError("invalid group")
    return D, groups

def budgets(t, m):
    t = tuple(t)
    if len(t) != m or any(type(v) is not int or v < 0 for v in t):
        raise ValueError("invalid extra-bit budgets")
    return t

def design(n, D, groups, t):
    D, groups = task(n, D, groups)
    m = len(D)
    t = budgets(t, m)
    rows = [[] for i in D]
    for S in groups:
        u = n - rank(equations(n, D, rows, S))
        need = u - sum(t[i] for i in S)
        if need > 0:
            return "lower", (S, need)
    T = sum(t)

    def potential(i, prefix, b):
        # Compare only groups containing i. Other terms are constant.
        res = 0
        for S in groups:
            if i not in S:
                continue
            B = equations(n, D, rows, S)
            d = n - rank(B)
            B.extend(1 << j for j in range(b, n))
            e = n - rank(B)
            f = n - rank(B + [prefix])
            r = sum(t[h] - len(rows[h]) for h in S)
            res += (2 * ((1 << f) - 1) + (1 << d) - (1 << e)) << (T - r)
        return res

    for i in range(m):
        for _ in range(t[i]):
            prefix = 0
            for j in range(n):
                other = prefix | (1 << j)
                if potential(i, other, j+1) < potential(i, prefix, j+1):
                    prefix = other
            rows[i].append(prefix)
    if all(rank(equations(n, D, rows, S)) == n for S in groups):
        return "ok", rows
    return "unknown", None

# Independently verify the encoder by testing every binary string.
def check(n, D, groups, rows, caps=None):
    D, groups = task(n, D, groups)
    rows = tuple(tuple(block) for block in rows)
    if len(rows) != len(D) or any(type(a) is not int or not 0 <= a < (1 << n)
                                  for block in rows for a in block):
        raise ValueError("invalid parity rows")
    if caps is not None:
        caps = budgets(caps, len(D))
        if any(len(block) > t for block, t in zip(rows, caps)):
            raise ValueError("budget exceeded")
    X = range(1 << n)
    books = []
    for seen, block in zip(D, rows):
        books.append([(x & seen, tuple((x & a).bit_count() % 2 for a in block))
                      for x in X])
    for S in groups:
        if len({tuple(books[i][x] for i in S) for x in X}) != 1 << n:
            raise ValueError("cannot recover", S)
    return sum(d.bit_count() + len(r) for d, r in zip(D, rows))

# Regression: the group family or a group itself can be a one-shot iterator.
def rejected(fn, *args):
    try:
        fn(*args)
    except ValueError:
        return True
    return False

used = combinations(range(2), 2)
assert design(1, [0, 0], used, [0, 0]) == ("lower", ((0, 1), 1))
assert rejected(check, 1, [0, 0], used, [[], []])
assert rejected(design, 1, [0, 0], [], [0, 0])
assert rejected(check, 1, [0, 0], [(0, 1)], [[]])
assert rejected(check, 1, [0, 0], [(0, 1)], [[], []])
assert rejected(check, 1, [0, 0], [()], [[1], []])
for t in ([1, 0], [2, 2]):
    st, rows = design(1, [0, 0], combinations(range(2), 2), t)
    assert st == "ok"
    assert check(1, [0, 0], [iter((0, 1))], rows, t) == sum(t)
    assert rejected(check, 1, [0, 0], [(0, 1)], rows, [0, 0])

# All deterministic single-message functions on four inputs up to relabelling.
X = range(4)
P = [v for v in product(X, repeat=4)
     if all(a <= 1 + max(v[:j], default=-1) for j, a in enumerate(v))]
assert len(P) == 15

def solo(v):
    return all(any(len({(x >> j) & 1 for x in X if v[x] == a}) == 1
                   for j in range(2)) for a in set(v))

def exact(m, require_solo):
    pool = [v for v in P if not require_solo or solo(v)]
    costs = [sum(max(v).bit_length() for v in V) for V in product(pool, repeat=m)
             if all(len(set(zip(a, b))) == 4 for a, b in combinations(V, 2))]
    return len(costs), min(costs)

print("partitions", len(P), sum(map(solo, P)))
ans = [exact(3, False), exact(3, True), exact(4, False)]
print("codes and minimum", ans)
assert [x[1] for x in ans] == [3, 4, 5]

G = tuple(combinations(range(3), 2))
D = [mask(0, 1, 6, 7, 8, 9), mask(2, 3, 6, 7, 10, 11),
     mask(4, 5, 8, 9, 10, 11)]
manual = [[mask(2, 4)], [mask(0, 5)], [mask(1, 3)]]
assert check(12, D, G, manual) == 21
print("12-bit lower", design(12, D, G, [0, 0, 0]))
status, rows = design(12, D, G, [1, 1, 1])
print("12-bit construction", status, rows)
if status == "ok":
    assert check(12, D, G, rows) == 21

H = tuple(combinations(range(4), 2))
assert design(2, [0]*4, H, [1]*4)[0] == "unknown"
for n in range(1, 7):
    for m in range(2, 6):
        for k in range(1, m+1):
            groups = tuple(combinations(range(m), k))
            # No direct positions. Equal parity budgets plus guaranteed slack.
            t = (n+k-1)//k + len(groups).bit_length()
            st, rows = design(n, [0]*m, groups, [t]*m)
            assert st == "ok"
            assert check(n, [0]*m, groups, rows) == m*t

def fixed(m, k, rho):
    def h(r):
        return r + F(m * comb(m-r, k), k * comb(m, k))
    x = rho * m
    r = int(x)
    return h(r) if x == r else (r+1-x)*h(r) + (x-r)*h(r+1)

def binary_gain(q):
    p = (1 + q)/2
    return 1 + p*log2(p) + (1-p)*log2(1-p)

def lower(m, k, rho):
    assert 2 <= k < m and 0 <= rho <= 1
    x = min(m*rho, F(m, k))
    if x <= 1:
        return m/k
    return m/k + float(x)*(k-1)/k * binary_gain(float((x-1)/(m-1)))

print("fixed", [str(fixed(3, 2, F(r, 6))) for r in range(7)])
for m, k in [(3, 2), (4, 2), (5, 3), (6, 3)]:
    hi = fixed(m, k, F(1, k))
    lo = lower(m, k, F(1, k))
    assert m/k < lo <= hi
    print(m, k, "lower approx", format(lo, ".8f"), "upper", hi)

def g(r):
    c = 1 - F(2-r,4) - F(1,48)
    return r*(r-1) - (3-r)*(F(3*r,4)-1)**2/(4*c)

assert all(g(r) >= g(1)+(r-1)*(g(2)-g(1)) for r in range(4))
q0 = (g(1)+g(2))/6
assert q0 == F(6229,19740) < F(26,81)
print("three, refined", format(1.5 + .75*binary_gain(float(q0)),".12f"))

# A 200-bit task with many admissible outputs.
# Number positions 1..7 label the seven nonzero three-bit columns.
def syn(x):
    s = 0
    for j in range(1, 8):
        if x >> (j-1) & 1:
            s ^= j
    return s

def unit(j):
    return (1 << (j-1)) if j else 0

def center(x, i):
    return x ^ unit(syn(x) ^ i)

def scalar(i, s):
    a, b = s & 1, (s >> 1) & 1
    return (a ^ b, a, b)[i]

for i in range(3):
    assert len({center(x, i) for x in range(128)}) == 16
for i, j in G:
    pairs = {}
    for x in range(128):
        u, v = center(x, i), center(x, j)
        assert syn(u) == i and syn(v) == j
        assert max((u ^ x).bit_count(), (v ^ x).bit_count()) <= 1
        pairs.setdefault((u, v), []).append(x)
    for a, b in pairs.values():
        assert syn(a) ^ syn(b) == i ^ j
        for z in (i, j):
            assert scalar(z, syn(a)) != scalar(z, syn(b))
L = [1 << j for j in range(12)]
R = [1 << j for j in range(12, 23)]
P3 = [a ^ b for a, b in zip(L, R+[0])]
assert all(rank(x+y) == 23 for x, y in combinations([L, R, P3], 2))
V = sum(comb(200, j) for j in range(26))
assert V.bit_length() == 106 and V != 1 << 105
b2 = sum(comb(200, j) for j in range(3))
assert b2 == 20101 and b2*b2 < 1 << 29
assert F(3,2)*(200-F(29,2)) + F(81675,8192)*F(10,7) > 292
print("200-bit task", 3*(201-V.bit_length()), 293, 3*125+len(L)+len(R)+len(P3))

# Same task, with or without a one-bit notice before the messages.
n0 = 1000
def cover_bits(radius):
    v = sum(comb(n0,j) for j in range(radius+1))
    M = (((n0+1) << n0)+v-1)//v
    return (M-1).bit_length(), n0-(v-1).bit_length()

a, _ = cover_bits(125)
b, k0 = cover_bits(10)
early = 3*max(a,(b+1)//2)
late = F(3,2)*k0 + F(3267*n0,65536)*F(10,7)
assert (a,b,k0) == (471,933,922)
assert late == F(41695251,28672)
assert (early, int(late)+1) == (1413,1455)
print("early plus notice, late lower", early+1, int(late)+1)
~~~

运行输出如下。

~~~text
partitions 15 7
codes and minimum [(637, 3), (121, 4), (2745, 5)]
12-bit lower ('lower', ((0, 1), 2))
12-bit construction ok [[20], [33], [10]]
fixed ['3/2', '3/2', '3/2', '7/4', '2', '5/2', '3']
3 2 lower approx 1.53417450 upper 7/4
4 2 lower approx 2.08170417 upper 7/3
5 3 lower approx 1.68903471 upper 2
6 3 lower approx 2.03873254 upper 12/5
three, refined 1.554801785229
200-bit task 285 293 410
early plus notice, late lower 1414 1455
~~~

第二行的每对数分别是可行的有序编码组数量与最小总长，已去掉每份摘要内部的标签重命名。三个模型依次是三份只需任意两份恢复、三份再加单份至少读出一位、四份只需任意两份恢复。穷举结论只覆盖四个输入的有限模型。

<a id="sources"></a>

## 7　已知结果、本文范围与下一步

**与已有工作的关系。** 本文属于多描述编码中单份可读和联合恢复的一个有限模型。术语“擦除”在这里表示不知道某个位置的值时只留下空白，不能用错误符号代替。我们的随机线性构造、条件期望法、熵不等式和相对熵变分原理都有成熟的数学基础。

- Ebad Ahmed 与 Aaron B. Wagner 的 [Erasure Multiple Descriptions](https://arxiv.org/abs/1002.2971) 研究二元源、对称描述与指定份数下无额外码率的情形。原文用 $n$ 表示描述数，本文用 $m$。[原文定理 2 至 4](https://arxiv.org/pdf/1002.2971#page=14) 已讨论单份 $1/m$ 门槛。本文允许各份不同长，给出对固定位置的整条价格曲线和内容决定位置时的冗余下界。原文允许 $k$ 份合用后仍有擦除，直接引用式 (6) 会漏掉这一差异。[独立补论](./02a-erasure-and-rate.md) 给出对该条件的推导，区别有限块取等和渐近逼近。
- Ralf Koetter 与 Muriel Médard 的 [An Algebraic Approach to Network Coding](https://www.mit.edu/~medard/mpapers/networkcoding.pdf) 系统研究网络中的线性编码与同时满足多方通信要求。这里用直接的未恢复坐标计数及矩阵构造，未把一般网络的割条件当作本问题的充分条件。
- 第 4.5 节使用了[七位汉明码](https://www.cs.tau.ac.il/~amnon/Classes/2017-ECC/Lectures/Lecture1.pdf#page=2)的校验列和陪集。第 4.6 节区分请求在编码之前和之后揭晓的代价。它与[第一篇](./01-memory-and-recall.md)的晚到任务共用一个条件，即生成摘要时不得读取未来请求。

以上是本模型的证明和可核对的比较，未完成穷尽性的优先权检索。

**后续问题。** 哪些多答案任务可以把共同交付的下界变成可实现的最低价格？何时只需找到两个方案之间的差异，便能节省完整评估的费用？第二个问题还要收取发现差异和核证结论的成本。三份各自按内容选取可读位置的界仍有差距，我们保留它作为检验一般方法的有限问题。
