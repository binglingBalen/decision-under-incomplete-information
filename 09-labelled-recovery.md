# 第 9 篇　知道每一组消息能恢复多少，还缺什么信息？

**带编号的擦除表、共同实现与单独使用的最低保证**

研究稿 v0.1 · 2026-12-27 · [研究目录](./README.md) · [擦除与位率](./02a-erasure-and-rate.md) · [联合观察](./02b-joint-observations.md) · [观察与价格](./11-observation-and-prices.md)

把一份独立公平比特记录写到四个地方。取回任意两份，都要能确定至少 $1-d$ 的原文。每份最多写原文长度的 $(1-d)/2$。再要求取回三份时，只有缺第一份会留下比例 $d$ 的空白，缺其他任意一份都能还原全部。

**允许的最大 $d$ 是多少？** 把所有缺失量分配给可能受损的位置，会得到 $d\le 1/4$。真正的上限是 $1/5$。在 $1/4$ 处，第一份必须传递相当于原文 $3/8$ 的信息，却最多只能受 $1/4$ 的原位翻转影响。这个矛盾在各组取平均后容易被掩盖。

本文给出任意份数下的有限精确判据。通过时，能构造一套供全部接收组共用的编码。再问相反的问题，给定这些联合能力，每个小组**至少**能单独读出多少？答案也能算出，且一套编码能让所有小组同时落在各自的下限。最后加一项未来任务。即使所有组的读出率、熵和单位置翻转影响分布都给齐，外部再给一位信息，所需追加费用仍可能不同。

