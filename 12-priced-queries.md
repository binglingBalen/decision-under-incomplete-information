# 第 12 篇　单价有限，改价能省多少次询问？

**从布尔格的链到一次报价能传回的信息**

研究稿 v0.1 · 2026-12-27 · [研究目录](./README.md) · [带编号恢复](./09-labelled-recovery.md) · [费用与观察](./11-observation-and-prices.md) · [近似报价](./16-approximate-quotes.md)

从四种资源中选一组，要求达到给定的保护水平。报价方知道哪些组达标，购买方只知道多买不会坏事、空组不行、四种全买一定行。每次可以给四种资源分别定价，但只能用 1、5、9 三档。报价方只报**最低总价**，不告诉你选了什么。

要认出全部达标组，把价格表一次排好，最坏需要 **8 问**。可以看了回答再改价，只需 **6 问**。如果换到更大的系统，固定同一份已知信息和同一门槛，两种做法甚至会相差指数倍。关键在于哪些集合能同时被一个数字区分，哪些集合在前面几次回答后已经不必再查。

[问题](#model) · [三档价格](#three) · [限价与误差](#chains) · [临界单价](#critical) · [通信](#bits) · [两层精确解](#two) · [放宽门槛](#slack) · [指数差](#exp) · [复算](#verify) · [边界](#scope)

<a id="model"></a>

## 1　同一份已知信息，允许哪些答案？

令 $`M=[m]`$， $`m\ge k\ge2`$， $`t=k-1`$。任一组 $`J`$ 的覆盖量为

~~~math
F(J)=\sum_{A\cap J\ne\varnothing}q_A,\qquad
q_A\ge0,\quad \sum_{A\subseteq M}q_A=1 .
~~~

把质量 $`q_A`$ 理解成被 $`A`$ 中任意一项保护的一类对象。空支撑始终漏保。已知表 $`h(M\setminus J)=1-F(J)`$ 覆盖所有 $`|J|\ge k`$ 的组。每个 $`k`$ 元组都漏保 $`d`$，要求 $`F(J)\ge |J|(1-d)/k`$ 对 $`|J|\le k`$ 成立。

这来自[第九篇定理 1](./09-labelled-recovery.md#criterion)。在独立公平比特、等率、有限块、零错填、任意 $`k`$ 份恰在率与擦除取等处的模型里， $`q`$ 可以取成翻转一位时发生变化的消息编号集的分布。满足上述条件的每组有理质量都能由某一有限块编码实现。有限批构造可取共同块长。**当收到的消息少于 $`k`$ 份时，本文仍然度量影响，不能把它直接解释成能读出的原位。**

门槛 $`0\le\varepsilon\le1`$ 已知。目标是识别整个向上封闭族

~~~math
\mathcal A=\{J:F(J)\ge1-\varepsilon\}.
~~~

单价 $`p_i\gt0`$， $`p(J)=\sum_{i\in J}p_i`$。一次只问 $`v(p)=\min_{J\in\mathcal A}p(J)`$。无解时返回独立符号 $`+\infty`$。若按[第十一篇的开关模型](./11-observation-and-prices.md#quotes)计实际执行费，先从 $`2+4v`$ 减 2 再除以 4，下文误差也按 $`v`$ 的单位计。

预排须在收到任何回答之前，一次锁定全部价格向量及各问的量化器（如有），包括每道分箱边界。允许依已有回答提前终止，不能改动后续分箱。改价程序可依此前回答同时选择下一问的价格及量化器。两者均用确定程序，对每个合法输入和允许的每串回答都须正确。计最坏询问次数。预排允许早停，按最坏长度补齐后仍是一张固定表。给定已知表和门槛，先优化程序，再对未知实现取最坏。第 2 至 6 节再对已知表和门槛取最坏，第 7、8 节固定二者。

空组的答案已知。若 $`\varepsilon\lt d`$，每个小组都包含在某个失败的 $`k`$ 元组里。若 $`\varepsilon=1`$，所有组都合格。以下主要处理 $`d\le\varepsilon\lt1`$，未知集合只在第 1 至 $`t`$ 层。记

~~~math
T=\sum_{j=1}^t\binom mj,\quad
r=\min(t,\lfloor m/2\rfloor),\quad W=\binom mr,\quad \mu=T/W .
~~~

**引理 1（同表实现）。** 在 $`h\equiv d=0,\ \varepsilon=0`$ 的同一个问题里，排除空集、包含全部 $`k`$ 元组的每个向上封闭族都能出现。

证明。给 $`M`$ 质量 $`1-1/k`$，其余 $`1/k`$ 均分到各极大失败集的补集，重合时相加。每个极大失败集的大小至多 $`t`$。任何非空小组仅靠全集质量已满足容量，每个 $`k`$ 元组命中全部支撑。一个组漏保正质量当且仅当它包含于某个极大失败集。应用第九篇的构造即可。后文用这张表作最坏输入，故结果也适用于只假设单调性的抽象模型。 $`\square`$

<a id="three"></a>

## 2　三个价位的精确答案

**定理 1。** 价格取自 $`\{1,m+1,2m+1\}`$，回答精确。预排和改价的最少询问数分别为

~~~math
P=\sum_{\substack{1\le j\le t\\j\equiv t\pmod2}}\binom mj,\qquad A=W .
\tag{1}
~~~

两者的最坏值在引理 1 的同一表和门槛上达到。特别地， $`m=k`$ 趋于无穷时 $`P/A\sim\sqrt{\pi m/8}`$。

### 2.1　只差一个集合的两个世界

对每个未知集合 $`S`$，先让失败集恰为 $`S`$ 的全部子集，再只将 $`S`$ 改为合格。引理 1 保证两个世界都存在。第一次的最小值是 $`o(S)=\min_{i\notin S}p_i`$，第二次为 $`\min(o(S),p(S))`$。故预排必须对每个 $`S`$ 至少有一次

~~~math
p(S)\lt o(S).
\tag{2}
~~~

反过来，只要 (2) 成立，就能在**任一**向上封闭族中用 $`v(p)\le p(S)`$ 判定 $`S`$ 合格。因为任何更便宜或同价的见证都包含在 $`S`$ 内。打平时只返回数值，无法识别新增的并列最小组。

满足 (2) 的组必为从最低价开始取若干完整价层的前缀。三档至多给两个非空真前缀。若同时给两个，第二个只能比第一个多一项，两项中价已超过最高价。任一相邻嵌套对又都可以赋内层价 1、新项价 $`m+1`$、外部价 $`2m+1`$。所以一次最多覆盖一个与 $`t`$ 同奇偶的集合。

将只差编号 1 的组全部配对，剩下 $`\{1\}`$ 和不含 1 的顶层组。若 $`t`$ 为奇数，较小一侧的偶层都已配到。若为偶数，从 $`\{1\}`$ 出发依次加入 $`2,\ldots,t+1`$，除最后一次外，每次加入后沿旧匹配翻转编号 1。所得交替路在 $`\{2,\ldots,t+1\}`$ 结束，中途不出未知层。沿路交换匹配边，全部奇层也都配到。每对问一次，未配到的各问一次，达到 (1) 的预排下界。

### 2.2　回答的顺序有价值

改价部分复述[第十一篇定理 3](./11-observation-and-prices.md#quotes)所需的链性质。用二进制串表示组，扫描时将 1 压栈，遇 0 与最近未配的 1 配对。固定配对，自由位置从左至右为若干 0 接若干 1。把自由位置从右到左改成 1，得到端点大小之和为 $`m`$ 的饱和链。各串有唯一配对记录，故得到对称链分解。与未知层相交的链各含恰好一个第 $`r`$ 层的点，共 $`W`$ 条。

按**原链**从短到长处理。一条链上连续三项的两个变化位是 $`00,01,11`$。另一个中间项 $`10`$ 多一对括号，所在链短两项，它的真假已经知道。它真则末项真，假则首项假。按包含关系传播后，当前链至多剩两个相邻未知项，一问即可。

下界让恰好所有大小至少 $`r`$ 的集合为真。每个备择各删一个第 $`r`$ 层集合。沿基准世界的回答走，一问至多排除一个备择，因为只有删除唯一最小解才改变标量。得 $`A\ge W`$。最后的渐近式由二项式奇偶和、中心二项式的 Stirling 估计得到。 $`\square`$

<a id="chains"></a>

## 3　整数单价、读数误差和一条链的价格

单价可选 $`1,\ldots,B`$。收到实数 $`y`$，满足 $`|y-v(p)|\le\eta`$。误差可以相关，每次都要对全部合法回答正确。令 $`a=\lfloor2\eta\rfloor+1`$。若只回 $`b`$ 位，另按第 1 节的时序规定一个至多 $`2^b`$ 档的单调量化器，按有误差的 $`y`$ 分箱。默认不限回传位数。

**定理 2。** 预排最少问数 $`P_B`$ 恰为覆盖所有未知组的最少链数，每条链的大小序列 $`s_1\lt\cdots\lt s_\ell`$ 必须满足

~~~math
(s_1+a)\prod_{i=2}^{\ell}(1+s_i-s_{i-1})\le B .
\tag{3}
~~~

限回传位数时再加 $`\ell\le2^b-1`$。若 $`B\lt t+a`$，即使改价也无法保证完成。以下设 $`B\ge t+a`$，且有位数限制时 $`b\ge1`$。写

~~~math
L=\min\left\{2^b-1,\ 1+\left\lfloor\log_2\frac B{t+a}\right\rfloor\right\}
~~~

（无限制时舍去第一项）。则改价最少问数 $`A_B`$ 与预排满足

~~~math
\max\{W,T/[2(L+1)]\}\le P_B\le W+(T-W)/L,\qquad
W\le A_B\le2W .
\tag{4}
~~~

若 $`B\ge2(t-1+a)`$ 且至少可回两位，则 $`A_B=W`$。

**证明。** 第 2.1 节两个回答区间要不相交，须 $`o(S)-p(S)\ge a`$。否则可用区间交点令两世界的回答相同。价差足够时以 $`y\le p(S)+\eta`$ 判别即可。排序后仍为完整价层前缀。第一组每项最低 1，若已到的前缀总价为 $`V`$，新增一项至少要花 $`V+a`$。加入 $`\Delta`$ 项后，新总价加 $`a`$ 至少变为原来的 $`1+\Delta`$ 倍。最后还要给外项定价。逐层取最低值得到 (3) 并同时达到。连孤立的第 $`t`$ 层集合都买不起时，缺口对每次可能的问价都存在。

单调量化必须把 $`p(S)+\eta`$ 与 $`o(S)-\eta`$ 分开。嵌套两组中前一道间隙的右端不超过后一道的左端，每道都要多一个档。反向按所有左端切分足够。链可以删去重复覆盖的点，任一子链仍能使用原价。

宽度给出 $`W`$ 下界。大小至少 $`\lceil k/2\rceil`$ 的未知集合至少占半数，因较小层 $`j`$ 的宽度不超过 $`k-j`$ 层。每链在此区间首项加 $`a`$ 至少为 $`(t+a)/2`$，每次再增长至少翻倍，故只容纳 $`L+1`$ 项。上界把每条截断对称链切成至多 $`L`$ 项的连续段，长 $`l`$ 的链用 $`\lceil l/L\rceil\le1+(l-1)/L`$ 问。改价时用短链优先，必要时逐项各回一位。若可负担相邻两项，直接同问。 $`\square`$

这里的 $`1,\ldots,B`$ 是完整整数目录。不能把三档无误差结果直接搬过来。取 $`m=k=4`$，仍只许 $`1,5,9`$，但 $`\eta=1`$，于是 $`a=3`$。二元与三元组同问只能用 $`1,1,5,9`$，外部与三元组只差 2，达不到 3。故六个对子和四个三元组必须分开覆盖。单点可用 $`1,5,9,9`$ 配给不同对子，四个三元组各用 $`1,1,1,9`$，预排恰需 10 问。

<a id="critical"></a>

## 4　要恰好只问宽度那么多次，价格需要多高？

**定理 3。** 不限回传位数，设 $`B_*`$ 为使 $`P_B=W`$ 的最小整数上限。统一地有

~~~math
\log_2 B_*=\Theta\big(\log_2(t+a)+\mu\big).
\tag{5}
~~~

若 $`t\ge2,\ T\le2W`$，还有精确式

~~~math
B_*=\max_{1\le j\lt t}(j+a)(1+t-j).
\tag{6}
~~~

特别地， $`k=m`$、无误差时，预排要用 $`2^{\Theta(\sqrt m)}`$ 级别的最大单价才能只问 $`W`$ 次。改价用线性级别就够。最大**数值**与写下这个数所需的位数不同。

**下界。** 至少 $`t+a`$。另有一条链至少含 $`\lceil\mu\rceil`$ 个集合，由 (3) 得 $`B_*\ge(1+a)2^{\lceil\mu\rceil-1}`$。

**上界的匹配构造。** 以宽度为 $`W`$ 的第 $`r`$ 层为中心，取一侧连同中心。按朝向中心的顺序，层宽非减。若这一侧含中心共有 $`U`$ 个点，从中心往外每 $`c=\lceil U/W\rceil`$ 层切一块，最后一块可不足。称含中心的一块为中心块。

1. 其余各块内部从外往里逐层匹配至相邻层。两层间的包含图双正则，较窄层均匀分出单位流，较宽层负载不超过 1，故存在饱和较窄层的匹配。每条链都在本块最靠中心的层结束。所有这些末端合计至多 $`W`$ 个。因为每个末端层向内紧邻的下一整块有 $`c`$ 层，宽度都不小于该末端层，这些整块互不重叠，故末端总量至多 $`U/c`$。
2. 让所有末端、中心块除中心层外的所有点一起作左侧，中心块的所有点作右侧，每点容量 1。中心块内部只许朝中心走一层，末端可连中心块内任一可比点。先把内部需求均匀分流。每个目标层内余量相同，余量合计恰为 $`W`$。再把每个末端的单位流按各层总余量的比例分配，在该层均摊给可比邻居。末端按整层出现，双正则性保证不超载。取二部匹配的整数解。

每条链至多接入一个远块，长至多 $`2c`$，至多一次跨越不相邻层。两侧按共同中心点拼起，得到 $`W`$ 条链。两侧点数合计 $`T+W`$，中心重复一次，故每链长至多 $`2\mu+5`$，至多两次跳层。用 $`t+1`$ 为跳层因子上界，得到

~~~math
B_*\le (t+a)(t+1)^2\,2^{\lceil2\mu+4\rceil}.
~~~

这证明 (5)。若 $`T\le2W`$，最宽层可取顶层 $`t`$。否则两个相邻层宽度之和已超过峰宽（奇数维有两个同宽峰），与总量矛盾。每个低层点都须与某个顶层点同链，只取这两点得 (6) 的下界。把全部低层点分流给包含自己的顶层点，每个顶层点负载 $`(T-W)/W\le1`$，取整数匹配得到上界。此式只用两位回传。 $`\square`$

<a id="bits"></a>

## 5　问几次与回答多少位

预排时所有问的单调量化都随价格一起事前锁定，按各问字母表大小之积的二进制对数收费。先不利用不同问之间不可能出现的答复组合。

**命题 4。** 当 $`B\ge(1+a)2^{t-1}`$ 且不限单问位数时，预排最小字母表积为

~~~math
\prod_{j=1}^W(1+l_j),\qquad
l_j=\#\{1\le i\le t:\tbinom mi\ge j\}.
~~~

一般可识别条件下，预排最低回传费为

~~~math
\Theta\left(W\log_2(1+\mu)+\frac TL\log_2(1+L)\right).
\tag{7}
~~~

改价的最坏回传费为 $`\Theta(W)`$，沿路径逐问收费。对 $`k=m`$ 和充分大的 $`B,b`$，即使问数都能取 $`W`$，最低回传费仍差 $`\Theta(\log m)`$ 倍。

证明。分派每个未知点给一个覆盖它的问。长 $`l`$ 的链要 $`1+l`$ 档。任意最长的 $`j`$ 条链共覆盖至多 $`\sum_i\min(j,\binom mi)`$ 个不同点。截断对称链按长度降序同时达到所有部分和上界，长度就是 $`l_j`$。对两列补零，用主序与 $`\log(1+x)`$ 的凹性得乘积下界。给定的价格足以读出每条链，因为跨 $`d'`$ 层只需因子 $`1+d'\le2^{d'}`$。

令 $`h_0`$ 为宽度至少 $`W/2`$ 的层数。层宽对数凹，从峰向两侧各走 $`h_0`$ 层就至多剩一半，之后同长区间的比值不增。分块求和得 $`T\le5h_0W`$。故至少一半的对称链长不小于 $`\mu/5`$，给出 (7) 第一项。高半层至少 $`T/2`$ 点，每问所分派的高半层点数 $`x\le L+1`$，用 $`\log(1+x)/x`$ 递减得第二项。两项的最大值与和只差常数。把链切成 $`L`$ 项整段和至多一个尾段，整段数至多 $`T/L`$，尾段用凹性即得上界。逐问向上取整只改常数。

改价时令第 $`r`$ 层任意取值，其下全假、其上全真。有 $`2^W`$ 种输入，决策树最坏路径的字母表积至少这么大。逐点回一位至多 $`2W`$ 位。若还要求同时只问 $`W`$ 次，且 $`B\ge\max(t+a,2(t-1+a)), b\ge2`$，按第 2.2 节和定理 2，每问至多三档也足够。 $`\square`$

四维全层、无误差且单价上限至少 8 时，独立字母表积为 $`4^4\,2^2=1024`$。若允许把全部可达的精确回答串一起重新编码，只有 166 种族，8 位就够。本文不把标价上行位数、生成最低报价的运算或实际执行成本算入回传费。

**只锁价格会怎样？** 取 $`m=k=4,\ B=8,\eta=0`$。若可以看过前面回答再选择本问的分界点，即使价格全部预排也会得到另一种答案。先查 $`13,24`$ 两个对子（每问内价 1、外价 8，按总价 2 分箱）。再沿循环顺序 $`1234,2341,3412,4123`$ 各把单价排成 $`1,2,4,8`$。每个顺序的前三个非空前缀合成一条链，原阈值为 1、3、7。第一和第三个编号组成的辅助对子已经查过。若它真，三元前缀必真，只用分界点 1、3。若它假，单点前缀必假，只用 3、7。这样 **6 问**、独立字母表积 $`2^2\,3^4=324`$ 就能区分全部族。若每问只回一位，每条长链的价格原样排两次，先看 3，再按回答看 1 或 7，合计 **10 问**，也低于全部分箱事前锁定时的 14 问。此例只给另一种时序的上界。

<a id="onebit"></a>

**仍只许 1、5、9 三档，每问只回一位。** 继续取四维全层、无误差，回传「最低价是否不超过分界点」。若分界点与价格都事前固定，**恰需 14 问**。由第 2.1 节的只差一组的世界对，一问要分离 $`S`$，分界点必须至少为 $`p(S)`$ 且严格低于所有组外单价。这样 $`S`$ 恰为单价不超过分界点的全体编号。一问只能负责一组。反过来，内价 1、外价 9，按组大小分箱，14 问足够。

价格向量全部提前锁定，只允许收到前答后再选下一问的分界点，**至多 10 问**。先按内价 1、外价 9 和分界点 2 查 $`13,24`$。对上面的四个循环顺序各排两问。若顺序为 $`i,j,l,w`$，依次定价 $`P=(1,5,9,9)`$ 和 $`Q=(1,1,5,9)`$，只按已知的 $`il`$ 选择分界点。

| $`il`$ | $`P`$ 的分界点及读出的组 | $`Q`$ 的分界点及读出的组 | 由单调性补足 |
|---|---|---|---|
| 真 | 1， $`i`$ | 2， $`ij`$ | $`ijl`$ 真 |
| 假 | 6， $`ij`$ | 7， $`ijl`$ | $`i`$ 假 |

每格的分界点恰为对应组的总价，且低于全部组外单价。四条链加两个辅助对子覆盖全部 14 个未知组。10 是可实现的上界，尚未证明在这种时序下最少也要 10 问。

<a id="two"></a>

## 6　只有单点和对子未知时，改价的精确代价

**定理 5。** 取 $`k=3`$，回传有界误差实数，不另量化， $`B\ge a+2`$。令 $`W=\binom m2`$。在第 1 节的最坏口径下，

| 价格上限 | $`m=3,4`$ | $`m\ge5`$ |
|---|---:|---:|
| $`B\lt2a`$ | $`W+2`$ | $`W+2`$ |
| $`B=2a`$ | $`W+1`$ | $`W`$ |
| $`B\ge2a+1`$ | $`W`$ | $`W`$ |

空的参数区间跳过。下文把一个点或对子的合格性简称为真或假。数值间隔达到 $`a`$ 即可区分。

### 6.1　价差很小时为什么恰好多两问

上界先以同价 $`a`$ 询问有无真点。没有时查全部对子。有时逐一检查单点，再查两个假点之间的对子，至多 $`1+m+\binom{m-1}2=W+2`$。单组检查用第 3 节的价格。

下界取全点假、全对真的世界。每次将价格排序为 $`p_1\le p_2\le p_3\le\cdots`$，下标只表示本问顺序。凡整数最低价集中在跨度至多 $`a-1`$ 的区间内，可共同回答其中最大值减 $`\eta`$。

- 若 $`p_2\lt a`$，回 $`p_1+p_2-\eta`$。任意增添真点都相容，删掉一个对子至多有一种删法不相容。
- 若 $`p_2\ge a`$，回 $`p_1+p_3-\eta`$。基准及所有单对删除均相容，因 $`p_3-p_2\lt a`$。

假设 $`W+1`$ 问足够，第二类恰有一次，且必须排除每一种只增添一个真点的备择。故 $`p_1+p_3-\max_i p_i\gt2\eta`$，从而 $`p_1\ge a`$。把这一问的答复改为 $`B-\eta`$。所有至少有一个真点、全对真的世界都与此前记录相容。

设此前有 $`j`$ 次第一类询问，每次标记其最便宜的一对，平价时任选。若 $`j\gt0`$，取被标记过的端点 $`i`$ 为唯一真点。若 $`j=0`$，等下一次第二类询问时，取其最便宜的一点为 $`i`$。若始终没有第二类，真点无法辨清。备择为再加一个真点，或删除一个不含 $`i`$ 且未标记的对子。第一类仍按原规则，至多区分一次删除，不能区分增点。第二类若 $`i`$ 最便宜就回 $`p_i`$，否则回 $`B-\eta`$。后者只可能排除增添那唯一一个低于 $`a`$ 的点，因为 $`p_i`$ 及任意对子价的较小者落在 $`[a,B]`$。两个回答都不能区分删对。

若 $`j\gt0`$，至少还要 $`(m-1)+\binom{m-1}2-(j-1)=W-j+1`$ 问，却只剩 $`W-j`$ 问。若 $`j=0`$，还有 $`W`$ 个备择，选定 $`i`$ 的那次第二类询问一个也排除不了。矛盾。

### 6.2　用同一轮回答兼查点和对子

若 $`B\ge2a`$，给两个点价格 $`a`$，其余给 $`2a`$。最低价为 $`a`$ 当且仅当这两个点中有真点。若后来证实全点假，本次回答还以 $`2a`$ 与至少 $`3a`$ 区分该对子。

首对全假时，固定一个已假点，逐一搭配余下各点，合计 $`m-1`$ 问。若全假则已查过 $`m-1`$ 对，否则至多再查 $`\binom{m-1}2`$ 对。首对含真点时，再单查其中一个就能指定一真点。让该点价 $`2a`$，其余价 $`a`$，查还有无真点。若无，至多 $`3+\binom{m-1}2`$ 问。若有，逐点补齐，至多 $`m+2+\binom{m-2}2`$ 问。对 $`m\ge5`$ 均不超过 $`W`$，对 $`m=4`$ 不超过 7。三点时先报 $`(a,2a,2a)`$，分成首点真、首点假但别处真、全点假三类，最低价分别为 $`a,2a,\ge3a`$，每类再查至多三项。

### 6.3　小维数的临界处

设 $`B=2a`$。三点若只问三次，首问在全点真与全点假全对真两个基准上，都须至少排除一个相应的删除备择。否则给出所有这些备择共有的回答，余两问不够。故排序后要同时有 $`p_2-p_1\ge a`$ 和 $`p_3-p_2\ge a`$，不可能。

四点若只问六次，同理根部需 $`p_3-p_2\ge a`$，所以最低两价不超过 $`a`$。这两点中至少一真共有 31 个世界，首问可答同一数。此后总有真点，所有最低价在 $`[1,2a]`$，对手可把每次回答压成 $`[1,a]`$ 与 $`[a+1,2a]`$ 两箱。接下来的第一问必须分成 15 和 16。若原来两点之一标低价，低箱至少 18 个世界。否则只看另两点，至多一个低价时低箱至多 13 个。两点都低价时，若两价之和超过 $`a`$ 则有 13 个，否则有 22 个。均不符。这些数可按真点集合 $`D`$ 计，每种有 $`2^{\binom{4-|D|}2}`$ 种对子补全。若指定一个双假点对子也要真，则将相应项减半。

若 $`B\ge2a+1`$，第 9 节给出有限构造证明。只用 $`1,a,a+1,2a,2a+1`$。三点首问 $`(1,a+1,2a+1)`$，四点首问 $`(a+1,a+1,2a+1,2a+1)`$。固定价格，世界按精确最低价归类。任一实际答复的相容世界包含于某个窗 $`[c,c+a-1]`$ 内， $`c`$ 为所含最小精确价。反过来每窗可共答，故只需检查极大窗。递归在剩余问数内为每窗找同一条可执行的后续规则。若世界数至多为剩余问数加一，每问检查一个尚有分歧的集合，至少去掉一个世界。单集合价格可用内部 1、外部 $`2a+1`$。

程序对 $`a=1,\ldots,5`$ 均构造成功。每个集合的总价形如 $`ua+v`$， $`u,v`$ 为非负整数且 $`v\le4`$。一切价格比较以及两价格差是否达到 $`a`$，在整数 $`a\ge5`$ 后都不变。故有限核验覆盖整个余段。下界 $`W`$ 由定理 1 的删除论证给出。 $`\square`$

<a id="slack"></a>

## 7　固定同一表，放宽门槛后反而拉开差距

现在固定 $`h\equiv d,\ d\lt\varepsilon\lt1`$，参数有理。去掉 $`q_\varnothing=d`$ 后把非空质量归一化。记

~~~math
e=\frac{\varepsilon-d}{1-d},\qquad \theta=1-e,\qquad u=\lceil k\theta\rceil-1 .
~~~

归一化后的覆盖门槛为 $`\theta`$，容量为 $`|J|/k`$（至第 $`k`$ 层）。下文把随机非空支撑的补集记作 $`D`$。必有 $`|D|\le t`$，组 $`J`$ 失败当且仅当 $`\Pr(J\subseteq D)\gt e`$。只剩第 1 至 $`u`$ 层可能未知。若 $`u=0`$，无需再问。

**命题 6。** 预排精确链覆盖式仍成立，只把未知层上限换成 $`u`$。

对大小 $`s\le u`$ 的非空组 $`S`$，先让 $`D=\varnothing,S`$ 的概率为 $`s/k,1-s/k`$。再把后一项中的 $`\theta-s/k`$ 均分转给 $`S\setminus\{i\}`$， $`i\in S`$。前者恰使 $`S`$ 的全部子集失败，后者只把 $`S`$ 改为成功。因为非空真子集至多命中新分配质量的 $`(s-1)/s`$。容量由全集质量及组外点的全覆盖保证。用定理 2 的证明即可。 $`\square`$

**定理 7。** 若 $`k=3,\ 0\lt e\lt1/3`$，整数上限 $`B\ge4a`$，回传有界误差实数，令 $`b_*=\min(m,\lceil2/e\rceil-1)`$。则

~~~math
P_B=\binom m2,\qquad A_B=m-b_*+\binom{b_*}2 .
\tag{8}
~~~

**上界。** 预排可将每个点配给一个含它的不同对子。实际失败点数 $`b'`$ 满足 $`b'e\lt2`$（有失败点时），因为 $`\mathbb E|D|\le2`$。未发现假点前给两个未知点和其余各点分别报 $`a,2a,4a`$。回答分成四档，依次是首点真、首假次真、双假对真、双假对假。只在第一档保留第二点未决。已有假点后，让它和一个未知点都报 $`a`$，其余报 $`4a`$。一次既判新点，若新点也假则同时判这一对。最后补查剩余双假点对子。

若发现第一批假点时一次读出两点，相比逐点逐对查，每个假点都已省下一问。若最后只剩一个未查点才第一次发现假，或全点真，至多用 $`m`$ 问。故上界是 $`\max\{m,m-b'+\binom{b'}2\}`$，不超过 (8)，因为 $`b_*\ge3`$。

**下界。** 先沿所有单点真的回答走 $`m-b_*`$ 问，每问保留一个最便宜的点为真。其余能选 $`b_*`$ 点构成 $`V`$。下面的基准让 $`V`$ 中单点全假，其余单点和所有对子全真。另有每次只删一个 $`V`$ 内对子的一族备择，均与此前回答相容。若程序提前结束，用同一构造补出冲突。再用唯一最小解论证得下界。

具体取

~~~math
e\lt w\lt\min(2e,1/3,2/b_*).
~~~

基准在 $`V`$ 的每个对子补集事件 $`D=\{i,j\}`$ 放 $`w/(b_*-1)`$。删除某对时给该对 $`w`$，去掉它的两端后按剩余点数重新均分，使余下每点的漏保概率为 $`w`$。若只剩一或两点，各给单点事件 $`w`$。其余质量都放空补集。总质量至多 $`\max(b_*w/2,3w)\lt1`$，每点漏保至多 $`w\lt1/3`$，每个普通对子至多 $`w/2\lt e`$，指定对子为 $`w\gt e`$。故容量和真值都合格。漏掉 $`w\lt2e`$ 会出错，例如 $`m=3,e=1/10,w=13/60`$ 使基准每对漏保 $`13/120`$。 $`\square`$

例取 $`m=100,d=0,\varepsilon=1/6`$，实际最大失败点数为 11。预排要 **4,950** 问，改价只需 **144** 问。

<a id="exp"></a>

## 8　相同的观察目录可以有指数差

**定理 8。** 保持第 7 节模型，设 $`u\ge1`$， $`W_n=\max_{1\le j\le\min(u,n)}\binom nj`$。只要价格允许逐组检查，即 $`B\ge u+a`$，就有

~~~math
W_m\le P_B\le mW_m,\qquad
m-t+W_t\le A_B\le m+O(k^2e^{-2}W_t).
\tag{9}
~~~

固定 $`0\lt e\lt1`$， $`k/m\to c\in(0,1)`$，以 $`h_2`$ 表二元熵，则

~~~math
\lim_{m\to\infty}\frac1m\log_2\frac{P_B}{A_B}
=h_2(\min(c\theta,1/2))-c\,h_2(\min(\theta,1/2))\gt0 .
~~~

例如 $`c=1/4,\ e=1/2`$ 时，指数为 $`h_2(1/8)-1/4`$，约 0.29356。这是**固定同一表与同一门槛**的分离，与 (1) 分别对门槛取最坏不同。

证明。预排用命题 6。改价先问全部单点，失败至多 $`t/e`$ 个。第 $`j`$ 层失败组数乘 $`e`$ 不超过 $`\mathbb E\binom{|D|}j\le\binom tj`$。逐层只从失败组添加失败点，遇到已有成功子集即跳过。任一失败组都不会被遗漏，所有未询组都可据包含关系判真。求和得到上界。

沿全单点真走 $`m-t`$ 问，留出 $`t`$ 点 $`V`$。选 $`1\le r'\le u`$ 使 $`\binom t{r'}=W_t`$。取

~~~math
\alpha+r'\lambda=\theta,\quad 0\lt\lambda\lt1/k,\quad
t/k\lt\alpha+t\lambda\lt1 .
~~~

当 $`t=r'`$ 取充分小的 $`\lambda`$。否则在
$`\max(0,(t/k-\theta)/(t-r'))`$ 与 $`\min(1/k,(1-\theta)/(t-r'))`$ 之间取值。由 $`r'/k\lt\theta`$ 知区间非空、 $`\alpha\gt0`$。令 $`D`$ 为空集、各 $`V\setminus\{i\}`$ 和 $`V`$ 的质量依次为 $`\alpha`$、每个 $`\lambda`$ 和余量。非空 $`J\subseteq V`$ 覆盖 $`\alpha+|J|\lambda`$，各层容量都严格有余，含外部点的组全覆盖。从空补集转极小正质量到指定 $`r'`$ 元组 $`H\subseteq V`$，只改变 $`H`$ 及其子集的覆盖量。真值只删除 $`H`$，因为其真子集原已失败。基准和各删除世界仍满足全部旧回答，故至少再问 $`W_t`$ 次。上述构造都可取有理数。

最后用二项式熵估计消去多项式因子。若 $`\theta\le1/2`$，严格凹性给正差。若 $`\theta\gt1/2`$，用单调性和 $`h_2(c/2)\gt c`$。 $`\square`$

平坦性不可随意移除。一般表下若有 $`b'`$ 个失败单点，令 $`Z`$ 为原始随机支撑漏掉的失败点数（这里包括空支撑）。当 $`b'\gt0`$ 时有 $`\mathbb EZ\gt b'\varepsilon`$， $`\mathbb E\binom Zk=d\binom{b'}k`$。由 $`(Z-k+1)_+^k\le k!\binom Zk`$ 和 Jensen 不等式，若 $`\varepsilon\gt d^{1/k}`$，仍有 $`b'\lt(k-1)/(\varepsilon-d^{1/k})`$。这只限制需继续检查的范围。

<a id="verify"></a>

## 9　复算

以下均为独立运行的 Python 3.10+ 标准库程序，保留断言。第一段生成全部单调族，检查第 1 节的容量和第 2 节的价格表。两行依次为尺寸、门槛层、族数、询问数和相异回答串数。第三行给出四维三档价中能分离 0、1、2 个集合的向量数和总比较数。随后两行给第 5 节后定分箱的相异记录数、问数和字母表积，末行单列三档价一位回传下的记录数与问数。

~~~python
from math import comb
from itertools import combinations,product
from collections import Counter
def worlds(m,t):
    allu=[0,1]
    for n in range(m):
        allu=[i|(j<<(1<<n)) for i in allu for j in allu if i&~j==0]
    sets=range(1<<m)
    mask=sum(1<<x for x in sets if x.bit_count()>t)
    return [z for z in allu if not z&1 and z&mask==mask]
def match(m,t):
    U=set(x for x in range(1,1<<m) if x.bit_count()<=t)
    match={}
    def aug(x,seen):
        for j in range(m):
            y=x^(1<<j)
            if y not in U or y in seen:continue
            seen.add(y)
            if y not in match or aug(match[y],seen):
                match[y]=x;return True
        return False
    for x in sorted(U):
        if (x.bit_count()+t)%2:assert aug(x,set())
    un=U-(set(match)|set(match.values()))
    pairs=[(x,y) if x&~y==0 else (y,x) for x,y in match.items()]+[(x,x) for x in sorted(un)]
    assert len(pairs)==sum(comb(m,j) for j in range(t,0,-2))
    return [(tuple(1 if a>>i&1 else m+1 if b>>i&1 else 2*m+1 for i in range(m)),a,b) for a,b in pairs]
def cost(m,p):
    return [sum(w for i,w in enumerate(p) if x>>i&1) for x in range(1<<m)]
def test(m,t):
    ss=worlds(m,t)
    pp=match(m,t)
    cc=[cost(m,p) for p,a,b in pp]
    replies=set()
    M=(1<<m)-1;k=t+1
    for fam in ss:
        accepted=[x for x in range(1,M+1) if fam>>x&1]
        bad=[x for x in range(M) if not(fam>>x&1) and all(fam>>(x|1<<i)&1 for i in range(m) if not(x>>i&1))]
        assert bad and max(a.bit_count() for a in bad)<k
        q=Counter(M^x for x in bad)
        q[M]+=(k-1)*len(bad)
        for j in range(M+1):
            f=sum(v for a,v in q.items() if a&j)
            assert f>=min(k,j.bit_count())*len(bad)
            assert (f==sum(q.values()))==bool(fam>>j&1)
        out=tuple(min(c[x] for x in accepted) for c in cc)
        assert all(((out[i]<=cc[i][x])==bool(fam>>x&1)) for i,(_,a,b) in enumerate(pp) for x in {a,b})
        replies.add(out)
    assert len(replies)==len(ss)
    print(m,k,len(ss),len(pp),len(replies))

test(4,3)
test(5,2)
m=k=4;M=15
count=Counter(); pairs=0
for p in product((1,5,9),repeat=m):
    c=cost(m,p);certs=[]
    for x in range(1,M):
        old=min(c[y] for y in range(1,M+1) if y&~x)
        new=min(c[y] for y in range(1,M+1) if y&~x or y==x)
        assert (old!=new)==(sum(p[i] for i in range(m) if x>>i&1)<min(p[i] for i in range(m) if not(x>>i&1)))
        if old!=new:certs.append(x)
        pairs+=1
    count[len(certs)]+=1
    assert len(certs)<=2
    if len(certs)==2:assert (certs[0]^certs[1]).bit_count()==1
assert dict(count)=={0:13,1:44,2:24} and pairs==1134
print([count[i] for i in range(3)],pairs)

def late(fam):
    def value(p):
        c=cost(4,p)
        return min(v for j,v in enumerate(c) if fam>>j&1)
    short=[value([1 if j>>i&1 else 8 for i in range(4)])<=2 for j in (5,10)]
    trit=short[:]
    bit=short[:]
    for i in range(4):
        p=[1<<((j-i)%4) for j in range(4)]
        v=value(p)
        aux=short[i%2]
        assert (v<=7 if aux else v>1)
        trit.append(sum(v>t for t in ((1,3) if aux else (3,7))))
        bit.extend((v<=3,v<=(1 if v<=3 else 7)))
    return tuple(trit),tuple(bit)
replies=[late(f) for f in worlds(4,3)]
for i in (0,1):
    distinct={r[i] for r in replies}
    assert len(distinct)==166
    print('late',len(distinct),len(replies[0][i]),324 if i==0 else 1024)

def three(f):
    def yes(p,t):
        return min(v for j,v in enumerate(cost(4,p)) if f>>j&1)<=t
    bits=[yes([1 if z>>i&1 else 9 for i in range(4)],2) for z in (5,10)]
    for i in range(4):
        def turn(p):return p[-i:]+p[:-i]
        x=bits[i%2]
        bits.extend([yes(turn([1,5,9,9]),1 if x else 6),
                     yes(turn([1,1,5,9]),2 if x else 7)])
    return tuple(bits)
ans={three(f) for f in worlds(4,3)}
assert len(ans)==166 and all(len(a)==10 for a in ans)
print('three',len(ans),len(next(iter(ans))))
~~~

~~~text
4 4 166 8 166
5 3 1450 10 1450
[13, 44, 24] 1134
late 166 6 324
late 166 10 1024
three 166 10
~~~

第二段为定理 5 的有限证明。用整数位集表示世界集合，删除被包含的窗口。输出依次为 $`m,a`$、不同查询窗口族数、首问各极大窗大小。大窗可以重叠。尝试顺序只影响搜索用时，成功判据是同一价格下所有保留的窗均能完成。

~~~python
from itertools import product
from functools import lru_cache
def verify(m,a):
    B=2*a+1
    low=[s for s in range(1,1<<m) if s.bit_count()<=2]
    high=[s for s in range(1,1<<m) if s.bit_count()>=3]
    worlds=[]
    for flags in product((0,1),repeat=len(low)):
        F=[s for s,b in zip(low,flags) if b]
        if all(s in F for t in F for s in low if t&s==t):worlds.append(high+F)
    assert len(worlds)==(18 if m==3 else 113)
    if m==4:
        first=[F for F in worlds if 1 in F or 2 in F]
        nums=[sum(any(s in F for s in L) for F in first)
              for L in ((1,2),(1,),(4,8),(4,8,12))]
        assert nums==[31,18,13,22]
    def shrink(groups):
        out=[]
        for g in sorted(set(groups),key=lambda z:(-z.bit_count(),z)):
            if g and all(g&~y for y in out):out.append(g)
        return tuple(out)
    def windows(p):
        costs=[sum(x for j,x in enumerate(p) if s>>j&1) for s in range(1<<m)]
        classes={}
        for i,F in enumerate(worlds):
            v=min(costs[s] for s in F)
            classes[v]=classes.get(v,0)|1<<i
        return shrink(sum(bits for y,bits in classes.items() if c<=y<c+a) for c in classes)
    queries={windows(p) for p in product(sorted({1,a,a+1,2*a,B}),repeat=m)}
    @lru_cache(None)
    def ok(S,d):
        if S.bit_count()<=d+1:return True
        if d<=0:return False
        choices=set()
        for q in queries:
            if any(S&x==S for x in q):continue
            g=shrink(S&x for x in q)
            if d==1:
                if g[0].bit_count()==1:return True
            else:choices.add(g)
        for g in sorted(choices,key=lambda g:(g[0].bit_count(),sum(x.bit_count()**2 for x in g),g)):
            if all(ok(x,d-1) for x in g):return True
        return False
    root=windows((1,a+1,B) if m==3 else (a+1,a+1,B,B))
    assert all(ok(x,m*(m-1)//2-1) for x in root)
    print(m,a,len(queries),[x.bit_count() for x in root])
for m in (3,4):
    for a in range(1,6):verify(m,a)
~~~

~~~text
3 1 19 [6, 5, 3, 2, 1, 1]
3 2 74 [8, 6, 5, 3, 2]
3 3 74 [8, 6, 5, 3, 2]
3 4 74 [8, 6, 5, 3, 2]
3 5 74 [8, 6, 5, 3, 2]
4 1 71 [32, 31, 30, 18, 1, 1]
4 2 514 [50, 31, 30, 2]
4 3 470 [50, 31, 30, 2]
4 4 470 [50, 31, 30, 2]
4 5 470 [50, 31, 30, 2]
~~~

第三段验证放宽门槛的两个构造。先穷举小维数下的上界算法，再对一组有理参数逐组核对容量与合格标记。末两行分别是命题 6、定理 8、定理 7 的受检分布数，以及百点例的两个最优数。这里利用了编号对称性，计数不含重新编号。

~~~python
from math import comb,ceil,lcm
from fractions import Fraction as F
from itertools import combinations
def worlds(m,t=2):
    h=[1,0]
    for a in range(m):
        h=[f|g<<(1<<a) for f in h for g in h if f&~g==0]
    kw=sum(1<<s for s in range(1<<m) if s.bit_count()>=t+1)
    return [a for a in h if a&kw==kw and not a&1]
def learn(m,fam):
    el=[1<<i for i in range(m)]
    pairs={i|j for i,j in combinations(el,2)}
    tr=[x for x in range(1,1<<m)if fam>>x&1]
    out={};queries=0
    def ask(i,j,p):
        nonlocal queries
        queries+=1
        return min(sum(1 if c==i else p if c==j else 4 for c in el if c&x)for x in tr)
    remain=el.copy();bad=[]
    while len(remain)>=2 and not bad:
        i=remain.pop(0);j=remain[0];v=ask(i,j,2)
        out[i]=v==1
        if v>1:
            bad.append(i);remain.pop(0);out[j]=v==2
            if v>2:
                bad.append(j);out[i|j]=v==3
    for i in remain:
        j=bad[0] if bad else None
        v=ask(i,j,1)
        out[i]=v==1
        if v>1:
            if j:out[i|j]=v==2
            bad.append(i)
    for x in pairs:
        if x not in out:
            i,j=(v for v in el if v&x)
            out[x]=out[i] or out[j] or ask(i,j,1)<=2
    assert all(out[x]==bool((fam>>x)&1) for x in out)
    assert len(out)==len(el)+len(pairs)
    assert queries<=max(m,m-len(bad)+comb(len(bad),2))
    return queries
for m in (3,4,5):
    fam=worlds(m)
    print('strategy',m,len(fam),max(learn(m,f) for f in fam))
def checklaw(m,k,law,fn):
    assert all(w>=0 and b.bit_count()<k for b,w in law)
    den=lcm(*[w.denominator for b,w in law])
    mass=[(b,int(den*w)) for b,w in law]
    assert sum(z for b,z in mass)==den
    for j in range(1,1<<m):
        loss=sum(z for b,z in mass if not(j&~b))
        assert (den-loss)*k>=min(j.bit_count(),k)*den
        assert fn(j,den,loss)
    return 1
wc=c3=pc=0
for m in range(2,10):
    M=(1<<m)-1
    for k in range(2,m+1):
        t=k-1;V=(1<<t)-1
        for e in sorted(set((F(1,2),F(1,3),F(1,2*k),F(2,5),F(1,5)))):
            theta=1-e
            def ok(loss,den):return loss*e.denominator<=den*e.numerator
            u=ceil(k*theta)-1
            if not u:continue
            for s in range(1,u+1):
                x=(1<<s)-1
                c=F(s,k)
                a=[(0,c),(x,1-c)]
                b=[(0,c),(x,e)]+[(x^(1<<i),(theta-c)/s)for i in range(s)]
                pc+=checklaw(m,k,a,lambda j,z,l:ok(l,z)==bool(j&~x))
                pc+=checklaw(m,k,b,lambda j,z,l:ok(l,z)==bool(j&~x or j==x))
            r=max(range(1,u+1),key=lambda j:comb(t,j))
            low=max(F(0),(F(t,k)-theta)/(t-r)) if t>r else F(0)
            hi=min(F(1,k),e/(t-r)) if t>r else F(1,k)
            lam=(low+hi)/2
            alpha=theta-r*lam;beta=1-alpha-t*lam
            assert 0<alpha and 0<lam<F(1,k) and 0<beta<F(1,k)
            x=(1<<r)-1
            eps=min(alpha,lam,F(1,k)-beta)/2
            vals=[(0,alpha),(V,beta)]+[(V^(1<<i),lam)for i in range(t)]
            wc+=checklaw(m,k,vals,lambda j,z,l:ok(l,z)==bool(j&~V or j.bit_count()>=r))
            vals[0]=(0,alpha-eps);vals.append((x,eps))
            wc+=checklaw(m,k,vals,lambda j,z,l:ok(l,z)==bool(j&~V or j.bit_count()>=r and j!=x))
    if m>=3:
        k=3
        for e in (F(1,6), F(2,9), F(3,10),F(1,10)):
            b=min(m,ceil(2/e)-1);g=(e+min(2*e,F(1,3),F(2,b)))/2;V=(1<<b)-1
            def valid(j,z,l):return l*e.denominator<=e.numerator*z
            def weights(a):
                if b-a<=2:return [(1<<i,g)for i in range(a,b)]
                return [((1<<i)|(1<<j),g/(b-a-1))for i,j in combinations(range(a,b),2)]
            for x,y in [(0,weights(0)), (3,[(3,g)]+weights(2))]:
                law=y+[(0,1-sum(w for _,w in y))]
                c3+=checklaw(m,k,law,lambda j,z,l:valid(j,z,l)==bool(j&~V or j.bit_count()>=2 and j!=x))
print('witness',pc,wc,c3)
assert (pc,wc,c3)==(860,344,56)
b=min(100,ceil(2/F(1,6))-1)
print(comb(100,2),100-b+comb(b,2))
~~~

~~~text
strategy 3 18 3
strategy 4 113 6
strategy 5 1450 10
witness 860 344 56
4950 144
~~~

<a id="scope"></a>

## 10　来源与边界

- [对称链的括号构造](https://tmuetze.de/papers/oscd.pdf#page=10)和 [Hansel 的短链优先方法](https://math.mit.edu/~djk/18.310/Lecture-Notes/parentheses.pdf#page=9)是第 2 节的组合基础。[Sudakov、Tomon 与 Wagner](https://arxiv.org/abs/1911.09533)研究布尔格的近等长链分解。这里要控制截断后的逐链价格，跳过多少层也会进入费用。
- [Blumrosen 与 Nisan 第 4 页](https://www.microsoft.com/en-us/research/wp-content/uploads/2005/01/demand.pdf#page=4)同时定义了需求查询及只回最优数值的间接效用查询。对有界价格和非空可行族，令 $`V(S)=C{\bf1}_{\{S\in\mathcal A\}}`$， $`C\gt mB`$，则 $`\max_S(V(S)-p(S))=C-v(p)`$。本文的标量接口是它的一个特例。若能直接看到被选组，第 2.1 节的两个世界就需要重新检查。
- [第十一篇](./11-observation-and-prices.md#quotes)已给出不受限单价的问数以及三档改价法。这里进一步限制价格、标量精度和独立回传，另在固定宽松门槛下给出分离。结论不把回答一次询问看成一次基本算术运算。

仍未求出一般 $`k`$ 和中间价格上限下改价的精确问数，也没有把跨问联合编码、生成报价的最短程序和外层通信同时优化。[第十六篇](./16-approximate-quotes.md)改为只交付一个合格组，回答的误差规则相近，但不能直接沿用这里的恢复下界。
