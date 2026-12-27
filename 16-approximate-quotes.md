# 第 16 篇　只看到带误差的最低报价，还能找出合格方案吗？

**可执行的范围查询、误差的分界与一次真实改写**

研究稿 v0.1 · 2026-12-27 · [研究目录](./README.md) · [硬门槛](./12-priced-queries.md) · [逐槽改写](./14-rewriting-with-readers.md) · [共享样本](./15-shared-samples.md)

有 $`N`$ 个候选，合格线为零。若至少一项达到正余量 $`g`$，只需交出一个不低于合格线的具体候选。若没有这样的余量，仍须控制误交付。每次可以改变资源单价，却只能看见一个带误差的最优费用。误差到底允许多大？

若知道回答恰好向下截断，且能把比较门槛精确放在格点上，最坏只需对数次询问。若只知道绝对误差不超过 $`e`$，当 $`g/4\lt e\le g/2`$ 时，最坏要线性次数。恰到 $`e=g/4`$，次数降为平方根量级。一般地，固定正整数 $`h=\lfloor g/(2e)\rfloor`$ 和错误额度，答案是 $`\Theta_h(N^{1/h})`$。当 $`2e\gt g`$，再问多少次也不能保证成功。

差别在于每次回答能安全承诺什么。本文还给一个两寄存器例子，把能读到的信息、购买一次报价、选择同一份可执行指令和真实写入费放到同一个预算里。