[模型](#model) · [完整判据](#criterion) · [构造与核证](#construct) · [四份消息](#four) · [强制读出](#forced) · [渐近边界](#limit) · [最少表示](#representation) · [外部伙伴](#partner) · [复算](#verify) · [来源](#scope)

<a id="model"></a>

## 1　先固定看得见的是什么

原文 $X$ 在 $`\{0,1\}^n`$ 上均匀， $n\gt 0$。写出 $m$ 份确定性消息 $U_i=E_i(X)$，编号集 $M=[m]$， $m\ge k\ge2$。每份的价格是定长码本上限

$$
\log_2|\operatorname{range}(U_i)|\le nR,\qquad
0\le d\le1,\qquad kR=1-d.
$$

接收组 $S$ 只看 $U_S=(U_i)_{i\in S}$。对每个有正概率的消息值，把给出同一值的原文集合称为这个值的原像。**规范读出**报告原像上取值固定的全部位置，其余擦除，绝不错填。令 $e_S$ 为擦除位数， $\rho(S)=1-\mathbb E e_S/n$ 为真实读出比例。允许任意译码器少报已知位置时，本文一律改看该编码能达到的规范值。

指定任意 $k$ 份满足 $\mathbb E e_K/n\le d$。称 $|S|\ge k$ 为高层， $|S|\lt k$ 为低层。按**失去的编号** $D=M\setminus S$ 给一张表

$$
h(D)=\mathbb E e_{M\setminus D}/n,\qquad |D|\le t=m-k .
$$

例如 $h(\varnothing)$ 记录全部收到时的擦除比例。下文的 $12$ 表示 $`\{1,2\}`$，具体指收到还是失去按所在公式的自变量区分。

第 2 至 5 节先取有理参数和表，问是否存在**某个**有限块长。允许延长原文并共同编码，消息的编号始终固定。第 6 节区分两种极限。第 7、8 节回到有限精确模型。

<a id="criterion"></a>

## 2　哪些表能由同一套消息实现？

把 $q_A$ 解释为一项原位变化恰好传到编号集合 $A$ 的概率。允许 $A$ 为空。定义

$$
F_q(J)=\sum_{A\cap J\ne\varnothing}q_A .
$$

**定理 1（有限精确区域）。** 下列条件等价。

**条件 1。** 存在满足第 1 节要求并实现整张表的确定性编码。

**条件 2。** 对每个 $|D|=t$ 都有 $h(D)=d$。存在有理概率向量 $(q_A:A\subseteq M)$，使

$$
h(D)=\sum_{A\subseteq D}q_A\quad (|D|\le t),\qquad
F_q(J)\ge |J|R\quad (|J|\le k).
\tag{1}
$$

**条件 3。** 同样的顶层等式成立。按包含关系作反演

$$
p_A=\sum_{B\subseteq A}(-1)^{|A|-|B|}h(B)\quad (|A|\le t),\qquad
Q=1-\sum_{|A|\le t}p_A .
\tag{2}
$$

所有 $p_A$ 及 $Q$ 非负。令 $`q^*`$ 在小支撑上取 $p_A$，把全部余量 $Q$ 放在 $M$，其他为零。令 $`F^*=F_{q^*}`$。最后一项检查为

~~~math
F^*(\varnothing)=0,\qquad
F^*(J)=1-\sum_{\substack{A\subseteq M\setminus J\\ |A|\le t}}p_A
\ \ge |J|R\quad (1\le |J|\le k).
\tag{3}
~~~

还有一个构造保证。对条件 2 中**任一**合格 $q$，都能构造二元扩域线性码，实际翻转分布就是 $q$。每个原文的高层擦除比例都等于指定值。

### 2.1　原像为何必须是一整个子立方体

固定 $|K|=k$。每个原像里只有擦除的坐标可以变动，因此

$$
n(1-d)\le n-\mathbb E e_K\le I(X;U_K)
=H(U_K)\le\sum_{i\in K}H(U_i)\le knR=n(1-d).
$$

每处都取等。各消息在组内独立，均匀用满各自的码本。任意 $|J|\le k$ 都能扩到一个 $K$，故

$$
H(U_J)=n|J|R.
\tag{4}
$$

还得到 $H(X\mid U_K)=\mathbb E e_K$。一个有 $e$ 处擦除的原像至多容纳 $2^e$ 个原文。平均熵取等迫使每个非空原像都容纳全部 $2^e$ 种补齐方式。各原像等大，恰有 $nd$ 个自由位。这一步可参照[第二篇补论第 5 节](./02a-erasure-and-rate.md#above)。

记 $x^{(\ell)}$ 为只翻转原文第 $\ell$ 位，定义

~~~math
A(x,\ell)=\{i:E_i(x)\ne E_i(x^{(\ell)})\}.
~~~

若 $S$ 未命中 $A(x,\ell)$，两种原文给出相同消息，原位无法确定。若命中且 $|S|\ge k$，选一个包含命中编号的内部 $k$ 元组。翻转改变了这一组的消息，其完整子立方体原像就不允许该位自由变化。因此该位可读出。

在均匀原文与独立均匀原位上取 $q_A=\Pr(A(X,\ell)=A)$，便得到 (1) 的第一式。这个论证也说明高层原像是若干相容子立方体的交，仍是子立方体。

### 2.2　小组仍须有足够的输入影响

对任意确定性摘要 $Y=f(X)$，记 $X_{\lt \ell}$ 为前面各位， $X_{-\ell}$ 为除此位之外的全部原文。以 2 为熵的底数，

~~~math
\begin{aligned}
H(Y)
&=\sum_{\ell=1}^n I(X_\ell;Y\mid X_{<\ell})\\ &\le\sum_{\ell=1}^n I(X_\ell;Y\mid X_{-\ell})\\ &=\sum_{\ell=1}^n\Pr\{f(X)\ne f(X^{(\ell)})\}.
\end{aligned}
\tag{5}
~~~

第一行用确定性和链式法则。先验各位独立，多给其他原位不会改变当前位的先验熵，却可能降低看完消息后的条件熵。最后一行用公平二元性。固定其他位，两种输入要么给出同一消息，要么能被完全分开。

代入 $Y=U_J$ 及 (4)，得到 $n|J|R\le nF_q(J)$。小组可能只看到了几位的异或，翻转某位能改变消息，直接读出该位却仍然困难。这里用到的是影响量上界。

### 2.3　不用猜不可见的高阶权重

(1) 的第一式在 $|D|\le t$ 上是三角系统。展开 (2) 后，每个真子集的系数按二项式正负相消，故 $q_A=p_A$ 对所有 $|A|\le t$ 成立。

更大支撑从未被任何表中 $D$ 包含。把未定的总量 $Q$ 全部放到 $M$，同时最大化每一个非空组的覆盖率。若 (3) 仍然失败，任何分配都无法挽救。若全部通过，$`q^*`$ 本身就是一份合格分配。下面证明如何将它或任何其他合格分配变成实际消息。

<a id="construct"></a>

## 3　共同构造与失败证书

### 3.1　从一组匹配到一套共同编码

取正整数 $N$，使 $Nq_A$ 及 $r=NR$ 均为整数。先把原文写成 $N$ 个扩域符号。每类 $A$ 分配 $Nq_A$ 列。每份消息有 $r$ 个输出行，第 $i$ 份只允许使用 $i\in A$ 的输入列。每个允许的矩阵位置用一个独立变量。

固定 $K$ 有 $k$ 份，它碰到的列数为 $NF_q(K)=N(1-d)=kr$，正好等于行数。在行与可用列的二分图上，任取若干行，设它们来自的编号为 $J$。这些行的总数至多为 $r|J|$，邻居并集大小恰为 $NF_q(J)\ge r|J|$。由 Hall 婚配定理有完美匹配。

记相应方阵为 $G_K$。其行列式中，匹配贡献的单项式只出现一次，即使特征为二也不会消失。多项式

$$
P=\prod_{|K|=k}\det G_K\ \cdot\prod_{\text{允许位置 }e}x_e
\tag{6}
$$

非零。最后一项保证所有设计依赖都实际存在。每个变量的次数至多为 $\binom{m-1}{k-1}+1$。取二元扩域 $\mathbb F_{2^w}$，使 $2^w$ 严格大于该上界。逐个变量使用非零一元多项式的根数界，便能得到 $P\ne0$ 的共同赋值。

实际可以只维护每个方阵的一份可逆完成矩阵。

1. 用各自匹配的置换矩阵初始化各方阵。此时同一个未固定位置在不同方阵中可以暂有不同的值。
2. 选下一个系数，固定每份完成矩阵的其余位置。各相关行列式关于该变量至多一次，在其当前值不为零，故各自至多排除一个域元素。
3. 再排除零，选共同可用值并写入所有相关矩阵。每个方阵仍有可逆完成。有限步后，全部系数共同固定。

当 $R\gt 0$，任一涉及某符号的消息至少有一行系数非零，翻转其二元表示中的任一位都会改变该消息。任意 $k$ 份解出恰好所接触的列。更大组对每一条接触边都可以选择含该边的内部 $k$ 元组。未接触列不参与收到的消息，保持完全自由。取固定的二元基，原文长度为 $n=Nw$ 位，规范恢复表和翻转分布同时实现。若 $R=0$，所有 $k$ 组的覆盖为零，只能有 $q_\varnothing=1$，常值消息即可。定理 1 得证。

### 3.2　怎样核对一张大表

给定一个 $k$ 元组 $K$，从源点连到各 $i\in K$，容量 $R$。从 $i$ 连到含 $i$ 的每个正质量支撑 $A$，容量取 2。从各支撑连到汇点，容量为 $`q_A^*`$。平凡割至多为 $kR\le1$。任何最小割都不会切断容量 2 的边。若源侧编号为 $J$，对固定 $J$ 的最低割值就是

$$
(|K|-|J|)R+F^*(J).
$$

因此每个 $K$ 做一次最大流就能检查 (3)。流量未满时，割给出一个具体缺口。流量已满时，残量图中不能到达汇点的节点构成最大源侧最小割，直接读出其中最大的取等编号集合。把 $K$ 换成任意小组也能做后一项计算。

输入是显式的编号和表。按子集反演、再逐个 $K$ 检查的费用相对于显式输入为多项式。构造矩阵的费用还随**实际共同分母** $N$、域运算和要保住的子式数增长。选择块长和实施编码是两项不同的计算。

| 核验对象 | 可以交付的证据 |
|---|---|
| 已证不可能 | 顶层等式失败的位置、反演出的负质量、总质量超限或具体容量缺口 |
| 已证存在 | 有理 $q$ 和各 $K$ 的满流，或全部容量不等式 |
| 实际实现 | $N,w$、域与基、列分配、共同矩阵，以及所有相关子式的满秩证书 |

### 3.3　固定短块会改变结论

取等使每份消息的码本大小 $2^{nR}$ 整除 $2^n$，故 $nR$ 必为整数。这还不够。例如 $k=2,d=0$，令 $n=2a$， $B=2^a$。每份消息的零均值实函数形成 $B-1$ 维空间。不同消息两两独立，相应空间两两正交，都在原文的 $B^2-1$ 维零均值空间中。所以 $m\le B+1$。反向用两个独立 $\mathbb F_B$ 符号、不同斜率的线性组合以及竖直方向就能达到 $B+1$ 份。最短正块长为 $`2\max\{1,\lceil\log_2(m-1)\rceil\}`$。定理 1 没有承诺按任意指定块长实现。

<a id="four"></a>

## 4　为什么四份消息的上限恰为五分之一？

取 $m=4,k=2,R=(1-d)/2$。给定

$$
h(\varnothing)=0,\quad h(1)=d,\quad h(2)=h(3)=h(4)=0,\qquad h(ij)=d\quad(i\ne j).
$$

由反演，非零的小支撑只可能为

$$
p_1=p_{23}=p_{24}=p_{34}=d,\qquad Q=1-4d.
$$

只检查质量非负，得到 $d\le1/4$。对第一份检查容量，却有

$$
1-3d=F^*(1)\ge R=(1-d)/2,\qquad d\le1/5.
$$

在 $d=1/4$ 处，第一份短缺 $3/8-1/4=1/8$。其他三份的最大覆盖均为 $1-2d$，限制较弱。

五位原文 $(a,b,c,e,z)$ 有以下端点构造。

$$
U_1=(a,z),\quad U_2=(b,c),\quad U_3=(b\oplus z,e),\quad U_4=(c\oplus z,e\oplus z).
\tag{7}
$$

| 收到的编号 | 仍不能确定的原位 |
|---|---|
| 12 | $e$ |
| 13 | $c$ |
| 14 | $b$ |
| 23、24、34 | $a$ |
| 123、124、134 | 无 |
| 234 | $a$ |
| 1234 | 无 |

例如 34 先由 $e,e\oplus z$ 还原 $z$。五个原位按顺序的支撑是 $1,23,24,34,134$，各重 $1/5$。最后一个支撑没有用满全集。这也说明 $`q^*`$ 可以用于可行性判断，却不能用来推断某个现成编码的实际接触位置。

$d=0$ 时可用四位 $(a,b,c,e)$，发送 $(a,b),(c,e),(a\oplus c,b\oplus e),(a\oplus e,b\oplus c\oplus e)$。两个端点按原文长度拼接，得到 $[0,1/5]$ 内的全部有理数。相应的恢复表也按相同比例拼接。

<a id="forced"></a>

## 5　哪些原位读出能力是被联合要求强制留下的？

对于 $|J|\lt k$，定义

~~~math
\mathcal L(J)=\{L\subseteq J:F^*(L)=|L|R\}.
~~~

这里允许 $L=\varnothing$。称其中的集合为取等集。

**定理 2（小组的最低真实读出率）。** 设有限精确表可实现。遍历实现这张表的全部编码、允许任选有限块长，则

$$
\boxed{\min_E\rho_E(J)=R\max_{L\in\mathcal L(J)}|L|.}
\tag{8}
$$

存在一套编码对所有小组同时达到这些下限。这是固定联合要求后不可避免的单独能力。若问如何让每个小组尽可能强，优化方向就改变了。

### 5.1　为何每个编码都必须达到下限

若 $L\in\mathcal L(J)$，则每个实现都满足

$$
|L|R\le F_q(L)\le F^*(L)=|L|R.
$$

因此 (5) 对 $Y=U_L$ 取等。两边之差是

$$
\sum_{\ell=1}^n I(X_\ell;X_{>\ell}\mid U_L,X_{<\ell})=0 .
$$

每一项都非负，故第一位在给定 $U_L$ 后独立于后面所有位。再用第二项，此时已可去掉第一位的条件，得到第二位独立于剩余各位。逐步剥离，得到每个非空原像上的后验都是乘积分布。

原文均匀、编码确定，故这个后验在原像上均匀。其支撑是各位支撑的笛卡尔积，每位要么固定，要么能自由取两个值。因此 $L$ 的读出率就是 $H(U_L)/n=|L|R$，收到更多消息也能读出这些位置。对 $L$ 取最大即得下界。

### 5.2　如何让所有其他列都无法单独读出

选用 $`q^*`$。覆盖函数满足次模不等式

~~~math
F^*(B)+F^*(C)\ge F^*(B\cup C)+F^*(B\cap C).
~~~

逐个检查每个支撑是否被命中即可证明。对于 $J$ 内两个取等集，左边等于 $R(|B|+|C|)$，右边由容量条件也至少为这个数。因此并与交均取等。令 $L_J$ 为所有取等集的并，它是唯一最大的取等集。

沿用第 3 节的行列图。若输入列 $x$ 未被 $L_J$ 接触，从组 $J$ 的矩阵中删去 $x$ 后，仍有覆盖全部行的匹配。否则有一批行失去 Hall 条件。删列前它们必恰有与行数相同的邻居，而且邻居中有 $x$。设其编号为 $I$、行数为 $a$。于是

$$
a\le r|I|\le NF^*(I)=a.
$$

所以 $I$ 也取等且接触 $x$，与 $I\subseteq L_J$ 矛盾。

为上述每一对 $(J,x)$ 选一个删列后满行匹配，把相应方形子式乘入 (6)。每个因子都是非零多项式。固定一个来自第 $i$ 份的系数，新增子式中只有包含 $i$ 的小组可能用到它，每组最多新增 $N$ 个子式。因此只要

$$
2^w>1+\binom{m-1}{k-1}+N\sum_{j=1}^{k-1}\binom{m-1}{j-1},
$$

第 3 节逐系数维护可逆完成矩阵的方法仍适用。

现在对每个收到的 $U_J$，任意指定 $x$ 的值，剩余列仍能解出一份满足这组消息的输入。故 $x$ 的每个二元位都无法固定。另一方面 $L_J$ 恰有 $r|L_J|$ 个接触列。前一小节的下界与未接触列全部自由的上界吻合。若 $R=0$，结论由常值消息直接成立。证毕。

### 5.3　同表的两份实际编码

在第 4 节 $d=1/5$ 的表中，只有第一份单独取等。把五个输入改成 $\mathbb F_4$ 符号，取 $\omega^2=\omega+1$。写出

$$
(a,z),\qquad (b+z,c+z),\qquad
(b+\omega z,e+z),\qquad (c+\omega z,e+\omega z).
\tag{9}
$$

第 2、3 份相减对应的第一分量可解 $z$。第 2、4 份利用 $c$，第 3、4 份利用 $e$，同样能解 $z$。收到第一份和任一其他份时 $z$ 已知。两份编码的高层恢复比例逐组相同。

| 编码 | 第 1 份 | 第 2 份 | 第 3 份 | 第 4 份 |
|---|---:|---:|---:|---:|
| (7) 的真实读出率 | $2/5$ | $2/5$ | $1/5$ | 0 |
| (9) 的真实读出率 | $2/5$ | 0 | 0 | 0 |

在 (9) 的后三份中单拿一份时， $z$ 可任取，而且每个混入 $z$ 的符号也随之遍历整个域。即使只要读出其中一位也做不到。

**若所有单份都没有保证，联合后呢？** 取 $m=6,k=3,d=1/10,R=3/10$。以 20 为分母，将编号分为 $`B=\{1,2\}`$ 和 $`C=\{3,4,5,6\}`$。每个跨两组的二元支撑重 1， $C$ 内每个三元支撑重 2，全集重 4。其余为零。这已经是 $`q^*`$。任意三个编号构成的丢失集包含的总质量都为 2。以下覆盖量均报分子。单份覆盖量在 $B,C$ 内分别为 8、12，均超过所需的 6。双份覆盖量按两份都在 $B$、跨组、都在 $C$ 的顺序为 12、15、16。于是非空小组中只有 $`\{1,2\}`$ 取等。以此分布生成的高层表为约束，定理 2 给出一套编码，六个单份都读不出任何原位，只有第 1、2 份这一对可以读出 $12/20$，其他各对均为零。这一对的读出比例对所有实现都相同，因为 (4) 还给出同样大小的上界。

### 5.4　只在极限指定表，强制读出可能消失

设 $d\lt 1$，固定一张可实现的有限精确表。另取 $q^\circ_\varnothing=d,q^\circ_M=1-d$，其余为零。保持 $R,d$ 不变，将 $`q^*`$ 与 $q^\circ$ 按 $1-\lambda,\lambda$ 混合， $0\lt \lambda\lt 1$ 为有理数。每个非空小组 $J$ 在第二种分布下都严格超过 $|J|R$，故混合后也严格超过。对这些非空小组，新表的最大补全覆盖量至少为混合分布对应的覆盖量。

应用定理 2，能让混合表的全部小组真实读出率同时为零。令 $\lambda\downarrow0$，必要时按块重复增大长度。每一块仍精确取等，高层表逐项趋近目标，所有小组却始终读不出一个原位。若原目标有正的强制读出率，这就是不连续点。第 4 节的第一份正好给出一个例子。

<a id="limit"></a>

## 6　精确取等的闭包与渐近无额外码率

### 6.1　逐块精确取等

固定 $m,k$。让每一块都精确取等，再让 $(R,d,h)$ 取极限，得到的区域恰为定理 1 的实数版。必要性由有限个闭线性条件给出。充分性由有理多面体的有理点逼近及有限构造给出。若还要求每块使用同一有理 $d$，就在该有理截面内逼近。

### 6.2　允许每一块有少量松弛

仍要求零错填。给第 $n$ 块的位率上限 $R_n$ 和任意 $k$ 份的擦除上限 $d_n$，允许

$$
\eta_n=kR_n-1+d_n\longrightarrow0 .
$$

考虑各参数与表收敛的序列。每个 $k$ 元组的擦除都夹在 $1-kR_n$ 与 $d_n$ 之间。附加一位总奇偶校验，就可能让几乎所有翻转都影响额外消息而新增位率趋零，见[补论第 8 节](./02a-erasure-and-rate.md#limits)。不能直接取实际翻转分布的极限当作高层读出率。

在同一原文和独立均匀位置 $I$ 上，令 $E_K$ 表示 $K$ 在这一位擦除，令

~~~math
T=\bigcup\{K:|K|=k,\ E_K\text{ 发生}\}.
~~~

空并为 $\varnothing$。按[续论第 5.2、5.3 节](./02b-joint-observations.md#curve)，固定 $m,k$ 时，每个 $|S|\ge k$ 的规范擦除事件与 $`\{S\subseteq T\}`$ 的差异概率同时趋零。因此 $M\setminus T$ 的极限分布正是由表反演的 $`q^*`$。理由是 $T$ 只能为空或至少有 $k$ 个元素，所有看不见的质量恰落在 $M$。这一步已给出 (2) 的非负性。下面专门研究 (3)。

### 6.3　位置表的熵足够小时，判据仍然完整

**命题 3。** 令 $\Lambda$ 汇集所有 $k$ 元组的规范擦除位置表。若 $H(\Lambda)=o(n)$，则极限表也满足 (3)。这一子类的区域恰为定理 1 的实数版，线性编码就足以达到全部极限。

**证明。** 令 $C_J$ 为全部包含 $J$ 的 $k$ 元组共同读出的位置交集，给定 $\Lambda$ 后已知。对每个 $K$，

$$
0\le g_K=\mathbb E e_K-H(X\mid U_K)\le n\eta_n .
$$

补给 $\Lambda$ 后，以位序展开条件熵， $K$ 擦除位置的平均熵亏损之和至多 $g_K+H(\Lambda)$，因为其余位置已确定。对固定的位置表，把 $C_J$ 之外每个位置指给一个擦除它的 $K\supseteq J$。给定位置表、前缀和 $U_J$ 时该位的条件熵，至少是再给 $U_K$ 后的条件熵。对位置表平均并按指派求和，得到

$$
H(X\mid U_J,\Lambda)
\ge n-\mathbb E|C_J|-\sum_{K\supseteq J,\ |K|=k}(g_K+H(\Lambda)).
$$

由任一包含 $J$ 的 $K$ 的总熵下界， $H(U_J)\ge n|J|R_n-n\eta_n$。上式又给 $H(U_J)\le\mathbb E|C_J|+o(n)$。在联合擦除事件的极限中， $I\notin C_J$ 等价于 $J\subseteq T$，因为非空的 $T$ 总能把内部的 $J$ 扩成 $k$ 元组。这里只须考虑非空 $J$。因此 $`\mathbb E|C_J|/n\to F^*(J)`$。反向沿用第 3 节，线性码的擦除位置由行空间决定， $H(\Lambda)=0$。证毕。

### 6.4　不限制位置表时的一组可检验外界

**命题 4。** 对任意非空小组 $J$，令 $\mathcal K_J$ 为包含它的全部 $k$ 元组。对任意固定实系数 $\lambda_K$，极限表满足

~~~math
|J|R\le
\sum_A q_A^*
\left|1-\sum_{\substack{K\in\mathcal K_J\\K\cap A=\varnothing}}\lambda_K\right|.
\tag{10}
~~~

**证明。** 用 $Z=(-1)^{X_I}$ 表示随机原位， $W_S=(I,X_{\lt I},U_S)$， $b_S=\mathbb E[Z\mid W_S]$。二元熵 $h_2$ 满足

$$
\frac{b^2}{2\ln 2}\le1-h_2((1+b)/2)\le |b|,\qquad |b|\le1 .
$$

左边可由二阶导数下界积分得到，右边来自熵曲线的两条弦。由确定编码和链式法则， $H(U_J)/n\le\mathbb E|b_J|$。又因 $E_K$ 可由 $W_K$ 确定，在未擦除位置条件熵为零，

$$
\mathbb E[{\bf1}_{E_K}(1-h_2((1+b_K)/2))]=g_K/n\le\eta_n .
$$

条件期望的塔式法则和柯西不等式给出

~~~math
\mathbb E\left|\mathbb E[Z{\bf1}_{E_K}\mid W_J]\right|
\le\mathbb E[{\bf1}_{E_K}|b_K|]\le\sqrt{2\ln 2\,\eta_n}.
~~~

在 $Z$ 上乘入 $`1=(1-\sum_K\lambda_K{\bf1}_{E_K})+\sum_K\lambda_K{\bf1}_{E_K}`$，条件于 $W_J$ 后取绝对值和期望。于是

~~~math
|J|R_n-\eta_n
\le\mathbb E\left|1-\sum_K\lambda_K{\bf1}_{E_K}\right|
+\sqrt{2\ln 2\,\eta_n}\sum_K|\lambda_K|.
~~~

用第 6.2 节的联合事件逼近，取极限得到 (10)。证毕。

如果对每个正质量、与 $J$ 不相交的支撑 $A$ 都能使内层系数和为 1，则 (10) 正好给 (3)。这是有限线性方程组。对第 4 节的第一份，只须取 $\lambda_{12}=\lambda_{13}=\lambda_{14}=1$，每个相关正质量支撑恰漏掉这三组之一。因此即使允许渐近无额外码率，这个特例的上限仍是 $1/5$。

**哪一步仍不清楚？** 一般非线性、位置表熵可为线性量级时，(10) 未必能给出 (3)。例如 $m=4,k=2,d=213/1000$，取 $p_1=203/1000$， $p_2=p_3=p_4=10/1000$， $p_{23}=p_{24}=p_{34}=193/1000$，其余可见质量为零， $Q=188/1000$。全部双点边界成立，$`F^*(1)=391/1000\lt 787/2000=R`$。漏掉第一份的相关支撑同时要求每个系数为 1 和每两个系数之和为 1，无法同时消去。更具体地，(10) 右端对三系数对称且凸，平均后令它们都为 $a$，右端为 $(391+579|1-a|+30|1-2a|)/1000$，最小值为 $421/1000$。这个表在有限精确区域之外。其一般渐近可实现性仍待判定。

<a id="representation"></a>

## 7　从恢复表到最少支撑表示

回到有限精确表。对非空 $|J|\lt k$，记 $`s_J=F^*(J)-|J|R`$。将大支撑按补集记为 $y_B=q_{M\setminus B}$，其中 $|B|\lt k$。全部可能的实际翻转分布恰为 (2) 已定的小支撑，加上下列系统的有理解

~~~math
\boxed{
 y_B\ge0,\qquad \sum_{|B|<k}y_B=Q,\qquad
 \sum_{B\supseteq J}y_B\le s_J\quad(1\le |J|<k).
}
\tag{11}
~~~

从全集移一单位到 $M\setminus B$，恰使每个非空 $J\subseteq B$ 的覆盖量少一单位。因而 (11) 等价于全部剩余的容量条件，再用定理 1 的共同实现即可。

**推论 5。**

- 最少的不同支撑类型数为 $`\#\{A:|A|\le t,\ p_A\gt 0\}+{\bf1}_{\{Q\gt 0\}}`$。反演的正质量都不能删除，剩余部分只用全集就足够。
- 完整 $q$ 唯一当且仅当 $Q=0$。若 $Q\gt 0$，把余量放在全集。任意两个不同单点的覆盖交叠至少为 $Q$。若所有单点都恰等于 $R$，双点就会低于 $2R$。故至少一个单点 $i$ 有正余量。把足够小的正有理质量从全集移到 $`M\setminus\{i\}`$，只会减少这个单点的覆盖率，给出另一合法实现。
- 对固定非空小组，

~~~math
\min_q F_q(J)=F^*(J)-
\min\{Q,\ \min_{\varnothing\ne I\subseteq J}s_I\}.
\tag{12}
~~~

最后一式中，所有漏掉 $J$ 的尾部质量都占用各个非空 $I\subseteq J$ 的余量。反过来，把允许的最大质量放在 $B=J$，其余放在 $B=\varnothing$ 即达到。不同 $J$ 的最小值未必同时可达。共同任务须保留 (11)。

知道 $R,h$ 就知道全部组按原文长度归一的熵。低层由 (4) 给出，高层由完整子立方体给出 $H(U_S)/n=1-h(M\setminus S)$。若另允许告诉接收者随机位置 $I$ 和除此位以外的整个原文，便可测得 $H(U_J\mid X_{-I},I)=F_q(J)$。连同已知高层值反演即可恢复 $q$。该实验需要另外取得 $n-1$ 个原位。下一节再问，知道完整 $q$ 后还漏了什么？

<a id="partner"></a>

## 8　给同一位外部信息，谁还要多发一位？

### 8.1　连所有组的熵、读出率和翻转分布都相同

令 $A=2a+b,\ B=2c+e$ 为两个独立均匀二位整数。前两份分别传 $A,B$。第三份分别尝试以下两条规则

$$
U_3=A\mathbin{\mathrm{xor}} B,\qquad U'_3=(A+B)\bmod 4.
$$

两套方案任意两份都能还原原文。单份读出率都是 $(1/2,1/2,0)$，全部组熵相同， $q_{13}=q_{23}=1/2$。现在第三个接收者还收到原文的同一个高位 $c$。异或的高位立即给出 $a$。模四和为奇数时没有低位进位，也可确定 $a$。模四和为偶数时两种进位都可能， $a$ 仍不确定。确定 $a$ 的概率分别为 1 和 $1/2$。

### 8.2　精确判别分区

在同一有限均匀原文空间 $\Omega$ 上，某份消息给出分区 $\mathcal P$。另有一条两套方案共同面对的、预先固定且双方已知映射的伙伴位 $`Z:\Omega\to\{0,1\}`$。接收者看见消息和 $Z$ 的取值。发送者知道原文，可补发一份定长消息，要求恢复完整原文。按每个剩余原像内编号，最低追加位数恰为

~~~math
C(\mathcal P,Z)=
\left\lceil\log_2\max_{P\in\mathcal P,\ z\in\{0,1\}}|P\cap Z^{-1}(z)|\right\rceil .
\tag{13}
~~~

**定理 6。** 若 $\mathcal P,\mathcal Q$ 的每块大小均为同一 $2^u$， $u\ge1$，则它们不同当且仅当存在一个全局均匀的共同伙伴位使

$$
C(\mathcal Q,Z)=u-1,\qquad C(\mathcal P,Z)=u .
$$

**证明。** 相同分区显然无法区分。若不同，存在 $Q_0\in\mathcal Q$ 和 $P_0\in\mathcal P$ 部分交叠。在每个 $\mathcal Q$ 块内均分 0、1，并令 $x\in Q_0\cap P_0$ 标 1， $y\in Q_0\setminus P_0$ 标 0。若 $P_0$ 不平衡就已完成。若平衡，交换 $x,y$ 的标记。所有 $\mathcal Q$ 块仍均分， $P_0$ 却不平衡。代入 (13) 即得。证毕。

这里的量词是每对不同分区都有一位能区别它们。没有要求同一位同时区别所有分区。若分别为每个分区设计最有利的伙伴位，两者都能让每块均分，追加价格都为 $u-1$。本节只计补发位数，伙伴的计算、存储与取得另行定价。

### 8.3　固定三份消息，最坏表示仍可达到指数长度

取 $n=2a$， $B=2^a$。前两份分别发送两个独立均匀的 $B$ 元整数，第三份发一张 $B$ 阶拉丁方在对应格子的符号。每行每列都是排列。任意两份完整恢复，第三份单独不确定任何原位，翻转任一位都改变第三份。整个族具有相同的全部擦除表、熵表和翻转分布。

考虑保存一份摘要，以后给定任意一个伙伴位映射，就能只凭摘要和该映射正确回答第三份的 (13)。由定理 6，摘要必须区分所有不同的第三份原像分区。

对 $B\ge4$，先构造前 $B/4$ 行。已完成 $j\lt B/4$ 行时，下一行的前 $B/4$ 列逐个填写，每格至少有 $B/2$ 个选择。剩余列和可用符号各 $3B/4$ 个。列与符号两侧每个顶点仍有至少 $3B/4-j$ 个可用邻居，超过一侧大小的一半，因而满足 Hall 条件。补齐整行。随后每行的允许图为正则二分图，仍可用匹配补齐整张表。

故至少有 $(B/2)^{B^2/16}$ 张拉丁方。第三份输出的名字重排不影响分区，一个分区至多对应 $B!$ 张表。将数量取二进制对数，固定长度表示至少需

$$
\frac{B^2}{16}\log_2(B/2)-\log_2(B!)=\Omega(n2^n)
$$

位。即使允许可变长度，最大长度的计数下界也只差一位。保存整张第三份取值表只需 $aB^2$ 位。因此这个接口下的最坏表示长度为 $\Theta(n2^n)$。这里允许任意确定编码和任意伙伴位映射，限制为小电路或原始坐标后需重新研究。

<a id="verify"></a>

## 9　从零复算

以下各段分别使用 Python 3.10+ 标准库。可单独运行，每段之后是预期标准输出。保留断言。编号集合在程序里用从低位起的位掩码，显示集合时转回从 1 开始的编号。

### 9.1　反演、最小割和最严重的缺口

取 $m=4,k=2$，以下用二十分之一为单位，双点固定为 6， $R$ 为 7 个单位。空集和四个单点各枚举 0 至 6，筛去负质量和超总量。对每张余表，逐个检查空集、四个单点和六个双点。最大流从残量图给出割，另按全部子集枚举作比较。小例使用整数容量 21 作为强制弧，超过任何平凡割。

~~~python
from collections import defaultdict, deque
from itertools import product

def parts(mask):
    return [s for s in range(mask + 1) if s & mask == s]

def cut(group, q, rate):
    source, sink = -9, -10
    cap = defaultdict(int)
    adj = defaultdict(set)
    def arc(i, j, amount):
        adj[i].add(j)
        adj[j].add(i)
        cap[i, j] = amount
    nodes = {-(i + 1): 1 << i for i in range(4) if group >> i & 1}
    for i, bit in nodes.items():
        arc(source, i, rate)
        for a in q:
            if a & bit:
                arc(i, a, 21)
    for a, w in q.items():
        arc(a, sink, w)
    flow = 0
    while True:
        parent = {source: None}
        queue = deque([source])
        while queue:
            i = queue.popleft()
            for j in adj[i]:
                if j not in parent and cap[i, j] > 0:
                    parent[j] = i
                    queue.append(j)
        if sink not in parent:
            break
        path, j = [], sink
        while j != source:
            path.append((parent[j], j))
            j = parent[j]
        gain = min(cap[e] for e in path)
        flow += gain
        for i, j in path:
            cap[i, j] -= gain
            cap[j, i] += gain
    rev, queue = {sink}, deque([sink])
    while queue:
        j = queue.popleft()
        for i in adj[j]:
            if i not in rev and cap[i, j] > 0:
                rev.add(i)
                queue.append(i)
    return flow - rate * len(nodes), sum(b for i, b in nodes.items() if i not in rev)

groups = [i for i in range(16) if i.bit_count() <= 2]
seen = passed = tests = 0
for entry in product(range(7), repeat=5):
    h = dict(zip((0, 1, 2, 4, 8), entry))
    q = {}
    for a in groups:
        q[a] = h.get(a, 6) - sum(q[b] for b in parts(a) if b != a)
    q[15] = 20 - sum(q.values())
    if min(q.values()) < 0:
        continue
    seen += 1
    feasible = True
    for group in groups:
        slack = {s: sum(w for a, w in q.items() if a & s) - 7*s.bit_count()
                 for s in parts(group)}
        minimum = min(slack.values())
        largest = 0
        for s in slack:
            if slack[s] == minimum:
                largest |= s
        assert cut(group, q, 7) == (minimum, largest)
        feasible &= minimum == 0
        tests += 1
    passed += feasible
print("nonnegative, feasible, rejected, cuts", seen, passed, seen-passed, tests)
~~~

~~~text
nonnegative, feasible, rejected, cuts 388 340 48 4268
~~~

### 9.2　从全部原像核对两套编码

用 $0,1,\omega,1+\omega$ 对应整数 0 至 3，域加法为逐位异或。每个原像逐列检查变化范围，同时逐二元位翻转确定实际支撑。最后再核对 $d=0$ 端点和式 (10) 中的未决算例。

~~~python
from collections import Counter, defaultdict
from fractions import Fraction as F
from itertools import product

def encode(x, width):
    a, b, c, e, z = x
    if width == 1:
        return (a, z), (b, c), (b^z, e), (c^z, e^z)
    w = (0, 2, 3, 1)[z]
    return (a, z), (b^z, c^z), (b^w, e^z), (c^w, e^w)

for width in (1, 2):
    size = 1 << width
    table = {x: encode(x, width) for x in product(range(size), repeat=5)}
    impact = Counter()
    for x, y in table.items():
        for j in range(5):
            for k in range(width):
                other = x[:j] + (x[j] ^ (1 << k),) + x[j+1:]
                touched = sum(1 << i for i in range(4) if y[i] != table[other][i])
                impact[touched] += 1
    expected = (1, 6, 10, 12, 13 if width == 1 else 15)
    assert impact == Counter({a: width*len(table) for a in expected})
    known = {}
    for s in range(16):
        groups = defaultdict(list)
        for x, y in table.items():
            groups[tuple(y[i] for i in range(4) if s >> i & 1)].append(x)
        counts = set()
        for rows in groups.values():
            sizes = [len(set(col)) for col in zip(*rows)]
            assert set(sizes) <= {1, size}
            counts.add(sizes.count(1))
            if s.bit_count() >= 2:
                assert size**sizes.count(size) == len(rows)
        assert len(counts) == 1
        known[s] = counts.pop()
        if s.bit_count() >= 2:
            assert known[s] == 5 - int(s.bit_count() == 2 or s == 14)
            assert known[s] == sum(bool(a & s) for a in impact)
    singles = [known[1 << i] for i in range(4)]
    assert singles == ([2, 2, 1, 0] if width == 1 else [2, 0, 0, 0])
    print("inputs, responses, flips, singles", len(table), 16*len(table),
          impact.total(), singles)

z = [((a,b), (c,e), (a^c,b^e), (a^e,b^c^e))
     for a,b,c,e in product(range(2), repeat=4)]
pairs = [(i,j) for i in range(4) for j in range(i)]
assert all(len({(y[i],y[j]) for y in z}) == 16 for i,j in pairs)
p = {1:203, 2:10, 4:10, 8:10, 6:193, 10:193, 12:193, 15:188}
assert sum(p.values()) == 1000
assert all(sum(w for a,w in p.items() if not a & ((1 << i) | (1 << j))) == 213
           for i,j in pairs)
slack = F(sum(w for a,w in p.items() if a & 1),1000) - F(787,2000)
assert slack == -F(1,400)
print("zero-erasure pairs, slack", len(pairs), slack)
~~~

~~~text
inputs, responses, flips, singles 32 512 160 [2, 2, 1, 0]
inputs, responses, flips, singles 1024 16384 10240 [2, 0, 0, 0]
zero-erasure pairs, slack 6 -1/400
~~~

### 9.3　同一个伙伴位

先按定义计算已知第三份和外部高位后，可以确定第一个高位的原文数。再枚举四阶拉丁方，按输出重命名去重。对每个分区独立列出所有块内平衡的标记，逐个寻找能区别另一分区的同一标记。

~~~python
from itertools import permutations, product, combinations

for op in (lambda a,b: a^b, lambda a,b: (a+b) % 4):
    rows = [(op(a,b), b >> 1, a >> 1) for a,b in product(range(4), repeat=2)]
    determined = sum(len({v for x,y,v in rows if (x,y) == (p,q)}) == 1
                     for p,q,_ in rows)
    print("known", determined, "of", len(rows))

def squares(done=()):
    if len(done) == 4:
        yield sum(done, ())
        return
    for row in permutations(range(4)):
        if all(all(a != b for a,b in zip(row, prev)) for prev in done):
            yield from squares(done + (row,))

def partition(square):
    return tuple(sorted(sum(1 << j for j,c in enumerate(square) if c == i)
                        for i in range(4)))

def balanced(block):
    bits = [1 << j for j in range(16) if block >> j & 1]
    return [x+y for x,y in combinations(bits, 2)]

def fee(part, z):
    largest = max(max((b & z).bit_count(), (b & ~z).bit_count()) for b in part)
    return (largest-1).bit_length()

latin = list(squares())
parts = set(map(partition, latin))
pairs = 0
for q in parts:
    tests = [sum(row) for row in product(*(balanced(b) for b in q))]
    assert len(tests) == 6**4 and all(fee(q,z) == 1 for z in tests)
    for p in parts - {q}:
        z = next(z for z in tests if fee(p,z) == 2)
        assert fee(q,z) == 1 and z.bit_count() == 8
        pairs += 1
print("squares, partitions, ordered pairs", len(latin), len(parts), pairs)
~~~

~~~text
known 16 of 16
known 8 of 16
squares, partitions, ordered pairs 576 24 552
~~~

<a id="scope"></a>

## 10　与已有结果的界线

- [Ahmed–Wagner 的原文，第 13 至 14 页](https://arxiv.org/pdf/1002.2971#page=14)用同一规模接收组的共同失真要求研究多描述擦除。定理 4 后，在 $k=2,m\gt 3$、有理 $d\lt 1-2/m$ 的范围内讨论单份最优性。这里按 $m$ 表消息数。本系列[补论的低层界](./02a-erasure-and-rate.md#below)与[续论定理 3](./02b-joint-observations.md#curve)给出相应对称模型中 $s\lt k$ 的共同最小擦除比例 $`1-s\min\{1/m,(1-d)/k\}`$。本文固定所有带编号的高层值，定理 2 又反过来问最低读出保证。两种极值不可互换。
- [Chakrabarty 与 Huang](https://arxiv.org/abs/1205.1587)研究完整覆盖函数的权重变换与识别。[Bhaskar 与 Kumar 定理 1](https://arxiv.org/pdf/1907.07230#page=3)证明一般部分覆盖函数延拓是 NP 完全问题。这里给齐了向下截断的全部包含和，余量还有一个共同的最大化放置点，才可以用 (2)、(3) 消去未知量。
- [Dau、Song、Dong 与 Yuen 引理 1 至 4](https://arxiv.org/pdf/1301.5108#page=2)给出受限生成矩阵、匹配、行列式和有限域次数界的工具。本文取每个接收组自己的接触列方阵，另加入删列匹配来控制单独读出的原位。只检查方阵的行列式不能保证所有低层下限同时取到。
- [第七篇第 7.2 节](./07-choosing-answers.md#belief)中，按内容选位的近乎高效报告可以让公用信息量超过固定交集的解释能力。该例的线路和接收组要求不同，不能直接当作本篇一般渐近问题的反例。

这里各项结论以明示模型和证明为准，不主张穷尽先行工作。尚待解决的包括一般渐近带编号区域、任意指定低层与高层目标的共同可实现性、限制伙伴位复杂度后的表示代价。若下一步关心一次替换需要多少实际操作，可从[第十篇的开关路径](./10-reconfiguration-and-repair.md#gate)和[第十一篇的定价接口](./11-observation-and-prices.md#bridge)继续。
