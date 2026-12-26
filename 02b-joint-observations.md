# 第二篇续论　合在一起，能多排除多少可能？

**从逐项合格行动到多描述擦除的渐近最优曲线**

研究稿 v0.1 · 2026-12-26 · [研究目录](./README.md) · [第二篇补论](./02a-erasure-and-rate.md)

两位读者各拿到一份消息。两人都不知道记录的第一位，碰面后却能确定它。这很容易做到。例如原文有两个独立公平比特，一人拿到两位的异或，另一人拿到第二位。合起来能读完。

但若每份消息的预算都只够它自己已经完成的任务呢？即使每份仍有少量富余，也能把许多额外答案藏在这种合作里吗？

本文给出一个定量限制。如果各份摘要已经用几乎全部信息去缩小每个坐标的可能集合，在一定条件下，联合后能比**逐项取交集**进一步缩小的坐标比例趋于零。摘要可以相关，可以由同一份原文生成，给什么答案也可以随原文变化。

这一结论有两个用途。第一，能在一类任务中把所有接收组的能力写成同一个加权覆盖函数，从而精确求最低传输费。第二，能去掉[上篇第 5 节](./02a-erasure-and-rate.md#above)高层折线下界中“每个有限块都恰好取等”的条件。在本文的擦除模型中，微量额外码率无法改变任何固定接收层的极限最优值。

[信息差额](#box) · [扰动证明](#change) · [合格行动](#actions) · [最低费用](#cost) · [高层曲线](#curve) · [三十位构造](#example) · [复算](#verify) · [适用边界](#references)

<a id="box"></a>

## 1　逐项报告和整份摘要之间的差额

令 $X=(X_1,\ldots,X_n)$ 取值于有限直积 $\mathcal X$，各坐标字母表大小介于 2 与 $q$ 之间。原文分布 $\pi$ 在整个直积上为正。若 $x,x'$ 只差一个坐标，要求

$$
\frac{\pi(x)}{\pi(x')}\le\Lambda,\qquad B=(q-1)\Lambda .
$$

公平独立比特有 $B=1$。这里没有要求一般信源的各位独立。一个例子是把相互独立的三元符号对依次拼接，整串分布是各对分布的乘积，每对中相等的两个符号组成的每个结果权重为 2，不等时权重为 1。此时 $q=3,\ \Lambda=2$。

有 $p\ge2$ 份有限摘要 $Y_1,\ldots,Y_p$，合写为 $Y$。给定原文，摘要可由任意联合分布生成。第 $j$ 份摘要给出各坐标的非空集合 $L_{ji}(Y_j)$，保证 $X_i\in L_{ji}(Y_j)$。记

$$
Q_j(Y_j)=\prod_{i=1}^n L_{ji}(Y_j),\qquad
g_j=\frac{H(Y_j)+\mathbb E\log_2\pi(Q_j(Y_j))}{n}.
\tag{1}
$$

这里 $\pi(Q)$ 是**整个集合**在原分布中的概率。全文熵与散度用比特计。给定 $Y_j=y$，后验支持在 $Q_j(y)$ 内，故

$$
n g_j=H(Y_j\mid X)
+\mathbb E_{y}\,D\bigl(P_{X\mid Y_j=y}\,\Vert\,\pi(\cdot\mid Q_j(y))\bigr)\ge0 .
$$

这是把相对熵分解到限制后的先验上。随机生成而接收者也看见的额外信息计入摘要熵。如果它是双方预先共享的独立随机性，可以先固定随机性再作条件分析。

对均匀二元原文，设 $e_j$ 为第 $j$ 份未填的位数，给已填位报单点，未填位报两种可能，则

$$
n g_j=H(Y_j)-n+\mathbb E e_j .
$$

若给的是码本长度上限，可直接用 $\log_2|\mathcal Y_j|$ 代替 $H(Y_j)$ 得到差额上界。整份消息可能比分项报告详细，所以即使读者不交出消息本身，也须对其全部可见信息计费。

<a id="change"></a>

## 2　联合读出的定量限制

给定正概率的联合记录 $y$，定义两类集合

$$
I_i(y)=\bigcap_{j=1}^p L_{ji}(y_j),\qquad
D_i(y)=\{a:\Pr(X_i=a,Y=y)>0\}.
$$

必有 $D_i(y)\subseteq I_i(y)$。令 $r$ 是严格包含的平均坐标比例，即

$$
r=\frac1n\sum_{i=1}^n\Pr\{D_i(Y)\subsetneq I_i(Y)\}.
$$

**定理 1。** 记 $h$ 为二元熵，$0\le t\le1$。有

$$
p r h(t)-(p-1)h(rt)-p rt\log_2 B\ \le\ \sum_{j=1}^p g_j .
\tag{2}
$$

特别地，

$$
\boxed{\displaystyle
r^p\le\frac{p B^p}{\log_2 p}\sum_{j=1}^p g_j .}
\tag{3}
$$

上界超过 1 时可截为 1。对固定的 $p,q,\Lambda$，若每份差额趋零，联合支持比逐项交集更小的坐标占比也趋零。

### 2.1　只改变联合记录能识别的那些坐标

记 $M(y)=\{i:D_i(y)\subsetneq I_i(y)\}$。对 $i\in M(y)$，按事先约定的顺序选出一个 $b_i(y)\in I_i(y)\setminus D_i(y)$。在给定 $(X,Y)$ 后，对 $M(Y)$ 内各位独立以概率 $t$ 改成对应的 $b_i(Y)$，其余不变，得到 $X'$。

这个随机变量只在证明中使用。**保留原来的全部消息，不在改过的原文上重新编码。** 对照下面三件事。

1. $X'$ 落在每个原来的 $Q_j(Y_j)$ 中。即使 $X'$ 不在消息的真实原像中，这一条仍成立。
2. 已知 $X',Y$ 时，能逐位看出哪些位置改过。新符号原来绝不可能出现，改过的位置各有至多 $q-1$ 种原符号。条件在改动位置集合上后，原文可能数至多为 $(q-1)^{\text{改动数}}$。
3. 平均改动 $nrt$ 位。只知道 $X'$ 时，可以用一份改动位置向量和各原符号描述 $X$。各位置的改动概率可以不同，熵次可加性和 $h$ 的凹性给出位置向量的熵至多 $n h(rt)$。

因此

$$
\begin{aligned}
H(X'\mid X,Y)&=nr h(t),\\
H(X\mid X',Y)&\le nrt\log_2(q-1),\\
H(X\mid X')&\le n h(rt)+nrt\log_2(q-1).
\end{aligned}
\tag{4}
$$

### 2.2　从同一份扰动同时计算两边

写 $D'=D(P_{X'}\Vert\pi)$。沿着改动位置逐个替换，有

$$
\mathbb E\log_2\frac{\pi(X)}{\pi(X')}\le nrt\log_2\Lambda .
$$

由 $H(X'\mid X)\ge H(X'\mid X,Y)$ 与 (4) 得

$$
\begin{aligned}
D'&=H(X)-H(X')+\mathbb E\log_2\frac{\pi(X)}{\pi(X')}\\
&\le n\,[h(rt)-r h(t)+rt\log_2 B] .
\end{aligned}
\tag{5}
$$

由 $X'\in Q_j(Y_j)$，在每一个正概率消息值上有
$D(P_{X'\mid y_j}\Vert\pi)\ge-\log_2\pi(Q_j(y_j))$。
对它平均，左边是 $I(X';Y_j)+D'$。于是

$$
H(Y\mid X')\le\sum_j H(Y_j\mid X')\le n\sum_jg_j+pD' .
\tag{6}
$$

另一方面，用熵链式法则和 (4)，

$$
\begin{aligned}
H(Y\mid X')
&=H(Y\mid X)+H(X)-H(X')+H(X'\mid Y)-H(X\mid Y)\\
&\ge D'+nr h(t)-nrt\log_2 B .
\end{aligned}
\tag{7}
$$

这里第一项只用非负性，最后两个条件熵之差等于 $H(X'\mid X,Y)-H(X\mid X',Y)$。合并 (5) 至 (7) 即得 (2)。保留 $H(Y\mid X)$ 还可把 (2) 右边减去 $H(Y\mid X)/n$。

### 2.3　选定扰动强度

若 $r=0$ 无须再证。对 $0<u<1$ 有

$$
u\ln(1/u)+u-u^2\le(\ln2)h(u)\le u\ln(1/u)+u .
$$

下界用 $-\ln(1-u)\ge u$，上界用 $-(1-u)\ln(1-u)\le u$。把 (2) 左边乘以 $\ln2$，它至少为

$$
rt\,[\ln(1/t)+(p-1)\ln r+1-pt-p\ln B].
$$

取 $t=r^{p-1}/(pB^p)$，方括号至少为 $\ln p$。这证明 (3)。没有在本节证明幂次 $1/p$ 最好。

### 2.4　有重叠的消息组可以按分数计算

摘要有时本身就是一组消息。例如第一位读者拿到消息 1 和 2，第二位拿到 2 和 3，第三位拿到 1 和 3。此时可以比按三份摘要分别计算更精细。

设接收者实际拿到 $U_S$，所用的子报告来自 $Y_J=U_J$，$J\subseteq S$。挑一族非空子集，给每个子集正权重 $\lambda_J$，要求每个 $i\in S$ 都有 $\sum_{J\ni i}\lambda_J\ge1$。记 $v=\sum_J\lambda_J>1$。按全部所选报告的交集和 $U_S$ 的真实支持定义 $r$，则

$$
\boxed{\displaystyle
r^v\le\frac{v B^v}{\log_2 v}\sum_J\lambda_J g_J .}
$$

证明只需替换 (6)。给 $S$ 中消息固定次序，按熵链式法则展开。展开每个 $H(U_J\mid X')$ 时，前面已知的消息只有完整次序中前驱的一部分，故

$$
H(U_S\mid X')\le\sum_J\lambda_J H(U_J\mid X')
\le n\sum_J\lambda_Jg_J+vD' .
$$

第一步就是条件形式的 Shearer 不等式。其余步骤中 $p$ 都替换为 $v$，代数只需 $v>1$。例如上面的三个二元组每组权重 $1/2$，所得指数为 $1/v=2/3$。该做法要求确实存在这些重叠的底层消息，不能因为观测彼此相关就任意打折。

<a id="actions"></a>

## 3　多种合格行动怎样用这条界？

设第 $i$ 项的真值为 $x_i$，可接受的动作集为 $\mathcal A_i(x_i)$。如果某份报告给出行动 $a$，并保证一定合格，它就在这一项给出一个集合

$$
L_i(a)=\{z:a\in\mathcal A_i(z)\}.
$$

不同报告可以针对不同任务，集合也可重叠。只要求所有任务的真值坐标及解释一致，联合接收者在行动前能合法看到这些报告，知道自己要回答哪一项任务。这里假设任务名称与说明没有在给定 $Y$ 后再揭露原文信息。若任务本身带来新观测，要把它计入实际可见记录并重新计算交集、支持与差额。例如消息只给两位的异或，任务编号又给出第二位，联合就能解出第一位。若动作有跨任务限制，须把相应承诺另列。

对任意后续逐项任务，若已知该位在 $T$ 内，稳妥行动恰为

$$
\mathcal C_i(T)=\bigcap_{z\in T}\mathcal A_i(z).
$$

故在 $i\notin M(y)$ 时，保留 $I_i(y)$ 会保全利用联合消息得到的**全部**稳妥行动。只需在 $i\in M(y)$ 时考虑额外信息。这个例外集不随下游逐项任务目录改变。

例如，允许取一个永远合格的回退行动。对每项按已公开的行动分数选最高合格者，分数在 $[0,1]$，能从任务说明直接得知，任务间可独立挑选。则对每个 $y$，仅用交集相对完整联合消息的平均得分损失至多 $|M(y)|/n$，期望至多 $r$。若对每个 $y$ 还可临时选择一组非负权重且每项至多 $c/n$，加权总损失至多 $cr$，这里对选择后的损失取期望。

**限定很重要。**

- 如果一次只考最难的那一项，少量例外就可能决定全部成绩。两位读者分别拿到前两位的异或和第二位，其余 $n-2$ 位无人读取。两份差额之和只有 $1/n$。读第一位的任务却始终需要用到交集以外的消息信息。
- 如果任务问整串的奇偶性，一个读者只存奇偶校验，另一个什么也不存。对 $n\ge2$，此时 $r=0$，两份差额之和为 $1/n$，坐标交集丢掉了正确答案。这也说明前文得到的是逐项支持结论，不能据此还原整份联合分布。
- 若按后验平均收益选动作，需控制概率，不能只检查支持。若行动之间有共用配额、较早承诺或必须使用同一策略，逐项可选也不保证能一起执行。第一篇的[共同合格条件](./01-memory-and-recall.md#sec1)和第三篇的[时序约束](./03-actions-and-communication.md#timing)仍须检查。

**一个在有额外条件时可用的概率界。** 在均匀直积原文下，若还知道联合差额
$g_\cap=(H(Y)+\mathbb E\log_2\pi(\prod_i I_i(Y)))/n$
很小，则按 (1) 的分解和条件熵次可加性，

$$
\frac1n\sum_i\mathbb E D(P_{X_i\mid Y}\Vert \mathrm{Unif}(I_i(Y)))\le g_\cap .
$$

故平均总变差至多 $\sqrt{(\ln2)g_\cap/2}$。这里用到了 Pinsker 不等式和平方根的凹性。把各项看成可以分别优化的有限行动问题。若两边使用**同一套可选行动**，每个行动的收益在所有相关真值上都有定义且属于 $[0,1]$，只以期望收益择优，那么用均匀交集代替真实后验挑选行动，平均损失至多两倍该量。因为对真实最优行动和所选行动各需估计一次同一行动的期望偏差。

若还要求在全部可能真值上保证合格，两边按各自的支持筛选，须另有一个永远合格的回退行动。在 $D_i=I_i$ 上可用共同动作域的结论，其余每项损失至多为 1。此时平均损失至多
$\min\{1,r+2\sqrt{(\ln2)g_\cap/2}\}$。
两条期望收益推论都要求另有联合差额界。式 (3) 本身只需要各份差额。

**为什么不能忽略动作域变化？** 取两个独立均匀符号 $X_1,X_2\in\{0,\ldots,q-1\}$，$q$ 为偶数。令 $Y_1$ 指示 $X_1<q/2$，$Y_2=Y_1\oplus\mathbf1_{\{X_2=0\}}$。各份报告自己的真实逐项支持。交集对第二项保留全部符号，两份消息合起来则知道第二项是否为零。此时 $g_\cap=h(1/q)/2$。第一项恒得零分，第二项可回退得零分，或在 $X_2\ne0$ 时才合格并得一分。按完整消息的真实支持决定能否接管，较按交集决定多得 $(1-1/q)/2$ 的两项平均收益。让 $q$ 增大，这个值趋于 $1/2$，单靠两倍总变差的上界却趋于零。

<a id="cost"></a>

## 4　单份都用满预算时，所有接收组共同受什么限制？

回到独立公平二元记录。固定 $m$ 个读者，一个编码者由原文生成每人一份定长消息。每个原文上都禁止错填，读者可以擦除。令 $b_S$ 表示接收组 $S$ 凭全部收到的消息，取所有能确定的坐标时，平均能读出的比例。未收任何消息的读出比例为零。

设第 $i$ 份消息码率上限为 $R_i$，并且单独读出达到 $R_i-o(1)$。允许各份码率有 $o(1)$ 的偏差。这里 $0\le R_i\le1$。只讨论块长趋于无穷时的极限。精确取等时的有理数据可直接按有限块实现。

**定理 2。** 全部 $b_S$ 的可达极限向量，恰好是满足以下条件的一组加权覆盖函数。存在同一份非负向量 $(w_A)_{A\subseteq[m]}$，使得

$$
\sum_A w_A=1,\qquad
b_S=\sum_{A:A\cap S\ne\varnothing}w_A,\qquad b_{\{i\}}=R_i .
\tag{8}
$$

其中 $w_\varnothing$ 允许有原文从未被任何一份接触。所有上述极限向量都有逐个输入保证同样读出比例的实现。

**必要性。** 对每个块长，随机抽原文并独立均匀抽一个坐标。令 $A$ 为能单独读出这一位的读者集合，取其概率分布 $w_A^{(n)}$。只要 $A$ 与 $S$ 相交，$S$ 一定能读出。若不相交而 $S$ 能读出，说明这一位的联合支持严格小于交集。对 $|S|\ge2$，(3) 给出

$$
0\le b_S^{(n)}-\sum_{A:A\cap S\ne\varnothing}w_A^{(n)}
\le\left(\frac{|S|}{\log_2 |S|}\sum_{i\in S}g_i\right)^{1/|S|}.
$$

单份按全部可确定位报告，$0\le g_i\le R_i-b_{\{i\}}^{(n)}+o(1)=o(1)$。接收组个数固定，向量 $w^{(n)}$ 在紧单纯形内取同一条收敛子序列，所有式子同时成立。

**充分性。** 把原文分成比例 $w_A$ 的互不相交的部分。对应 $A$ 的每一个原位直接写入 $A$ 中各份消息，其他消息不写它。每份预算正好用满，各组读出恰是 (8)。有理数据取公分母长度，实数数据用有理单纯形逼近。若要求码率每个块长都不向上越界，可将非空块长度向下取整，把余数留在空块。这只花固定数量的坐标。

### 4.1　求最低真实传输费

每个消息位置发送一位收费 $c_i\ge0$，共用原文可由同一个编码者访问，固定收件组 $S$ 至少要读出比例 $a_S$。允许选择各单份码率，但仍要求每份的单独读出用满相应码率。由定理 2，最低渐近费用按每个原文位计，为

$$
\min_{w\ge0}\ \sum_A w_A\sum_{i\in A}c_i,\qquad
\sum_A w_A=1,\qquad
\sum_{A:A\cap S\ne\varnothing}w_A\ge a_S .
\tag{9}
$$

固定单份码率或有各自容量上限时，可再加 (8) 的单份等式或相应上界。若 $R_i$ 也要优化，必要性中再对单份码率取同一收敛子序列即可。每份消息只写一次。若每次读取也收费，须给出读者请求和计费规则，不能从 (9) 直接推出最低读取费。线性规划有 $2^m$ 个权重，尚未计入求解、布置和索引成本。

无需相信优化器也可核证下界。选 $y_S\ge0$ 和实数 $z$，对所有 $A$ 验证

$$
z+\sum_{S:S\cap A\ne\varnothing}y_S\le\sum_{i\in A}c_i .
$$

用 $w_A$ 加权求和得价格至少 $z+\sum_S a_Sy_S$。若另有同价可行分块，最优性即证。这里的证书对应 (9) 不含附加容量约束的版本。

### 4.2　让每份都能直接使用，会改变最优值

三个读者，各位价格一，要求任意两份能恢复全部。若每份必须单独用满自身码率，按 (9) 每一位至少要出现在两份中，总价至少 2。把每位都写两份即可。相同的下界也由三个二人组各取 $y_S=1$、$z=-1$ 得到。

去掉单份要求，任意两份的长度之和至少为原文长度，三式相加只要求总价至少 $3/2$。将两个半块 $u,v$ 及其逐位异或分别发送就达到 $3/2$。因此单独读出的效率约束把总价从 $3/2$ 提到了 2，即使允许渐近的微小差额也一样。

若三份码率又都固定为 $1/2$，每份单独读一半，任意两份最多共同保证读出 $5/6$。令 $a$ 为每一位被几份直接持有，平均为 $3/2$。对 $a=0,1,2,3$，避开持有者的二人组个数 $\binom{3-a}2$ 至少是 $2-a$。对位和三对读者平均，至少缺 $1/6$。用六个等长块，分别放在三个单点和三个二人组上，即可取等。这段计数在极限下合法的理由恰是 (8)。

<a id="curve"></a>

## 5　越过任意 $k$ 份的恢复门槛

### 5.1　精确问题与结论

沿用[上篇第 1 节](./02a-erasure-and-rate.md#scope)的二元擦除模型。固定 $m\ge k\ge2$。独立公平的 $n$ 位原文确定地编码成 $m$ 份消息 $U_i$，每份的对数码本大小至多 $nR_n$。每个接收者知道自己收到的组 $S$，不得错填。称填出原像上全部确定位的做法为**规范解码**。

要求任意 $k$ 份的平均擦除比例至多 $d_n$。令

$$
\eta=kR_n-1+d_n\ge0,\qquad
R_n\longrightarrow (1-d)/k,\qquad d_n\longrightarrow d .
\tag{10}
$$

不要求每个 $n$ 都有 $\eta=0$，也不要求 $n\eta$ 有界。若只给出渐近上界，可以用实际 $k$ 份最大平均擦除比例作 $d_n$，它被码率下界从另一侧夹住。每个 $k$ 元组 $K$ 按规范解码报告，其 (1) 满足 $g_K\le\eta$。

用 $e_S$ 表示规范擦除数，记同层接收组的平均为
$\bar d_s=\binom ms^{-1}\sum_{|S|=s}\mathbb E e_S/n$。
这与每一组都必须遵守的共同上限不同。定义

$$
v_s(b)=\frac{\binom bs}{\binom ms},\qquad
b\in\mathcal B=\{0,k,k+1,\ldots,m\},\qquad k\le s\le m .
$$

约定 $b<s$ 时分子为零。让 $L_s$ 依次连接 $(v_k(b),v_s(b))$，这就是[上篇的折线](./02a-erasure-and-rate.md#above)，在非零顶点，$b$ 是未命中的位置总数。未命中数小于 $k$ 时，高层读出全部原文，在这里合并为同一个 $b=0$ 顶点。

**定理 3。** 在 (10) 下有以下结论。

1. 规范解码的高层平均向量 $(\bar d_k,\ldots,\bar d_m)$ 的全部可能极限，恰好为
$$
\left\{\left(\sum_{b\in\mathcal B}\pi_b v_s(b)\right)_{s=k}^m:
\pi_b\ge0,\quad\sum_b\pi_b=1,\quad\sum_b\pi_bv_k(b)=d\right\}.
\tag{11}
$$
2. 对每一层所有接收组共同保证的最小渐近擦除比例，在平均标准和最坏输入标准下相同。各层可由一套编码同时达到，值为
$$
\boxed{\displaystyle
D_s^*=
\begin{cases}
1-s\min\{1/m,(1-d)/k\},&1\le s<k,\\
L_s(d),&k\le s\le m .
\end{cases}}
\tag{12}
$$

低层部分沿用[上篇第 3、4 节](./02a-erasure-and-rate.md#below)。这里证明一般渐近条件下的高层必要性、全向量断言及其与同一构造的衔接。仅对 (11) 中的平均向量取凸包，不主张每个带编号接收组的指标都能任意指定。

### 5.2　全部高层共享同一个随机集合

独立均匀抽取坐标 $\ell$。以下事件都针对同一个原文 $X$ 和同一个 $\ell$。定义

$$
T=\bigcup\{K:|K|=k,\ K\text{ 对这一位规范擦除}\}.
$$

空并集为 $\varnothing$。若 $|S|\ge k$ 且 $S$ 擦除，则 $S$ 的每个 $k$ 元子组也擦除，故 $S\subseteq T$。反向需要额外论证。

**第一步。** 把“存在两个不同的 $k$ 元组分别擦除，而其并集能读出”记为事件 $F$。取 $p=2,B=1$ 用 (3)，再取并界，

$$
\Pr(F)\le P_2:=\min\left\{1,\ 2\binom{\binom mk}2\sqrt\eta\right\}.
\tag{13}
$$

在 $F$ 以外，$T$ 中每个 $k$ 元组都擦除。证明如下。任取 $K_0\subseteq T$，$|K_0|=k$。从一个擦除组 $K$ 出发。如果有 $a\in K_0\setminus K$，从定义取一个含 $a$ 的擦除组 $K'$。并集仍擦除。把 $K$ 中一个不在 $K_0$ 的成员换成 $a$，得到的 $k$ 元组包含在这个并集中，故也擦除。每步至少多命中目标组一个成员，有限步得到 $K_0$。若 $T=\varnothing$，无需这一步。

**第二步。** 对固定 $|S|=s>k$，考虑所有内部 $k$ 元组分别都擦除、$S$ 却能读出的概率 $r_S$。在 §2.4 给每个内部组权重 $1/\binom{s-1}{k-1}$，覆盖总重为 $v=s/k$。于是

$$
r_S\le P_s':=\min\left\{1,\
\left(\frac{(s/k)^2}{\log_2(s/k)}\eta\right)^{k/s}\right\}.
\tag{14}
$$

当 $k\le s\le 2k$ 时，在 $F$ 以外其实不需要 (14)。$s=k$ 由第一步已证。其余这样的 $S$ 可写成两个内部 $k$ 元组的并集，若两者都擦除，则整个 $S$ 擦除。

**为什么大组还要第二步？** 取 $m=2k+2$ 位和同样多份消息。前 $2k$ 份和最后一份分别送出各自原位。第 $2k+1$ 份送前 $2k+1$ 位的异或。对第 $2k+1$ 位，任意两个 $k$ 元组的并集仍不能解出，前 $2k+1$ 份合起来却能解出。对其余任意一位，两个都缺该位的组也不会通过合并得到该位，因为目标裸位仍未收到，异或中还缺第 $2k+1$ 位，或该位根本不在异或中。所以 $F$ 始终不发生。将一块这样的记录与许多同长、全用裸位的记录拼接，任意 $k$ 份至多比全裸位方案多缺一位，故可有 $\eta\le1/n$。这排除了把第二步完全省掉的逐点推论，未证明 (14) 的幂次最优。

### 5.3　从有限误差到完整区域

记 $b=|T|$。对固定 $S$，$S$ 擦除和 $S\subseteq T$ 两个事件只可能沿一个方向不同，差异概率至多
$\epsilon_s=P_2+\mathbf 1_{\{s>2k\}}P_s'$，约定 $P_k'=0$。于是

$$
0\le\mathbb E v_s(b)-\bar d_s\le\epsilon_s .
\tag{15}
$$

常数只与固定的 $m,k,s$ 有关。所有层所有组可同时用同一个 $T$ 近似，因为组数有限，可以再作一次有限并界。$T$ 是证明中依原文与坐标定义的集合，并不要求接收者知道它。

用 $\bar d_k\ge1-kR_n$、$v_s(b)=L_s(v_k(b))$、折线非减且凸，得到可在有限块上直接使用的界

$$
\bar d_s\ge L_s\bigl(\max\{0,1-kR_n\}\bigr)-\epsilon_s .
\tag{16}
$$

折线的相邻斜率为
$\binom mk\binom{b-1}{s-1}/(\binom ms\binom{b-1}{k-1})$
（$b=k,\ldots,m$），随 $b$ 不减。最左段从零到 $v_k(k)$，同一公式适用。可同时取零和 $1-sR_n$ 作为下界。在 $s=m$ 层，仅靠 $\max\{0,1-mR_n\}$ 已经给出所需极限。若 $m\le 2k+1$，所有中间高层的 (15) 均可直接用 $P_2$ 控制。

**(11) 的必要性。** $b$ 总属于 $\mathcal B$，沿同一条子序列取其分布的极限。由 (15) 得向量表示。又 $1-kR_n\le\bar d_k\le d_n$，所以第 $k$ 个层次在极限中为 $d$。

**(11) 的充分性。** 对 $k\le b<m$，取[上篇第 6 节](./02a-erasure-and-rate.md#attain)的重数 $m-b$。每一个原文块对应这么多个消息位置。任意 $s\ge k$ 份恰好读出与所收位置相交的块。未接触的块从没有参与这些消息，规范擦除比例正是 $v_s(b)$。$b=m$ 取全空消息，$b=0$ 取重数 $m-k+1$ 的完整恢复方案。每一顶点每份码率均为 $(1-v_k(b))/k$。按 $\pi_b$ 分块，码率和各层规范读出都按块长加权。不同块原文独立并按块分别编码，故其他块不会使某一块的未知位额外可读。实数权重可用有理权重取极限。

**(12) 的高层部分。** 各层组内最大失真至少为该层平均，自行多擦除也不能降低失真。由 (16) 得必要下界。令 $v_k(b)$ 中夹住 $d$ 的相邻两点按同一权重拼接，即能同时达到所有 $L_s(d)$。上篇的系统发送部分还同时达到全部低层下界。对有理 $d$ 可选一次有限块精确实现，对实数 $d$ 用有理逼近。每一个构造的读出比例对每个输入与每个同层的接收组都成立。这也给出最坏输入标准下的结果。

### 5.4　从平均数据反推出结构

给定候选极限 $(d_k,\ldots,d_m)$，由 (11) 得到三角系统
$\binom ms d_s=\sum_{b\ge s}\binom bs\pi_b$。
二项式反演给出唯一候选

$$
\pi_b=\binom mb\sum_{j=0}^{m-b}(-1)^j\binom{m-b}j d_{b+j}
\quad(k\le b\le m),\qquad
\pi_0=1-\sum_{b=k}^m\pi_b .
\tag{17}
$$

代回时用 $\binom mb\binom{m-b}j=\binom m{b+j}\binom{b+j}b$ 和二项式定理即可。故只需检查 $d_k=d$ 与所有这些权重非负，即可判定是否属于 (11)。这是对规范解码的各层平均值的判据。由它可以恢复 $|T|$ 的极限分布，不能一般性地恢复 $T$ 内具体有哪些编号。

**例子。** 取 $m=5,k=2$。即使每个指标都能分别实现，给出的全部规范平均值也未必可以恰好一起出现。下节将给出一对可行与不可行向量。

### 5.5　附加模型，允许错填比例趋零

式 (12) 还有一个单独的必要性推论。仍用确定编码和解码。改为要求每个非空组的**平均错填位数除以块长**至多 $\delta_n\to0$，擦除照常单列。这里允许实际程序偶尔写错，和 Ahmed–Wagner 原定义的无穷损失不同。

对每个非空组 $S$，根据原文与确定编码、解码函数生成一个长 $n$ 的错误指示向量，恰好标出错填处，不标擦除处。把全部指示向量组成辅助变量 $J$。由熵次可加和二元熵的凹性，对足够大的 $n$ 有

$$
H(J)\le(2^m-1)n h(\delta_n)=o(n).
$$

在证明中让每份消息都附带同一个 $J$，接收者把相应错误位取反。这样每组擦除数未变、再无错填，而每份消息的熵至多 $nR_n+H(J)$。本篇 (10) 至 (16) 的下界只用每份消息的熵上限。[上篇式 (2) 及第 4 节](./02a-erasure-and-rate.md#limit)给出的低层下界也只需这个上限，因每个 $k$ 元组的总相关至多 $n\eta+kH(J)=o(n)$。故所有层的最低共同擦除率仍服从 (12)。原无错方案可以直接使用。

这一步把真实程序放到一个信息更多的假想实验里求必要界。指示向量的最坏长度可能很大，没把它当作一份真的短定长消息，也不把 (11) 直接套给有错程序的输出向量。

<a id="example"></a>

## 6　三十位原文，五份各九位

取 $m=5,k=2,d=2/5$，所以每份码率为 $3/10$。式 (12) 给出

| 收到份数 | 1 | 2 | 3 | 4 | 5 |
|---|---:|---:|---:|---:|---:|
| 规范读出位数 | 6 | 18 | 24 | 28 | 30 |
| 最低擦除率 | $4/5$ | $2/5$ | $1/5$ | $1/15$ | 0 |

只需二元异或就能同时达到。给每个编号 $i$ 两位私有原文，另给每对不同编号一位有方向的原文 $x_{ij}$。共 $10+20=30$ 位。“私有”仅指所属分块，编码者知道全部。

1. 消息 $i$ 发送自己的两位以及四个 $x_{ij}$，共六位。
2. 令四个进入 $i$ 的原位 $x_{ji}$ 按 $j$ 从小到大为 $a,b,c,d'$。再发 $a\oplus b,a\oplus c,a\oplus d'$。

单份仍可将四个进入位同时取反，不能单独读出其中任何一位。收到至少两份时，对每个收到的 $i$，另一份已直接给出其中一个进入位。故四个位都可以解开。此后读出的恰是各已收编号的私有位，以及至少一端在已收编号中的有向位。其余位没有出现在收到的消息中。若有 $s\ge2$ 份，空位数为 $2(5-s)+(5-s)(4-s)$。

**同一套消息能否同时做到？** 按 $b=0,2,3,4,5$ 的次序，把表中后四层代入 (17)，权重为 $(0,0,2/3,1/3,0)$。若把其中 $1/15$ 改成 $1/10$，其他三个高层指标不变，则权重变成

$$
(-1/2,1,0,1/2,0).
$$

负概率说明这四个**规范平均值**不能来自同一套渐近编码。单看 $1/10$ 又确实能做到，取权重 $(1/6,0,1/3,1/2,0)$，此时第二层仍为 $2/5$，第三层变为 $7/30$。如果只把第四层的要求放宽到“擦除不超过 $1/10$”，原表已经满足。规范观测值和允许上限必须区分。

<a id="verify"></a>

## 7　独立复算

每段代码都可单独使用 Python 3.10+ 标准库运行。程序检查有限实例，任意维数的结论依赖前面的证明。

### 7.1　直接从原像算差额和新排除位置

第一行枚举四个世界上的全部集合分划，三份摘要有序选取且允许重复。另两行枚举二值摘要，把第一个世界的输出固定为 0 以去掉标签翻转，对八个二元串或九个三元串上的摘要分别两两搭配。三元例采用第 1 节的非均匀分布。

设原文整数权重之和为 $W$，$N=nW,M=Nr$。对每个摘要的每个非空原像，令 $v$ 为原像权重，$u$ 为其各坐标投影的直积权重，所有 $(u/v)^v$ 的乘积为 $G$。故 $\log_2 G=N\sum_jg_j$。把 (2) 在 $t=1/4$ 两侧乘以 $4N$，把 (3) 整理为 $M^p\log_2p\le p B^p N^{p-1}\log_2G$，再分别取二为底的幂，即能用有理数比较。程序在每个场景内只对重复的不等式参数省去相同的幂运算，仍逐个核查原像。

~~~python
from collections import defaultdict
from fractions import Fraction as Q
from itertools import product
from math import prod

# h(a/b) = log2(hpow(a,b))/b
def hpow(a, b):
    return Q(b**b, a**a * (b-a)**(b-a))

def summary(X, w, f):
    cells = defaultdict(list)
    for i, y in enumerate(f):
        cells[y].append(i)
    G = Q(1)
    masks = [None]*len(X)
    for ids in cells.values():
        L = tuple(frozenset(c) for c in zip(*(X[i] for i in ids)))
        v = sum(w[i] for i in ids)
        u = sum(t for x, t in zip(X, w)
                if all(a in s for a, s in zip(x, L)))
        G *= Q(u, v)**v
        for i in ids:
            masks[i] = L
    return G, masks

def run(q, n, p, funcs, weights, lam):
    X = list(product(range(q), repeat=n))
    w = [weights(x) for x in X]
    assert max(Q(w[i], w[j]) for i, x in enumerate(X)
               for j, y in enumerate(X)
               if sum(a != b for a, b in zip(x, y)) == 1) == lam
    data = [(f, *summary(X, w, f)) for f in funcs]
    N, C = n*sum(w), (q-1)*lam
    count = nonzero = tight_boxes = 0
    seen = set()
    for F in product(data, repeat=p):
        joint = list(zip(*(f for f, _, _ in F)))
        D = summary(X, w, joint)[1]
        M = 0
        for i, L in enumerate(D):
            for k, s in enumerate(L):
                I = frozenset.intersection(*(z[i][k] for _, _, z in F))
                assert s <= I
                M += w[i]*(s != I)
        G = prod(v for _, v, _ in F)
        count += 1
        nonzero += M > 0
        tight_boxes += G == 1
        if G == 1:
            assert not M
        if (G, M) in seen:
            continue
        seen.add((G, M))
        # The perturbation inequality at t=1/4, then its optimized corollary.
        assert hpow(1, 4)**(p*M) <= G**4*hpow(M, 4*N)**(p-1)*C**(p*M)
        assert p**(M**p) <= G**(p*C**p*N**(p-1))
    print(q, n, p, count, nonzero, tight_boxes, len(seen))

def partitions(a):
    if len(a) == 4:
        yield a
    else:
        for b in range(max(a)+2):
            yield from partitions(a+(b,))

run(2, 2, 3, partitions((0,)), lambda x: 1, 1)
run(2, 3, 2, ((0,)+a for a in product(range(2), repeat=7)),
    lambda x: 1, 1)
run(3, 2, 2, ((0,)+a for a in product(range(2), repeat=8)),
    lambda x: 1+int(x[0] == x[1]), 2)
~~~

~~~text
2 2 3 3375 1392 512 38
2 3 2 16384 13338 16 134
3 2 2 65536 60030 49 1489
~~~

各列为字母数、原文长度、摘要份数、检查总数、严格缩小过支持的组数、全部差额恰为零的组数、不同 $(G,M)$ 对数。三个场景里，差额全为零时均未发现严格缩小。每一组的两条不等式都通过。

### 7.2　不借用读出公式核验五份摘要

把每一位表示成二元线性式，按消息实际发送的九行消元。一个单位向量属于行空间，当且仅当对应原位可唯一确定。必要性由行空间正交补就是核得到。程序另按原位归属逐位比较，输出收到份数、接收组数、秩、读出位数和擦除比例。

~~~python
from itertools import combinations
from fractions import Fraction as Q
from math import comb

V = range(5)
def pair(i, j):
    assert i != j
    return 1 << (10+4*i+j-(j > i))

def rows(i):
    rest = [j for j in V if j != i]
    incoming = [pair(j, i) for j in rest]
    return ([1 << (2*i), 1 << (2*i+1)]
            + [pair(i, j) for j in rest]
            + [incoming[0] ^ z for z in incoming[1:]])

def reduce_by(v, basis):
    while v and (p := v.bit_length()-1) in basis:
        v ^= basis[p]
    return v

all_bits = {1 << k for k in range(30)}
assert {pair(i, j) for i in V for j in V if i != j} == {1 << k for k in range(10,30)}
for s in range(1, 6):
    checks = set()
    for S in combinations(V, s):
        B = {}
        for i in S:
            for v in rows(i):
                z = reduce_by(v, B)
                if z:
                    B[z.bit_length()-1] = z
        known = {v for v in all_bits if not reduce_by(v, B)}
        expected = {1 << (2*i+j) for i in S for j in (0, 1)}
        expected |= {pair(i,j) for i in S for j in V if i != j}
        if s >= 2:
            expected |= {pair(j,i) for i in S for j in V if i != j}
        assert known == expected
        checks.add((len(B), len(known)))
    assert len(checks) == 1
    rank, L = checks.pop()
    d = Q(30-L, 30)
    assert d == (Q(4,5) if s == 1 else
                 Q(comb(4,s)+2*comb(3,s), 3*comb(5,s)))
    print(s, comb(5,s), rank, L, d)
~~~

~~~text
1 5 9 6 4/5
2 10 18 18 2/5
3 10 24 24 1/5
4 5 28 28 1/15
5 1 30 30 0
~~~

### 7.3　反演和闭合条件

除两条向量外，还对 $2\le k\le m\le13$ 的每个顶点做正算、逆算。对 $(m,k)=(4,2),(5,2),(5,3)$ 枚举所有 $k$ 元组族，核对“任意两条成员并集内的全部 $k$ 元组仍属于该族”等价于“恰为总并集中的所有 $k$ 元组”。空族也包含在内。

~~~python
from fractions import Fraction as Q
from math import comb
from itertools import combinations

def recover(m, k, d):
    w = {b: comb(m, b)*sum((-1)**j*comb(m-b,j)*d[b+j]
                            for j in range(m-b+1))
         for b in range(k, m+1)}
    w[0] = 1-sum(w.values())
    return w

def forward(m, k, w):
    return {s: sum(u*Q(comb(b,s), comb(m,s)) for b, u in w.items())
            for s in range(k, m+1)}

good = {2: Q(2,5), 3: Q(1,5), 4: Q(1,15), 5: Q(0)}
bad = dict(good)
bad[4] = Q(1,10)
other = forward(5,2,{0: Q(1,6), 3: Q(1,3), 4: Q(1,2)})
assert other[2] == good[2] and other[4] == bad[4] and other[3] == Q(7,30)
for d in (good, bad):
    w = recover(5,2,d)
    assert forward(5,2,w) == d
    print('weights', *(w[b] for b in sorted(w)))
assert recover(5,2,bad)[0] == -Q(1,2)
# Invert every vertex. Audit compatibility of each row of pair-erasure events.
vertices = families = closed = 0
for m in range(2, 14):
    for k in range(2,m+1):
        for b in [0]+list(range(k,m+1)):
            w = recover(m, k, forward(m,k,{b: Q(1)}))
            assert w[b] == sum(w.values()) == 1 and min(w.values()) >= 0
            vertices += 1
for m,k in [(4,2), (5,2), (5,3)]:
    K = [frozenset(z) for z in combinations(range(m),k)]
    for bits in range(1 << len(K)):
        F = {a for i,a in enumerate(K) if bits >> i & 1}
        T = frozenset().union(*F)
        ok = all(c in F for a,b in combinations(F,2) for c in K if c <= a|b)
        assert ok == (F == {c for c in K if c <= T})
        families += 1
        closed += ok
print('vertices, families, closed', vertices, families, closed)
~~~

~~~text
weights 0 0 2/3 1/3 0
weights -1/2 1 0 1/2 0
vertices, families, closed 442 2112 56
~~~

<a id="references"></a>

## 8　已有工作和适用边界

- [Ahmed 与 Wagner 的预印本第 13 至 15 页](https://arxiv.org/pdf/1002.2971#page=13)给出多描述擦除模型、单份优化及相关命题。定理 4 后的猜想针对其参数下的单份最优性。[上篇的逐项核对](./02a-erasure-and-rate.md#scope)与本篇高层渐近问题是两个不同的论证。本篇定理 3 处理的是固定消息数和联合恢复任务下的全部高层极限。来源排查沿用[上篇第 8 节](./02a-erasure-and-rate.md#limits)，其中保留了当时尚未完成的步骤。
- 加权覆盖函数本身是标准对象。可对照 Chakrabarty 与 Huang 的 [Recognizing Coverage Functions](https://hub.hku.hk/bitstream/10722/217771/1/content.pdf#page=1)。把分块重复放到各个节点也有独立的存储编码背景，见 El Rouayheb 与 Ramchandran 的 [Fractional Repetition Codes for Repair in Distributed Storage Systems](https://arxiv.org/pdf/1010.2551#page=1)。前者讨论函数识别，后者包含节点修复目标。定理 2 关心的是未预设为原位复制的任意近乎高效的单份消息，为什么其联合读出比例在极限中也服从 (8)。
- 式 (1) 的散度分解、熵链式法则、条件 Shearer 不等式、二项式反演和线性规划对偶均用通常结论。本文给出选择性扰动、逐项合格行动、分数覆盖和高层区域的具体推导。不由文献检索的结果推断优先权或公开问题状态。

**还没有得到的结论。** 允许 $m$、字母表或相邻概率比随块长增大时，必须重新检查各项误差。给不同且重叠的接收组分别规定码率与目标时，(15) 的必要表示本身没有给出通用编解码器。用交集计算合格行动，也需真正取得各份合格报告并支付处理费用。上述证明没有给出任意张量分解、任意联合收益或长程序的最低运行代价。
