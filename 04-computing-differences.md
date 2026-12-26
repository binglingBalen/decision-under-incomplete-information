# 第 4 篇　比较两个方案，必须把它们分别算完吗？

**精确差值的必要信息、发现费用和停止条件**

研究稿 v0.1 · 2026-12-26 · [研究目录](./README.md) · [合格行动与通信](./03-actions-and-communication.md)

两条流程经过不同的前半段，随后汇入同一条长链。要算出任意一条流程的成功率，都得去读链尾。要知道谁更好，有时只需找到汇合点。难处在于，汇合点在哪里也要花钱查。

本文给出两种答案。

- 对一类有限随机过程，若按首次读取一行转移的价格计费，精确差值有唯一的最小必要行集。图的连接方式事先未知，允许有环。我们给出一个确定性算法，**包括发现必要行在内，逐实例至多支付这份最小证书的两倍**。即使允许零错误随机化并按期望收费，统一常数也不能降低。若有可信拓扑次序，一倍就够。
- 对一族严格相差 $1/5$ 的方案，只求较好者或求精确差值，最低最坏查询数均为 $2M$。允许两个值共享任何已读内容，联合精确求值仍需 $M^2+4M$ 次。两边都要自己找出结构。这里还可以把查询以外的操作一起算清。

[可执行程序与校验](#code)使用有理数。第一项的两倍保证只针对行查询。我们分别说明算术、内存、构建和核证的代价。

<a id="model"></a>

## 1　已知接口和必须付费的信息

有两个起始选择 $A,B$。此后使用同一套固定操作规则。在每个非终止状态 $i$，以概率 $r_i$ 成功退出，按非负行 $P_{i\cdot}$ 进入其他状态或本状态，剩余概率失败退出。成功退出和继续转移的概率之和至多为一。状态有限，参数为有理数，从每一状态最终都以概率一退出。于是 $P$ 暂态，

$$
V=r+PV,\qquad V=(I-P)^{-1}r,\qquad 0\le V_i\le1.
$$

对 $a=A,B$，预先给出直接成功概率 $g_a$ 和有限支撑的非负起始行 $\mu_a$，满足 $g_a+\sum_i\mu_{a,i}\le1$。余额为立即失败。记

$$
Q_a=g_a+\mu_a V,\qquad
\Delta=Q_A-Q_B,\qquad c_0=g_A-g_B,\qquad \alpha=\mu_A-\mu_B.
$$

### 1.1　访问规则

1. 状态由不透明标识给出。程序能比较两个标识是否相等。最初只有起始行中的标识。打开已见标识 $i$ 的一行，付标识出现时可知的正有理价格 $w_i$，得到 $r_i$ 及非零后继、概率和相应标识。结果可缓存。标识和价格不编码未知行内容。无免费反向索引、总规模、类型、变更列表或预先算好的价值。
2. **自由补全条件。** 真实系统中任取若干行，同时改为各自立即成功或立即失败，保留其他行、价格和公开事实，仍是允许的系统。这个条件既允许改完全部未开行，也允许只改一部分。这样替换只会增加吸收机会。给出已有的拓扑次序不妨碍这种替换。
3. 允许先把对局历史、剩余时限、信息、后验、已作承诺和接管模式编进状态。若两个状态共用标识，它们在同一个合法后续规则下必须具有相同的未来转移语义。相同画面或使用同一随机种子都不能单独保证这一点。
4. 时间、内存和消息长度与读行费分账。把原始模型做成这个接口的费用另计。这里不允许免费取得只能通过昂贵模拟或未知参数估计才能产生的精确行。

若起点只有部分信息，只能按该信息允许的规则选择动作。数值计算可以在可合法积分的隐藏状态上进行，但不能据此让策略偷看隐藏状态。若后续还要重新求最优，通常要保留整组相容续策，当前的线性方程未必成立。

### 1.2　三种交付问题

精确求差要求给出 $\Delta$。判优允许平局任选，严格测试则问 $\Delta>0$ 是否为真。联合求值要求两个数 $(Q_A,Q_B)$，两边可以共享全部工作。在相同的输入类、信息接口与计价下比较。

一个**行证书**是若干真实行，固定它们之后所有合法补全都支持所交付的答案。这个定义先允许直接指认行。实际程序仍要从起点自行发现行。比较算法对全部允许输入正确，在具体输入上计算费用。若另加类型或优势承诺，下文会单独指明。

<a id="interval"></a>

## 2　不展开剩余部分，能确定到什么程度？

令 $O$ 是已经打开的行，$U$ 是其余行。消去 $O$ 得

$$
y=\alpha_O(I-P_{OO})^{-1},\qquad
c=c_0+yr_O,\qquad f=\alpha_U+yP_{OU},\qquad
\Delta=c+fV_U.
$$

只要保留起点或已读行指向的未开标识即可。其余未发现的坐标系数为零。$f$ 是两种起始选择在**首次**到达未读区域时的概率差。它和稍后定义的全程访问量不同。

**引理 1（精确端点）。** 对同一份已读内容，在自由补全条件下，最小和最大可能差值为

$$
L=c+\sum_{f_i<0} f_i,\qquad
U_* =c+\sum_{f_i>0} f_i,\qquad U_*-L=\sum_i |f_i|.
$$

**证明。** 由 $0\le V_i\le1$ 得界。求上端时把所有正系数未开行改成立即成功，负系数未开行改成立即失败，其余未开行任选直接出口。下端反之。每次用的是一份合法联合补全。两端可达不要求所有中间值都可达。证毕。

这个步骤提供了一个可以实际停止的检查。

| 交付要求 | 支持肯定一侧 | 支持另一侧 |
|---|---|---|
| 平局任选 | $L\ge0$ 交付 $A$ | $U_*\le0$ 交付 $B$ |
| 严格问 $A$ 是否更好 | $L>0$ 答真 | $U_*\le0$ 答假 |
| 已知优势绝对值至少 $\gamma>0$ | $L>-\gamma$ 交付 $A$ | $U_*<\gamma$ 交付 $B$ |

前两行以自由补全类为准。第三行以该类再与 $|\Delta|\ge\gamma$ 相交为准，要求当前历史至少有一种符合承诺的补全。否则报输入矛盾。两项都未满足时，两个端点本身就是相反答案的见证。例如 $L=-\gamma$ 时，负端仍合法。只要还有未覆盖的额外相关约束，端点仍可作保守界，其必要性须另证。

<a id="support"></a>

## 3　真正必须知道的行

定义完整的带符号访问量和对应价格

$$
d=\alpha (I-P)^{-1},\qquad
D=\{i:d_i\ne0\},\qquad H=\sum_{i\in D} w_i .
$$

$d_i$ 是从 $A$ 开始比从 $B$ 开始多出的期望访问次数，同一状态多次进入要重复算。两个动作都经常到达的状态也可能有 $d_i=0$。

**定理 1（最小精确证书）。** 在第 1 节的自由补全模型中，已读结果足以精确求差，当且仅当 $D\subseteq O$。精确求差的唯一包含极小行集是 $D$，最小价格为 $H$。

**证明。** 按引理 1，精确可判当且仅当 $f=0$。消去方程 $d(I-P)=\alpha$ 的 $O$ 部分，

$$
d_U\left[I-P_{UU}-P_{UO}(I-P_{OO})^{-1}P_{OU}\right]=f .
$$

方括号是可逆的舒尔补，因 $I-P$ 和 $I-P_{OO}$ 均可逆。因此 $f=0$ 等价于 $d_U=0$。若手里有 $D$ 的行，$d_D=\alpha_D(I-P_{DD})^{-1}$ 也表明，每个必要标识都能从起点经过 $D$ 中的行发现。证毕。

以 $\mu_A,\mu_B$ 分别代替 $\alpha$，相同证明说明联合精确求值必须读完两者正概率可达集的并 $J$。沿图遍历并缓存，恰花 $\sum_{i\in J}w_i$。该下界允许最高程度的复用。

**拓扑次序可见时。** 若所有边都指向更晚状态，且程序可以当场比较已见标识的次序，每次处理最早的非零系数。它的系数已经是最终的 $d_i$。把直接成功贡献加进常数，将带符号质量分给后继，等于零的标识暂不读取。归纳可知，每个 $D$ 中的行恰读一次，总费用 $H$。不要求预先枚举所有状态。

**一张有环的小图。** 令 $\alpha=(1,-1,0)$。第一行一半自环，一半进入第三行。第二行直接进入第三行。第三行未知。实际 $d=(2,-1,0)$。打开前两行就知道差为零。只把自环算一次会留下 $-1/2$ 的假差异。若再改第一行，使其以 $1/2$ 自环、$1/4$ 成功、$1/4$ 进入第三行，则差变成 $(1-V_3)/2$。这时可以直接选第一项，仍不能报出精确差值。

<a id="discovery"></a>

## 4　不知道汇合位置和拓扑次序时

定义 $A_*=U\cap D$ 和 $Z=U\setminus D$。算法不知道这个划分。

**引理 2（至少一半的系数落在必要行上）。** 在任意查询历史，

$$
\sum_{i\in Z}|f_i|\le\sum_{i\in A_*}|f_i|.
$$

**证明。** 同时更改若干 $d_i=0$ 的行，若新系统仍暂态，则

$$
d(I-P')=\alpha,\qquad dr'=dr.
$$

所以 $d$ 仍是新系统的带符号访问量，差值不变。只把 $Z$ 中的行改为直接出口，先使 $f_Z V_Z$ 取最大，再使其取最小。两份系统的已读行相同，$c,f$ 相同，差值也相同。$Z$ 的贡献改变了 $\sum_Z|f_i|$。$A_*$ 的贡献必须反向改变同样多，但每个值在 $[0,1]$，最多改变 $\sum_{A_*}|f_i|$。证毕。

**定理 2（含发现费的两倍界）。** 对任意正的已知行价格，有一份通用的确定性程序，对每个输入精确给出差值，且读行费不超过 $2H$。若 $H=0$，程序不读行。

**算法。** 每个已见未开行保存累计量 $z_i$，初值零。它不代表已经发生的支出。每轮用已读行更新 $c,f$。若 $f=0$ 就返回 $c$。否则取

$$
\lambda=\min_{f_i\ne0}\frac{w_i-z_i}{|f_i|},\qquad
z_i\leftarrow z_i+\lambda |f_i| .
$$

选一个当前系数非零且达到价格的行，付费读取。其他行的累计量全部保留，即使本轮系数变成零。多个行同时达到价格时按固定次序选，下一轮可有 $\lambda=0$。每轮读一行，至多读完有限系统。

**证明。** 本轮所有累计增量之和至多是 $A_*$ 上增量的两倍，这正是引理 2。每个必要行累计至多到自己的价格，所有必要行合计至多 $H$。已开行各自恰好累计到价格。把各轮相加，实际读行费至多 $2H$。精确性由引理 1 保证。证毕。

**同时比较多项。** 若要精确交付一组给定线性差值，用每一行在各个问题上的 $\sum_j |f_i^{(j)}|$ 来累计，$D$ 改为各非零支撑的并。每个问题单独应用引理 2，再把右侧放宽到并集，求和即得同一两倍界。下界也取并集。这不等于只求一个最优行动的最低费用，后者可能更小。

<a id="separation"></a>

## 5　精确分离与常数的紧性

取整数 $M\ge1$ 和 $N>2M$，读一行花一单位。已知两根 $a,b$，且

$$
Q_A=\tfrac15+\tfrac45 V_a,\qquad Q_B=\tfrac45 V_b .
$$

本节先给出比自由补全更强的**公开结构承诺**。共同尾链有 $N$ 行，最后一行才给出未知比特 $x$，前面都是确定性转向下一行。初始标识及后继标识除相等测试外没有信息。每个输入属于以下一种类型。

| 类型 | 从两根开始会看见什么 | $V_a,V_b$ | $\Delta$ |
|---|---|---|---|
| 正型 $P^a_m$ | 从 $a$ 经过 $m$ 行进入 $b$，$b$ 是尾链首行，$1\le m\le M$ | $x,x$ | $1/5$ |
| 正型 $P^b_m$ | 对调两根 | $x,x$ | $1/5$ |
| 负型 $F$ | 两侧各有 $2M$ 行互不相交的前缀，末行各一半进入同一尾链，另一半分别失败、成功 | $x/2,(1+x)/2$ | $-1/5$ |

**定理 3（含发现的严格分离）。** 在此族上，零错误的最低最坏行查询数如下。下界也适用于随机程序的最坏输入期望费。

| 交付内容 | 最低最坏查询数 |
|---|---:|
| 判优、严格判正或给出精确差值 | $2M$ |
| 单独给出任意一个精确值 | $N+2M$ |
| 两个精确值，允许全部复用 | $N+2M$ |

**证明。** 从两侧交替读。见到另一根就知道是正型。两侧都走满 $M$ 行未见另一根，就知道是负型。反过来，在负型读不足 $2M$ 行，至少一侧尚未走满 $M$ 行，两侧均未揭示特殊末行。可令较短一侧在第 $M$ 行进入另一根，另一侧已读部分放入尾链。$N>2M$ 保证留有足够长度。已见标识及已读边完全相容，两种输入要求相反结论。

要在负型上求任一值，则必须知道 $x$，至少沿一侧读 $2M$ 行再读 $N$ 行。只沿 $a$ 侧走到最后就够了。中途看见半概率出口便知是负型，否则是正型。两种情形知道 $x$ 都能同时恢复两值。下界对负型每条正确执行都成立。对随机程序，可在有限规范输入族上去掉零概率的错误随机带。证毕。

取 $N=M^2+2M$，于是

$$
\frac{C_{\rm compare}}{C_{\rm joint}}=\frac{2M}{M^2+4M}=\frac{2}{M+4}\longrightarrow 0 .
$$

这个例子没有把汇合地点作为免费提示。只保留两根、两游标及计数器即可实现比较。按可存放标识和计数器的机器字计，准备为常数个字，查询外每步只需常数次操作。独立验证者重走已给路径，在正型检验汇合，在负型检验两边各满 $M$ 行且未汇合，验证也只需 $O(M)$ 步。若接口给出的标识最长为 $B$ 位，复制或判等一个标识至多需 $O(B)$ 位操作，处理计数器至多需 $O(\log(N+M))$ 位操作。因此执行者与独立核证者在行读取之外，分别可用 $O(M(B+\log(N+M)))$ 次位操作处理编号和计数。若接口直接提供 $O(\log(N+M))$ 位的紧凑不透明标识，才得到这里的 $O(M\log(N+M))$ 上界。允许的语义操作仍限于保留、传递和判等。将外部的长标识转成短编号须单列构建费。这里对输入族的公开承诺按约定信任。若还要验证整个输入确属该族，需要另算。

**撤掉结构提示后。** 通用程序仍可在这些实例上交替读取，直到由引理 1 确认差值。正型在发现汇合时即可，负型最多读完两侧 $4M$ 行前缀。两条半概率边到同一尾链，系数相消。自由补全类在这些负型实例上的联合精确求值必须读 $N+4M$ 行。在这一口径，负型上 $H=4M$，不是承诺族的最低费 $2M$。两种比较都保留了渐近分离。

### 5.1　为什么统一系数不能小于二

仍看刚才的 $2M$ 种正型，固定末位。每种的非零净访问行正是汇合前的 $m$ 行，所以 $H=m$。即使给出上述结构承诺，这些行也构成一个费用 $m$ 的证书。下面只用较容易的判优要求来证明下界。

将任何确定性程序在“确定性转到新标识”的连续反馈下，前 $2M$ 次**不同的**读行写成左右序列。前 $2M-1$ 次内这种历史仍与负型和至少一种正型相容。若程序重复读取或做额外工作，删去重复不会增加这个下界。记 $T_a(m)$ 为第 $m$ 次读左侧的位置，未达到则记 $2M$，右侧同理。正型 $P^a_m$ 在发现汇合前与此反馈相同，必须至少支付 $T_a(m)$。右侧亦然。

每个小于 $2M$ 的位置最多记在一个目标上，故

$$
\sum_{m=1}^{M}\bigl(T_a(m)+T_b(m)\bigr)\ge M(2M+1),\qquad
\sum_{m=1}^{M} 2m=M(M+1).
$$

固定随机带再平均，有一个正型输入的期望查询费除以 $H$ 至少为 $2-1/(M+1)$。有限规范族中，程序若以概率一正确终止，所有输入同时正确终止的随机带仍有概率一。令 $M$ 增大就得到定理 2 的常数下界。这个论证只需要用负型阻止过早停止，未把受限族上的证书普遍等同于自由补全下的 $H$。

这个下界在每个有限的 $M$ 上也能达到。以 $M/(M+1)$ 的概率随机选一侧先手并交替走，以其余概率随机选一侧先走满 $M$ 步再查另一侧。看见汇合即停。对距离 $m$ 的正型，两个规则的期望分别为 $2m-1/2$ 和 $m+M/2$，混合后恰是 $(2-1/(M+1))m$。负型花 $2M$。这里测的是上述正型集合上的最大期望费用比。

<a id="threshold"></a>

## 6　只求判优，短证书是否就能便宜地找到？

回到自由补全类。另有一条真实承诺 $|\Delta|\ge\gamma>0$。对当前输入，取 $0\le\eta\le|\Delta|$。定义 $C_\eta$ 为能保证真实胜方至少有 $\eta$ 优势的最小证书费用。**证书本身要对未加优势承诺的全部补全成立。** $\eta=0$ 时允许平局。$\eta$ 和这个最小值都无需告知算法。

**定理 4（提前停止）。** 定理 2 的程序每轮先按第 2 节第三行测试，实际判优查询费满足

$$
C_{\rm run}\le
\min\left\{2H,\frac{1+\gamma}{\eta+\gamma}C_\eta\right\}.
$$

**证明。** 先设 $A$ 胜，固定一份证书 $K$。在尚未停止的历史上，$L\le-\gamma$。取达到 $L$ 的直接出口补全，再恢复 $K\setminus O$ 中的真实行。其余未开行保持直接出口，仍是允许的系统。由证书，新差值至少为 $\eta$。当前 $c,f$ 未变，除恢复的行外所有未开行的值也没变，故

$$
\sum_{i\in K\setminus O}|f_i|\ge\eta-L,\qquad
\frac{\sum_{i\in U}|f_i|}{\sum_{i\in K\setminus O}|f_i|}
\le \frac{1-L}{\eta-L}
\le \frac{1+\gamma}{\eta+\gamma}.
$$

其中用了 $U_*\le1$ 和 $\eta\le1$。按定理 2 的累计量对各轮求和即得第二项。第一项依然成立。$B$ 胜时对调。证毕。

**代价不能只看证书长度。** 令 $Q_A$ 为 $n\ge3$ 个未知零一行的平均值，$Q_B=1/n$，单价一，$\gamma=1/n$。在全零输入和恰有两个一的输入上，差值为 $\mp1/n$。看到一个一就能证明 $A$ 至少不差，所以后一类输入的 $C_0=1$。然而沿全零反馈，任意确定性程序在还剩两个未读位置时不能排除这两个位置恰为一。于是存在正输入要读至少 $n-1$ 行。即使随机化，在均匀随机的一对位置上，第一个一的期望位置是 $(n+1)/3$，在之前不能安全选定。故 $1/\gamma$ 量级一般不可去。

若未指定优势间隔，仍可用第 2 节前两行。预算用尽且区间跨过判决边界时，应报告区间和未决。若必须行动，可沿用已授权的基准，不能把回退记为已经证优。

<a id="representation"></a>

## 7　结构从哪里来？

### 7.1　有共享标识的二叉树

令 $h\ge1$，$N=2^h$。两个版本都是满二叉树，等概率沿外生比特串到叶。每个叶对象有一个未知零一结果。事先有 $t\ge1$ 个位置被替换为新对象，共同位置的旧叶对象仍可复用，新旧叶的值可以碰巧相同。只复制通向替换位置的祖先，其他同位子树沿用旧标识，且没有跨位置的别名。手中只有两根，没有改动列表。读一个内部节点给两个子标识，读叶给比特，各花一单位。

令 $a_\ell$ 是长度 $\ell$ 的前缀中含替换的个数，$T=\sum_{\ell=0}^h a_\ell$。对固定的替换位置，比较按严格判正，在全部叶赋值上，

$$
C_{\rm compare}^{\rm worst}=C_{\Delta}^{\rm worst}=2T,\qquad
C_{\rm joint}^{\rm worst}=2N-1+T
$$

其中比较按确定性最坏计，也适用于零错误程序的硬查询预算。

**证明。** 同位标识相同就跳过整棵子树，否则两边都读并配对子节点。比较最多读 $2T$ 个对象。不同对象的 $2t$ 个独立位写成 $A_i,1-B_i$，和超过 $t$ 等价于 $A$ 严格更好。对严格判正，按读取顺序让前 $2t-1$ 个位中恰有 $t$ 个一，最后一个决定答案。到这些叶必须读完对应两组祖先。精确差至少同样难。对两值，任何一个未读叶都可翻转其影响的值，故必须读全部不同对象。遍历一次并缓存就达界。证毕。

这里的比较指**严格判正**。若平局两个行动都可交付，不能照搬最后一位下界。例如 $t=1$，先支付祖先读取费用，定位到替换位置。此后只须读新叶的结果，新叶为一就选新版，为零就选旧版，平局时总有一个合格选择。

由 $a_\ell\le\min(2^\ell,t)$，并可在首次拥有至少 $t$ 个位置的层上分散替换，使此前每个前缀都被占到，此后各走独立路径，故

$$
\max T=\sum_{\ell=0}^h\min(2^\ell,t)
=\Theta\bigl(t(1+\log_2(N/t))\bigr).
$$

当 $t=1$，严格比较只读 $2(h+1)$ 个对象。若有人在获取原始两张表以后才建共享结构，建表费必须加回。以两张独立的原始零一表为输入，即使承诺恰有一个值不同，确定性最坏情况下也得检查线性多个位置。一路答零，若尚有一个位置两边都没读，则在那里放 $(1,0)$ 或 $(0,1)$ 可使结论相反。

### 7.2　低秩不能替代发现

将后一例的逐位差写成 $h$ 个二元坐标上的数组。唯一的非零项可写为带符号的坐标单位向量张量积，秩为一。原始逐项接口仍需 $\Omega(N)$ 次最坏查询。若直接得到分解、可信索引或带共享的根，问题已经换了输入接口。张量形式可以描述答案的结构，获取这一形式的代价仍须证明。

### 7.3　自由补全何时失效

设两个不同标识都只有一行，规则另保证两行均为同一未知数 $p$。取 $\alpha=(1,-1)$，$c_0=0$。真实差恒为零，一行也不必读，形式上的 $H$ 却为两行之和。可信的等式约束可以更便宜。反过来，若两个相似标识背后允许不同后验，擅自合并会遗漏任意方向的差。上面的证书必要性只适用于允许相应联合替换的模型。

<a id="costs"></a>

## 8　实现、成本与可验证的输出

### 8.1　增量消元

可以每次重新解线性方程。更直接的办法是为已经打开的每个 $i$ 保留从它出发、直至第一次离开已读区域的成功概率 $g_i$ 与进入各边界行的分布 $G_i$。这里的 $g_i$ 是内部状态的临时量。新开 $v$，先代入旧表

$$
s=r_v+\sum_{i\in O}P_{vi}g_i,\qquad
q=P_{vU}+\sum_{i\in O}P_{vi}G_i.
$$

若先回到 $v$，就从 $v$ 重来。暂态保证 $q_v<1$。于是新行的成功概率和边界分布为 $s/(1-q_v)$、$q_{U\setminus\{v\}}/(1-q_v)$。把旧表和 $(c,f)$ 中指向 $v$ 的系数各替换一次。所有步骤都只读当前已付费的信息。

设一共开了 $k$ 行，整个过程中见过 $L$ 个标识。按稠密表实现，新增第 $j$ 行时，代入和更新各花 $O(jL)$ 次算术操作，累计 $O((k+1)^2(L+1))$，存放 $O((k+1)(L+1))$ 个数和标识。字典实现另计标识查找。精确分数的位长、读写、最大公因数和比较均可能昂贵。价格若只反映一次昂贵仿真的票价，就不能把两倍查询界说成两倍墙钟时间。只在第 5 节的双链中另外给出了线性操作数的专用实现。

### 8.2　输出与独立核证

给出起始行、已开标识及其有权核对的行内容、$y,c,f,L,U_*$、任务口径和结论。核证者可直接检查

$$
y(I-P_{OO})=\alpha_O,\qquad c=c_0+yr_O,\qquad f=\alpha_U+yP_{OU}.
$$

另查价格、概率、标识一致性、所有涉及的边界项和停止不等式。有限暂态若不是可信输入约定，可另证已开子系统从每个状态都有正概率路径退出该子系统。未读部分的全局合法性仍须由接口保证。需要独立重读时，照付核证费。凭一份没有来源保证的行表，只能查代数，不能查它是否来自实际系统。

若精确证书只给出 $D$，核证者可用 $d(I-P)=\alpha$ 检查这个支撑。对支撑外的列，需检查已给行的流入与初始质量相抵。支撑外的行系数为零，不必打开。为核证算法确实只付了哪些费，可另附读取顺序和可验证的价格记录。

<a id="code"></a>

## 9　有理数复算

下列完整程序使用 Python 3.10+ 标准库。输入约定为整数或精确分数，读取函数返回直接成功概率和非零转移字典。程序假定模型条件已验，不负责认证黑盒。主程序在每轮的已见非零项上计价。校验部分另用三阶行列式求两个值及净访问量，并将全部合法输入按已开内容分组，直接对每组取最小值和最大值。

每行有立即失败、立即成功、以一半概率跳到指定三点之一且另一半成功或失败、确定性跳到另外两点之一，共十种。排除非暂态输入。价格为 $(1,1,2)$。非零差的实例另测两个承诺间隔、三个证书门槛。这里把真实差的倍数当作受控测试输入，实际使用时不能预读答案。最后一个递推只看两侧已读的普通前缀长度，比较下一步选哪一侧。读到别根还须走完尾链剩余部分才能报两个值，读到半概率出口则还剩整条尾链。

~~~python
from collections import defaultdict
from fractions import Fraction as F

def cut(c0, alpha):
    # g[i], G[i] hold the success and boundary distributions out of i.
    g, G = {}, {}
    c, f = F(c0), {i:F(a) for i,a in alpha.items() if a}
    while True:
        v, r, P = yield c, f.copy()
        assert v not in g
        r = F(r)
        q = defaultdict(F)
        for j,x in P.items():
            x = F(x)
            if j not in g:
                q[j] += x
            else:
                r += x*g[j]
                for u,b in G[j].items():
                    q[u] += x*b
        den = 1 - q.pop(v, 0)
        assert den > 0
        r /= den
        out = {j:x/den for j,x in q.items() if x}
        def replace(row):
            a = row.pop(v, F(0))
            if a:
                for j,x in out.items():
                    row[j] = row.get(j, F(0)) + a*x
                    if not row[j]:
                        del row[j]
            return a*r
        for i in g:
            g[i] += replace(G[i])
        c += replace(f)
        g[v], G[v] = r, out

def bounds(c,f):
    return (c + sum(min(x,0) for x in f.values()),
            c + sum(max(x,0) for x in f.values()))

def compare(c0, alpha, price, read, mode='exact', gap=0):
    assert mode in ('exact','pick','positive')
    assert gap >= 0 and (mode=='pick' or not gap)
    K = cut(c0, alpha)
    c,f = next(K)
    z,trace,cost = defaultdict(F), [], F(0)
    while True:
        L,U = bounds(c,f)
        ans = None
        if mode=='exact' and not f:
            ans = c
        if mode=='pick':
            if gap:
                assert L <= -gap or U >= gap
                if L > -gap: ans = 'A'
                if U <  gap: ans = 'B'
            elif L >= 0: ans = 'A'
            elif U <= 0: ans = 'B'
        if mode=='positive':
            if L > 0: ans = True
            if U <= 0: ans = False
        if ans is not None:
            return ans, cost, trace, (L,U)
        lam = min((F(price(v))-z[v])/abs(a) for v,a in f.items())
        assert lam >= 0
        for v,a in f.items():
            z[v] += lam*abs(a)
        v = next(i for i in f if z[i]==price(i))
        cost += z[v]
        r,P = read(v)
        trace.append(v)
        c,f = K.send((v,r,P))

from itertools import product

I = range(3)
a = (F(1),F(-1),F(0))
alpha = {i:v for i,v in enumerate(a) if v}
prices = (1,1,2)
def det(A):
    x,y,z = A
    return sum(x[i]*(y[(i+1)%3]*z[(i+2)%3] -
                     y[(i+2)%3]*z[(i+1)%3]) for i in I)

def solve(A,b):
    return tuple(det([[b[i] if j==k else A[i][j] for j in I]
                        for i in I])/det(A) for k in I)

def choices(i):
    return ([(F(0),{}),(F(1),{})] +
            [(F(s,2),{j:F(1,2)}) for j in I for s in (0,1)] +
            [(F(0),{j:F(1)}) for j in I if j!=i])

groups = {}
stats = []
margin_cases = 0
for rows in product(*(choices(i) for i in I)):
    r,P = zip(*rows)
    A = [[F(i==j)-P[i].get(j,0) for j in I] for i in I]
    if not det(A):
        continue
    V,d = solve(A,r),solve(tuple(zip(*A)),a)
    delta = V[0]-V[1]
    H = sum(prices[i] for i in I if d[i])
    def run(mode,gap=0):
        return compare(0,alpha,prices.__getitem__,rows.__getitem__,mode,gap)
    val,fee,opened,edge = run('exact')
    assert val==delta and H<=fee<=2*H
    assert all(i in opened for i in I if d[i])
    action,paid,_,_ = run('pick')
    assert paid<=fee and (delta if action=='A' else -delta)>=0
    assert run('positive')[0]==(delta>0)
    if delta:
        assert run('pick',abs(delta))[0]==('A' if delta>0 else 'B')
    stats.append((fee/H,fee,paid))
    certs = []
    for mask in range(8):
        K = cut(0,alpha)
        c,f = next(K)
        key = []
        for i in I:
            if mask>>i & 1:
                key.append((i,r[i],tuple(P[i].items())))
                c,f = K.send((i,*rows[i]))
        lo,hi = bounds(c,f)
        assert lo<=delta<=hi and bool(f)==any(d[i] for i in I if not(mask>>i&1))
        X = sum(abs(x) for i,x in f.items() if not d[i])
        assert 2*X<=hi-lo
        L,U,Y = groups.setdefault(tuple(key),(lo,hi,[]))
        assert (L,U)==(lo,hi)
        Y.append(delta)
        certs.append((lo if delta>0 else -hi,
                      sum(prices[i] for i in I if mask>>i & 1)))
    if delta:
        for gap in (abs(delta),abs(delta)/2):
            act,cost,_,_ = run('pick',gap)
            assert act == ('A' if delta>0 else 'B')
            for eta in (F(0),abs(delta)/2,abs(delta)):
                cheapest = min(w for b,w in certs if b>=eta)
                assert (eta+gap)*cost<=(1+gap)*cheapest
                margin_cases += 1
for L,U,Y in groups.values():
    assert (min(Y),max(Y))==(L,U)
print('graphs, cuts, groups',len(stats),8*len(stats),len(groups))
print('max ratio, cheaper picks',max(x for x,y,z in stats),
      sum(z<y for x,y,z in stats))

print('margin checks',margin_cases)

def tree_cost(n,N,target):
    # State (i,j) before either prefix reveals the type.
    from functools import lru_cache
    @lru_cache(None)
    def dp(i,j):
        options = []
        for l,s in ((i,j),(j,i)):
            if l==2*n or s==2*n:
                return 0 if target=='sign' else N
            if l>=n and s>=n and target=='sign':
                return 0
            # A hit of the opposite root leaves N-s tail rows unread.
            hit = (N-s if target=='both' else 0) if l<n else -1
            options.append(1 + max(hit,dp(l+1,s)))
        return min(options)
    return dp(0,0)

for m in (1,2,3,8,16):
    N = m*m+2*m
    x,y = tree_cost(m,N,'sign'),tree_cost(m,N,'both')
    assert (x,y)==(2*m,N+2*m)
    print('M, N, compare, both',m,N,x,y)
~~~

~~~text
graphs, cuts, groups 968 7744 1296
max ratio, cheaper picks 2 804
margin checks 2592
M, N, compare, both 1 3 2 5
M, N, compare, both 2 8 4 12
M, N, compare, both 3 15 6 21
M, N, compare, both 8 80 16 96
M, N, compare, both 16 288 32 320
~~~

“更便宜”的计数按同一累计规则，比较允许平局任选和精确求差两种停止时刻。计数没有给这些图分配自然先验，也没有测量最优判优程序的平均成本。

## 10　已有工作和下一步

- 吸收链的基本矩阵可查 [Grinstead 与 Snell，第 11 章](https://natanaso.github.io/ece276b2024/ref/Grinstead-Snell-Ch11.pdf#page=15)。状态消元参见 [Hahn、Hermanns 与 Zhang](https://depend.cs.uni-saarland.de/tools/bibitem/HahnHZ10.pdf)。只展开部分模型并保留概率界，可对照 [Brázdil 等](https://arxiv.org/abs/1402.2967)。本文在两条流程合用同一个未读区域的条件下，追踪有符号的首次进入量。
- [局部 PageRank 排序](https://arxiv.org/abs/1604.00202)研究图的访问方式怎样限制排名判断。[局部求解线性系统](https://arxiv.org/abs/1809.02995)研究只需了解解的一部分时的访问费用。这里的行能替换为直接出口，目标是差值，给出逐输入的零错误界。不同的访问模式不能直接互换下界。
- 共享结构的背景见 [Driscoll、Sarnak、Sleator 与 Tarjan 的持久化数据结构](https://www.cs.cmu.edu/~sleator/papers/making-data-structures-persistent.pdf)和 [McSherry 等的差分数据流](https://www.microsoft.com/en-us/research/wp-content/uploads/2013/01/differentialdataflow.pdf)。第 4 节按价格累计的做法可和 [Buchbinder 与 Naor 的在线原始对偶方法](https://www.tau.ac.il/~nivb/download/primal-dual-mor.pdf)比较。这里的两倍系数来自引理 2，必须另证。

本文按给出的模型和证明接受检查，不作优先权认定。两个仍未解决的推广是，行之间受守恒、共同参数或其他承诺约束时，如何找到相应的最小证书，以及在大规模有环系统中怎样把精确算术和维护边界的费用也压到接近必要读取量。若后继只能带噪采样，端点可达的确定性证明不能取代统计误判控制。
