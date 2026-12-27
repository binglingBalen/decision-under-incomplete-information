# 第 14 篇　读者不能离线，换一种写法要写多少次？

**逐槽改写、共用校验与公开时序**

研究稿 v0.1 · 2026-12-27 · [研究目录](./README.md) · [重构与修复](./10-reconfiguration-and-repair.md) · [额外观察](./13-recovery-beyond-equality.md) · [近似报价](./16-approximate-quotes.md)

两个目标各改变两个槽。每个读者在开始和结束时能区分的原文完全相同。一个目标只需写两次，另一个却要写三次。差别发生在写完第一槽、尚未写第二槽的短暂时刻。

我们先求一个读者时最少的临时空间。再构造多读者系统，把允许任意确定性写入的最短转换，精确化成一条可以双向实现的标签路径。由此能算出完全图的费用，也能证明哪怕只问是否能把额外写入限制在三次以内，一般图上仍是 NP 完全问题。

[操作](#model) · [单读者](#one) · [多读者](#realization) · [二元证书](#binary) · [判定复杂性](#complexity) · [完全图](#clique) · [保护与清空](#cover) · [逐次揭晓](#online) · [复算](#verify) · [来源](#scope)

<a id="model"></a>

## 1　先固定什么算一步

原文 $`X`$ 取遍有限域上的全部向量。一次写一个槽，存一个域元。为一条预定写指令付一次费，即使某个输入的新旧值碰巧相同。写者可以从当前允许读取的全部槽算出一个新值，不能跨步私存数据，也没有原文副本。缓冲初末均为零，装入、换内容、清空各算一次。每次写完，所有指定读者必须仅用此时对自己可见的数据无错恢复指定内容，不能依赖自己的历史副本。

除特别说明，写入的地址、次序、函数及版本公开，且不依赖原文值。写入的**内容**当然可以依赖输入。若允许地址本身传递信息，以下下界未必适用。计写入指令，不把读带宽、计算函数、找路、通告和核证折成写入。

在线性情形，读者所见矩阵为 $`M`$，要求的线性函数可读当且仅当其系数行属于 $`M`$ 的行空间。一般情形的判据为，任何给出同一可见数据的两个输入，要求的输出都必须相同。

### 1.1　同一套原像，两个不同的距离

四个比特 $`a,b,c,d`$ 写成

~~~math
(a,b),\qquad(c,d),\qquad(a+c,b+d)
~~~

三份，加法为异或。只有第一份可改，任意两份始终要恢复全部。没有缓冲。考虑

~~~math
(a,b)\longrightarrow(a+b,b)\longrightarrow(a+b,a)\longrightarrow(b,a).
~~~

各步都是可逆换基。以第二步为目标，两写最优，因为两个槽都变。以最后一步为目标，三写最优，因为两写要求第一步直接复制另一槽，第一份与第二份合起来无法恢复四位。这一下界允许非线性函数。两种终码对每个读者都与初码有相同的原像分区，翻转影响也同为 $`q_{\{1,3\}}=q_{\{2,3\}}=1/2`$。若把整个消息内的换基当作免费重命名，交付要求便已改变。

<a id="one"></a>

## 2　一位读者，所有直接改写共用同一批校验

设初末主存分别为 $`AX,BX`$， $`A,B\in\mathbb F_q^{m\times n}`$ 都有列秩 $`n`$，允许冗余。一个读者能看全部主存和缓冲，始终要恢复整个 $`X`$。指定 $`s`$ 个变化槽的更新顺序 $`\pi`$，每个只准直接写成目标行一次，其余主存槽全程保持原值。写完前 $`t`$ 个后的主存矩阵为 $`M_t`$。

**定理 1。** 设 $`r_\pi=\max_{0\le t\le s}\dim\ker M_t`$。最小缓冲容量为 $`r_\pi`$，最少写入为 $`s+2r_\pi`$。允许非线性缓冲也不能更少。一套全程不变的线性校验就能达到，不需扩大域。

证明。在最大秩亏处，主存的一个原像有 $`q^{r_\pi}`$ 种原文，至少要 $`r_\pi`$ 个有信息的域元来区分。相应槽都要写入并清空。

记 $`P_t`$ 为已写地址集， $`U_t=\ker A_{\overline{P_t}}`$， $`K_t=\ker M_t`$，其中下标取相应行。则

~~~math
0=U_0\subseteq\cdots\subseteq U_s,\quad
\dim U_t-\dim U_{t-1}\le1,\quad
K_t=U_t\cap\ker B_{P_t},\quad
K_t\cap U_{t-1}\subseteq K_{t-1}.
~~~

逐步把线性映射 $`C:U_t\to\mathbb F_q^{r_\pi}`$ 扩大，保持其在所有已出现的 $`K_j`$ 上单射。若 $`K_t\subseteq U_{t-1}`$，任意扩张即可。否则取 $`v\in K_t\setminus U_{t-1}`$，令 $`Cv`$ 不属于 $`C(K_t\cap U_{t-1})`$。后者维数至多 $`r_\pi-1`$，而这里只增加一个方向，故可行。最后扩张到原文全空间。先写 $`CX`$，按序改主存，再清空。每一步当前联合数据都能恢复 $`X`$，所以写者也能算出下一值。 $`\square`$

**可以改顺序时一格就够。** 满秩时任选一个待改槽，至多掉一秩。若只差一秩，最终满秩保证存在一个尚未写入、目标行不在当前行空间内的槽。先删其旧行至多掉一秩，新行必补一秩。依此得到峰值秩亏至多一的顺序。故最低写入只可能是 $`s`$ 或 $`s+2`$。两个长为 $`h`$ 的原文块交换，先写完前半会亏 $`h`$ 秩，逐对写则只亏一秩。允许对主槽反复写时，第一节已经展示了三写交换。

<a id="realization"></a>

## 3　多个读者只看各自的一部分

取无孤点简单图 $`G=(V,E)`$， $`d=|V|\ge2`$。从这里起用 $`q=2^a`$， $`a\ge1`$。原文为所有 $`x_i,y_i`$， $`i\in V`$。每点的两个主槽从 $`(x_i,y_i)`$ 改为 $`(y_i,x_i)`$。允许反复覆盖、交错写入和任意确定函数。另有 $`R`$ 个公共缓冲和下列已经写好的只读校验。

| 位置 | 常驻内容 |
|---|---|
| 每点 | $`p_i=x_i+y_i`$ |
| 每条无向边 | $`x_i+x_j,\ x_i+y_j,\ y_i+x_j,\ y_i+y_j`$ |

共 $`3d+4|E|`$ 个常驻槽，初始化另计。固定校验在所有原位一起加同一域元时不变，不能单独重建全部原文。

每条有向邻接 $`i\to j`$ 有两位读者。他们都看 $`i`$ 的当前两主槽、全部缓冲和所有 $`k\notin\{i,j\}`$ 的 $`p_k`$。一位另看同名相加的两行 $`x_i+x_j,y_i+y_j`$，另一位另看交叉相加的两行 $`x_i+y_j,y_i+x_j`$。两位始终都要恢复 $`x_i,y_i,x_j,y_j`$。写者可看全部槽。没有缓冲时各点用三写异或交换即可。

### 3.1　从任意写入到标签，再回到真实写入

给每点一个 $`R`$ 维标签 $`c_i\in\mathbb F_q^R`$，列成矩阵 $`C`$。从全零矩阵出发，一次可改其中一整行，最终回到零。定义

~~~math
S(C)=\{i:c_i\ne c_j\text{ 对所有 }j\in N(i)\}.
~~~

称此版本可服务 $`S(C)`$。记路径的行改写数为 $`w`$， $`U`$ 为从未得到服务的点集。

**定理 2（双向实现）。** 上述目录的最少物理写入恰为

~~~math
D_R(G)=2d+\min_{\mathcal P:0\to0}\big(w(\mathcal P)+|U(\mathcal P)|\big).
\tag{1}
~~~

其中不声称所有非线性系统都能线性化。这里的图、读者和可写集合都是定理的假设。

**任意程序的下界。** 每个点至少两写。恰写两次的点称为直接完成，第一次必将两主槽变成相同内容。记暂时失去的原符号为 $`\alpha_i`$，其他点也任选 $`\alpha_i\in\{x_i,y_i\}`$。把某时刻全部缓冲作为原文的确定函数 $`W`$，给点 $`i`$ 的标签取

~~~math
c_i=W(e_{\alpha_i}),
~~~

其中 $`e_{\alpha_i}`$ 是只有该位置为 1 的原文。固定一次公开程序后，这些测试输入走同一操作次序。直接点 $`i`$ 的复制刚完成时，若某邻居 $`j`$ 与其标签相同，比较原文 $`e_{\alpha_i},e_{\alpha_j}`$。两份可见主槽均为零，其余点校验均为零，缓冲相同。同名或交叉读者中必有一个看到的边校验也完全相同，却要读出不同原文，矛盾。因此直接点一定被服务。物理缓冲每写一次至多改一行标签，未服务者至少各多一次主写。

**任意标签路径的上界。** 实际第 $`\ell`$ 个缓冲写

~~~math
Z_\ell=\sum_i c_{\ell i}p_i .
~~~

这可直接由只读校验算出。点 $`i`$ 被服务时，依次完成其两个直接写入。两主槽暂时重复的那一步，读者从边校验得到 $`p_i+p_j`$，用缓冲消去已知项得到 $`c_ip_i+c_jp_j`$。标签不同，故至少一行给出独立方程，解出 $`p_i,p_j`$。再用保留的主位和边校验恢复四个原位。写者可用固定 $`p_i`$ 完成第二写。其他点的主槽此时仍可逆，读者不受影响。每点只选一个服务时刻，余点三写，最后清空。 $`\square`$

<a id="binary"></a>

## 4　二元系统的最少写入只差一项判定

取 $`q=2`$，缓冲容量暂不限。令 $`\Delta(G)=\min_R D_R(G)-2d`$， $`H=\lceil\log_2\chi(G)\rceil`$， $`\chi`$ 为色数。

**定理 3。** $`\Delta(G)\in\{2H-1,2H\}`$。若 $`H\ge2`$ 且 $`d\gt2H-1`$，取较小值当且仅当能把顶点分成至多 $`2^{H-2}`$ 组，并在每个诱导子图上用两次二元划分，使每个点至少在一次划分中与全部组内邻居分开。 $`d\le2H-1`$ 时全用三写已够。 $`H=1`$ 时附加费为 2。

### 4.1　给行的变化记账

把一种合法染色用 $`H`$ 位表示，装入、清空各 $`H`$ 写给出上界。为证下界，设一条路径实际用过 $`r\ge1`$ 个非零缓冲地址，共 $`w`$ 写，令 $`z=w-2r`$。每行在首次非零前延用首个非零值，在最后清零后延用最后一个非零值。替代原来全零的一行不会消除任何已经成立的区别。得到至多 $`z+1`$ 个版本，相邻至多改一行，允许重复补足。反向任何这样的版本串用 $`2r+z`$ 写以内就可实现。

给每个得到服务的点选**一个**见证版本，未服务点取全部版本之后。删去两端均未服务的边得 $`G'`$。则

~~~math
\chi(G')\le 2^r+z\,2^{r-1}.
\tag{2}
~~~

从初版到见证版为止，若没有某次中途行写入将该点的这一位写为 1，记录初版标签。否则记录最后一次写 1 的更新序号和写后其余 $`r-1`$ 位。同记录的两点从该记录时起到较早见证时止，后续写入都只能在同一地址写 0，故在该见证时标签相同。它们在 $`G'`$ 里不能相邻。这就给出 (2)。

令 $`a(2h)=2^h,\ a(2h+1)=3\cdot2^{h-1}`$， $`h\ge1`$。对固定 $`w`$，(2) 不超过 $`a(w)`$。代入 $`r=\lfloor w/2\rfloor-j`$，分别用 $`1+j\le2^j`$ 和 $`2j+3\le3\cdot2^j`$。若有未服务者，除一个外各补一个新色，得

~~~math
\chi(G)\le a(w)+|U|-1\le a(w+|U|-1).
~~~

最后一步用相邻 $`a`$ 至少增 1。若从未启用缓冲，则附加费 $`d`$ 且 $`\chi\le d\le a(d)`$。因 $`\chi\gt2^{H-1}`$，附加费不能低至 $`2H-2`$。 $`H=1`$ 时，无孤点且缓冲启停至少两写，单独得到下界 2。

### 4.2　四个版本为什么可以压成两个

设 $`d\gt2H-1`$ 且达到附加费 $`2H-1`$。上面加强一档的估计排除任何未服务点。此时 $`w=2H-1`$。若 $`1\le r\le H-3`$，(2) 至多为 $`7\cdot2^{H-4}\lt2^{H-1}`$，故只有 $`r=H-1`$ 的两版，或 $`r=H-2`$ 的四版。

四版时，按每点的见证在前两版还是后两版，分为两组。改用一位静态组号、各组两版间不动的 $`r-1`$ 位及一位更新位。组间由组号区别，组内两版重现原来的标签。两组原来改的行可以不同，因为新行允许对各顶点分别定系数。若两版相同任选一行作为更新位。这样只需 $`H-1`$ 行和两版，仍在原预算内。再按其中 $`H-2`$ 个静态位分组，即得定理的证书。反向按组号和两次划分直接生成路径。 $`\square`$

**例。** 五环按环序使用 $`00101,01001`$，分别服务 $`3,4,5`$ 和 $`1,2,5`$。一格先写 $`p_3+p_5`$，改为 $`p_2+p_5`$，最后清空，总计 13 写。若所有校验只能预装一次、期间不变，至少 14 写。一格的任意二分都有同色边，其两个端点都不能直接完成。两格静态染色可达 14。将 $`2^{H-2}`$ 个五环互相加全边，组间用静态位区分，可在每个 $`H\ge2`$ 达到较短端。

<a id="complexity"></a>

## 5　判定给定写入费是否够用

图同态 $`G\to F`$ 指把每条边映到一条边的顶点映射。令八点图 $`L`$ 的顶点为 $`(z_1,z_2,t)\in\{0,1\}^2\times\{1,2\}`$，两点相邻当且仅当二者在彼此选定的时刻标签都不同。 $`J_h`$ 是 $`2^{h-1}`$ 个 $`L`$ 的完全联结，即不同副本之间全加边。对 $`h\ge1`$，定理 3 给出

~~~math
\begin{aligned}
\Delta(G)\le2h &\iff \chi(G)\le2^h,\\ \Delta(G)\le2h+1 &\iff d\le2h+1\quad\text{或}\quad G\to J_h .
\end{aligned}
~~~

第二式中，映射直接给出静态组号、两版标签和见证时刻。若 $`\chi\le2^h`$，每个 $`L`$ 至少含一条边，足以容纳这些颜色。若 $`\chi\gt2^{h+1}`$，预算不足。中间范围恰用第 4.2 节。由五环的两次划分， $`L`$ 接受五环同态，因而非二部。由 [Hell–Nešetřil 固定目标图同态定理](https://www.sciencedirect.com/science/article/pii/009589569090132J)，固定任一奇数附加预算至少 3 时，判定均为 NP 完全。可先去掉孤点再补若干不交边，排除小图例外。偶数预算至少 4 时由固定色数判定得到同样结论。

**定理 4（连容量也固定）。** 二元系统对每个固定 $`R\ge1`$、固定 $`c\ge3`$，判定 $`D_R(G)\le2d+c`$ 是 NP 完全的。

证明。固定实际行数 $`r\le R`$、中途更新的地址串及长度 $`z`$， $`2r+z\le c`$。构造一个不含自环的有限目标图。每个顶点记录 $`r`$ 个初始位、随后 $`z`$ 个写入位及某一版本作为见证。两记录能相邻当且仅当在两者各自的见证版都给出不同标签。因此给所有点服务等价于向某个这类目标图存在同态。

只有有限多个候选，含一格两版的非二部图 $`L`$。先合并同态等价类，再按同态方向选一个极大的非二部目标 $`F`$。给定要测是否映入 $`F`$ 的图 $`G_0`$，去掉孤点，与 $`F`$ 作不交并，再复制 $`c+1`$ 份。若 $`G_0\to F`$，同一版本串足以服务全部。若写入预算内可行，至多 $`c`$ 点未服务，至少一份完好。其上 $`G_0,F`$ 同时映入某目标 $`F'`$，后者也非二部，由极大性 $`F'\to F`$。故 $`G_0\to F`$。这是从固定非二部目标图同态的归约，标签路径和未服务清单又是多项式可核的证书。 $`\square`$

$`R=0`$ 时只需检查 $`d\le c`$。 $`R\ge1,c=2`$ 时等价于二部判定。上述复杂性针对由图明确生成的目录，即使允许非线性中间函数，(1) 也保证不必把任意函数真值表写进证书。

<a id="clique"></a>

## 6　完全图，格数和每格容量都有限

恢复 $`q=2^a`$。完全图上，一个点可被服务恰好要求它的标签在某一版只出现一次。

**定理 5。** 令 $`C_r=(q-1)q^{r-1}`$。对 $`R\ge0`$，

~~~math
D_R(K_d)=2d+\min\left(\{d\}\cup\{f_r(d):1\le r\le R\}\right),\qquad
f_r(d)=
\begin{cases}
2r,&d\le q^r,\\ 2r-1+\lceil d/C_r\rceil,&d\gt q^r .
\end{cases}
\tag{3}
~~~

**上界。** $`d\le q^r`$ 时用静态不同标签。否则用 $`r-1`$ 个静态域元把点尽量均匀分入 $`q^{r-1}`$ 组，每个版本在每组至多选 $`q-1`$ 个尚未完成的点，各赋不同非零末位，其余末位为零。用 $`\lceil d/C_r\rceil`$ 版足够，每次只改最后一行。再与完全不用缓冲比较。

### 6.1　连续版本能服务多少个不同的点

用第 4.1 节的首尾延续，把实际用 $`r`$ 行的路径写成 $`k'=w-2r+1`$ 个版本。若 $`k'\ge2`$，我们证明

~~~math
\#\{\text{曾得到服务的不同顶点}\}\le k'C_r .
\tag{4}
~~~

每个曾被服务的点**只指定一个**见证版本。把连续版本切成长度二或三的段，所以只须分别计两版和三版。相邻相同时任选一个更新地址。

**两版。** 按不动的 $`r-1`$ 位分组。若一组至多 $`q`$ 人，两版合计不超过 $`q\le2(q-1)`$。若超过 $`q`$ 人，每版最多 $`q-1`$ 个单例。三版若两次写同一行，同理合计至多 $`3(q-1)`$。

**三版改不同的两行。** 固定不动的 $`r-2`$ 位，按中版的这两位排成 $`q\times q`$ 格。旧版到中版保留列号，中版到末版保留行号。要证每张表合计至多 $`3q(q-1)`$ 人。

先设 $`q\ge4`$。每列旧版与中版获指派的人合计至多 $`2(q-1)`$。若末版不超过 $`q(q-1)`$，结论已得。否则有一行至少 $`q`$ 人指派给末版。此行恰有 $`q`$ 人且全部指派给末版，否则末版不可能出现 $`q`$ 个单例。对任一列，旧中两版若合计达到 $`2(q-1)`$，因其超过 $`q`$，各版必恰有 $`q-1`$ 个。中版这 $`q-1`$ 人各独占一格，均不在刚才那一行。留给旧版 $`q-1`$ 人的唯一剩格便落在这一行，矛盾。因此每列合计至多 $`2q-3`$，总数至多 $`q(2q-3)+q^2=3q(q-1)`$。

再设 $`q=2`$。只需考虑组内至少七人。每一版最多三个单例。若中版至少两个单例，两个相邻版本对能服务的人各至多四个，两集合交集含中版全部单例，合计至多六个。中版无单例也显然。若恰有一个中版单例，要到七人，旧版和末版各须额外贡献三个不同的人。旧版的三人按保留列号分配，必有一列恰两人且都是这批新贡献，故该列不能包含中版单例。末版同理必有一行恰两人且避开中版单例。该行、该列合起来覆盖原单例以外的其余三格，总人数至多 $`2+2+1=5`$，矛盾。这样证得 (4)。

### 6.2　合并费用

当 $`d\gt q^r`$ 时，单版至多服务 $`q^r-1`$ 人，附加费至少 $`2r+d-q^r+1`$。它不小于 (3) 的第二行，因为在 $`d=q^r+1`$ 处右侧的上取整至多 3，以后每增一人最多增一。若有至少两版，附加费至少

~~~math
2r+k'-1+(d-k'C_r)_+\ \ge\ 2r-1+\lceil d/C_r\rceil .
~~~

当 $`d\le q^r`$ 时只用启停下界。对实际使用的 $`r`$ 取最小即得。 $`\square`$

例如 $`K_6`$，每格四元、一格缓冲，两版可使 18 写降到 15 写。二元一格对任何 $`K_d`$ 都需 $`3d`$ 写。若把各点的目标改为 $`(x_i+y_i,x_i)`$，只需 $`2d`$ 写。两种目标都改动 $`2d`$ 个槽，按每对主槽作为一个消息看，终态的所有原像分区仍完全相同。

<a id="cover"></a>

## 7　什么时候可以直接套覆盖公式？

另取两个主槽 $`(x,y)`$，目标 $`(y,x)`$。无只读副本，强制每槽直接写一次。 $`L`$ 个读者都可见主槽，备用槽 $`j`$ 只对 $`F_j`$ 中的读者可见。要求每步至少有 $`r`$ 个读者可恢复两位。令 $`\tau_r`$ 为覆盖至少 $`r`$ 人的最少备用槽数，不可行取无穷。写者有权使用已启用的备用数据。

若 $`1\le r\le L`$，主槽相同的中间一刻，每个合格读者须能看到至少一个补充数据符号。用同一个 $`x+y`$ 写入选出的各槽即可。若写完即生效，费用恰为 $`2+2\tau_r`$。若每个槽另有必须独立写入的有效标志，启用时先写数据再置标，退出时先撤标再清空，费用恰为 $`2+4\tau_r`$。标志的时序与数据无关，不能拿来传值。

**零保护边界。** 直接取 $`\tau_0=0`$ 会错误地预言两写。即使没有读者，第一写后写者自己也必须能找回丢失的位。

| $`r=0`$ 的物理规则 | 最少总写入 |
|---|---:|
| 无可存取的备用槽 | 不可达 |
| 有一格，写完即生效 | 4 |
| 写者也须置标后才可读备用槽 | 6 |
| 读者受标志约束，写者可读未置标的数据 | 4 |

表中有槽的各行均要求终态清零，标志也复位。若允许重复主写，三写异或交换始终可用且最优。若允许原子同时交换，另一个目录下只要两次符号写入或一个事务。与[第十篇](./10-reconfiguration-and-repair.md)相同的数式来自具体的启用规则。

<a id="online"></a>

## 8　同一行能服务全部请求，为什么事前仍可能写不对？

回到二元图目录。图为 $`T\ge1`$ 个不交的 $`K_p`$， $`p\ge3`$。每阶段在新的分量揭晓一个指定顶点，只许交换它的主槽和操作公共缓冲，下一阶段的要求稍后才公开。读者始终按第 3 节的权限。只有一格缓冲，可以保留到下阶段，持有一条非零函数跨一次阶段边界另付 $`\lambda\ge0`$，最后清空。程序可依先前请求调整，但同一请求和内部随机币下的公开操作不随原文值变化。

**定理 6。** 事前全知、确定程序最坏、随机程序对事先固定序列的最坏期望费用，分别是

~~~math
\begin{aligned}
D_{\rm off}&=2T+\min\{T,2+(T-1)\lambda\},\\ D_{\rm det}&=3T,\\ D_{\rm rand}&=2T+\min\{T,2+(T-1)(1-1/p+\lambda)\}.
\end{aligned}
\tag{5}
~~~

证明。一条既有二元缓冲在同一个分量至多准许一个点不换缓冲直接完成。若两点都有这种可能，分别选其可能暂失的一位，再选第三点的一位。按第 3.1 节的单位原文检验，这三个输入的缓冲值要两两不同，二元时不可能。这个结论也允许缓冲函数非线性。

设 $`I`$ 指示是否曾使用缓冲， $`N`$ 为非零持有的边界数， $`N\le(T-1)I`$。每阶段至少两写。若阶段开始时没有能直接服务的缓冲，至少还要多写一次主槽或写一次可用的非零缓冲。曾启用缓冲还必须付最后清空的一写，不能拿这次清空来填前述缺口。事前全知时额外费至少 $`T-N+I+\lambda N`$，全程只预装一个正确校验或全用三写即可取最小。确定程序总可在每阶段挑一个未获服务的点，这给出一条可事后固定的坏序列。

对随机程序，将各分量请求独立均匀抽取。条件于过去，原有缓冲成功服务下一请求的概率至多 $`1/p`$。期望额外费至少 $`T+\mathbb E I+(\lambda-1/p)\mathbb E N`$。平均下界给某条固定序列的下界。上界在第一次见到请求后，为它安装正确校验，同时对未来每个分量独立均匀猜一个点，给这些点标签 1，其余标签 0。猜中两写，猜错三写，缓冲不变，最后清空。与不用缓冲取小得 (5)。 $`\square`$

$`p=3,T=7`$ 时，持有免费给出 16、21、20。持有费 $`1/3`$ 时依次为 18、21、21。若下一请求可根据已经公开的随机操作来挑选，随机程序也只能保证 21。

<a id="verify"></a>

## 9　独立复算

以下 Python 3.10+ 程序可分段运行，保留断言。第一段在四个比特的线性状态图中广度优先搜两种终态，随后枚举二、三维可逆终矩阵和一个冗余初矩阵的全部满秩终态。对每个顺序直接搜索是否存在一套达到峰值秩亏的共同校验。输出为状态图距离分布、两目标距离，随后是各峰值的顺序数及最优顺序对应的矩阵数。

~~~python
from collections import Counter,deque
from itertools import product,combinations,permutations
def rank(M):
    tab={}
    for u in M:
        while u:
            if u.bit_length() not in tab:
                tab[u.bit_length()]=u;break
            u^=tab[u.bit_length()]
    return len(tab)
base=(1,2)
Q=[(x,y) for x,y in product(range(16),repeat=2)if rank([x,y,4,8])==rank([x,y,5,10])==4]
ans={base:0}
q=deque([base]);e=0
while q:
    u=q.popleft()
    for v in Q:
        if sum(x!=y for x,y in zip(u,v))==1:
            e+=1
            if v not in ans:ans[v]=ans[u]+1;q.append(v)
print('dist',len(Q),e//2,sorted(Counter(ans.values()).items()),ans[3,1],ans[2,1])
def common(M,N,order,n):
    K=[]
    for j in range(len(order)):
        rows=[N[i] if i in order[:j+1] else M[i] for i in range(len(M))]
        K.append([x for x in range(1,1<<n) if all((x&m).bit_count()%2==0 for m in rows)])
    r=max([len(k).bit_length() for k in K]+[0])
    if r:
        union=set(x for k in K for x in k)
        assert any(all(any((x&y).bit_count()%2 for y in c)for x in union) for c in combinations(range(1,1<<n),r))
    return r
for n in (2,3):
    M=[1<<j for j in range(n)]
    a=Counter();b=Counter()
    for N in product(range(1,1<<n),repeat=n):
        if rank(N)!=n:continue
        vals=[common(M,N,O,n) for O in permutations([j for j in range(n)if M[j]!=N[j]])]
        a.update(vals);b[min(vals)]+=1
    print('buffer',n,sorted(a.items()),sorted(b.items()))
n=2
M=[1,2,1];vals=Counter()
for N in product(range(4),repeat=3):
    if rank(N)!=n: continue
    for O in permutations([j for j in range(3) if M[j]!=N[j]]):
        vals[common(M,N,O,n)]+=1
print('redundant',sorted(vals.items()))
assert (ans[3,1],ans[2,1])==(2,3)
~~~

~~~text
dist 36 108 [(0, 1), (1, 6), (2, 16), (3, 13)] 2 3
buffer 2 [(0, 5), (1, 4)] [(0, 5), (1, 1)]
buffer 3 [(0, 226), (1, 528)] [(0, 121), (1, 47)]
redundant [(0, 92), (1, 44)]
~~~

第二段直接枚举两个相邻点时单格二元函数的 65,536 个真值表。每个点任选暂失的方向，共四个方向，逐原像检验同名和交叉两位读者。再以四元域核对线性反向实现，用一格的分组大小枚举单例上限。末段的 1,608 组参数比较由版本容量得出的费用下界与构造公式，未穷举任意大图的物理程序。

~~~python
from itertools import product,combinations
from collections import Counter
def mul(a,b):
    ans=0
    while b:
        if b&1:ans^=a
        b>>=1;a=(a<<1)^(7 if a&2 else 0)
    return ans
assert all({mul(a,b) for b in range(4)}==set(range(4)) for a in range(1,4))
X=list(product((0,1),repeat=4))
def seen(x,i,h,cross):
    a,b=x[2*i],x[2*i+1];v,w=x[2-2*i],x[3-2*i]
    if cross:v,w=w,v
    return (b if not h else a,a^v,b^w)
def fibers(i,h,cross):
    c={}
    for j,x in enumerate(X):
        c.setdefault(seen(x,i,h,cross),[]).append(j)
    assert len(c)==8 and all(len(l)==2 for l in c.values())
    return list(c.values())
checks={(i,h,c):fibers(i,h,c) for i,h,c in product((0,1),repeat=3)}
t=Counter();imp=0
for f in range(1<<16):
    n=0
    for i,h in product((0,1),repeat=2):
        good=all((f>>a^f>>b)&1 for c in (0,1) for a,b in checks[i,h,c])
        n+=int(good)
        if good:
            u=(f>>(1<<(3-2*i-h)))&1
            for e in (0,1):
                assert u!=(f>>(1<<(1+2*i-e)))&1
                imp+=1
    t[n]+=1
assert t=={0:65484,1:48,4:4}
print('truth tables',sorted(t.items()),imp)
X=list(product(range(4),repeat=4));put=Counter()
for a,b in product(range(4),repeat=2):
    for i,h,c in product((0,1),repeat=3):
        f={(seen(x,i,h,c),mul(a,x[0]^x[1])^mul(b,x[2]^x[3])) for x in X}
        assert (len(f)==256)==(a!=b)
        put[len(f)]+=1
print('GF4',sorted(put.items()))
# One row over GF(4), d=3,...,8. Union of singleton sets in one to three versions.
for d in range(3,9):
    best=[0,0,0]
    def parts(t,u,L=()):
        if not t:
            yield L;return
        for a in range(min(t,u),0,-1):
            if len(L)<4:yield from parts(t-a,a,L+(a,))
    single=set()
    for p in parts(d,d):
        n=p.count(1);single.update(sum(1<<j for j in x)for x in combinations(range(d),n))
    cur={0}
    for j in range(3):
        cur={x|y for x in cur for y in single}
        best[j]=max(x.bit_count() for x in cur)
    assert best==[d if d<=4 else min(d,3*j) for j in range(1,4)]
    print('clique',d,best)
# independent finite price minimization, includes static and all unserved vertices
count=0
def big(d,q,R):
    choices=[d]
    for r in range(1,R+1):
        C=(q-1)*q**(r-1)
        for j in range(1,d+1):
            cap=(d if d<=q**r else q**r-1)if j==1 else j*C
            choices.append(2*r+j-1+max(0,d-cap))
    return min(choices)
for q,d,R in product([2,4,8,16],range(2,69),range(0,6)):
    guess=min([d]+[2*r if q**r>=d else 2*r-1+(d+(q-1)*q**(r-1)-1)//((q-1)*q**(r-1))for r in range(1,R+1)])
    assert guess==big(d,q,R)
    count+=1
print('capacity',count)
~~~

~~~text
truth tables [(0, 65484), (1, 48), (4, 4)] 128
GF4 [(64, 32), (256, 96)]
clique 3 [3, 3, 3]
clique 4 [4, 4, 4]
clique 5 [3, 5, 5]
clique 6 [3, 6, 6]
clique 7 [3, 6, 7]
clique 8 [3, 6, 8]
capacity 1608
~~~

第三段对二至六点的全部无孤点编号图，分别从两次二分可服务的点集和到八点图的同态检验。输出各尺寸的图数及可用两版服务全体的图数。最后对是否持有校验作两状态递推，验证 (5)。

~~~python
from itertools import combinations,product
from fractions import Fraction as F
def down(masks,e):
    good=bytearray(1<<e)
    for x in masks: good[x]=1
    for x in range((1<<e)-1,0,-1):
        if good[x]:
            y=x
            while y:
                b=y&-y
                good[x^b]=1
                y-=b
    return good
total=0
for d in range(2,7):
    E=list(combinations(range(d),2));e=len(E)
    pos=[sum(1<<i for i,(u,v) in enumerate(E) if j==u or j==v) for j in range(d)]
    # generate all graphs admitting a homomorphism to 8-node target L by edge-constraint positions
    # quotient target by fixing binary values at the last vertex and its service time
    # classify 2 versions with explicit service schedule
    cut=[sum((s>>i&1 ^ s>>j&1)<<v for v,(i,j) in enumerate(E)) for s in range(1<<(d-1))]
    pre=set()
    for s in range(1<<(d-1)):
        m0=sum(1<<v for v,(i,j) in enumerate(E) if (s>>i&1) and (s>>j&1))
        m1=sum(1<<v for v,(i,j) in enumerate(E) if not((s>>i&1) or (s>>j&1)))
        for x,y in product(cut,cut):
            pre.add((m0|y)&(m1|x))
    allowed=down(pre,e)
    count=num=0
    for g in range(1<<e):
        if not all(h&g for h in pos):continue
        num+=1
        # direct brute force test all 1/2-cut patterns via sets of covered vertices
        bits=set()
        for u in cut:
            b=sum((not(h&(g&~u)))<<j for j,h in enumerate(pos))
            bits.add(b)
        z=any(x|y==(1<<d)-1 for x in bits for y in bits)
        assert z==bool(allowed[g])
        count+=z
    total+=num
    print(d,num,count)
assert total==28263
def solve(p,T,fee,mode):
    V=(F(0),F(1))
    prob={'off':F(1),'worst':F(0),'iid':F(1,p)}[mode]
    for _ in range(T):
        nxt0=min(1+V[0],1+min(1+V[0],fee+V[1]))
        c=min(1+V[0],fee+V[1])
        hit=c
        miss=1+c
        V=nxt0,prob*hit+(1-prob)*miss
    return V[0]
for p,T,fee,mode in product(range(3,9),range(1,13),[F(0),F(1,16),F(1,3),F(7,10),F(1)],['off','worst','iid']):
    pr={'off':F(1),'worst':F(0),'iid':F(1,p)}[mode]
    got=solve(p,T,fee,mode)
    assert got==min(T,2+(T-1)*(1-pr+fee)),(p,T,fee,mode,got)
print("online",6*12*5*3)
~~~

~~~text
2 1 1
3 4 3
4 41 22
5 768 237
6 27449 3961
online 1080
~~~

<a id="scope"></a>

## 10　已有模型和本篇的适用范围

- [Gadouleau 与 Riis](https://arxiv.org/pdf/1111.6026#page=13)研究逐寄存器计算与置换。[Cameron、Fairbairn 与 Gadouleau](https://arxiv.org/pdf/1310.6009#page=4)研究有限域上的逐行更新。[Bridoux](https://arxiv.org/pdf/1803.00438#page=6)给出固定顺序与混淆图染色之间的关系。第 2 节的构造允许初末主存有冗余，并把持续可读与末态清空一起计价。
- [Byrne 与 Calderini](https://arxiv.org/pdf/1506.00785#page=7)讨论带编码旁信息的索引编码。[Maturana 与 Rashmi](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.ITCS.2020.66)研究编码转换与访问费用。这里的额外要求是每次单槽提交后，各读者在自己的可见范围内都要能恢复。第 3 节的归约需要两个方向的构造，单凭某个静态矩阵的秩得不出路径长度。
- [固定目标图同态的复杂性结论](https://arxiv.org/pdf/1904.03214#page=1)用于第 5 节。固定一条路径后，可以逐行核对是否只动一个地址，并沿每条边检验服务时刻。找到最优路径的工作不能记为零。

对二元图的线性实现，写一行公共校验最多需要读取 $`d`$ 个 $`p_i`$。若分别通告每一步的地址和原文系数行，一种直接表示至多用 $`\lceil\log_2(2d+R)\rceil+2d`$ 位。预排时可另行压缩。缓存 $`S(C)`$ 后可以直接判断新请求能否被服务，改行后则至少要重新确认可能受影响的边，或者另有增量证书。

隐藏版本时，两种可逆表示 $`(x,y)`$ 与 $`(x+y,y)`$ 都可给出读数 $`(0,1)`$，对应原文却不同。允许根据原文选地址、跨步私存值、向读者隐藏版本、更换必须获得服务的读者或成本单位，都会改变可执行集合。对这些目录，本文没有给出统一最短距离。