[接口](#model) · [范围最大值](#range) · [已知截断](#grid) · [固定误差比](#power) · [下界](#lower) · [小误差](#small) · [从观察到写入](#bridge) · [复算](#verify) · [边界](#scope)

<a id="model"></a>

## 1　四个必须固定的条件

1. **同一世界。** 取 $`M=[m]`$， $`m\ge k\ge2,\ s=k-1,\ N=\binom ms`$， $`\rho=1/(8kN2^s)`$。每个 $`s`$ 元组 $`H`$ 有独立可变的未知数 $`u_H\in[-\rho,\rho]`$。独立可变指允许整个参数盒，不指定先验。真实世界在任何询价以前就已固定。
2. **同一目标。** 给定 $`0\lt g\le\rho`$， $`0\lt\alpha,\beta\le1/4`$。返回一个具体 $`s`$ 元组或未决。在每个世界误交付 $`u_H\lt0`$ 的概率至多 $`\alpha`$。在 $`\max_Hu_H\ge g`$ 的强世界，交付某个 $`u_H\ge0`$ 的概率至少 $`1-\beta`$。灰区仍受第一条约束，等于零可以交付。
3. **同一观察接口。** 允许逐项指定严格正单价 $`p_i`$。令 $`p(J)=\sum_{i\in J}p_i`$，只返回下式的某种近似。没有最优组编号、内部求解轨迹、另一次抽样或精查。

~~~math
\Psi(p)=\min_{J\subseteq M}\{1-F(J)+p(J)\}.
\tag{1}
~~~

4. **同一成本。** 可依已有回答改价，算法可用私有随机币。每问计一次，分别求最小硬询问上限及最小最坏期望问数。后者先对内部随机性取期望，再对世界和合法回答规则取最坏。生成一个最优数值的内部计算及上行位数另计。

沿用[第十一篇引理 2](./11-observation-and-prices.md#hidden)和[第十五篇第 1 节](./15-shared-samples.md#model)的覆盖分布。为方便直接核验，所需的全部数值为

~~~math
1-F(J)=
\begin{cases}
1,&J=\varnothing,\\ 1/2-2\rho+2\rho\binom{m-j}{s-j}2^{s-j},&1\le j=|J|\lt s,\\ 1/2-u_J,&|J|=s,\\ 1/2-2\rho,&|J|\ge s+1 .
\end{cases}
\tag{2}
~~~

全盒有理参数可以由有限编码的翻转影响实现。以下也适用于直接定义的实参数盒。例子用的是覆盖量，不能据此断言真的读出了哪些原文位。

<a id="range"></a>

## 2　怎样只买一次报价就限制搜索范围？

固定不相交的必选集 $`C`$ 与禁选集 $`D`$，有 $`|C|\le s\le m-|D|`$。写

~~~math
\mathcal H(C,D)=\{H:|H|=s,\ C\subseteq H,\ H\cap D=\varnothing\},\qquad
P_C=1/2+3s\rho-2|C|\rho .
~~~

**引理 1。** 给 $`C,D`$ 和其余项分别定价 $`\rho,2,3\rho`$，则

~~~math
\Psi(p)=P_C-\max_{H\in\mathcal H(C,D)}u_H .
\tag{3}
~~~

证明。合法组的价恰为 $`P_C-u_H`$。碰到 $`D`$ 至少要付 2，空组付 1，均不可能更低。其余 $`s`$ 元组若漏一个必选项，价格增加至少 $`2\rho`$，因此不会胜过最差合法组。比 $`s`$ 多 $`a\ge1`$ 项的组支付至少 $`P_C+(3a-2)\rho`$。少 $`a\ge1`$ 项的非空组由 (2) 至少支付

~~~math
P_C+\rho\left(2\binom{m-s+a}{a}2^a-2-3a\right)\ge P_C+a\rho ,
~~~

因 $`m-s\ge1`$。这也允许非法组与最差合法组打平，结论只用最优数值。 $`\square`$

<a id="grid"></a>

## 3　截断方向已知且门槛对齐时

若回答严格为 $`\widetilde\Psi=\rho\lfloor\Psi/\rho\rfloor`$，因为 $`P_C`$ 在格点上，

~~~math
\widetilde\Psi\lt P_C\quad\Longleftrightarrow\quad
\max_{H\in\mathcal H(C,D)}u_H\gt0 .
\tag{4}
~~~

**定理 1。** 这个目录下两种最优问数都是 $`\Theta(\ln N)`$，甚至可用确定程序找一个严格正项或确认没有严格正项。

先查全域。没有严格正项则未决。否则设 $`b=\min(s,m-s)`$，在较小的一侧搜索，即候选的 $`H`$ 或 $`M\setminus H`$。把编号分为 $`b`$ 个近等大的桶，各桶二分到单点。逐块测试「将整块从较小一侧排除后是否还有正项」。搜索补集时，排除对应于强制原组包含这一块。空范围直接判不可。若仍有则永久排除，若没有就继续查子块。

每个无法删除的块都必须与所有仍可用的正项的较小侧相交。之后只缩小范围，严格正这个门槛从未改变。所以每一深度至多有 $`b`$ 个失败块。到叶子，留下的每一点都必选，且有一个正项，故恰剩 $`b`$ 点。总询价 $`O(b(1+\ln(m/b)))=O(\ln N)`$，最后用 $`\binom mb\ge(m/b)^b`$。

下界取仅一个 $`+g`$、其余全 $`-g`$ 的 $`N`$ 个世界。任一报价在它们之中的真值跨度至多 $`2g\le2\rho`$，因为取最小值对各费用的最大变化量是 1-Lipschitz。截断后至多三种回答。固定随机币后深度 $`Q`$ 的树至多 $`3^Q`$ 叶，每叶至多对一个世界交付正确。对均匀世界和随机币平均， $`3^Q\ge(1-\beta)N`$。最坏期望为 $`B_0`$ 时在 $`8B_0`$ 截断并改回未决，右端只需再减 $`N/8`$。 $`\square`$

<a id="power"></a>

## 4　只承诺绝对误差时的阶梯

现在只要求 $`|\widetilde\Psi-\Psi|\le e`$。回答可以依真实世界、既往记录和本次价格而变，不能预知未来私有随机币。没有固定偏差方向、独立性或重复询问会更准的假设。按 (3) 可取得范围最大值的估计 $`\widehat V=P_C-\widetilde\Psi`$，误差同样至多 $`e`$。

**定理 2。** 当 $`2e\gt g`$，任何只用此接口的程序都不能保证目标。当 $`0\lt2e\le g`$，记

~~~math
h=\lfloor g/(2e)\rfloor,\qquad x=N^{1/h}.
~~~

对固定 $`h`$ 及固定错误额度，最优硬问数与最优最坏期望问数均为 $`\Theta_h(x)`$。常数允许依赖固定的错误额度。上界程序在所有世界误交付概率为零。

**不可达。** 取全部 $`u_i=-\xi`$ 与仅一项改为 $`g`$ 的两个世界， $`0\lt\xi\le\rho,\ g+\xi\le2e`$。所有问价的允许回答区间都相交，按相同历史逐次给共同回答即可。两个世界的输出分布相同，但一边要求交付概率至多 $`\alpha`$，另一边至少 $`1-\beta`$。反之， $`2e\le g`$ 时逐组查询 (3) 的单元素范围，只在 $`\widehat V-e\ge0`$ 时交付，一定能找到强项或别的合格项。

### 4.1　每一步只丢掉一次误差宽度

保持一个非空范围。最初有 $`N`$ 项。还剩 $`r+1`$ 级时，当前 $`K`$ 项不超过 $`N^{(r+1)/h}`$。目标是用若干报价选出一张至多 $`R=N^{r/h}`$ 项的子表。这里 $`r\ge1`$，最后一级另做。

若 $`K\le R`$ 就跳过本级。否则在自由的 $`n`$ 个编号中还须选定若干个，必要时取自由部分的补集，使选择数 $`b\le n/2`$。于是 $`K=\binom nb`$。取最大 $`z`$ 满足 $`\binom zb\le R`$。有

~~~math
\binom zb\gt R/17 .
\tag{5}
~~~

因为 $`R\ge\sqrt K\ge2^{b/2}`$。若相邻组合数比 $`(z+1)/(z+1-b)`$ 大于 17，写 $`d'=z+1-b\lt b/16`$。由 $`\binom{b+d'}{d'}\le[\mathrm e(b+d')/d']^{d'}`$ 及右端关于 $`d'`$ 递增，得到 $`\binom{z+1}b\le(17\mathrm e)^{b/16}\lt2^{b/2}`$，矛盾。最大性的严格不等式给 (5)。

每次从自由编号中均匀抽 $`z`$ 个，要求所选的 $`b`$ 个都在其中。若用补集，这等于强制原组包含其余自由编号。均可按 (3) 问价。条件于进入此级时的记录，固定一个当前最大者，一次包含它的概率为 $`\binom zb/K\gt1/(17x)`$。独立重复

~~~math
q=\left\lceil17x\ln((h-1)/\beta)\right\rceil
~~~

次，选估计最大值最高的子表。 $`h=1`$ 时没有这一步。只要有一次包含该最大者，所选子表的真最大值至多损失 $`2e`$。这个成功概率下界对所有允许的误差方向都成立，因为包含事件只用随机子表。

~~~text
从全体候选开始
对 r 从 h−1 降至 1
    表长已不超过目标时跳过
    在同一当前表上独立选 q 个合法子表
    各按一次报价求范围最大值估计，只保留估计最高的一张
逐个询问剩余至多 floor(x) 个单组
    发现估计减 e 非负时交付该组
否则未决
~~~

总问数至多 $`(h-1)q+\lfloor x\rfloor`$， $`h=1`$ 时直接用 $`N`$。在强世界以至少 $`1-\beta`$ 的概率，末轮真最大值至少 $`g-2(h-1)e\ge2e`$。包括 $`2he=g`$ 的端点也通过末检。

<a id="lower"></a>

## 5　下界甚至允许给每个候选独立加偏置

取 (1) 的相反数。由 (2)，它形如

~~~math
V=\max\big(c,\ \max_i(u_i-w_i)\big),
\tag{6}
~~~

其中常数 $`c`$ 汇总全部非 $`s`$ 层项， $`w_i`$ 来自候选的总价和已知常数。下面放宽为查询者可任选 $`c,w_1,\ldots,w_N`$。仍只回一个距 $`V`$ 至多 $`e`$ 的数。若这个更强的接口也办不到，原询价同样办不到。

### 5.1　事先固定背景和一个强点

设 $`x\ge2`$。取 $`g/(h+1)\lt\delta\le\min(2e,g/h)`$，并取足够小的 $`\xi\gt0`$。设

~~~math
a_0=-\xi,\qquad a_j=g-(h+1-j)\delta,\quad
p_j=x^{1-j}/32\qquad(1\le j\le h).
~~~

于是 $`a_1\ge0`$，可取 $`\xi\le\rho`$ 使 $`a_1-a_0\le2e`$，从这里到 $`g`$ 的每次跃升也都至多 $`2e`$。对每个候选和每一层独立放一个概率为 $`p_j`$ 的标志。候选的背景值取最高已中标志的 $`a_j`$，全无则取 $`a_0`$。再独立均匀选一个编号 $`I`$，把其值覆写为 $`g`$。所有世界都强。若只许有理参数，可取有理的 $`\delta,\xi`$（上端点可取时仍有开余量）。概率只是下界中选世界的权重。

### 5.2　一个只记整块是否非空的模拟过程

先固定程序的私有随机币。各层各自有退出集合，初始为空。模拟过程不知道强点 $`I`$，从不读取某块内究竟哪些编号命中。对每一问，先令 $`L=\max(c,a_0-\min_i w_i)`$，在第 $`j`$ 层按下列方式更新。

~~~text
按本问 w 从小到大排列本层未退出的编号，平局按编号
块长取 ceil(1/p_j)
依次取完整块，只查其中是否至少有一个本层标志
    刚查过的整块立即退出本层
    若有标志，以 a_j 减去该块最大的 w 去更新 L 的下界
    一旦成功就停止本层，后面的编号都保留
若本层没有成功的完整块
    把最后不足一块的所有编号一并退出，不查它们的标志
各层结束后，模拟回答 L+e
~~~

更新下界的意思是取两者最大值。各层只在本层退出，不从候选本身删除。实际回答规则用相同步骤，若模拟回答超过许可误差则改答真实值。把标志和强点在开始时固定，每一种固定选择都给出一个确定世界和一条合法的因果回答规则。即使同一世界可能对应多条规则，逐世界逐规则的要求仍可对这些配对取平均。为分析耦合，在纯模拟中永不作此改答。程序在不可能的模拟记录上可任意补为至多 $`Q`$ 问的决策树。

**为何必须处理短块？** 取 $`h=1,N=33,s=1,e=g/2`$， $`a_0=-g/8,\ a_1=g/4`$，背景标志全空，最后一位是强点。取所有 $`w_i=0,c\le a_0`$。只查首个 32 项整块后， $`L+e=3g/8`$，离真值 $`g`$ 相差 $`5g/8\gt e`$。若最后一个编号既不查也不退出，则下文的风险事件会漏掉它。现在短块退出，强点计入风险，实际回答改回合法数值。

### 5.3　当问也要计入的风险

按纯模拟已生成的所有问、答和块的空非空记录作条件。给定程序种子，形成这条记录的限制只是各层中互不相交的受检块各自全空或非空。按历史选块不会增加限制，因为给定记录可重建所选的块。未检的位仍然独立，退出但未读的短块保持原来的边际，非空整块中任一指定项的条件概率为

~~~math
\frac{p_j}{1-(1-p_j)^{\lceil1/p_j\rceil}}\lt 2p_j .
~~~

这一步不能把具体命中位置写进模拟记录。强点 $`I`$ 仍为独立均匀。给定过去，完整块非空概率至少 $`1-\exp(-1)`$，所以每问每层的期望新增退出数至多

~~~math
\left(\frac1{1-\exp(-1)}+1\right)\lceil1/p_j\rceil\lt 4/p_j .
~~~

多出的一个块长已经覆盖无成功块时退出的尾段。定义风险为下列任一事件在截至本问的记录上发生，**包括本问新退出的位置**。

- 某个第 $`j`$ 层退出编号带有第 $`j+1`$ 层的标志， $`j\lt h`$。
- 第 $`h`$ 层退出了强点 $`I`$。

对本问新退出集合，先给定含本问的模拟记录再用上述后验界，最后对数量取期望。每一对相邻层的新增风险至多 $`(4/p_j)2p_{j+1}=8/x`$，顶层至多 $`4/(Np_h)=128/x`$。

**没有风险时模拟回答合法。** 每个更新下界的块里确有一个编号能达到给出的下界，覆写强点只会提高值，因而 $`V\ge L`$。第一层及以下由基础下界加 $`2e`$ 保护。若某编号的最高标志在第 $`j+1`$ 层，且无风险，它在第 $`j`$ 层尚未退出。此层本问必有成功块，且其最差偏置仍不劣于该编号。因此 $`a_{j+1}-w_i\le L+2e`$。强点同理由第 $`h`$ 层保护。故 $`V\le L+2e`$，双方记录可一直相同直到发生风险。

### 5.4　可以交付其他合格项也没有捷径

条件于纯模拟记录，指定输出非负的概率至多 $`1/N+2\sum_jp_j\le1/N+1/8`$，因为它要么是强点，要么至少带一个标志。把风险概率加回，任何至多 $`Q`$ 问的程序平均成功率至多

~~~math
\boxed{\frac18+\frac1N+\frac{(8h+120)Q}{x}} .
\tag{7}
~~~

对程序私有币平均并不改变这个上界。若所有世界都达标，成功率至少 $`3/4`$。最坏期望问数为 $`B_0`$ 时，在 $`\lfloor16B_0\rfloor`$ 问后截断，损失不超过 $`1/16`$。即使 $`N=2`$，余量也为正。若 $`x\lt2`$，固定 $`h`$ 时只需常数下界。比较全负和单强世界，第一次查询前的交付分布完全相同，故至少以 $`1-\alpha-\beta`$ 的概率发起一次询问。结合第 4 节得到定理 2。 $`\square`$

当 $`h`$ 也增长时，(7) 保留显式因子，不能把 $`\Theta_h`$ 直接用作一致等价式。另一个下界来自第 3 节的单强世界。取其余项为足够小的负数，使真值跨度小于 $`2e(h+1)`$。将每个真值舍入到最近的 $`2e`$ 格点是合法回答，每问最多有 $`h+2`$ 种记录。截断后的叶数论证再给 $`\Omega(\ln N/\ln(h+2))`$。这两条下界没有覆盖全部增长区间的常数。

<a id="small"></a>

## 6　误差随规模变小时，怎样重新得到对数次询问？

### 6.1　一次失败的删除很快就会过期

考虑一种错误的做法。持有当前最大值至少为 $`T`$ 的保证。按第 3 节的二分树试删一块，若新估计至少为 $`T-e`$，接受并把保证降为 $`T-2e`$。否则分裂该块，叶子失败则把此编号永久留在池中。每次接受后的数值保证都正确，最终却可能无法交付要求大小的组。

取 $`m=8,s=3,g=\rho,e=g/100`$。以下以 $`e`$ 为单位。只有 $`135,456`$ 的真值分别为 100、95，其他全为负 100。首问估计 100，按保守的 $`g-2e`$ 取初值 98。按第 3 节分成三个近等大的桶 $`12,346,578`$，逐层从左到右，失败的非叶块在中间切分，奇数块左短右长。**每次估计都可以恰好等于真值。**

| 块 | 试删后真最大值及估计 | 操作后保证 |
|---|---:|---:|
| 12 | 95 | 98 |
| 346 | −100 | 98 |
| 578 | −100 | 98 |
| 1 | 95 | 98 |
| 2 | 100 | 96 |
| 3 | 95 | 94 |
| 46 | −100 | 94 |
| 5 | −100 | 94 |
| 78 | 95 | 92 |
| 4 | −100 | 92 |
| 6 | −100 | 92 |

含首问共 12 问， $`2\cdot12e\lt g`$，最终却剩 $`1456`$ 四个编号。试删 1 时需要估计值至少 97，得到 95，便把 1 永久留下。删掉 2 后，门槛变成 95，删 3 也就成功了。此时真实最大者已转到 $`456`$，早先的失败不再证明 1 有用。误差累计界本身不能维持「池中每个保留点都不可少」这一条件。

若改用整池起步、先二分成 $`1234,5678`$ 的变体，试删 1 时将 95 估作 94，其余估计准确，13 问也得到同样的四个编号。下方代码从各自的起始分块生成两条轨迹。

### 6.2　随机重试只保留真实保证

令 $`b=\min(s,m-s)`$，仍在较小侧维护编号池。初查估计低于 $`g-e`$ 则未决，否则立 $`T=g-2e`$。当池大小 $`l\ge2b`$，用新鲜随机性均匀试删 $`\lfloor l/(2b)\rfloor`$ 个编号，仍按 $`T-e`$ 决定是否接受。接受后令 $`T\gets T-2e`$，拒绝则保持 $`T`$ 不变。**拒绝后不记录任何永久保留标记。**

固定当前一个真值至少为 $`T`$ 的候选。试删块与其相交的概率至多 $`1/2`$，所以条件成功概率至少 $`1/2`$，与对手如何使用误差无关。每次成功把池缩小至少 $`1/(4b)`$ 的比例。令 $`a=\lceil4b\ln(m/(2b))\rceil+1`$。取 $`q=\lceil4a+16\ln(1/\beta)\rceil`$ 次尝试上限，由与成功率 $`1/2`$ 的二项变量耦合及其下尾界，未能缩到不足 $`2b`$ 的概率至多 $`\beta`$。超限未缩完就未决。

此后逐编号比较强制入选和强制排除的两个子范围，空范围跳过，取估计较高的一侧。每个编号至多损失 $`2e`$，至多 $`4b`$ 问。令 $`Q=1+q+4b`$，若 $`2Qe\le g`$，结尾只剩一组，保证非负。费用为 $`O(\ln N+\ln(1/\beta))`$。这是一条充分条件。

### 6.3　确定程序可以用正奖励保住见证

另一种做法不把失败标记带到更低门槛。在较小侧 $`R(H)=H`$ 或 $`M\setminus H`$ 上加非负奖励 $`w`$。取

~~~math
D_0=1+\lceil\log_2\lceil m/b\rceil\rceil,\qquad
\lambda=5e,\qquad 0\lt10e(b+1)D_0\le g .
\tag{8}
~~~

**命题 3。** 满足 (8) 时，存在只用 $`O(\ln N)`$ 次报价的确定程序，对所有允许误差均不误交付且在强世界必成功。

沿 $`b`$ 个近等大桶的二分树作深度优先搜索。强制与禁止条件始终译为原组的 $`C,D`$。每次需要比较

~~~math
V(w)=\max_{H\in\mathcal H(C,D)}[u_H+w(R(H))]
~~~

与块 $`T`$ 内每项新增 $`\lambda`$ 后的值。若估计增量不超过 $`2e`$，真增量至多 $`4e`$，原有最优者不可能命中此块，否则增量至少 $`5e`$。永久排除它，回到原奖励。若估计增量超过 $`2e`$，真增量为正，**每个新最优者**都命中此块。保留新增奖励并递归检查子块，若是叶则直接强制入选。左子被排除时，父块的最优见证仍在右子中。

强世界中，当前最优值从不降低，至少为 $`g`$。每个获奖节点最终至少有一个强制叶后代（叶可算自己）。这是因为进入节点时新最优者均命中它，左子若获奖就递归得到一个这样的叶，否则删左保留最优者，右子就必须获奖。若已经强制 $`b`$ 片叶便可终止，深度优先下仍在访问的获奖祖先也都已有见证。故获奖节点至多 $`bD_0`$，访问至多 $`b+2bD_0`$ 个节点。若未提前完成，所有未排除叶均已强制，非空范围保证恰有 $`b`$ 个。每点奖励至多 $`\lambda D_0`$，一组总奖励至多 $`b\lambda D_0`$。

**实现这两个估计。** 先按引理 1 定价。若较小侧是原组，对不在 $`D`$ 的每项减 $`w_i`$，比较基准仍为 $`P_C`$。若较小侧是补集，对不在 $`D`$ 的每项加 $`w_i`$，比较基准用 $`P_C+w(M)`$。禁项价仍为 2。所有价格为正，比较基准小于 1，因 $`w_i\le\lambda D_0\le\rho/[2(b+1)]`$ 且 $`N\ge m`$。任一不触禁项的组，在新基准下恰好多得其较小侧定义所给的奖励，连遗漏必选项的组也按同式计。

对大小与 $`s`$ 相差 $`a'\ge1`$ 的非空组，未加奖励前比 $`P_C`$ 至少贵 $`a'\rho`$，可得奖励至多 $`(b+a')\lambda D_0`$。同层漏选必选项的也至少贵 $`\rho`$，奖励至多 $`b\lambda D_0`$。这些组的净值均低于零，强世界里不会干扰两次估计。空组和触禁项的组也不会胜出。故以相应基准减去实际回答确能估到 $`V`$，误差不超过 $`e`$。

最终候选真值至少 $`g-b\lambda D_0\ge2e`$，用**不加奖励**的一次单组报价，只在下端非负时交付。任何世界一旦出现空范围、无法确定唯一组、访问将超限或末检不通过，都返回未决。这样不必假设弱世界中的每次加奖查询都正确表示范围最大值。零误差时直接按第 3 节比较真值。 $`\square`$

<a id="bridge"></a>

## 7　报价能区分世界，执行费用还要另算

下面**另换一个零错交付问题**。这里买的是固定门槛下的精确硬报价，与 (1) 的误差模型分开。用它检验如何把前几篇的三个环节接在一起。

两种未知写法 $`I=(x,y)`$ 和 $`H=(x\oplus y,y)`$，原文是两个独立公平比特。两份合收均完整恢复。目标是在获取许可的观察后，承诺一串把寄存器恢复为 $`(x,y)`$ 的行加法。每次写一行付 1，只能把另一行加到这一行。选择程序时不能查看编码器名称或实际寄存器内容，执行端按承诺计算。观测在实际改写之前完成。

| 量 | $`I`$ | $`H`$ |
|---|---:|---:|
| 第一份单独可确定的原位比例 | 1/2 | 0 |
| 翻转均匀一位改变第一份的概率 | 1/2 | 1 |
| 匿名完整影响集，两个等概率结果 | $`\{1\},\{2\}`$ | $`\{1\},\{1,2\}`$ |
| 零漏保、同价为 1 的硬报价 $`2+4\min \lvert J\rvert`$ | 10 | 6 |
| 已知世界后真正需写的行数 | 0 | 1 |

表中硬报价的最小化约束为 $`F(J)=1`$。**取得一次这样的报价**另付 8。每付 1 可以抽一次新的匿名均匀翻转，低权限仅问预选一组是否命中，高权限允许看完整影响集。原位编号不透露，样本与待改写数据独立。没有一串共同的可逆行操作能同时把两个不同矩阵变成单位阵。

**最低硬预算为 9。** 查询不论选哪种集合，总有共同回答，完整观察也有共同的 $`\{1\}`$。任何有限询问路径都能沿共同记录保留两个世界，故硬预算必须允许问价并为 $`H`$ 留一次写入。直接问价达到 9。这一判断包括零错误随机程序，因为有限硬上限下，给定种子后的共同分支在两个世界都有正概率。

**有先验后的期望费用。** 给定 $`\Pr(H)=p\in(0,1)`$，硬预算 $`K\ge9`$ 为整数。单组中只有问第一份能够区分，漏掉即知 $`I`$。完整观察则两种世界都以一半概率直接识别。去掉无信息的询问，确定程序只须决定在共同回答的唯一延续分支上先试几次。无信息的随机结果也只能形成这些方案的混合。已知世界后立即交付最短写法。故分别最小化

~~~math
\begin{aligned}
C_{\rm one}&=\min_{0\le n\le K-9}
\{p+p(n+8)+(1-p)(2+6\cdot2^{-n})\},\\ C_{\rm full}&=\min_{0\le n\le K-9}
\{p+2+6\cdot2^{-n}\}.
\end{aligned}
\tag{9}
~~~

其中 $`p`$ 是实际期望写入， $`2(1-2^{-n})`$ 是有一半机会提前识别时截断的平均样本数，再加 $`8\cdot2^{-n}`$ 即得相应括号。等先验、 $`K=11`$ 时，直接问价为 $`17/2`$，单组最优 $`29/4`$，完整影响集最优为 4。

**同表、同观察、却不可识别。** 把 $`H`$ 换为 $`S=(y,x)`$。它和 $`I`$ 的匿名影响集同分布，所以任意命中询问、完整匿名观察及所有只依赖该覆盖函数的报价都无法区分。已知后实际最少为 3 写和 0 写。联合来看，任何同一串可逆更新都不能同时完成，故零错任务无法交付。这里缺的是能选对程序的证据。

<a id="verify"></a>

## 8　复算与反例

以下均为独立的 Python 3.10+ 标准库程序，保留断言。第一段按 (1)、(2) 对全部子集直接取最小值，与合法范围内的最大值比较。并重演旧的逐块删除为什么会多留一项。

~~~python
from itertools import product
from math import comb
def data(m,s):
    M=(1<<m)-1
    sets=[j for j in range(M+1) if j.bit_count()==s]
    rate=8*(s+1)*len(sets)*(1<<s)
    def value(u):
        out=[]
        for x in range(M+1):
            j=x.bit_count()
            if j==0:v=rate
            elif j<s:v=rate//2-2+2*comb(m-j,s-j)*2**(s-j)
            elif j==s:v=rate//2-u[sets.index(x)]
            else:v=rate//2-2
            out.append(v)
        return out
    return M,sets,rate,value
num=0
for m,s in [(3,1),(4,2),(4,3),(5,4)]:
    M,hs,rate,fn=data(m,s)
    worlds=tests=0
    legal=[]
    for C in range(M+1):
        for D in range(M+1):
            if C&D or C.bit_count()>s or D.bit_count()>m-s:continue
            cost=[(x&C).bit_count()+2*rate*(x&D).bit_count()+3*(x&~(C|D)).bit_count() for x in range(M+1)]
            legal.append((C,D,cost))
    for u in product((-1,0,1),repeat=len(hs)):
        val=fn(u);worlds+=1
        for C,D,cost in legal:
            tar=rate//2+3*s-2*C.bit_count()-max(v for v,x in zip(u,hs)if not x&D and C&x==C)
            assert tar==min(x+y for x,y in zip(val,cost))
            tests+=1
    print('quotes',m,s,worlds,tests)
    num+=tests
print('allquotes',num)
assert num==77220
from itertools import combinations
u={(1,3,5):100,(4,5,6):95}
def expired(roots,offset):
    A=set(range(1,9));T=98
    todo=list(roots);trace=[]
    while todo:
        block=todo.pop(0)
        B=A-set(map(int,block))
        v=max(u.get(x,-100) for x in combinations(sorted(B),3))
        est=v-offset*(block=='1')
        assert abs(est-v)<=1
        if est>=T-1:
            A=B;T-=2
        elif len(block)>1:
            h=len(block)//2
            todo.extend([block[:h],block[h:]])
        trace.append((block,v,est,T))
    assert (T,A)==(92,{1,4,5,6})
    print('expired',1+len(trace),sorted(A),[t[-1] for t in trace])
    return trace
z=expired(('12','346','578'),0)
assert [q[0] for q in z]==['12','346','578','1','2','3','46','5','78','4','6']
assert [q[1] for q in z]==[95,-100,-100,95,100,95,-100,-100,95,-100,-100]
assert len(expired(('1234','5678'),1))==12
~~~

~~~text
quotes 3 1 27 513
quotes 4 2 729 45927
quotes 4 3 81 3807
quotes 5 4 243 26973
allquotes 77220
expired 12 [1, 4, 5, 6] [98, 98, 98, 98, 96, 94, 94, 94, 92, 92, 92]
expired 13 [1, 4, 5, 6] [98, 98, 98, 98, 98, 96, 96, 94, 92, 92, 92, 92]
~~~

第二段先按整数幂而非浮点开方检查第 4 节的子表大小与包含概率。再缩小第 5 节的层数、块长和标志分母，枚举全部标志配置与强点，逐个模拟记录核对后验界，逐问检查「截至本问无风险则本问模拟回答合法」。`oracle` 行为候选数、问数、记录数、总组合数及按（有无风险，回答是否合法）分类的计数。缩小例检查逻辑，不用它验证渐近常数。末尾用原块长 32 单独核对第 33 项。布尔值记录是否计入风险，3 是模拟回答，8 是真值，计入风险后实际接口会将越界回答换回真值。

~~~python
from itertools import product,combinations
from collections import defaultdict,Counter
from fractions import Fraction as F
from math import comb
cnt=tree=0
ratio=F(1)
for m in range(2,51):
    for s in range(1,m):
        N=comb(m,s)
        for h in range(2,9):
            n,b,K=m,s,N
            for r in reversed(range(1,h)):
                b=min(b,n-b)
                assert K==comb(n,b) and K**h<=N**(r+1)
                if K**h<=N**r:continue
                cnt+=1
                z=next(u for u in range(b+1,n+1) if comb(u,b)**h>N**r)-1
                K2=comb(z,b)
                ratio=max(ratio,F(z+1,z+1-b))
                assert K2**h<=N**r<=(K2*17)**h and K**h <= (K2*17)**h *N
                assert K2*comb(n,z)==K*comb(n-b,z-b)
                n=z;K=K2
            assert K**h<=N
            tree+=1
print('partitions',cnt,tree,ratio)
vis=total=0
for m in range(2,10):
    for b in range(1,1+m//2):
        coords=range(m)
        for z in range(b,m):
            count=Counter()
            for W in combinations(coords,z):
                count.update(combinations(W,b))
            assert len(count)==comb(m,b) and set(count.values())=={comb(m-b,z-b)}
            vis+=len(count);total+=sum(count.values())
print('small',vis,total)
# independent simulation conditional lazy layered oracle, units e=2, g=10, a0=-1, a1=2, a2=6
def oracle(n,h,B,steps,p):
    g=10;a=(-1,2,6);e=2
    stats=Counter();hist=defaultdict(Counter)
    for flags in product(range(1<<n),repeat=h):
        prob=1
        for f,x in zip(flags,p):
            prob*=x.numerator**f.bit_count()*(x.denominator-x.numerator)**(n-f.bit_count())
        W=[max([v for v,Fj in zip(a[1:],flags) if Fj>>i&1]+[-1])for i in range(n)]
        ret=[set()for _ in range(h)];tr=[];notes=[];lines=[];prev=0
        for time in range(steps):
            w=[(2*i+prev*(i+1)+time*(1-3*i))%7 for i in range(n)]
            c=-15 if time!=2 else 1
            low=max(c,-1-min(w))
            for j in range(h):
                ix=sorted(set(range(n))-ret[j],key=lambda x:(w[x],x))
                for b in range(0,len(ix),B[j]):
                    block=ix[b:b+B[j]];ret[j].update(block)
                    if len(block)<B[j]:break  # already retired, no test
                    pos=bool(flags[j]&sum(1<<i for i in block))
                    notes.append((j,tuple(block),pos))
                    if pos:
                        low=max(low,a[j+1]-w[block[-1]]);break
            prev=low+e
            tr.append(prev)
            adjacent=any(flags[j+1]>>i&1 for j in range(h-1) for i in ret[j])
            lines.append((prev,w,c,adjacent,ret[-1].copy()))
        key=tuple(tr),tuple(notes)
        hist[key][-1]+=prob
        for j,f in enumerate(flags):
            for i in range(n):
                if f>>i&1:hist[key][j,i]+=prob
        for k in range(n):
            danger=k in ret[-1] or any(flags[j+1]>>i&1 for j in range(h-1) for i in ret[j])
            legal=True
            for v,w,c,cross,top in lines:
                V=max([c]+[(g if i==k else y)-w[i]for i,y in enumerate(W)])
                assert V>=v-e
                assert cross or k in top or abs(V-v)<=e
                if V>v+e:legal=False
            assert danger or legal
            stats[danger,legal]+=1
    for key,z in hist.items():
        for j,x in enumerate(p):
            for i in range(n):
                assert F(z[j,i],z[-1])<=x/(1-(1-x)**B[j])
    assert sum(y[-1]for y in hist.values())==p[0].denominator**n*p[1].denominator**n
    print('oracle',n,steps,len(hist),sum(stats.values()),sorted(stats.items()))
for n,steps in ((5,1),(6,2),(6,3),(7,2)):
    oracle(n,2,(2,3),steps,(F(1,2),F(1,3)))

# h=1, g=8, e=4. Recompute the actual reply before and after retiring a short tail.
def single(flags,plant,retire_tail):
    w=[0]*33
    live=sorted(range(33),key=w.__getitem__)
    low=-1;out=set()
    while live:
        block,live=live[:32],live[32:]
        if len(block)<32:
            if retire_tail:out.update(block)
            break
        out.update(block)
        if flags.intersection(block):
            low=max(low,2-w[block[-1]])
            break
    v=max((8 if j==plant else 2 if j in flags else -1)-w[j] for j in range(33))
    return plant in out,low+4,v
assert single(set(),32,False)==(False,3,8)
for marks in [set()]+[{i} for i in range(33)]:
    for i in range(33):
        risk,reply,v=single(marks,i,True)
        assert risk or abs(reply-v)<=4
print('tail',single(set(),32,False),single(set(),32,True))
~~~

~~~text
partitions 34072 8575 29/7
small 2761 24001
oracle 5 1 6 5120 [((False, True), 192), ((True, False), 2336), ((True, True), 2592)]
oracle 6 2 28 24576 [((True, False), 18304), ((True, True), 6272)]
oracle 6 3 32 24576 [((True, False), 18304), ((True, True), 6272)]
oracle 7 2 28 114688 [((False, True), 144), ((True, False), 77056), ((True, True), 37488)]
tail (False, 3, 8) (True, 3, 8)
~~~

第三段核对第 6.3 节。把 $`e`$ 作为一个单位，取 (8) 等号， $`g=\rho`$。在小的三值盒上，凡真增量在 $`(0,4]`$，便把两种合法决策都递归检查。输出为 $`m,s`$、强世界数、终叶数、两条分支都合法的节点数、最大访问数。受限报价的物理实现由引理及第 6.3 节的价差证明负责，此处只检验搜索逻辑。

~~~python
from itertools import combinations,product
def test(m,s):
    M=set(range(m));b=min(s,m-s)
    H=list(map(set,combinations(M,s)))
    sides=H if s==b else [M-x for x in H]
    buckets=[list(range(i,m,b)) for i in range(b)]
    D=1+(max(map(len,buckets))-1).bit_length()
    g=10*(b+1)*D
    worlds=leaves=splits=maximum=0
    for u in product((-g,g-2,g),repeat=len(H)):
        if max(u)<g:continue
        worlds+=1
        def dfs(todo,I,O,w,n):
            nonlocal leaves,splits,maximum
            assert n<=b+2*b*D and I.isdisjoint(O)
            S=[(u[i]+sum(w[j] for j in x),x,u[i])
               for i,x in enumerate(sides) if I<=x and x.isdisjoint(O)]
            v=max(a for a,x,val in S)
            assert v>=g and max(w)<=5*D
            if not todo or len(I)==b:
                assert len(S)==1 and S[0][2]>=g-5*b*D
                leaves+=1;maximum=max(maximum,n)
                return
            z=todo[0];T=set(z);sub=todo[1:]
            v2=max(a+5*len(T&x) for a,x,val in S)
            if v2<=v+4:
                dfs(sub,I,O|T,w,n+1)
            if v2>v:
                r=[a+5*(i in T) for i,a in enumerate(w)]
                if v2<=v+4:splits+=1
                if len(z)==1:dfs(sub,I|T,O,r,n+1)
                else:
                    h=len(z)//2
                    dfs([z[:h],z[h:]]+sub,I,O,r,n+1)
        dfs(buckets,set(),set(),[0]*m,0)
    print(m,s,worlds,leaves,splits,maximum)
for m,s in ((3,1),(3,2),(4,2),(4,3),(5,1),(5,4)):test(m,s)
~~~

~~~text
3 1 19 26 7 5
3 2 19 26 7 5
4 2 665 764 99 6
4 3 65 93 28 5
5 1 211 323 112 7
5 4 211 323 112 7
~~~

第四段从两行二元矩阵的实际原像、影响和可写后继开始，枚举每次可问的全部集合，按相容权重递推费用。末行比较五种先验、两种权限、八个预算共 80 种组合，并打印等先验时预算 9 到 12 的结果。

~~~python
from fractions import Fraction as F
from itertools import product
from functools import lru_cache
U=((1,2),(3,2),(2,1))
def hits(M,i): return sum(1<<j for j,row in enumerate(M) if row>>i&1)
def read(J,rows,x):
    return tuple((row&x).bit_count()%2 for j,row in enumerate(rows) if J>>j&1)
def fixed(J,rows):
    z=0
    for x in range(4):
        eq=[y for y in range(4) if read(J,rows,x)==read(J,rows,y)]
        z+=sum(all(((x^y)>>i&1)==0 for y in eq) for i in range(2))
    return F(z,8)
def fam(M):
    masks=[hits(M,i) for i in range(2)]
    return [j for j in range(1,4) if all(j&a for a in masks)]
def conv(A,target=(1,2)):
    L={A};v={A}
    while target not in L:
        L={((a^b,b) if i==0 else (a,a^b)) for a,b in L for i in (0,1)}-v
        assert L
        v|=L
        yield len(L)
C=8
for M in U:
    print("M",M, [fixed(j,M) for j in range(4)],sorted(hits(M,i) for i in range(2)),fam(M),2+4*min(j.bit_count() for j in fam(M)),len(list(conv(M))))
assert [len(list(conv(M))) for M in U]==[0,1,3]
for a,b in product(range(1,7), repeat=2):
    f=lambda M:min(a*(j&1)+b*(j>>1) for j in fam(M))
    assert [f(M) for M in U]==[a+b,a,a+b]
def obs(w,j):
    out=[hits(U[w],i) for i in (0,1)]
    if j>=0:out=[int(bool(a&j)) for a in out]
    return out
@lru_cache(None)
def dp(z,o,h,full):
    if not z or not o: return (0 if not o else 1) if h>=bool(o) else float("inf")
    if h<=0:return float("inf")
    ans=C+F(o,z+o) if h>=C+1 else float("inf")
    for j in range(-full,4):
        u,v=obs(0,j),obs(1,j);s=1
        for a in set(u+v):
            x=z*u.count(a);y=o*v.count(a)
            s+=F(x+y,2*(z+o))*dp(x,y,h-1,full)
        ans=min(ans,s)
    return ans
checks=0
for x,y in [(1,1),(1,4),(5,1),(3,2),(9,1)]:
    p=F(y,x+y)
    for full,h in product((0,1),range(8,16)):
        z=dp(x,y,h,full)
        if h<=8:assert z==float("inf")
        else:
            f=lambda n:p+(2+(C-2)*F(1,2**n) if full else p*(n+C)+(1-p)*(2+(C-2)*F(1,2**n)))
            assert z==min(f(n) for n in range(h-C))
        checks+=1
print(checks,[str(dp(1,1,h,0)) for h in range(9,13)],
      [str(dp(1,1,h,1)) for h in range(9,13)])
assert dp(1,1,11,0)==F(29,4) and dp(1,1,11,1)==4
~~~

~~~text
M (1, 2) [Fraction(0, 1), Fraction(1, 2), Fraction(1, 2), Fraction(1, 1)] [1, 2] [3] 10 0
M (3, 2) [Fraction(0, 1), Fraction(0, 1), Fraction(1, 2), Fraction(1, 1)] [1, 3] [1, 3] 6 1
M (2, 1) [Fraction(0, 1), Fraction(1, 2), Fraction(1, 2), Fraction(1, 1)] [1, 2] [3] 10 3
80 ['17/2', '15/2', '29/4', '29/4'] ['17/2', '11/2', '4', '13/4']
~~~

<a id="scope"></a>

## 9　来源和边界

- [第十一篇第 6 节](./11-observation-and-prices.md#grid)在已知覆盖格距时重建函数值。[第十二篇](./12-priced-queries.md)在硬门槛下识别整个可行族。这里用的是漏保加价的最优标量，只要交付一份合格方案。三种任务的询问数不通用。
- [Blumrosen 与 Nisan](https://www.microsoft.com/en-us/research/wp-content/uploads/2005/01/demand.pdf#page=4)的间接效用查询返回最优标量。取估值为 $`F`$，其值就是 $`1-\Psi`$。[Ajtai 等](https://arxiv.org/abs/1501.02911)研究有限精度的成对比较。本文一次可涉及整个候选族，误差直接加在优化后的数值上。成对比较的下界不能直接移来。
- 固定 $`h`$ 的量级结论依赖完整参数盒、每个候选的带编号输出、足够自由的逐项定价和逐次因果误差。若把判断目标换成仅答有无，或额外给出最优组合编号，需另证下界。对随规模变化的 $`h`$，第 4、5、6 节只给显式界和充分条件。
- 真实改写的最短路还需要[第十四篇](./14-rewriting-with-readers.md)那样的操作目录。第 7 节展示了怎样共同计费。若能免费查看编码器或原位编号，观察权限发生变化，原来的硬预算下界不能继续使用。
