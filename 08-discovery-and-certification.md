# 第 8 篇　找到一处改善、核证一整套改动、算出全部价值，各要付多少？

**可选接管、共享后继与有限标注的同一份账本**

研究稿 v0.1 · 2026-12-26 · [研究目录](./README.md) · [差值发现](./04-computing-differences.md) · [安全回退](./05-errors-and-fallback.md) · [寻找合格改进](./06-shared-feedback.md)

一个已有控制器可以在许多地方改动。越早改动，越可能进到原来很少见的分支。最终留下指数多种可能的执行方案。现在分别交付三个结果。

1. 当有明显改善时，交出一份真正变好的规则。
2. 对每一份合法组合，给出相对旧控制器的收益差，误差同时受控。
3. 给出全部规则各自的价值，允许共享所有计算。

在[第 7 节的同一个系统](#family)中，只允许每条路径改动两次。让每个专用分支只需读一行，共同部分长为 $r^2$，固定误差、改善门槛和置信水平。三个任务分别需要的最坏费用是
$\Theta(r)$、$\Theta(r\ln r)$、$\Theta(r^2)$。
这里有 $r$ 个独立的改动方向，系统允许在看到分支后决定是否继续接管。算法必须自己找到不同的后继。三项任务允许完全相同的操作，每次读转移行和购买终局标注都收费。若还要求保留更多收益，**能否看见分支后再撤回改动**也会改变最优费用的阶。第 1 至 6 节证明一般工具。只关心这一项分离时，可直接读[第 7 节](#family)。

[合法前缀](#prefix) · [必要信息](#directions) · [提前停止](#early) · [联合检查](#joint) · [有限标注](#sample) · [准入与交还](#safety) · [严格分离](#family) · [复算](#compute) · [来源和边界](#scope)

<a id="prefix"></a>

## 1　同一过程的两个部分

### 1.1　已知的可控前缀

前缀是显式给出的有限有向无环图。状态 $h$ 包含可用的全部决策信息，例如阶段、已消费的资源和仍须履行的承诺。给定起点分布。每个状态的合法动作及其转移概率已知。有一份在**所有**这些状态都定义的确定基准 $a_0(h)$，包括原来从不到达的状态。

实际动作不同于 $a_0(h)$ 时，记一次偏离。每条可能路径至多偏离 $b$ 次。状态与剩余次数可见，下一步的条件律只依赖眼前的状态与动作。除这一计数外，前缀各处按可见历史分别改选，不存在必须共用一个未知决定的额外限制。合法控制器可随时永久交还基准。一个控制器在不同分支上修改了很多位置，只要每条路径的次数合规，就在此范围内。若限制整张规则表只能改 $b$ 行，须另建约束。

前缀最后到达收益已知的出口，或进入共同续程。收益在 $[0,1]$。用一个已知成功概率代表同值的已知出口即可。离开前缀后不再改变控制规则。若两个入口承诺不同、信息不同、后验不同或剩余时间不同，必须在此处分开，除非已有等价证明。

### 1.2　查询和标注是两种操作

- **结构。** 续程是有限暂态随机过程，允许有环。每个状态的标识已见时可按公开正价格付费，取得该行转移、已知出口和新标识，重复使用已知结果免费。未给出的行可独立改成直接给任一 $v\in[0,1]$ 的出口，已有行保持不变。必须满足暂态，不能免费读取未发现的行。这里比[第四篇的自由补全条件](./04-computing-differences.md#model)显式多允许中间概率，后面的平局扰动会用到它。标识与价格只用于识别和计费。
- **标注。** 对能够按合法接口单独试验的某些入口，可购买一条独立的 $[0,1]$ 结果，均值为该入口的真实续值。第 5 节取单位价。必须能点名并重复访问所购坐标。没有该权限时，只能用结构信息或其他已证的观测模型。
- **边界。** 先处理只用结构的情形。到某个时刻后，可将仍未知的续值冻结成待标注的坐标，或有些位置本来就只能标注。用已发现的行把每种规则的增益写成已知常数与这些坐标的线性函数。能否继续按结构付费、能否直接购得某个坐标及其计费，都由同一份操作目录规定。算法不能把一次廉价试验擅自等同于任意长的付费轨迹。

下文比较读行和标注费用。前缀输入、消元、规划、随机数、核证和部署另列。独立核证若须重新购买同一份数据，也要重计。对精确代数部分可用有理输入。

<a id="directions"></a>

## 2　哪些差值必须保留？

### 2.1　一个局部生成集

用向量 $P_0(h)$ 记录从 $h$ 交给基准直至离开前缀的出口分布。用 $P_a(h)$ 记录只在这一步选 $a$，随后交还的出口分布。两者都可按逆拓扑次序计算。记

$$
G_{ha}=P_a(h)-P_0(h),\qquad
b_h=\text{从起点以正概率走到 }h\text{ 所需的最少偏离次数}.
$$

不可达记作无穷。$b_h$ 可用每条正概率转移边上的零一偏离费用顺推。只保留 $b_h<b$ 且 $a\ne a_0(h)$ 的行。

记 $\Pi$ 为全部合法确定规则，$P_\pi$ 为它的起点出口分布，$P_0$ 为起点基准分布。以下取实线性张成。

**定理 1。**

$$
\operatorname{span}\{P_\pi-P_0:\pi\in\Pi\}
=\operatorname{span}\{G_{ha}: b_h<b,\ a\ne a_0(h)\}.
\tag{1}
$$

**从左到右。** 沿着新规则的轨迹观察基准的出口分布向量。它在出口处等于对应单位向量。每一步的条件期望增量恰是 $G_{ha}$。逐步相加得

$$
P_\pi-P_0=\sum_{h,a}x^\pi_{ha}G_{ha},
\tag{2}
$$

其中 $x^\pi_{ha}$ 是按**新规则**到达 $h$ 并选 $a$ 的概率。用旧轨迹的概率会漏掉新到达的状态。

**从右到左。** 对每个保留的 $h$，固定一条只用 $b_h$ 次偏离的正概率路径。只在这条路径仍匹配时执行其前序操作，偏离路径就交还。抵达指定历史时两份规则分别取 $a$ 和基准，之后都交还。二者合法，起点出口分布之差是 $G_{ha}$ 乘上同一个正到达概率。两份规则分别减去基准再作差，即得所需生成方向。

如果只允许依赖公开状态与计数的确定规则，也可在目标路径的各个状态及相应计数上预设动作，其他处照旧。两份规则只在目标状态与指定计数处相异，并将目标之后的动作设回基准。无环性保证前序中改过的状态不可能在目标之后再次出现。目标状态仍有正到达概率。

式 (1) 保留差值的线性空间。只拿这组方向分别挑最优动作，未必能得到一个合法组合。优化时仍须用真实到达概率与整套控制约束。

### 2.2　结构行的最低精确证书

先设续程可全部按行查询。将 (1) 保留的行限制到未知入口，组成矩阵 $A$，续程中非入口状态的初始项补零。记完整续程的暂态转移为 $P$，定义

$$
D=A(I-P)^{-1},\qquad
J=\{i:D_{\cdot i}\ne0\},\qquad H=\sum_{i\in J} w_i,
\tag{3}
$$

其中 $w_i$ 为第 $i$ 行的实际读取价格。这里的 $D$ 只作刻画，算法不先展开整个图。

**定理 2。** 同时精确求出全部起点增益的最小行证书为 $J$，价格 $H$。已知拓扑次序的无环续程按最早的非零列展开，恰好支付 $H$。一般暂态情形包含发现费用也至多支付 $2H$。

读过集合 $O$ 后先消去其中转移。令 $U$ 为未开区域，$v$ 是未开行的真实续值。每个生成方向此时有形式 $c_j+F_{j\cdot}v$。具体为

$$
F=A_U+A_O(I-P_{OO})^{-1}P_{OU}.
$$

只有已见标识才可能有非零列。每份合法控制器的起点增益相应写成
$\Delta_\pi(v)=c_\pi+f_\pi^\top v$。
由 (1)，$f_\pi^\top$ 的张成空间正是 $F$ 的行空间。已知常数也要按 (2) 合成。

把 $D(I-P)=A$ 中的已知部分消去，得

$$
D_{\cdot U}\left(I-P_{UU}-P_{UO}(I-P_{OO})^{-1}P_{OU}\right)=F.
\tag{4}
$$

括号内是可逆的舒尔补。$F=0$ 当且仅当全部必要行都已读。若仍有某个 $f_\pi$ 非零，所有未开坐标可独立改成直接出口，至少有两种合法补全给出不同的增益。反之可用已读部分复算差值。按[第四篇第 3、4 节](./04-computing-differences.md#support)对这一组线性方向处理即得两条费用保证，下一节再给一份可以中途停止的统一顺序。

**何时只判定也必须读这么多？** 若真实所有规则与基准打平，必要行的真实值全在 $(0,1)$ 内，那么判断“是否有严格改善”、判断“是否每份都不亏”、或保证挑到一个最优规则，也都必须读出 $J$。确实，$F$ 的非零列可由其中尚未读出的必要列张成。原因是把所有未读必要行临时按真值展开后，其他列都变成零。若 $A_*=J\setminus O,\ Z=U\setminus J$，则

$$
F_{\cdot Z}=-F_{\cdot A_*}K,
$$

$K$ 记录从 $A_*$ 出发、在 $O\cup A_*$ 内继续，首次进入 $Z$ 的概率。若还存在非零方向，就能对一个尚未读出的必要坐标作正负两种小扰动，其他未读行直接取各自真值。某份规则相对基准的差值可正可负。因此两项判定都可能改变，也没有一个规则在正负两侧同时最优。

仅有起点打平不够。例如两个入口值为 $A=1/2+V_u/2,\ B=1/2$，真实 $V_u=0$。只打开两个入口就知道 $A$ 不差，精确差却还需要 $u$。把 $A$ 改成 $V_u/2$ 并取真实 $V_u=1$，同样打平，但无须读 $u$ 便能排除严格改善。这些是允许独立改变未开坐标时的结论，额外参数约束会改变答案。


<a id="early"></a>

## 3　同一条读取顺序可以在多种精度下停手

这里暂不买标注。尚未打开的各行可以独立接到任意直接出口。读过集合 $O$ 时，把每个未知值取 $1/2$，同时给出全部增益的中心。任何程序在相同观测上的最小同时最坏绝对误差恰为

$$
R_O=\tfrac12\max_{\pi\in\Pi}\|f_\pi\|_1 .
\tag{5}
$$

上界来自同一个中心。下界只需取半径最大的那份规则，在使它最大和最小的两个补全间，任何共同报告至少有一边达到该半径。读更多行只会缩小可能集合。

令 $C_\eta$ 为这个真实输入上，能把半径降至 $\eta$ 以内的最便宜行集价格。给证书者允许直接指认行。实际程序仍须付发现费。令 $Q_\varepsilon$ 为程序第一次达到 $R_O\le\varepsilon$ 的累计真实行费。

**定理 3。** 有一条不看目标精度的顺序，同时满足

$$
Q_0\le2H,\qquad
Q_\varepsilon\le\min\left\{2H,\frac{2\varepsilon}{\varepsilon-\eta}C_\eta\right\},
\qquad 0\le\eta<\varepsilon .
\tag{6}
$$

例如，用最便宜的半误差证书作比较，费用至多是它的四倍。

**执行。** 为每个未开标识保留累计数 $z_i$，初值零。只要 $R_O>0$，取实现 (5) 的一份规则，置 $a_i=|f_{\pi,i}|$。下面的累计数只用于决定次序。

$$
\lambda=\min_{i:a_i>0}\frac{w_i-z_i}{a_i},\qquad
z_i\gets z_i+\lambda a_i .
$$

从 $a_i>0$ 且 $z_i=w_i$ 的行中按固定规则选一行，支付 $w_i$ 并打开。更新系数，保留其余所有累计数。碰到并列，下一步允许 $\lambda=0$。每次至少解决一行，零系数的消失和重现均无须清账。

**证明。** 第 2 节的 $K$ 非负且行和至多一。左乘当前规则的访问量，就有
$\sum_{i\in Z}a_i\le\sum_{i\in A_*}a_i$。
因此每轮新增累计量至少有一半落在 $J$ 中。每行一生累计不超过自己的价格，已开行都正好达到价格，得 $2H$。

再固定一份实现 $C_\eta$ 的行集 $S$。对本轮选出的 $\pi$，假想现在补开 $S\setminus O$。这些边界坐标的系数消失，另有部分质量转移给余下坐标。首次到达概率的行和至多一，故

$$
2\eta\ \ge\ \|f_{\pi,O\cup S}\|_1
\ \ge\ \|f_{\pi,O}\|_1-2\sum_{i\in S\setminus O}a_i .
$$

于是本轮 $S$ 内的权重至少为 $R_O-\eta$，全部权重为 $2R_O$。停手前 $R_O>\varepsilon$，两者之比至多 $2\varepsilon/(\varepsilon-\eta)$。逐轮相加得 (6)。证明允许每轮换一份最难的规则。已知拓扑时若改用第 2 节的顺序，可以在精确任务上省掉因子二，本文没有把这项节省同时套到 (6) 的近似项上。

**常数与精度差都重要。** 两个动作各以总质量 $t\in(0,1]$ 均匀走向自己一侧的 $n$ 个入口，剩余质量给相同的已知出口。入口每行价格一，普通入口各自指向互不相同的新行，后者价格大于 $2n$。只有一个特殊入口，直接转向对侧同编号入口。实际续值都为 $1/2$。允许的输入仍是自由补全模型，算法没有“必有一个特殊入口”的先验。

初始半径为 $t$，打开普通入口只是把系数转给新行。单开特殊入口即可把半径降为 $\eta=t(1-1/n)$。选任意 $\eta\le\varepsilon<t$。未知拓扑时，沿普通回答序列，让最后一个被查的入口特殊。先前所有回答都相容，若改查昂贵行则已经付得更多。因此任一确定程序在某个此类输入上须付至少 $2n$，而 $C_\eta=1$。这个图无环。让 $\varepsilon$ 从下方逼近 $t$，(6) 的第二个系数趋于 $2n$。即使给定第一侧先于第二侧的拓扑次序，只在第一侧安排特殊入口，也能在自由补全类中迫使查 $n$ 行。固定任意 $0<\varepsilon<1$，取足够大的 $n$ 和 $t=\varepsilon n/(n-1)$，同精度比较 $Q_\varepsilon/C_\varepsilon$ 没有通用常数界。此处结论针对确定程序。

**读完一行，秩能变多少？** 消去自回路与已读区域后，其他列的更新形如 $F'_j=F_j+q_j F_i$，$q_j\ge0$，新见列原来算零。所以未缩放矩阵的秩不会增加，一次至多降一。由第 2 节的列张成关系，当前最便宜的列基价格还是剩余精确读费的下界。秩很小也可能很难发现抵消位置，上面的整个反例只有秩一。

<a id="joint"></a>

## 4　同时检查有多少工作？

### 4.1　固定世界与低维极点

给定一组边界值 $v$，在前缀状态附上剩余偏离次数 $j$。选 $a$ 要扣 $d(h,a)=\mathbf1\{a\ne a_0(h)\}$。用实际出口值作边界，按逆拓扑递推

$$
T(h,j)=\mathop{\mathrm{opt}}_{a:d(h,a)\le j}
\sum_{h'}p(h'\mid h,a)\,T(h',j-d(h,a)).
$$

最后对起点取平均并减去同一 $v$ 下的基准。取最大或最小都可以。只计算误差项时，将已知常数清零，边界改用扰动量。对一份已指定的规则检查永久交还，在尚未交还时只比较照做和立即永久交给基准。若规则依赖额外记忆，要把该记忆加入状态，必要时展开历史。见[第五篇](./05-errors-and-fallback.md#rollback)。

设共同边界为 $v=\bar v+\operatorname{diag}(\rho)u$，$|u_i|\le1$。作秩分解 $F\operatorname{diag}(\rho)=LH'$，内维为 $r$。记 $H'$ 的列为 $g_i$。所有可能改变差值的扰动都经由

$$
z=\sum_i u_i g_i \in \sum_i[-g_i,g_i].
$$

这是线段的闵可夫斯基和，称为带状多面体。删去零列，平行列按同方向合并线段，剩 $s$ 个方向。$r=0$ 时一个点足够。$r>0$ 时只需至多

$$
2\sum_{j=0}^{r-1}\binom{s-1}{j}
\tag{7}
$$

个极点，就能分别求 $\max_v\max_\pi\Delta_\pi(v)$、$\min_v\min_\pi\Delta_\pi(v)$，以及把扰动单独作为目标的最大半径。最后一项利用了扰动盒关于零对称。特别地，(5) 可直接从这里取到一份最难的规则。盒若只是联合可行域的外包，则结论给安全外界。

**枚举与复核。** 固定规则时目标对 $z$ 仿射，每个极点都能用一个不垂直于任何生成列的方向 $w$ 唯一暴露。相应取 $u_i=\operatorname{sgn}(g_i^\top w)$，合并前若方向相反须还原符号。逐条加过原点的超平面，新增区域至多等于其上由旧超平面切出的区域数。用 $s=1$ 或 $r=1$ 时至多两个区域起推，二项式递推给出 (7)。

伸展一条部分符号串 $\sigma$ 时，检查已指定的每个 $\sigma_i g_i^\top w\ge1$。严格正的共同余量可由缩放达到一。不可行等价于这些带符号向量的凸包包含零，可提交非负、和为一、加权和为零的系数。逐节点核对正反两支即可保证没有遗漏。每个可行内部节点至少延伸到一个完整区域，所以至多用 (7) 乘 $2s$ 次可行性检查。若前缀共 $E$ 条动作转移边，每个极点的递推用 $O((b+1)E)$ 次算术运算，另计出口求值、矩阵消元、精确位长、存储和检查证书。$r$ 增大时不承诺快速。

### 4.2　谁在看到未知量之前选方案？

若要先交付**同一份**控制器，不能逐个极点挑完动作再取最差。允许独立随机化且真实世界不以抽签结果为条件选择时，有另一种精确算法。

令 $X$ 是在状态与剩余次数上按动作流出的非负流。每个点的出流等于起点注入加上游按转移概率送达的流，出口只进不出。行和为正时归一化得到合法随机控制器，未到达处用基准。也可在开始前为每个状态和计数抽好动作，故同一占用流集合是确定规则流的凸包。记流 $x$ 的增益为 $\beta(x)+d(x)^\top u$，两项由 (2) 给出且对流线性。最大保证改善值等于

$$
\max_{x\in X,t}\left\{\beta(x)-\sum_i t_i:\ t_i\ge d_i(x),\quad t_i\ge-d_i(x)\right\}.
\tag{8}
$$

对固定流，盒的最差贡献为负的一范数，故得此线性规划。由有限矩阵博弈的极小极大定理，对方可在盒顶点间混合。因为收益仿射，只保留其均值即可，等价于 $\min_v\max_\pi\Delta_\pi(v)$。下界证书为可行流，上界证书为一份共同世界及其中的最优递推表。两数相等即闭合。

存在一个最优混合只须至多 $r+1$ 份确定规则。写每份规则的收益为 $\beta_\pi+y_\pi^\top z$。在最坏均值 $z^*$ 上，最优混合中所有正权规则都达到同一最优值。保住平均斜率就保住平均截距。支持数若大于 $r+1$，斜率仿射相关，沿相关方向改变权重直至至少一项为零，重复即可。

**一个秩一例子。** 只有一个 $v\in[0,1]$，基准成功率是 $3/8+v/4$，两个替换分别为 $5/16+v/2$ 与 $9/16$。二者增益是 $1/16\pm(v-1/2)/4$。每份单独用都有亏损世界，保留基准的确定最优保证为零。等权混合保证 $1/16$，在 $v=1/2$ 达到共同上界。逐个端点换动作会误报 $3/16$。若须每个抽签结果都安全，或对方能看见抽签再改世界，(8) 的保证也不能照用。

<a id="sample"></a>

## 5　用一批终局样本覆盖整个差值空间

如果实际标注只能沿旧轨迹得到，先检查能否访问所需位置。一个新分支从未被旧规则访问，且所有其他观测与这个分支的收益无关时，把它改成全胜或全败不会改变任何旧记录。若两种世界的最优行动相反，就不能从这些记录统一判定。下面明确增加按点付费试验的能力。

### 5.1　结论和可检验的抽样分布

冻结一次发现过程的结果，保留 $m$ 个能影响差值的待标注位置。只对 $F$ 的行空间 $\mathcal E$ 作保证。记 $r=\dim\mathcal E$。用满列秩矩阵 $B\in\mathbb R^{m\times r}$ 表示 $\mathcal E=\operatorname{col}(B)$，第 $i$ 行为 $a_i^\top$，零行已去掉。$r=0$ 时不用标注。

**定理 4。** 设 $r\ge1$，$0<\tau\le1/2,\ 0<\delta\le1/4$。每次按选好的位置取得 $Y\in[0,1]$，给定以往全部信息和此次所选位置 $i$ 后，条件均值为同一 $v_i$。可以仅用 $B$ 制定抽样方案，用至多

$$
\left\lceil 4r\,\tau^{-2}\ln(8r/\delta)\right\rceil
\tag{9}
$$

次单位价标注构造一个共同报告 $\widehat v$，满足

$$
\Pr\left\{\ \forall f\in\mathcal E,\quad
|f^\top(\widehat v-v)|\le\tau\|f\|_1\ \right\}\ge1-\delta .
\tag{10}
$$

所有控制器、比较、允许的回退及其线性组合都可以在看到这批结果后再选。标注费不含规则数或 $m$ 的对数。计算抽样分布仍然要看到这些系数。

**权重。** 使用 $\ell_1$ Lewis 权重迭代的一种向上取整版本。令 $\omega_i=1$。每轮同时计算

$$
G=\sum_i\frac{a_i a_i^\top}{\omega_i},\qquad
t_i^2=a_i^\top G^{-1}a_i,
$$

把 $\omega_i$ 全部换成不小于 $t_i$ 的最小二的整数次幂。没有变化即停。有理输入可只比较平方，无须舍入浮点数。

初始 $t_i^2\le1$，因为 $B(B^\top B)^{-1}B^\top$ 是正交投影。权重减小时，$G$ 在半正定序中增大，所有 $t_i$ 不增。令 $\ell>0$ 是初始 $t_i^2$ 的最小值。每轮 $t_i^2\ge(\min_j\omega_j)\ell$，故所有权重一直不低于 $\ell$。至多 $m\lceil\log_2(1/\ell)\rceil$ 轮有改变。停下后

$$
\omega_i/2<t_i\le\omega_i,\qquad
u_i=G^{-1/2}a_i/\omega_i,\qquad
\sum_i\omega_i u_i u_i^\top=I_r .
$$

于是 $1/2<\|u_i\|_2\le1$。取迹可核实 $r\le Z=\sum_i\omega_i\le4r$。逆平方根只用于证明。实际证书可直接验 $\omega_i^2/4<t_i^2\le\omega_i^2$。

### 5.2　为何不必对所有位置分别作置信保证？

取 $N=\lceil Z\tau^{-2}\ln(2Z/\delta)\rceil$。每次用新随机数按 $\omega_i/Z$ 抽位置 $I_j$，付费得到 $Y_j$。输出

$$
\widehat v_i=\tfrac12+\frac{Z}{N\omega_i}\sum_{j:I_j=i}(Y_j-\tfrac12).
\tag{11}
$$

写 $f=Bq$，$x=G^{1/2}q$。有 $f_i=\omega_i u_i^\top x$ 以及 $x=\sum_i f_i u_i$。故 $\|x\|_2\le\|f\|_1$，$|f_i|\le\omega_i\|f\|_1$。令

$$
g=\frac1N\sum_{j=1}^N\left[Z(Y_j-\tfrac12)u_{I_j}
-\sum_i\omega_i(v_i-\tfrac12)u_i\right].
$$

则 $f^\top(\widehat v-v)=x^\top g=\sum_i f_i u_i^\top g$。对任意 $\lambda>0$，用 $|f_i|/\|f\|_1$ 作凸组合，再用刚才的坐标上界，得到

$$
\exp\left(\lambda\sup_{0\ne f\in\mathcal E}
\frac{|f^\top(\widehat v-v)|}{\|f\|_1}\right)
\le\sum_i\omega_i\exp(\lambda|u_i^\top g|).
\tag{12}
$$

对固定 $i$，形成 $u_i^\top g$ 的每个中心化加数在除以 $N$ 之前，条件均值为零，绝对值至多 $Z$，条件方差至多

$$
\tfrac{Z}{4}\sum_j\omega_j(u_i^\top u_j)^2\le Z/4 .
$$

对这样的加数 $X$，展开指数并用 $k!\ge2\cdot3^{k-2}$（$k\ge2$）得
$\mathbb E[\exp(tX)\mid\text{过去}]\le\exp(t^2 Z/[8(1-tZ/3)])$，其中 $0<t<3/Z$。正负两侧逐次取条件期望，用 (12) 和 $\lambda=Nt$，再取 $t=\tau/(Z/4+Z\tau/3)$，失败概率至多

$$
2Z\exp\left(-\frac{N\tau^2}{Z/2+2Z\tau/3}\right)\le\delta .
$$

这证明了 (9)–(10)。对数为自然对数。整数实现若不直接算对数，可用向上取整的二进制对数作保守替代并按实际多出的标注计费。每轮权重计算可用 $O(mr^2+r^3)$ 次算术操作，另计求基和位长。二进制有理权重可用整数拒绝抽样，标注次数有硬上限，随机比特和实际运行时间须另计。

### 5.3　误差是共同投影，不能裁掉离群坐标

(10) 的正确事件恰好是

$$
B^\top v\in B^\top\widehat v+B^\top[-\tau,\tau]^m.
\tag{13}
$$

沿任意方向 $q$，右端中心以外的支撑函数是 $\tau\|Bq\|_1$。由凸集分离即得等价性。故可把这个形式盒直接交给第 4 节。若还要强化真实范围，保留变量 $v$ 与 $e$，同时施加 $0\le v\le1,\ |e_i|\le\tau,\ B^\top v=B^\top(\widehat v+e)$。

单个 $\widehat v_i$ 可能远在 $[0,1]$ 之外。例取仅有方向 $(1,1,1,1)$、均值均为一、只买一次，等概率抽位置。命中的估计为 $5/2$，其他三个均为 $1/2$，方向和精确为四。逐点截成概率后，和变为 $5/2$。这个例子只说明裁剪会破坏投影，不以单次抽样代替 (9)。

**已有预测的用法。** 可把 (11) 两处 $1/2$ 同时换成相同的冻结预测 $p_i\in[0,1]$。若已证 $|Y-p_i|\le a$，对 $a>0$ 将残差映射成 $1/2+(Y-p_i)/(2a)$，在 (10) 中用 $\min\{\tau/(2a),1/2\}$，最后映回。$a=0$ 时无需标注。仅知均值误差小不等于单次残差小，缺少此证据可取 $a=1$ 或直接使用原式。若样本均值仍有系统偏移 $d$，必须另计 $|f^\top d|$。同一个偏移只在相应系数和为零时完全消失。对一批数据反复扩大方向空间不能继续套用 (10)，可条件冻结新空间、分配总和不超过 $\delta$ 的各批风险，再分别买新样本。

<a id="safety"></a>

## 6　既不能乱接管，也不能永远回退

### 6.1　交付一份改善

对每份规则 $\pi$，令 $p_\pi$ 为路径上至少一次实际偏离基准的概率。到第一次偏离前，两者的历史分布相同。把这之前就共同结束的质量消去，剩下的两份未读边界首次到达分布的质量各至多 $p_\pi$。所以

$$
\|f_\pi\|_1\le2p_\pi\le2,\qquad
L_\pi=c_\pi+f_\pi^\top\widehat v-\tau\|f_\pi\|_1
\ \in\ [\Delta_\pi-2\tau\|f_\pi\|_1,\ \Delta_\pi]
\tag{14}
$$

在 (10) 的共同事件上成立。候选可以重复到达续程中的同一行，这里只计从已读区域首次离开时的质量。

指定误放上限 $\alpha$、足量改善漏报上限 $\beta$、改善门槛 $0<\gamma\le1$。取 $\delta=\min\{1/4,\alpha,\beta\}>0$、$\tau=\gamma/8$。在 (11) 的值上按第 4 节递推求一份估计最好的规则 $\widehat\pi$，只在 $L_{\widehat\pi}>0$ 时交付它。否则保留基准。

**定理 5。** 错误交出一份非正改善规则的概率至多 $\alpha$。若存在真实增益至少 $\gamma$ 的规则，至少以概率 $1-\beta$ 交出真实增益不低于 $\gamma/2$ 的规则。

**证明。** 每份估计偏差至多 $2\tau$。在共同事件上，估计赢家的估计分不低于 $\gamma-2\tau$，再扣至多 $2\tau$ 后仍有 $\gamma/2$。误放也只能发生在共同事件之外。以上是对校准试验的概率保证，改善度量为从原起点出发的期望终局收益。它不要求每一条实际运行都更好。

### 6.2　允许执行中永久交还

令 $\mathcal T(\pi)$ 是交付前声明的允许版本，执行中只据合法可见历史决定是否从此照旧。修改前后条件律、承诺和部署权限必须在上述图中。给定整体损失额度 $\xi\ge0$，完整执行要严格改善，任何允许交还都不得比起点基准低超过 $\xi$。对每一份确定候选核对

$$
L_\pi>0,\qquad \min_{\rho\in\mathcal T(\pi)}L_\rho\ge-\xi .
\tag{15}
$$

对固定候选，第二项正是投影盒上的共同最小化，可按第 4 节逐极点验证允许交还的递推。若交还时间受其他约束，要保留其合法状态或显式列出允许版本。只核对一份候选后退回可以保证安全，却不自动保证发现功效。

**充分的发现条件。** 有一份 $\pi$ 满足

$$
\Delta_\pi\ge\gamma,\qquad
\Delta_\rho\ge-\xi+2\tau\|f_\rho\|_1
\quad(\rho\in\mathcal T(\pi)).
\tag{16}
$$

每个回退余量也可用更保守的 $\gamma p_\rho/2$ 代替。立即交回的 $p_\rho=0$，无需留出正余量。由 (14)，在共同事件上这份规则必通过 (15)。枚举全部合法确定候选，在通过者中取 $L_\pi$ 最大者，保留定理 5 的保证，且任何允许交还也同时合格。该设计搜索可能昂贵。只给候选筛选留有限时间时，须另证筛选足以找到见证，或放弃本条功效声明。

**压线时的障碍。** 基准从根得 $1/2$。第一次改动进入 $h$，在此交回得可试验的伯努利均值 $u$，第二次改动则确定得一。完整改善恒为 $1/2$，中间交回的增益为 $u-1/2$。取 $\xi=0$，比较 $u=1/2$ 与 $u=1/2-\zeta$。前者可以安全改善，后者没有满足全回退要求的严格改善。若只有至多 $N$ 次标注，按相同均匀数耦合，两世界的交付概率之差不超过 $N\zeta$。当 $\alpha+\beta<1$，令 $\zeta$ 充分小即矛盾。这个例子也排除在边界世界几乎必停的统一保证，先在该世界把尾概率截小，再对有限截断使用同一论证。要跨过这条界，需精确证据、余量或改变交付标准。

### 6.3　何时停止读行，开始买标注？

固定一条只用结构回答决定的合法读取序列，例如第 3 节的次序。在第 $j$ 个位置，已付 $A_j$。若能用当前结果完成目标，记一套具体余下标注方案的硬费用上界为 $B_j$。可用 (9)，异价时可先保守乘以最高单价。若已精确，记零。无接口或方案不满足要求，记无穷。各处都须采用同一交付标准，例如用 (16) 的保守版统一功效条件。缓存须允许回到旧位置重新点名取样。

**读行与标注的选择程序**

1. 更新 $M_j=\min_{s\le j}(A_s+B_s)$，保留达成位置的全部系数和合法标识。
2. 若仍有下一行且 $A_j+w_{\rm next}\le M_j$，读该行并回到第 1 步。
3. 否则，若 $M_j$ 有限，按最佳旧位置购买一次全新的批次并核证。若没有可行方案，报告未决、照旧。

只要序列中有可行位置，实际读行与标注费之和至多为
$2\min_s(A_s+B_s)$。因为未走到的位置单是行费就已更贵，停止时 $A_j\le M_j$，旧位置的标注费也至多 $M_j$。这是相对**同一条发现顺序和给定标注方案**的保证。若只有硬预算 $K$，可预留当前最佳位置的 $B_s$，在 $A_j+w_{\rm next}>K$ 时禁止继续付费。若已有可负担的标注方案，需保持至少一份能在下一行付费后依然买完，否则现在就用它。预算耗尽且没有证书就退回，不能计作已证明没有改善。若 $K\ge2\min_s(A_s+B_s)$，原程序本身能付清。

以上先选位置后看标注。缓存失效、回访昂贵、结果驱动的再次抽样、部署时按额外秘密信息挑选哪一处交还，都会改变保证。若规划、核证等也从总预算扣除，只有把它们各自的实际费或可兑现的上界纳入剩余预算，才可声称程序能执行到底。

<a id="family"></a>

## 7　同一份操作目录下的四种费用

### 7.1　两处修改才会生效

取 $r\ge4$ 为四的倍数，$L,D$ 为正整数。起点先以一半概率进入共同链，另一半到达选择点。共同链的值记为 $v_0$。在选择点可以照旧，直接得 $1/2$，或作第一次偏离，有两类选项。

- **点名 $i$。** 以一半概率到达标号 $i$ 的状态，其余得 $1/2$。
- **分发。** 等概率到达 $r$ 个标号中的一个，标号公开。

到达 $i$ 后，照旧得 $1/2$。第二次偏离才会进入第 $i$ 条专用链，值记为 $v_i$。沿路径至多偏离两次，永久交还可发生在任何一次选择前。能看到标号后再交还，且能对不同标号作不同决定。只准一次偏离时，所有增益都为零。

共同链有 $D$ 个潜在行，每条专用链有 $L$ 个。**操作目录有额外结构承诺。** 链上每行读费一，其结果要么是直接退出并给出一个确定的成功概率，要么是继续到下一行，末行继续才开放该链的专属标注位置。每购买一次标注，得到独立伯努利结果，收费一。链中间不能点名试验，不能整条免费试跑。每条链从首行开始，不能跳读。链被截断后余下行不再需要。所有控制器共享这些结果，旧规则也无免费价值报告。这里的下界直接在这份受限目录中证明。

令 $d_i=v_i-1/2$。基准值为 $v_0/2+1/4$。非平凡的确定规则为点名后继续的 $P_i$，以及分发后在 $S\subseteq[r]$ 上继续的 $G_S$，有

$$
\Delta(P_i)=d_i/4,\qquad
\Delta(G_S)=\frac1{2r}\sum_{i\in S}d_i.
\tag{17}
$$

任意交还版本要么照旧，要么保留原点名，或把 $S$ 换成任意子集。故最坏交还增益为

$$
\min\{0,d_i/4\},\qquad
-\frac1{2r}\sum_{i\in S}(-d_i)_+ .
\tag{18}
$$

最大可能的剩余差值秩为 $r$，点名方向已经张成，无须另列 $2^r$ 个系数。共同链不出现在任何一条增益里。

### 7.2　最低费用

算法可随机化、自适应选操作和停止，交付对象为一份确定规则或整份可查询的数值报告。$0<\varepsilon\le1/64,\ 0<\delta\le1/4$。对每个输入，发现任务有两项要求。

- 交出一份完整增益非正或存在允许交还损失超过 $\xi$ 的规则，概率至多 $\delta$。
- 若最佳完整增益至少 $\varepsilon$，以至少 $1-\delta$ 的概率交出一份达到表中保证增益且所有交还均合格的规则。

允许明确退回基准，它不算发现。两项报告任务要求以至少 $1-\delta$ 的概率对所有规则同时达到绝对误差 $\varepsilon$。硬预算指任意输入与随机结果都不超支。另一口径是先对算法的全部随机性和标注取期望，再对输入取最坏。

**定理 6。** 分别对这两种费用取最优，均得到下表的阶。常数独立于表中参数。令 $0\le\xi\le\varepsilon/8$，$M=\min\{r,\varepsilon/\xi\}$，$\xi=0$ 时取 $M=r$。

| 交付要求 | 最低费用的阶 |
|---|---|
| 发现一份增益至少 $\varepsilon/16$、任何交还均无损的规则 | $\Theta(rL+r\varepsilon^{-2}\ln(1/\delta))$ |
| 发现一份增益至少 $3\varepsilon/4$、任何交还损失至多 $\xi$ 的规则 | $\Theta(rL+r\varepsilon^{-2}\ln(M/\delta))$ |
| 同时估准全部增益 | $\Theta(rL+r\varepsilon^{-2}\ln(r/\delta))$ |
| 同时估准全部绝对价值 | $\Theta(D+rL+r\varepsilon^{-2}\ln(r/\delta))$ |

取 $L=1,\ D=r^2$，固定精度和可靠性，第一、三、四行给出开头的三个不同增长率。第二行还给出一个独立比较。**同样要求取得门槛的四分之三**，若允许交还损失门槛的八分之一，费用为线性阶。若要求所有交还都无损，费用升为 $r\ln r$ 阶。若 $L$ 很大，发现各链结构本身可能盖过统计节省。

这里只比较目录中的真实读取与试验次数。规则报告可用参数向量和 (17) 随问随答，若要求打印所有规则另加输出费。以下给出硬预算上界和适用于任意自适应程序的最坏期望下界。

### 7.3　构造上界

**全部报告。** 先读各专用链，至多 $rL$。每个需要试验的位置买 $\lceil(2\varepsilon^2)^{-1}\ln(2(r+1)/\delta)\rceil$ 次，按有界均值尾界与联合界，全部坐标误差至多 $\varepsilon$ 的事件概率至少 $1-\delta$。用 (17) 得所需增益。求绝对价值时再读共同链并以相同精度标注它，按原始非负出口概率合成。一般方向也可以用第 5 节的设计。

**只求一份改善。** 仍先读各专用链。若最佳增益至少 $\varepsilon$，(17) 保证至少有一个 $d_i\ge2\varepsilon$。用中位数淘汰找一条距最大均值不超过 $\varepsilon$ 的链。下面给出完整预算，后面还会复用。已精确的位置直接代入真值。

从 $r$ 个位置开始。第 $j=0,1,\ldots$ 轮只要剩余数大于一，取
$h_j=(\varepsilon/4)(3/4)^j$、$\delta_j=\delta/2^{j+3}$。
给各剩余位置各买 $\lceil2h_j^{-2}\ln(6/\delta_j)\rceil$ 个新样本，保留经验均值最大的向上取整的一半，打平按标号。单个位置偏差超过 $h_j/2$ 的概率至多 $\delta_j/3$。本轮真实最好者估得准确，且估得不准的个数严格少于半数，这两件事同时成立的失败率至多 $\delta_j$，由联合界与马尔可夫不等式即得。若最好者被淘汰，保留者中至少一个准确且经验分不低于它。每轮真实最优至多损失 $h_j$。各轮总损失至多 $\varepsilon$，总失败率至多 $\delta/4$。第 $j$ 轮位置数至多 $2r/2^j$，求和只需控制 $\sum_j (8/9)^j(1+j)$，故总费 $O(r\varepsilon^{-2}\ln(1/\delta))$。

最后独立验证胜出位置，以 $\lceil8\varepsilon^{-2}\ln(8/\delta)\rceil$ 个新样本把均值误差控制在 $\varepsilon/4$，例外概率至多 $\delta/4$。验证值减 $1/2$ 至少 $\varepsilon/2$ 才交出该点名方案。成功事件上，交出的增益至少为 $\varepsilon/16$，任意交还均无损，且有足量改善时必交出。

**更高的收益要求。** 在上面程序之前另取一批样本。每个需要试验的位置买

$$
n=\left\lceil32\varepsilon^{-2}\ln(12M/\delta)\right\rceil
$$

次，取均值 $\bar v_i$。按缩减后的分数 $\bar v_i-1/2-\varepsilon/8$ 选择全部严格正项构成 $S$，用这些分数代入 (17) 得分发估计。该估计若至少为 $7\varepsilon/8$ 就交付 $G_S$，否则运行上面的点名程序。

验证这一步需两个事件。第一，以 $e_i=\bar v_i-v_i$ 记误差，任意 $\lambda>0$ 有

$$
\mathbb E\exp\left(\frac\lambda r\sum_i|e_i|\right)
\le \frac1r\sum_i\mathbb E e^{\lambda|e_i|}
\le2e^{\lambda^2/(8n)} .
$$

第一步是凸性，第二步是有界平均的指数矩。故平均绝对误差超过 $\varepsilon/8$ 的概率至多 $2e^{-n\varepsilon^2/32}$。否则**所有子集**的缩减估计与真分发收益相差至多 $\varepsilon/8$。有分发收益达到 $\varepsilon$ 时一定交付，且凡交付都达到 $3\varepsilon/4$。

第二，错误选入亏损量 $a=-d_i>0$ 的概率至多
$\exp(-2n(a+\varepsilon/8)^2)$。若 $M=r$，联合界把任何误选的概率压到 $r e^{-n\varepsilon^2/32}$ 以内。否则，用 $a e^{-2na^2}\le\varepsilon$，(18) 的期望损失至多 $\varepsilon e^{-n\varepsilon^2/32}/2$，损失超过 $\xi$ 的概率至多 $(M/2)e^{-n\varepsilon^2/32}$。合并两事件，失败率小于 $\delta/2$。

若分发没过线而真实最佳增益至少 $\varepsilon$，在这些事件上一定存在 $d_i\ge4\varepsilon$ 的点名方案。淘汰后真值仍有 $d_i\ge3\varepsilon$，必过独立验证并取得 $3\varepsilon/4$。这解释了为何同一份较便宜的点名程序可以在这里接续使用。每一轮的最多存活位置数可事先确定，故上述上界都是标注硬上限。

### 7.4　即使自适应也绕不过的费用

**两种基本证据。** 只更改一条结构行，两个世界可以在首次读到它之前给出完全相同的轨迹。若两边要求的交付事件概率相差至少 $1-2\delta$，原世界读到它的概率至少为 $1-2\delta$。

若只改伯努利均值，用 $\operatorname{kl}(p,q)$ 表示伯努利相对熵，$N_i$ 是在位置 $i$ 实际买的标注数。对任意交付事件 $E$ 有

$$
\sum_i\mathbb E_v N_i\,\operatorname{kl}(v_i,v_i')
\ge\operatorname{kl}(\Pr_v(E),\Pr_{v'}(E)).
\tag{19}
$$

在相同可见历史下，程序自身选择的条件律一致。依链式法则，只有所买标注产生相对熵，最后只保留事件指示量再用数据处理。无界停时可先截到有限步，取已停止且事件发生的指示量，再取极限。只需讨论两边都几乎必停的程序，否则有无穷费用或须把未决明确作为输出。下文也用到
$\operatorname{kl}(p,q)\ge p\ln(1/q)-\ln2$
以及相对熵的联合凸性。

**两种发现任务的共同底价。** 原世界所有链都走到底，均值全为 $1/2$。只能以至多 $\delta$ 的概率交付。把任意专用行换成直接得一，或单独让某个 $v_i=1/2+4\varepsilon$，都使最佳改善至少为 $\varepsilon$，交付概率至少为 $1-\delta$。前一组要求期望读费至少 $(1-2\delta)rL$。对后一组取“未交付”为事件，逐一应用 (19)。单次相对熵
$-\ln(1-64\varepsilon^2)/2\le64\varepsilon^2$，
事件相对熵至少 $(1-\delta)\ln(1/\delta)-\ln2\ge\frac14\ln(1/\delta)$。在同一个原世界求和得到 $\Omega(r\varepsilon^{-2}\ln(1/\delta))$。

**同时报告的标注底价。** 让所有专用链走到底，$v_i=1/2+8\varepsilon\sigma_i$，$\sigma_i\in\{-1,1\}$。共同链走到底，均值为 $1/2$。各个点名的增益为 $\pm2\varepsilon$，绝对价值为 $1/2\pm2\varepsilon$。任一合格报告都能还原完整符号串。

均匀选 $\sigma$ 和位置 $i$，在 (19) 中由 $\sigma$ 对比翻一位后的 $\sigma^{(i)}$，事件取“报告解码为 $\sigma$”。原侧概率至少 $1-\delta$。反侧固定后，$r$ 种错误串相互排斥，所以反侧平均概率至多 $\delta/r$。每次翻转坐标的标注相对熵至多 $1024\varepsilon^2$，可由

$$
\operatorname{kl}(1/2+a,1/2-a)
=2a\ln\frac{1+2a}{1-2a}\le\frac{8a^2}{1-2a}
\quad (0<a<1/2)
$$

核对。设 $T=\sup_v\mathbb E_v\sum_i N_i$，平均后由联合凸性得到
$1024\varepsilon^2 T/r\ge (1-\delta)\ln(r/\delta)-\ln2$。
同样的论证把空间直接取为 $\mathbb R^r$，均值取 $1/2\pm2\tau$，当 $0<\tau\le1/8$ 时下界为 $\Omega(r\tau^{-2}\ln(r/\delta))$。故在 $0<\tau\le1/8$ 时，(9) 在只知道秩、要求整个空间同时准确的最坏情形达到正确阶。不能把匹配下界直接延伸到 $\tau=1/2$，因为此时逐坐标报告 $1/2$ 已满足 (10)，标注费为零。这个下界没有要求每个特定子空间都一样贵。

对任一符号串，把任一专用行截成直接得零，相应点名值与点名增益都改变至少 $(1/2-8\varepsilon)/4>2\varepsilon$，原报告和新报告的合格区间不交。因此还有 $\Omega(rL)$ 行费。求绝对价值时，任何一处共同行改为直接得零，会使基准价值改变 $1/4$，另需 $\Omega(D)$。三项下界合起来得到表中后两行。

### 7.5　交还损失逐步缩小时的下界

还要说明第二行为什么会出现 $\ln M$。这里不能要求程序报告全部符号，它只需交付一份好规则。

令全部链走到底。取 $K=3r/4$，在任意大小为 $K$ 的集合 $P$ 上令 $d_i=a=8\varepsilon/3$，其余取 $-a$。分发到恰好这些正项能得 $\varepsilon$，任一点名至多得 $2\varepsilon/3$。所以要交付 $3\varepsilon/4$ 就必须分发。在联合成功事件上，所选集合 $S$ 满足

$$
|S\cap P|-|S\setminus P|\ge9r/16,\qquad
|S\setminus P|\le k=\lfloor3r\xi/(4\varepsilon)\rfloor .
\tag{20}
$$

前者来自净增益，后者来自允许的最坏交还。一个只在完整执行时表现合格的选择可以违反第二项。

令 $t=4k+1$，在 $P$ 中均匀取 $t$ 个位置构成 $U$，将它们翻为负号，得 $Q=P\setminus U$。由 $\xi\le\varepsilon/8$ 和 $r\ge4$ 有 $t\le K$。在 (19) 中由 $P$ 对比 $Q$，事件为

$$
E_{P,U}=\{\text{交付分发集合 }S,\quad
 |S\cap U|\ge\lceil t/2\rceil,\quad |S\setminus P|\le k\}.
$$

**原侧。** 试验程序看不到 $U$。在 (20) 上，$P$ 中至少四分之三入选。故随机 $U$ 的入选比例期望至少为 $3/4$，入选比例至少一半的概率至少 $1/2$。原侧事件平均概率至少 $(1-\delta)/2\ge3/8$。

**反侧。** 令 $P$ 也均匀。固定翻转后世界 $Q$，$U$ 在其 $r/4+t$ 个负项中均匀，且与此世界下的输出独立。事件出现就至少选了 $\lceil t/2\rceil>k$ 个负项，已违反交还约束，所以这类输出的概率不超过 $\delta$。另一方面，若所选负项超过 $t+k$ 个，则无论 $U$ 怎样取都不可能发生该事件。固定任一可能造成事件的输出，至多有 $2^{t+k}$ 个子集可作为其中被 $U$ 覆盖的 $\lceil t/2\rceil$ 个负项。每个特定子集被包含的概率至多为 $(t/(r/4+t))^{\lceil t/2\rceil}$，由不放回抽取直接相乘可得。因此反侧事件的平均概率至多

$$
\delta\min\left\{1,\ 2^{t+k}
\left(\frac{t}{r/4+t}\right)^{\lceil t/2\rceil}\right\}
\le\delta\min\{1,(32t/r)^{t/2}\}.
\tag{21}
$$

**计费。** 固定 $P$ 时每个正项被翻的概率为 $t/K$。故 (19) 左边的平均至多为 $1024\varepsilon^2(t/K)T$。若 $r/t\ge1024$，由联合凸性、(21) 和原侧概率下界，右边至少为

$$
\tfrac38\left(\ln(1/\delta)+\tfrac t2\ln(r/(32t))\right)-\ln2
\ \ge\ \tfrac{t}{16}\ln(r/t).
$$

这里用了 $\ln(r/(32t))\ge\frac12\ln(r/t)$ 和 $\delta\le1/4$。约去 $t$ 得到 $\Omega(r\varepsilon^{-2}\ln(r/t))$。因为 $t\le4\max\{1,r\xi/\varepsilon\}$，所以 $M\le4r/t$。若 $r/t<1024$，$\ln M$ 有绝对常数上界，由第 7.4 节的共同底价覆盖。两项下界相加至多引入常数因子，第二行得证。

**哪条权限产生了这笔费用？** 如果只能在看到标号前选择整套照做或整套交还，(18) 第二式就变成 $\min\{0,\Delta(G_S)\}$。在同样的 $3\varepsilon/4$ 要求下，取第 7.3 节的 $M=8$，只核对整体增益，就能在所有允许交还均无损的条件下实现第一行的费用阶。共同底价依然适用。把交还决定移到看到标号之后，才产生 (20) 的负项约束。这是时序造成的严格分离。

<a id="compute"></a>

## 8　从零复算

四段程序分别使用 Python 3.10+ 标准库，按原样运行并保留断言。以下运算均用整数与有理数，不用随机试跑证明尾概率或渐近阶。

### 8.1　真实发现费用和提前停止

基准进入 0，两种改动分别进入 1 或 2。第 3 行是共同部分，4 有自环，5 与 6 相互返回。每行所给整数除以四为后继概率，余额退出，已知出口项在计算半径时置零。程序先用完整模型生成独立参照，再检查各个已读集合的系数与全部未读端点。顺序计算只根据当前系数定价。打印的三元组为新读行、累积实付费与新半径。

~~~python
from fractions import Fraction as F
from itertools import product

n = 7
P = [[F(0)] * n for _ in range(n)]
for i, row in enumerate([{3: 2, 4: 2}, {3: 2, 5: 2}, {3: 2, 4: 1, 6: 1},
                         {}, {4: 1}, {6: 2}, {5: 1}]):
    for j, x in row.items():
        P[i][j] = F(x, 4)
w = [4, 1, 2, 1, 3, 2, 1]
def cost(mask):
    return sum(x for i, x in enumerate(w) if mask >> i & 1)
def solve(M, y):
    rows = [list(a) + [b] for a, b in zip(M, y)]
    for i in range(n):
        rows[i] = [x / rows[i][i] for x in rows[i]]
        for j in range(n):
            if j != i:
                rows[j] = [x - rows[j][i]*z for x,z in zip(rows[j],rows[i])]
    return [row[-1] for row in rows]
def row(mask, i):
    return [F(i == j) - (p if mask >> i & 1 else 0)
            for j,p in enumerate(P[i])]
def coeff(mask):
    T = list(zip(*(row(mask,i) for i in range(n))))
    return [solve(T, [F(j == a) - F(j == 0) for j in range(n)])
            for a in (1, 2)]

full = (1 << n) - 1
D = list(zip(*coeff(full)))
J = sum(1 << i for i,col in enumerate(D) if any(col))
radius, worst, trials = {}, {}, 0
for mask in range(full + 1):
    U = [i for i in range(n) if not mask >> i & 1]
    rows = [[x if i in U else 0 for i,x in enumerate(a)] for a in coeff(mask)]
    f = max(rows, key=lambda a: sum(map(abs, a)))
    R = sum(map(abs, f)) * F(1,2)
    assert (R == 0) == (mask & J == J)
    assert 2*sum(abs(f[i]) for i in U if J >> i & 1) >= 2*R
    M = [row(mask, i) for i in range(n)]
    # Centered perturbations. Known terminal terms vanish.
    corners = []
    for signs in product([-1,1], repeat=len(U)):
        y = [F(0)] * n
        for i,s in zip(U,signs):
            y[i] = F(s,2)
        x = solve(M,y)
        corners.append(max(abs(x[a]-x[0]) for a in (1,2)))
        trials += 1
    assert R == max(corners)
    radius[mask], worst[mask] = R, f

mask, z, order = 0, [F(0)]*n, []
grid = sorted(set(radius.values()))
checks = 0
while True:
    R, f = radius[mask], worst[mask]
    for e in grid:
        if R <= e:
            continue
        for u in grid:
            if u < e:
                S = min((s for s in radius if radius[s] <= u), key=cost)
                assert sum(abs(a) for i,a in enumerate(f) if S >> i & 1) >= R-u
    if not R:
        break
    lam = min((w[i]-z[i])/abs(a) for i,a in enumerate(f) if a)
    z = [b+lam*abs(a) for b,a in zip(z,f)]
    i = next(i for i,a in enumerate(f) if a and z[i] == w[i])
    mask |= 1 << i
    order.append((i, cost(mask), str(radius[mask])))
assert cost(mask) <= 2*cost(J)
for e in grid:
    q = 0 if radius[0] <= e else next(c for _,c,r in order if F(r) <= e)
    for u in grid:
        if u < e:
            C = min(cost(s) for s in radius if radius[s] <= u)
            assert q*(e-u) <= 2*e*C
            checks += 1
print("masks, corners, budgets", len(radius), trials, checks)
print("necessary, H, paid", [i for i in range(n) if J >> i & 1], cost(J), cost(mask))
print("order", order)
~~~

~~~text
masks, corners, budgets 128 2187 36
necessary, H, paid [0, 1, 2, 4, 5, 6] 13 14
order [(1, 1, '1'), (3, 2, '1'), (0, 6, '3/4'), (2, 8, '1/2'), (5, 10, '3/8'), (4, 13, '1/8'), (6, 14, '0')]
~~~

第 3 行虽在精确证书外，实际程序仍为发现付了一次费。36 组误差比较取自本例有限的半径表，连续精度的保证来自 (6) 的证明。

### 8.2　秩一能否保证便宜？

核对第 3 节 $n=3,t=1$，假设第二层价格超过六。枚举第一层普通回答路径上的全部顺序，逐次在六种特殊位置里检查实际半径。最后核对第 4 节的三种选择次序。

~~~python
from fractions import Fraction as F
from itertools import permutations

# Check the hidden meeting row on both sides.
n = 3
def radius(mask, special):
    # Unopened first rows are their own boundary variables.
    # Ordinary opened rows lead to distinct fresh variables.
    def front(i):
        if not mask >> i & 1:
            return i
        if i == special:
            return front((i+n) % (2*n))
        return 2*n+i
    d = [0]*(4*n)
    for i in range(2*n):
        d[front(i)] += 1 if i < n else -1
    return F(sum(map(abs,d)),2*n)
tab = [[radius(mask,i) for mask in range(1 << (2*n))] for i in range(2*n)]
target = 1-F(1,n)
assert all(min(m.bit_count() for m,y in enumerate(t) if y <= target) == 1
           for t in tab)
worst = []
for seq in permutations(range(2*n)):
    mask, stopped = 0, {}
    for j,i in enumerate(seq,1):
        mask |= 1 << i
        for a,t in enumerate(tab):
            if t[mask] <= target:
                stopped.setdefault(a,j)
    worst.append(max(stopped.values()))
assert set(worst) == {2*n}
print("orders, best worst cost, certificate",len(worst),min(worst),1)

V = [F(0),F(1,2),F(1)]
g = [(F(5,16)+v/2-(F(3,8)+v/4), F(9,16)-(F(3,8)+v/4)) for v in V]
assert min(max(pair) for pair in g) == min(sum(pair)/2 for pair in g) == F(1,16)
assert min(max(g[i]) for i in (0,2)) == F(3,16)
assert max(min(a) for a in zip(*g)) < 0
print("endpoints, common, pure including default", max(g[0]), sum(g[1])/2, 0)
~~~

~~~text
orders, best worst cost, certificate 720 6 1
endpoints, common, pure including default 3/16 1/16 0
~~~

### 8.3　按差值空间标注

下例有六个位置、两个方向。先生成向上取整权重，再故意只取三条标注，完整列举有序抽样。固定样本时，二维参数空间被 $a_i^\top q=0$ 的直线分成扇区。每个扇区内分母 $\|Bq\|_1$ 线性，分子是线性式的绝对值。将分母归一为一，最大值必在边上取得，故测垂直于各行的方向足够。最后给出将自然对数换成向上取整的二进制对数后的保守购买量。

~~~python
from fractions import Fraction as F
from itertools import product
from math import prod

B = [(1,0), (1,0), (1,1), (0,1), (-1,1), (0,5)]
m, r = len(B), 2
v = [F(k,4) for k in (1, 3, 2, 2, 3, 1)]
w = [F(1)]*m
steps = 0
while True:
    a,b,c = [sum(F(x)/p for x,p in zip(col,w))
             for col in zip(*[(x*x,x*y,y*y) for x,y in B])]
    t2 = [(c*x*x-2*b*x*y+a*y*y)/(a*c-b*b) for x,y in B]
    assert all(0 < t <= h*h for t,h in zip(t2,w))
    if all(4*t > h*h for t,h in zip(t2,w)):
        break
    for i,t in enumerate(t2):
        while 4*t <= w[i]*w[i]:
            w[i] /= 2
    steps += 1
Z = sum(w)
assert r <= Z <= 4*r
q = [h/Z for h in w]
dirs = set(tuple(x*b-y*a for x,y in B) for a,b in B)
assert all(any(f) for f in dirs)
obs = [(i,y,q[i]*(v[i] if y else 1-v[i])) for i in range(m) for y in (0,1)]
N, tau, delta = 3, F(1,4), F(1,20)
mass = fail = F(0)
avg = [F(0)]*m
count = 0
for batch in product(obs, repeat=N):
    pr = prod(e[2] for e in batch)
    z = [F(1,2)]*m
    for i,y,_ in batch:
        z[i] += F(2*y-1,2*N)/q[i]
    err = [s-t for s,t in zip(z,v)]
    if any(abs(sum(x*y for x,y in zip(err,f))) > tau*sum(map(abs,f)) for f in dirs):
        fail += pr
    avg = [x+pr*y for x,y in zip(avg,z)]
    mass += pr
    count += 1
assert mass == 1 and avg == v and fail > delta
p = 0
while 2**p < 2*Z/delta:
    p += 1
hard = Z*p/tau**2
draw = [F(5,2)] + [F(1,2)]*3
assert sum(draw) == 4 and sum(min(1,x) for x in draw) == F(5,2)
print("updates, weights, mass", steps, [str(x) for x in w], Z)
print("batches, failure probability, safe count", count, fail, hard)
~~~

~~~text
updates, weights, mass 2 ['1/2', '1/2', '1/2', '1/4', '1/2', '1'] 13/4
batches, failure probability, safe count 1728 13385/17576 416
~~~

三条标注的估计虽无偏，整份同时误差超过 $1/4$ 的概率仍为 $13385/17576$。416 是保证失败率至多 $1/20$ 的一个充分数，不主张它最小。

### 8.4　交还权限及翻转事件

用第 7.5 节的固定正项数世界族，按置换对称固定正项集合。逐个分发方案再枚举其所有交还子集。前半段报告达到目标七成五的方案数，以及其中所有交还均无损的数量。后半段对给定 $k$ 取 $t=4k+1$。正向按最低可接受正项数计算超几何概率。反向固定 $Q$ 及一个输出，在负项中有 $j$ 个被选。若翻入其中 $b$ 个，事件还须满足 $j-b\le k$。对 $j$ 取最大后检查 (21) 中的组合上界，输出值未乘误放率。

~~~python
from fractions import Fraction as F
from math import comb

# One fixed positive set represents all others by permutation.
for r in (4, 8, 12):
    K = 3*r//4
    P = (1 << K)-1
    plans, subplans, strong, safe = 0, 0, 0, 0
    for S in range(1 << r):
        pos, neg = (S & P).bit_count(), (S & ~P).bit_count()
        j, worst = S, 0
        while True:
            worst = min(worst, (j & P).bit_count() - (j & ~P).bit_count())
            subplans += 1
            if not j:
                break
            j = (j-1) & S
        assert worst == -neg
        gain = F(4*(pos-neg),3*r)   # units of epsilon
        assert gain <= 1
        plans += 1
        if gain >= F(3,4):
            assert 4*pos >= 3*K
            strong += 1
            safe += (worst == 0)
    assert plans == 2**r and subplans == 3**r
    print("r, choices, handovers, high, lossless-high", r, plans, subplans, strong, safe)

def overlap(N, j, t):
    # t draws without replacement from N including j marked.
    return F(sum(comb(j,b)*comb(N-j,t-b) for b in range((t+1)//2,t+1)),
             comb(N,t))
for r,k in [(12,1), (32,2), (1024,0), (8192,1), (32768,4)]:
    K = 3*r//4
    t = 4*k+1
    assert k <= 3*r//32 and t <= K
    pos = (9*r+15)//16
    p = overlap(K,pos,t)
    N = r-K+t
    # If j > t+k is selected outside Q, the event is impossible.
    exact = max(F(sum(comb(j,b)*comb(N-j,t-b)
                      for b in range(max((t+1)//2,j-k),t+1)),comb(N,t))
                for j in range(min(t+k,N)+1))
    union = 2**(t+k)*F(t,N)**((t+1)//2)
    assert p >= F(1,2) and exact <= union and union**2 <= F(32*t,r)**t
    print("r, k, t, forward bound, reverse maximum", r, k, t, p, exact)
~~~

~~~text
r, choices, handovers, high, lossless-high 4 16 81 1 1
r, choices, handovers, high, lossless-high 8 256 6561 9 7
r, choices, handovers, high, lossless-high 12 4096 531441 79 46
r, k, t, forward bound, reverse maximum 12 1 5 1 1/2
r, k, t, forward bound, reverse maximum 32 2 9 9473/9614 1059/4862
r, k, t, forward bound, reverse maximum 1024 0 1 3/4 1/257
r, k, t, forward bound, reverse maximum 8192 1 5 138491298813/154467872764 4097/147606193665
r, k, t, forward bound, reverse maximum 32768 4 17 1052549238277976749345968368259209585773/1065718954431902994329875431633400486716 952425320359679/25539371454869740289075977745231713535
~~~

例如 $r=12$，79 份达到目标的分发规则中只有 46 份允许在看见标号后任意交还而仍无损。若只能事先整套交还，这 79 份都通过。大参数行只核对组合计数，没有展开全部规则。

<a id="scope"></a>

## 9　已有方法、可移植部分和未解问题

### 9.1　已有方法怎样用进来

- 出口概率向量可看作终端指示特征的期望累积量。相关工具见 [Barreto 等，后继特征](https://arxiv.org/pdf/1606.05312#page=3)、[Kakade 与 Langford，性能差分](https://people.eecs.berkeley.edu/~pabbeel/cs287-fa09/readings/KakadeLangford-icml2002.pdf)及 [Regan 与 Boutilier，奖励不确定下的占用频率](https://www.cs.toronto.edu/~cebly/Papers/Regan_Boutilier_aaai10.pdf#page=2)。本文还需证明带路径预算时生成方向能由合法规则实现，且其必要支撑可以逐行发现。
- 权重来自 [Cohen 与 Peng 的 Lewis 权重定义及迭代](https://arxiv.org/pdf/1412.0588#page=5)。按此类权重购买少数标签已有先例，见 [Parulekar、Parulekar 与 Price 的主动绝对损失回归](https://drops.dagstuhl.de/storage/00lipics/lipics-vol207-approx-random2021/LIPIcs.APPROX-RANDOM.2021.49/LIPIcs.APPROX-RANDOM.2021.49.pdf)。这里按有理不等式核对设计，直接证明 (10) 的所有线性差值保证。允许测量的位置和最终要比较的方向不同，也可参照 [Fiez 等的线性试验设计](https://arxiv.org/pdf/1906.08399#page=1)。
- 第 7 节的淘汰和换测度分别用 [Even-Dar、Mannor 与 Mansour 的算法 4](https://www.jmlr.org/papers/volume7/evendar06a/evendar06a.pdf#page=10) 与 [Kaufmann、Cappé 与 Garivier 的引理 1](https://jmlr.org/papers/volume17/kaufman16a/kaufman16a.pdf#page=7)。比较找一份合格选择与找很多选择，可读 [Katz-Samuels 与 Jamieson](https://proceedings.mlr.press/v108/katz-samuels20a.html)。在必须选出恰好 $K$ 项时，[Chen 等的式 (1)](https://arxiv.org/pdf/1706.01026#page=2) 用最佳 $K$ 项的平均期望收益减去所选 $K$ 项的平均期望收益来定义集合遗憾。
- 允许的回退族会把收益要求转为多重检验中的负项约束。已有工作包括 [Jamieson 与 Jain 的自适应发现控制](https://arxiv.org/pdf/1809.02235#page=1) 和 [Song 与 Fellouris 的广义错误约束](https://arxiv.org/pdf/1608.07014#page=1)。本文的损失以被保留的负增益总量计，目标同时限制起点净增益，(20) 只有在等幅困难子族中才化成计数门槛。
- 安全改进可比较 [基准自举式安全改进](https://proceedings.mlr.press/v97/laroche19a.html)及[相应的树搜索方法](https://proceedings.mlr.press/v202/castellini23a.html)。本文明确限定了观测时刻、边界试验和回退清单。换成只有基准离线记录的任务时，要先解决未覆盖分支问题。

这些出处用于区分已有工具和这里逐项证明的结论。没有穷尽相邻文献，也不作优先权声明。

### 9.2　怎样把工具用于另一项任务

1. 写出可见历史、基准、可以改几次、何时能交还以及一条完整路径上的真实目标。验证同一标识能否在同一承诺下复用。信息不足时保留不同历史，不能交叉拼接。
2. 将差异分成可读结构、只能试验的未知量、没有识别能力的部分。优先消去共同部分。可交付的证据为已读行、消元等式、覆盖全部受检规则的系数空间及未决半径。
3. 只有在满足条件取样时才使用第 5 节。保存冻结的基、权重不等式、抽样机制、计数与标注总和。抽样机制与条件均值需要独立依据，报告数表自身不能证明采样合法。
4. 交出完整规则、触发范围、起点下界及最坏交还证书。规划器可复验等式与账本，若核证者还须独立取得真实数据，另付这笔费用。

例如，仓储调度要把已锁定的订单和可取消时点放进状态，若改用新路线后不能按旧方案履行承诺，就不能直接交还。在交互式证明助手中，子目标名称相同仍须比较上下文和未解约束。若工具只能告诉整份证明是否通过，不能直接对指定的中间位置购买条件试验。两例只说明如何检查接口。

这里的秩是**已取得的差值系数空间的矩阵秩**。它限制可共同估计的方向数、极点数的增长和混合支持大小。秩一的未知汇合例已足以排除“秩小就能廉价获得这些系数”的推断。一般相关补全、只能从根试验、重复访问有价格、确定候选的高效联合设计，以及不同保证增益比例之间的完整费用曲线，仍需分别研究。
