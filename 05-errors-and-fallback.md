# 第 5 篇　改完以后，随时退回旧方案就安全吗？

**共享误差、联合接管与验证一整组回退规则的最低信息量**

研究稿 v0.1 · 2026-12-26 · [研究目录](./README.md) · [精确差值与发现费用](./04-computing-differences.md)

一套新方案和旧方案的期望收益完全相同。允许系统中途看一眼，再决定沿用哪一套，会不会更安全？

在一个三点例子中，完整替换永远打平。若要求**任意允许的回退方式都安全**，最大可能损失却是 $1/3$。把其中一个未知值精确查清后，同时估计所有回退规则所需的最坏误差降到 $1/4$。再查一个降到 $1/6$。如果一开始就规定不许按分支改主意，一次也不用查。

本文把三件事连起来。

1. [抵消](#errors)　当不同方案共用后续价值时，什么样的预测错误不影响比较？
2. [组合](#rollback)　怎样验证多处改动同时生效，以及在任意合法时刻永久交还基准？
3. [价格](#cut)　为所有允许的交付同时校准，要查哪些真实值？一类问题的答案可以直接写成图上的割。这个等式既给出计算障碍，也给出能高效求解的子类。

目标始终是起点的期望终局收益。若还要求单条路径不亏、灾难概率受限或每个子群都改善，必须另列目标。

<a id="errors"></a>

## 1　同一份错误怎样进入两个方案？

### 1.1　合法的公共出口

固定初始分布、环境和对方的响应规则。考虑有限时域，过去的信息、还剩多少资源、已经答应的事和控制器内部记忆都可以进入历史。动作只能依赖当时允许知道的信息。

对每个完整控制方案 $s$，已知到第一次进入出口集合 $X$ 的分布 $P_s$。出口 $x$ 后的真实条件收益 $v_x\in[0,1]$ 未知，**所有使用同一出口的方案共用这个条件均值**。若出口背后的隐藏后验、未来承诺或后续策略不同，必须拆分或另证相同。立即终止可用已知值的出口补齐，使每份 $P_s$ 总质量均为一。下文也允许已知常数项 $c_s$，它表示未计入出口部分的已知收益差，不能把同一项算两次。

以 $0$ 为可信基准，设预测 $\widehat v$ 在比较时固定，记

$$
d_s=P_s-P_0,\qquad e=\widehat v-v,\qquad
\Delta_s=c_s+d_s^\top v,\qquad
\widehat\Delta_s=c_s+d_s^\top \widehat v,\qquad\widehat\Delta_s-\Delta_s=d_s^\top e .
$$

已知出口的误差固定为零。此处的 $d_s$ 是**出口概率差**。[上一篇](./04-computing-differences.md#interval)中消去已知区域后得到的边界系数也能使用，但若只保留未决出口，通常需要再补一个误差为零的坐标来配平。

### 1.2　差分误差界

记 $\tau_s=\tfrac12\|d_s\|_1$。若 $\tau_s>0$，取正、负部分各自归一化的分布 $p^+,p^-$，则

$$
d_s^\top e=\tau_s(\mathbb E_{p^+}e-\mathbb E_{p^-}e),\qquad
|d_s^\top e|\le \tau_s\left(\max_{\operatorname{supp}d_s}e-\min_{\operatorname{supp}d_s}e\right).
\tag{1}
$$

$\tau_s=0$ 时误差恰为零。共同加性偏差沿平衡的差分消失，不要求偏差均值为零。更一般地，$e=B\theta+u$ 且 $B^\top d_s=0$ 时，任意大小的共同分量 $B\theta$ 都消失，仍要控制 $d_s^\top u$。若只知 $|\theta_j|\le b_j$，未抵消部分还要加 $\sum_j b_j |(B^\top d_s)_j|$。多份预测共用的偏差不会因为简单平均而自动缩小。

**取等例。** 令 $P_s=(21,19)/40,\ P_0=(19,21)/40$，两个真实均值都为 $1/2$，预测误差为 $(0.10,0.06)$。分开用统一绝对误差界得到 $0.20$。$\tau_s=0.05$，跨度是 $0.04$，式 (1) 给出 $0.002$，与真实误差相等。两种保证相差一百倍，前提是确实有跨度证据。

**缺一项就会错。** 若一个方案总是进入预测值偏高 $0.1$ 的未决出口，另一个直接终止，未决出口内部的误差跨度为零。真实差分误差却是 $0.1$。补入终止出口后，跨度才是 $0.1$。同样地，若只有预测本身且两个未知值都可在 $[0,1]$ 内自由取值，交换它们就能保持预测不变并翻转比较。两套模型意见一致也不能排除同一错误。

若出口分布本身也是估计的，需同时控制它。用 $\widehat d_s=\widehat P_s-\widehat P_0$ 代替真实差时，总误差还含 $(\widehat d_s-d_s)^\top v$。对归一化概率和 $0\le v\le1$，此项绝对值至多为两个分布各自的总变差误差之和。已知常数若也有误差须另加。

### 1.3　从有限证据给出最紧的线性保证

设已知 $e$ 属于同一非空紧集 $K$，它同时约束所有相关出口。定义支撑函数 $h_K(d)=\max_{e\in K}d^\top e$。那么

$$
\widehat\Delta_s-h_K(d_s)\le\Delta_s\le
\widehat\Delta_s+h_K(-d_s).
\tag{2}
$$

这是给定 $K$ 的精确端点。若 $K$ 只是外包界，只能说保证成立。各个端点未必能同时取得。数据不相容导致 $K$ 为空时，不能以空集上的逻辑真作为准入依据。

常见证据是上下游误差之差 $e_j-e_i\le c_{ij}$。固定一项 $e_0=0$ 也能写入逐点区间。给每条有向边非负流 $f_{ij}$，各点净流入为 $d_i$，需要时在锚点补齐总和。则

$$
d^\top e=\sum_{ij} f_{ij}(e_j-e_i)\le\sum_{ij}c_{ij} f_{ij}.
$$

当 $K$ 恰由这些约束和锚点定义、非空且有界时，取右侧最小值恰得 $h_K(d)$。对边约束引入非负乘子，自由势变量的系数必须相抵，得到上述流守恒，由线性规划强对偶取等。相同目标值的一组可行势与可行流就是独立证书。对称距离情形是有限空间的运输对偶。若某个簇内只知道误差差值，跨簇的共同偏差未知，只有各簇净质量为零时才能直接消掉全部簇偏差。

约束本身必须有来源。例如比较两个出口的真实条件样本，先给 $v_j-v_i$ 置信区间，再由 $e_j-e_i=(\widehat v_j-\widehat v_i)-(v_j-v_i)$ 翻译。若没有足够样本或结构假设，就保留原值域。在单次评估中不能把经验上很小的跨度升格为统计保证。

<a id="rollback"></a>

## 2　一次改动、整套改动与允许回退

### 2.1　必须沿实际生效的方案计价

记 $g(h)$ 为从合法历史 $h$ 交还基准后的真实价值。它必须对新方案可能到达的历史也有定义。令 $H'$ 是走一步后的完整历史，所有收益可并入终局。继续执行候选的一步基准优势为

$$
a(h)=\mathbb E_s[g(H')\mid h]-g(h).
$$

对真实执行路径逐步相减并取条件期望，得到

$$
V(s)-V(0)=\mathbb E_s\sum_{k<T}a(H_k).
\tag{3}
$$

这是性能差分恒等式的有限版本。$T$ 为实际停止时间，访问分布由整套新方案产生。终止后不再贡献。若隐藏状态影响条件律，须保留足以确定条件续值的历史或信念，不能用旧数据中的另一个后验。若以不同的内部模型解释同一历史，须对每个模型分别核对。

例如第一次修改改变进入高损分支的概率，第二次修改把后续规则整体替换。以下反例暂用 $[-1,1]$ 收益，统一改成 $(Y+1)/2$ 后所有差值减半，正负不变。

| 后续规则 | 普通分支 | 高损分支 |
|---|---:|---:|
| 原规则 | $0$ | $1/5$ |
| 改后 | $1/5$ | $-1$ |

原来进入高损分支的概率为 $1/10$，改后为 $9/10$。原方案、仅改第一处、仅改第二处、两处同改的期望依次为 $1/50,9/50,2/25,-22/25$。两次单独试验都改善，合用却损失 $9/10$。第二处修改面对的是不同的分支分布。

**有限前缀也能认证。** 预先指定可见的单步接管点，其余历史按基准行动。执行前 $j$ 次接管后永久回到基准，得方案 $s_j$。$s_{j-1}$ 与 $s_j$ 在第 $j$ 次接管之前使用同一规则。因此两者起点差是共同前缀到达该次接管的概率，乘以到达时的条件一步优势。按 $j$ 求和正好望远镜相消。接管点按抽取本次动作之前的合法信息确定。若第 $k+1$ 次接管发生的概率至多为 $p$，终局在 $[0,1]$，则完整方案与 $s_k$ 的值相差至多 $p$。这个界只给一份完整的预定规则。若根据已抽到的具体动作再判断分歧，条件优势须相应改变。

### 2.2　把永久回退当作另一项交付义务

在指定的公开历史上允许二选一，继续执行候选，或现在永久交还基准。设 $\mathcal T$ 是允许的有限个确定性回退规则构成的集合，含起点直接回退。每份规则都必须在不知道真实误差时可执行。固定一份完整候选与回退权限，再问是否对**每一份**合法回退规则都能守住损失额度 $\varepsilon$。

对已知条件律和终局值，若回退者可在每个公开历史独立决定，最坏剩余价值可逆推为

$$
W(h)=\min\{g(h),\mathbb E_s[W(H')\mid h]\},\qquad
R(h)=g(h)-W(h)=[\mathbb E_s R(H')-a(h)]_+ .
\tag{4}
$$

终局 $R=0$。某处不许回退时只取继续项，此处的 $R$ 也可能为负。若所有决策点都允许回退，非负额度 $b(h)$、终局为零、满足

$$
a(h)\ge\mathbb E_s b(H')-b(h)
$$

就能保证任意回退的损失至多为起点额度。逆推即证，最小逐点额度就是 $R$。这项递推在完整可见历史树上逐项取最小。若不同历史受同一承诺绑定，应先合并合法信息或枚举共同规则，不可根据未见的真实状态各取一个分支。

**定理 1（同一世界下的联合证书）。** 对第 1 节的共同出口模型，所有允许回退方式的最坏起点损失为

$$
\mathcal R(K)=\max_{T\in\mathcal T}\{h_K(d_T)-\widehat\Delta_T\}.
\tag{5}
$$

当 $K$ 恰是所有可能误差且每份规则的出口分布已知时，$\mathcal R(K)\le\varepsilon$ 是对所有误差和规则同时安全的充要条件。若 $K$ 为多面体，取其每一个顶点，固定该次使用的同一份误差，再按 (4) 求最坏回退，在上述可逐历史决定的条件下取各顶点之最大也精确。用顶点表时，每个顶点只需一次逆推，生成顶点表的费用另计。

**证明。** 对每份规则，真实损失是 $d_T^\top e-\widehat\Delta_T$。在有限规则和紧误差集上取两个最大值，次序可换。固定 $T$ 时目标线性，在多面体的一个顶点取到。固定 $e$ 时，(4) 对有限历史逆推恰好实现允许的最坏规则。证毕。

这里是验证给定权限下的**全部**行为。若设计者只须选一份规则，就要研究 $\min_T\max_e$，顺序不能随便互换。特别是，允许起点回退后只求一份不亏的规则，始终回退就能做到。若还要有能力发现改善，必须另设功效要求。

**为什么不能逐步选最坏模型。** 根处基准给 $1/5$。继续到第二处，此时交回基准给同一未知量 $u\in[3/10,7/10]$，继续到底给 $2/5$。允许的起点增益是 $0,u-1/5,1/5$，全部非负。两步优势分别是 $u-1/5$ 与 $2/5-u$，分别取最小再相加却得到 $-1/5$。它在第一步用了最小 $u$，第二步用了最大 $u$。另一方面，若把中间值改为 $0$，继续到底仍然改善，但中途交还就会损失 $1/5$。

<a id="radius"></a>

## 3　付费获得准确标注，先查谁？

本节只处理**准确无噪声**的回答。每个可购买的检查 $i$ 返回线性量 $A_i e$。例如精确计算某个出口的价值，和查出它的预测误差等价。可以共享准备和缓存，定义合法检查序列的费用为实际支付的总额。若一个前置也有回答，须把它计入观测矩阵。

设目录有限，允许序列及其费用由已执行项目决定，与具体回答无关。固定最坏硬预算 $B$，令 $\mathcal S_B$ 是可执行的全部序列，含空序列。模型、检查方式和候选差分族 $\mathcal D$ 预先确定。要输出每个差分的一份估计，损失取全部坐标里最大的绝对误差。允许各坐标单独取中心，不要求整份估计来自同一假想世界。若必须交付一份同时可行的后续政策，需另行证明。

**定理 2（确定性同时估计）。** 若 $K$ 是非空、紧、凸、关于零中心对称的真实误差集，则确定性程序的最小最坏误差为

$$
R_B=\min_{S\in\mathcal S_B}
\max_{d\in\mathcal D} h_{K\cap\ker A_S}(d).
\tag{6}
$$

允许根据前面的数值改选下一项也不能降低这个最坏值。这里 $A_S$ 堆叠序列中的所有观测，$\mathcal D$ 为有限集。误差对称性要在考虑真实值域等全部约束后仍成立。

**证明。** 让任意程序沿全零回答执行，记所得序列为 $S$。因 $0\in K$，这条路径合法。在 $K\cap\ker A_S$ 内每个 $e$ 及 $-e$ 给出相同记录。任一个差分的两个答案相距 $2|d^\top e|$，至少一侧的估计误差不小于其一半。这给出下界。

事先买下右侧的最优序列。给定实际回答 $y$，对每个差分分别计算 $K_y=K\cap\{e:A_Se=y\}$ 上的上下端，输出中点。若 $e_1,e_2\in K_y$，则 $(e_1-e_2)/2\in K\cap\ker A_S$。故每一坐标的区间半宽都不超过 (6)。证毕。

对盒子 $|e_i|\le r_i$ 和直接坐标检查，(6) 简化为

$$
R_B=\min_{S\in\mathcal S_B}\max_{d\in\mathcal D}\sum_{i\notin S}r_i |d_i|.
\tag{7}
$$

给定目标误差 $\xi$，最低硬费用就是使上式不超过 $\xi$ 的最便宜合法序列费用。若无此序列，则在规定目录下达不到目标。这个等式首先计量购买信息的最低费用。给定有限序列和有理多面体，可以用线性规划求截面端点。一般抽象紧集没有自带的优化接口，求端点、表示实数、寻找最优序列与核证均须另计。(6) 不处理只交付任意一个合格动作、平均费用、允许失败概率或一份单独的准入决定。这些问题可能有很大的自适应收益。

<a id="cut"></a>

## 4　共享后继把回退问题变成一张图

### 4.1　一个只有一次选择的过程

取一张没有自环的无向图 $G=(V,E)$，边权 $w_{ij}>0$，总权 $W>0$。每条边的两个方向各以 $w_{ij}/(2W)$ 被抽到。抽到 $i\to j$ 时，旧方案取出口 $i$，新方案取出口 $j$。控制者在选择前只能知道起点的分区类 $\Pi(i)$，可以让新方案继续，也可以回退旧方案。两种操作都能执行，无需控制者说出隐藏边的端点。

一份确定回退规则是一个类集合 $T$。在其中的类继续，在其他类回退。记 $U_T$ 为这些类包含的所有顶点。完整新方案与完整旧方案的出口分布逐点相同。全部继续和全部回退的差值都为零。若允许随机选择规则，在期望最坏损失的计算中，取确定规则已经足够。

设全部预测同为 $1/2$，所有 $|e_i|\le r_i\le1/2$ 的联合取值都可能。**本节只允许逐点精查**。除已知模型、预测和误差盒之外，购买的未知信息仅是一个顶点的精确价值，不另给联合线性量、比较结果、相关标注或其他免费信号。$S$ 为部署前精查的点集，执行时只使用规定的信息。用 $\partial U$ 表示恰一端在 $U$ 的边集，写 $a_i=r_i\,\mathbf1_{\{i\notin S\}}$。

**定理 3（回退、误差与割）。** 用 $S$ 的真实标注同时估计所有合法回退规则的起点收益差，最小最坏绝对误差为

$$
R(S)=\frac{1}{2W}\max_{T\subseteq\Pi}
\sum_{\{i,j\}\in\partial U_T}w_{ij}(a_i+a_j).
\tag{8}
$$

因此给定预算的最小最坏误差为 $\min_{S\in\mathcal S_B}R(S)$。若不查任何点，$R(\varnothing)$ 还恰等于所有合法回退的最坏真实损失。

**证明。** 给定 $T$，内部边的两种方向在差分中抵消，外部边没有改动。每条过割边只有从 $U_T$ 内向外的那个方向继续修改。因此

$$
\Delta_T=\frac{1}{2W}
\sum_{\substack{\{i,j\}\in\partial U_T\\ i\in U_T,\ j\notin U_T}}
w_{ij}(v_j-v_i).
$$

每个参与过割边的顶点在全部相关项中符号一致。把未查内点的值设为 $1/2+a_i$、未查外点的值设为 $1/2-a_i$，所有残余项能在**同一个世界**同时取到最大损失方向。对估计误差可固定已查点为中心，反向再取一次，即得 (7) 中相应的支撑值。若 $S$ 为空，所有预测差为零，由 (5) 也得到同一表达式。证毕。

必须区分**查询前的最坏半径**与**查询后的实际准入**。若已查点的实值偏离 $1/2$，用这些实值代替预测计算各个新的 $\widehat\Delta_T$，未查点仍取中心。将每个 $T$ 对应的残余割权除以 $2W$，再减去它自己的 $\widehat\Delta_T$，最后取最大，才是 (5) 的真实最坏损失。采集信息可以揭示确实存在的风险，不能把真实风险本身买掉。

### 4.2　信息时序会改变最坏结果

- **不透露起点。** 只有一类，不能切开任何边，最坏损失为零。
- **每个起点可辨认。** 当 $r_i=1/2$ 且没有标注，最大损失是最大割权除以 $2W$。对单位边权，计算精确值已包含简单最大割问题。给定整数 $k\ge1$，判断是否对所有规则保证损失至多 $(k-1)/(2|E|)$，等价于不存在大小至少 $k$ 的割。给出一个超标割即可反证。
- **提前看到整条有向边。** 固定 $v$ 时，最坏规则可以在 $v_i>v_j$ 的方向继续、反向回退。每条无向边贡献 $w_{ij}|v_i-v_j|/(2W)$。对全部 $v$ 取最坏，凸函数在盒子的某个顶点达最大。各半径均为 $1/2$ 时端点为零一，又回到最大割。因此这一例中，起点可辨认已经足以实现与整条边可见相同的最坏值。对一般半径不能从这一证明推出同样结论。

在最后一项中，最坏分析对所有预先可写下的合法规则取最大，给定一组 $v$ 总能找到相应的固定映射。它并未授权执行者在未知世界中读取 $v$。若要在不知道 $v$ 时设计一份最优回退规则，须改变量词。

**三角形。** 三条边等权，各半径 $1/2$，起点可辨认。最大割为二，$R(\varnothing)=1/3$。查一个点后，取两个未查点之一为单点割，权为 $1+1/2$。查两个点后，只剩两条半权边。预算从零到三的误差依次为 $1/3,1/4,1/6,0$。

### 4.3　多看一步，会不会让同一份标注失去价值？

全边可见时，允许两个方向分别决定是否回退。相应的同时估计半径满足

$$
2W R_{\rm edge}(S)=
\sum_{\{i,j\}\in E}w_{ij}|a_i-a_j|
+2\max_{U\subseteq V}\sum_{\{i,j\}\in\partial U} w_{ij}\min(a_i,a_j).
\tag{9}
$$

**证明。** 在 (6) 的零回答截面上取定一个误差向量。每条无向边两个方向可独立选择。为使总误差最大，保留差非负的方向，故要最大化 $\sum w_{ij}|e_i-e_j|$。这是凸函数，取盒子角点 $e_i=\pm a_i$ 即可。端点同号时差的绝对值为 $|a_i-a_j|$，异号时再加 $2\min(a_i,a_j)$。枚举正号集合就是 (9)。证毕。

这给出一个精确的等价条件。全边可见与只见起点分区的半径相同，当且仅当 (9) 有一个最大割能由分区类的并实现，且切开所有 $a_i\ne a_j$ 的边。因为对同一类割，(9) 的目标恰比 (8) 多了所有未过割边的 $w_{ij}|a_i-a_j|$。若两最优值相同，任意 (8) 的最优割都得把这些额外项清零，并同时最优化 (9)。逆向直接代入。

仍看三角形。查一个点后半径为 $(0,1/2,1/2)$。只知起点时误差已降到 $1/4$，看到整条边时却仍是 $1/3$。增加执行者获得的信息也扩大了需要验证的回退规则集合。

这一现象存在于任意奇数阶完全图。取单位权、初始半径均为 $1/2$，顶点数 $n=2l+1\ge3$。全边可见、不查时 (9) 右端为 $l(l+1)$。精查任意一点后，第一项为 $l$，第二项为其余 $2l$ 点的最大割 $l^2$。两者之和不变。即使首次精查无助于该最坏标准，全部查完仍能把误差降到零。

### 4.4　什么时候可以直接挑最值得查的点？

把每个分区类缩成一个顶点，舍去类内边。若此商图是二分图，则同一割能切开全部类间边，对任意 $S$ 同时最优。定义

$$
b_i=r_i\sum_{j:\Pi(j)\ne\Pi(i)}w_{ij},
$$

其中缺边权重取零。于是 $2W R(S)=\sum_{i\notin S}b_i$。计算这些收益只需扫描点和边。无先决条件且单价相同，按 $b_i$ 从大到小选取即可。独立异价时恰是零一背包，价格与预算以同一整数单位表示时可按容量做动态规划。有理价格可先统一缩放，复杂度取决于缩放后的容量。有共享前置则用实际准备与读取合计限定可行集。

**异价反例。** 一条四点路径边权为 $5,3,2$，半径为 $(1,2,3,4)/8$，价格为 $(1,3,1,2)$，预算为 3。收益乘八后为 $(5,16,15,8)$。按单位价格收益依次选可装下的点，会选第 3、1 点，收益和乘八为 20。最优为第 3、4 点，得到 23，剩余误差 $21/160$。

对一般商图，若已给宽度 $w$ 的树分解，固定 $S$ 后也可精确算 (8)。每条类间边只分配给一个含其两端的袋。为每袋记录袋内顶点的二元割侧，汇总本袋边的贡献，将各子袋在交集上相容的最大值相加。由每个顶点出现的袋连通，不同子树只通过当前袋相互约束。对子袋先按交集取最大，每袋只需遍历至多 $2^{w+1}$ 种赋值并处理本袋边与树邻接。找到分解的费用另计。这个递推对固定标注集合求最坏割，不让不同割事后改选标注集合。

**一般图也有两倍保证。** 令 $P(S)=\sum_{i\notin S}b_i$，$P_B^*=\min_{S\in\mathcal S_B}P(S)$。把每个分区类独立公平地涂上两种颜色之一，每条类间边有一半机会被切开。因此

$$
\frac{P_B^*}{4W}\le \min_{S\in\mathcal S_B}R(S)\le\frac{P_B^*}{2W}.
$$

精确最小化 $P(S)$ 的方案，其实际最坏误差至多为最优误差的两倍。若有额外费用约束，解这个较简单的选择问题也要计费。

**同价也不能总靠排序。** 取四顶点 $0,1,2,3$，五条边 $02,03,12,13,23$ 的权分别为 $1,1,2,3,2$。起点可辨认，半径均为 $1/2$。加权度为 $(2,5,5,6)$。以 $F(S)=36R(S)$ 计，空集及单独查询各点分别得到 $14,12,9,11,10$。排序首选 3，却不如查询 1。再算得 $F(\{0,1\})=8$，$F(\{1,2\}),F(\{1,3\}),F(\{1,2,3\})$ 为 $7,6,2$。两个集合二阶差分为 $14-12-9+8=1$ 和 $9-7-6+2=-2$。所以一般的残余误差既不次模也不超模，不能照搬依靠边际收益递减的贪心保证。

### 4.5　近似估计和准确判线的最低费用不同

至少有三种交付。估计全部 $\Delta_T$ 由 (8) 控制。若只估计真实世界下的最大损失这**一个标量**，零次观测时它的极值为零与 $R(\varnothing)$，报中点就能把最坏绝对误差降到 $R(\varnothing)/2$。若要无误判定真实损失是否在给定额度内，代价又变了。

**定理 4（精确准入）。** 设每点可按独立正价格精确查询，误差盒包含全部实数中间值。起点逐点可辨认。活跃点是半径为正且有邻边的点。要求每个合法世界都给出正确的是非答案，判断其最坏回退损失是否 $\le\varepsilon$。若 $\varepsilon\ge R(\varnothing)$，零查询足够。若 $0\le\varepsilon<R(\varnothing)$，最低最坏查询费恰为**全部活跃点的价格之和**。

**证明。** 查询全部活跃点当然足够。取 (8) 在 $S=\varnothing$ 时的一个最大割。每个活跃点都至少有一条过割边，否则翻转这个点会严格增加割值。按定理 3 的取等方式选一个误差角点 $e^*$，使这份规则的损失达到 $R(\varnothing)$。将整个向量乘以 $\varepsilon/R(\varnothing)$。所有规则的损失同比缩放，故新世界恰好达标。若程序在该世界没查某活跃点，只将这点复原至原角点，其他回答全部不动。该点在所选割上有严格的单向贡献，原规则损失便严格超过 $\varepsilon$。程序无法给出两种正确答案，矛盾。证毕。

任意分区在 $\varepsilon=0$ 时也有相同结论，把活跃改成“半径为正且有类间邻边”。在全零误差的世界上，漏查某活跃点，就能只调该点，使某个合法类割出现正损失。对于正额度，不能擅自翻转类中的单个点，前述一般分区推广在这里没有给出。

一条单位边、两个半径均为 $1/2$ 的点已经能分离三种任务。误差或损失门槛取 $1/4$，估计最坏损失标量、同时估计全部差值、无错判定真实最坏损失是否达标，最低最坏查询次数依次为 $0,1,2$。不许以“始终拒绝”取代正确的是非判定。若另售一单位价格的 $e_1-e_2$，查询一次就能准确获知最坏损失 $|e_1-e_2|/2$，零次又无法区分两点相等与分别取端点的世界，此时准确判线的最低费用降为一。

<a id="labels"></a>

## 5　没有完整标签时，证据从哪里来？

一条独立的终局结果通常只能提供一个带噪样本，不能作为第 3 节的一次准确检查。下面固定三个可检验的接口。

### 5.1　有限出口的同时置信集

对每个可查出口 $i$，第 $n$ 次合法抽样得到 $Y_{i,n}\in[0,1]$。给定过去和这次预先确定的选择，条件均值始终为同一 $v_i$。给出口分配事前固定的 $\delta_i>0$，$\sum_i\delta_i\le\delta$，用

$$
I_{i,n}=[0,1]\cap
\left[\overline Y_{i,n}\ \pm\
\sqrt{\frac{\ln(2n(n+1)/\delta_i)}{2n}}\right].
\tag{10}
$$

零次样本保留 $[0,1]$。对每个采样次数用条件 Hoeffding 界，再对 $i,n$ 取并界，因 $\sum_{n\ge1}1/(n(n+1))=1$，以至少 $1-\delta$ 的概率，全部实际查看的区间同时正确。若某条样本序列提前终止，可以在证明中以相同条件均值的有界结果补齐，不使用补齐数据作决策。

将 $e_i=\widehat v_i-v_i$ 的相应区间与其他已证约束相交，就能自适应选择下一项，或在任何一次查看后按 (2)、(5) 停止。这里允许查询次序根据过去回答产生。预测、出口语义和可行控制器族必须在保证范围内。若是新近找到的未覆盖状态，可在第一次取样前为它从总失败额度中预留份额，并只用此后与定义相容的样本。若旧轨迹会把相同外观但不同后验的状态混在一起，(10) 的条件均值前提就没有满足。

这是一条保守的任意停时路线。也可以先用旧数据筛选，把所选整套规则冻结，再为这一份规则独立采集核验样本。反复重选又重复使用同一次核验的名义显著性水平没有这样的保证。若 $m$ 个独立的错误放行事件各有概率 $\delta$，至少一次发生的概率已是 $1-(1-\delta)^m$。

### 5.2　用少量样本修正共同预测

设能按给定分布 $q$ 选择出口 $I$，然后取得条件均值为 $v_I$ 的新终局样本 $Y$。对每个候选先选定修正向量 $w$，在 $q_i=0$ 的位置令 $w_i=0$。用

$$
Z_s=\widehat\Delta_s+\frac{w_I}{q_I}(Y-\widehat v_I).
$$

则 $\mathbb E Z_s-\Delta_s=(d_s-w)^\top e$。未抽部分按 (2) 保留偏差。覆盖全部差分时可以取 $w=d_s$ 得到无偏修正。条件方差的贡献仍然存在。忽略固定常数，单样本二阶矩为

$$
\sum_{i:q_i>0}\frac{w_i^2}{q_i}
\bigl(\operatorname{Var}(Y\mid I=i)+e_i^2\bigr).
$$

预测若能解释大部分变动，可以减少第二项。若多个候选用同一个真实结果，估计会互相关联。取并界不需要它们独立，但每个估计本身的抽样前提仍要满足。对于给定 $q,w$，当预测也在 $[0,1]$ 内，随机修正的绝对值不超过 $D=\max_{q_i>0}|w_i|/q_i$。固定 $n$ 个独立结果的均值可在偏差界外再加 $D\sqrt{2\ln(2/\delta)/n}$，多次检查可按上节分摊失败额度。支撑缺口不能靠重复抽取已看见的结果填平。

### 5.3　一对方案的样本费用可以匹配

固定一个已知平衡差分 $d$，$\tau=\|d\|_1/2>0$。现在每花一个单位可自行指定一个出口，独立取得一次 $[0,1]$ 结果。错误额度 $0<\alpha,\beta\le1/4$。当 $\Delta\le0$ 时，接管概率至多 $\alpha$。当 $\Delta\ge\gamma$ 时，接管概率至少 $1-\beta$。中间允许任一答案。程序在所有允许世界都要终止。

取 $q_i=|d_i|/(2\tau)$。用常数 $1/2$ 作中心，单样本量

$$
Z=\frac{d_I}{q_I}(Y-1/2)\in[-\tau,\tau],\qquad
\mathbb E Z=d^\top v
$$

依赖于真实结果的部分只需看一个出口。已知常数 $c$ 直接加回。令

$$
n=\left\lceil\frac{8\tau^2}{\gamma^2}
\ln\frac{1}{\min(\alpha,\beta)}\right\rceil .
$$

若 $c+\overline Z\ge\gamma/2$ 就接管。Hoeffding 单侧界保证上述两项指标。若已由确定界判定或 $\tau=0$，可跳过采样。

**同量级下界。** 取 $c=0$，所有相关出口都可独立指定未知均值，$0<\gamma\le\tau/2$，$a=\gamma/\tau$。构造两个世界，相关出口的结果为伯努利变量，均值为

$$
v_i^\pm=\tfrac12(1\pm a\,\operatorname{sign}d_i).
$$

它们的真实差为 $\pm\gamma$，允许给两者同样的预测。每次标注两方向相对熵均不超过 $a\ln((1+a)/(1-a))\le4a^2$。令 $\operatorname{kl}(p,q)$ 为两个伯努利分布的相对熵。将整个记录映为最终接管事件，数据处理和逐次条件相对熵相加给出

$$
4a^2\,\mathbb E_-N\ge\operatorname{kl}(\alpha,1-\beta),\qquad
4a^2\,\mathbb E_+N\ge\operatorname{kl}(1-\beta,\alpha).
$$

可先在第 $k$ 次截断取“已在此前接管”的事件，再令 $k$ 增大，故允许根据结果决定下一次查哪里和何时停。对两个错误额度均不超过 $1/4$，两下界分别至少为 $\tfrac14\ln(1/\beta)$ 和 $\tfrac14\ln(1/\alpha)$，由二元熵至多 $\ln 2$ 得到。因此最小硬预算与最小最坏期望标注数同阶，均为

$$
\Theta\left(\frac{\tau^2}{\gamma^2}\ln\frac1{\min(\alpha,\beta)}\right).
\tag{11}
$$

这给出一对方案、自由未知均值下的极限。若只能付费从根开始，或指定稀有出口需要拒绝采样，定位费必须加回。若有更强的联合偏差证书，上面的两个困难世界可能不再合法。

<a id="procedure"></a>

## 6　一个有限预算的接管流程

1. 固定真实目标、公开信息、接管点、可否按分支回退和交还后的规则。将实际部署、每种故障退路和预算耗尽时的行为写进待核证的控制器。
2. 由已核对的模型求出口差分。代价高时，可在[第四篇的已读边界](./04-computing-differences.md#interval)停止，在边界上保留全部未决价值。若不同分支的承诺不能同时执行，先排除这份候选。
3. 建立共享误差集。准备、标注、计算与核证各自记账。对于多份候选，确定性同时估计可按 (6) 选检查。带噪数据可用 (10) 或独立核验。若有多个统计环节，预先使总失败额度之和不超过要求。
4. 对要提交的**完整规则**计算 (2)。若声称任意永久回退也能守住 $\varepsilon$，须另外验证 (5)。若所求只是按指定触发方式回退，验那一份规则即可。保守下界已高于零可判严格改善，达到 $-\varepsilon$ 只能说明满足损失额度。上界低于 $-\varepsilon$ 则排除该规则。
5. 当前界无法判断时，若仍有预算就继续购买能缩小相关差分的证据。否则给出未决区间，按已获授权的旧规则运行。已经支付不可逆资源后能否立即回退，要查第 4 步实际覆盖的情形。

**从核验到实施的条件。** 设 $\mathcal F$ 包含完整核验、选择记录及选定的规则，$G$ 为用于准入的全部置信结论同时正确的事件，$\Pr(G)\ge1-\delta$。只在通过时实施，否则从起点沿用基准。对固定真实模型，规则的模型期望损失在 $G$ 上至多为 $\varepsilon$，其余至多为一。对选中规则的这个模型价值取核验随机性的平均，损失至多 $(1-\delta)\varepsilon+\delta$，其中 $0\le\varepsilon\le1$。

要把保证用于核验和**实际执行**的共同随机性，还须给定 $\mathcal F$ 后，实施规则和对照基准的条件期望与核证时相符。按同一模型重新独立运行是充分条件。此时令 $D$ 为实施相对基准的损失，就有 $\mathbb E[D\mid\mathcal F]\le\varepsilon\mathbf1_G+\mathbf1_{G^c}$，再取平均即得同一上界。若核验改变后验、库存或环境，应把这些变化纳入部署起点重新认证。只知两份条件均值各偏移至多 $\rho_1,\rho_0$ 时，可在上界中用 $\min(1,\varepsilon+\rho_1+\rho_0)$ 替换 $\varepsilon$。这些无条件保证不能推出给定已通过后的误判概率界。

**同一边缘分布仍会失败。** 基准恒得 $23/100$。核验候选时取得 101 个独立公平伯努利样本，成功数为 $K$。只在最后用 (10) 查看一次，给唯一未知均值 $\delta=1/100$。半宽为 $\sqrt{\ln(2060400)/202}$。下界在 $K=50$ 低于基准，在 $K=51$ 高于基准，恰有一半机会通过。若实际候选潜在收益是 $\mathbf1_{\{K\le50\}}$，边缘均值仍为 $1/2$，通过时实施却总得零。其余时候回到基准。平均损失为 $23/200>1/100$，即使 $\varepsilon=0$ 也不能沿用先前的实施推论。附录用指数函数在 1 处的七阶部分和及几何尾界夹住自然对数的底数，再以有理比较检查两个临界点。

一般流程只承诺安全。若要求显著改善必须被发现，还须像第 5.3 节那样给出可识别的间隔、采样接口和足够预算。

<a id="code"></a>

## 7　精确小例

以下 Python 3.10+ 标准库程序穷举四点全部非空无向简单图、全部分区和所查点集。它直接枚举同一个误差世界与各方向收益，再和 (8) 及 (9) 对照。为避免逐项使用小数，异权批次把四个半径同时乘八，所有误差数同比扩大，等式与排序不变。全边可见的零一角点枚举另用单位权和真实半径 $1/2$。输出中的规则数按图相加，未乘以世界数。

~~~python
from itertools import combinations, product
from fractions import Fraction as F

def parts(n):
    if n == 0:
        yield ()
    else:
        for c in parts(n-1):
            for j in range(max(c,default=-1)+2):
                yield c+(j,)

def labels(c):
    # Allowed continuation bits for each vertex.
    for x in product((0,1),repeat=max(c)+1):
        yield tuple(x[j] for j in c)

def subsets(n):
    return list(product((0,1),repeat=n))

def price(E,c,r,known):
    # Edge tuples (i,j,w). r and known are indexed by the source vertex.
    W = sum(w for i,j,w in E)
    a = [u*(1-s) for u,s in zip(r,known)]
    return max(sum(w*(a[i]+a[j]) for i,j,w in E if T[i]!=T[j])
               for T in labels(c))/F(2*W)

def design(E,c,r,cost,B):
    return min((price(E,c,r,S),S) for S in subsets(len(c))
               if sum(a*b for a,b in zip(S,cost)) <= B)

def brute(E,c,r,S):
    # Enumerate actual oriented outcomes and a common error vector.
    arcs = [(i,j,w) for i,j,w in E]+[(j,i,w) for i,j,w in E]
    corners = list(product(*[(0,) if s else (-u,u) for s,u in zip(S,r)]))
    worst = 0
    for T in labels(c):
        for e in corners:
            loss = sum(w*(e[j]-e[i]) for i,j,w in arcs if T[i])
            worst = max(worst,loss)
    return worst/F(sum(w for _,_,w in arcs))

def all_edge_rules(E,n):
    # All rules with the entire oriented edge visible.
    arcs = [(i,j) for i,j,w in E]+[(j,i) for i,j,w in E]
    worst = count = 0
    for rule in product((0,1),repeat=len(arcs)):
        count += 1
        for v in product((0,1),repeat=n):
            loss = sum(v[i]-v[j] for z,(i,j) in zip(rule,arcs) if z)
            worst = max(worst,loss)
    return F(worst,len(arcs)),count

def edgeprice(E,r,S):
    a = [v*(1-x) for v,x in zip(r,S)]
    base = sum(w*abs(a[i]-a[j]) for i,j,w in E)
    vals = {T:base+2*sum(w*min(a[i],a[j]) for i,j,w in E if T[i]!=T[j])
            for T in subsets(len(a))}
    high = max(vals.values())
    direct = max(sum(w*abs(x[i]-x[j]) for i,j,w in E)
                 for x in product(*[(-v,v) for v in a]))
    assert high==direct
    cuts = [T for T,h in vals.items() if h==high and
            all(a[i]==a[j] or T[i]!=T[j] for i,j,w in E)]
    return high/F(2*sum(w for _,_,w in E)),cuts

# Heterogeneous prices, allowances and known coordinates.
n = 4
edges = list(combinations(range(n),2))
classes = list(parts(n))
Q = subsets(n)
g = checked = rich = fast = 0
for mask in subsets(len(edges))[1:]:
    g += 1
    E = [(i,j,1) for flag,(i,j) in zip(mask,edges) if flag]
    entire,count = all_edge_rules(E,n)
    assert entire==price(E,tuple(range(n)),[F(1,2)]*n,[0]*n)
    rich += count
    # Multiply radii by 8 and defer division until after the checks.
    Ew = [(i,j,i+2*j) for i,j,w in E]
    r = (1,2,3,4)
    reference = {S:edgeprice(Ew,r,S) for S in Q}
    for c in classes:
        cell = {}
        for S in Q:
            cell[S] = price(Ew,c,r,S)
            assert cell[S]==brute(Ew,c,r,S)
            edge,cuts = reference[S]
            assert cell[S]<=edge
            assert (cell[S]==edge)==any(T in cuts for T in labels(c))
            weight = sum(w*(r[i]*(1-S[i])+r[j]*(1-S[j]))
                         for i,j,w in Ew if c[i]!=c[j])
            twice = 2*sum(w for _,_,w in Ew)*cell[S]
            assert weight<=2*twice<=2*weight
            checked += 1
        if any(all(T[i]!=T[j] for i,j,w in Ew if c[i]!=c[j])
               for T in labels(c)):
            score = [0]*n
            for i,j,w in Ew:
                if c[i]!=c[j]:
                    score[i]+=r[i]*w
                    score[j]+=r[j]*w
            for B in range(n+1):
                remain = sum(sorted(score)[:n-B])
                best = min(x for S,x in cell.items() if sum(S)<=B)
                assert remain==best*2*sum(w for i,j,w in Ew)
                fast += 1
print('graphs, partitions, cells, rich rules, greedy',g,len(classes),checked,rich,fast)
E = [(0,1,1),(1,2,1),(2,0,1)]
r = (F(1,2),)*3
print('triangle',*(design(E,(0,1,2),r,(1,1,1),b)[0] for b in range(4)))
print('hidden',price(E,(0,0,0),r,(0,0,0)))
print('entire triangle',*(edgeprice(E,r,(1,)*b+(0,)*(3-b))[0] for b in range(4)))
E = [(0,1,5),(1,2,3),(2,3,2)]
print('weighted',design(E,(0,1,2,3),[F(i,8) for i in (1,2,3,4)],(1,3,1,2),3))

# A single tight world, then one unqueried coordinate is perturbed.
def excess(E,T,e):
    return sum(w*(e[j]-e[i])*(T[i]-T[j]) for i,j,w in E)

count = 0
for mask in subsets(len(edges))[1:]:
    E = [(i,j,i+2*j) for flag,(i,j) in zip(mask,edges) if flag]
    r = tuple(F(i,8) for i in (1,2,3,4))
    costs = {T:sum(w*(r[i]+r[j]) for i,j,w in E if T[i]!=T[j])
             for T in Q}
    T = max(costs,key=costs.get)
    corner = tuple(x*(1-2*t) for x,t in zip(r,T))
    for num in (0,1,2):
        e = [F(num,3)*x for x in corner]
        value = F(num,3)*costs[T]
        assert max(excess(E,t,e) for t in Q)==value
        for i in {j for u,v,_ in E for j in (u,v)}:
            f = e.copy()
            f[i] = corner[i]
            assert excess(E,T,f)>value
            count += 1
print('threshold witnesses',count)

J = [(0,2,1),(0,3,1),(1,2,2),(1,3,3),(2,3,2)]
def residual(*known):
    return 36*price(J,tuple(range(4)),[F(1,2)]*4,
                    [int(i in known) for i in range(4)])
vals = [residual(),*(residual(i) for i in range(4)),
        residual(0,1),residual(1,2),residual(1,3),residual(1,2,3)]
assert vals==[14,12,9,11,10,8,7,6,2]
print('nonbipartite',*vals)

# Shared forecast, same two policies, same terminal scale.
P,Q = (F(21,40),F(19,40)),(F(19,40),F(21,40))
d = [a-b for a,b in zip(P,Q)]
e = [F(1,10),F(3,50)]
tau = sum(map(abs,d))/2
exact = sum(x*y for x,y in zip(d,e))
assert exact==tau*(max(e)-min(e))==F(1,500)
print('TV, error, ratio',tau,exact,2*max(e)/exact)

def value(ch1,ch2):
    p = F(9 if ch1 else 1,10)
    return ((1-p)*(F(1,5) if ch2 else 0)+p*(-1 if ch2 else F(1,5)))
print('composition',*(value(i,j) for i,j in ((0,0),(1,0),(0,1),(1,1))))
v0,v1 = F(1,5),F(2,5)
points = (F(3,10),F(7,10))
direct = min(min(0,u-v0,v1-v0) for u in points)
independent = min(u-v0 for u in points) + min(v1-u for u in points)
assert direct==0 and independent==F(-1,5)
print('joint / separate lower',direct,independent)

# Valuation conditional on the validation record.
from math import factorial,comb
S7 = sum(F(1,factorial(j)) for j in range(8))
assert F(2718,1000)<S7<S7+F(9,8*factorial(8))<F(2719,1000)
N = 2*101*102*100
assert F(2719,1000)**29<N**2 and N**5<F(2718,1000)**73
old = F(23,100)
assert 202*(F(50,101)-old)**2<F(29,2)<F(73,5)<202*(F(51,101)-old)**2
pass_rate = F(sum(comb(101,k) for k in range(51,102)),2**101)
loss = old*pass_rate
assert pass_rate==F(1,2) and loss==F(23,200)>F(1,100)
print('admission, correlated loss',pass_rate,loss)

# Threshold 1/4, no other information available.
worlds = list(product((F(0),F(1,2),F(1)),repeat=2))
def verdict(x):
    return abs(x[0]-x[1])/2<=F(1,4)
assert all({verdict(x) for x in worlds if x[i]==0}=={False,True}
           for i in (0,1))
assert all(verdict(x)==(abs(x[0]-x[1])<=F(1,2)) for x in worlds)
def decide(S):
    sets = {}
    for x in worlds:
        y = (x[0],x[1],x[0]-x[1])
        key = tuple(y[i] for i in S)
        sets.setdefault(key,set()).add(verdict(x))
    return all(len(cell)==1 for cell in sets.values())
def min_checks(n):
    return min(j for j in range(n+1) for S in combinations(range(n),j)
               if decide(S))
print('coordinate / contrast',min_checks(2),min_checks(3))
~~~

~~~text
graphs, partitions, cells, rich rules, greedy 63 15 15120 15624 4070
triangle 1/3 1/4 1/6 0
hidden 0
entire triangle 1/3 1/3 1/6 0
weighted (Fraction(21, 160), (0, 0, 1, 1))
threshold witnesses 672
nonbipartite 14 12 9 11 10 8 7 6 2
TV, error, ratio 1/20 1/500 100
composition 1/50 9/50 2/25 -22/25
joint / separate lower 0 -1/5
admission, correlated loss 1/2 23/200
coordinate / contrast 2 1
~~~

## 8　证明用到的已有工具与尚未解决的事

- (1) 是有限空间的总变差与振幅界。(2) 使用线性规划对偶，距离版参见 [Kantorovich–Rubinstein 公式，命题 6.5](https://ot.cs.uni-goettingen.de/files/2022-01-19_computationalOT.pdf#page=26)。准确查询下的核空间下界属最优恢复方法，参见 [Foucart，附录命题 13](https://foucart.github.io/publi/OR_Multivalued_v5.pdf#page=19) 与 [Ettehad、Foucart，第 3 节末式 (38)–(39) 及第 4 节](https://foucart.github.io/publi/OR_Uncertainty_v2.pdf#page=9)。本文对给定目录、同时最大绝对误差和硬预算直接给出证明。
- 逐步性能差分可对照 [Kakade 与 Langford](https://people.eecs.berkeley.edu/~pabbeel/cs287-fa09/readings/KakadeLangford-icml2002.pdf)。同一模型下的基准稳健比较见 [Petrik、Chow 与 Ghavamzadeh，定义 2](https://arxiv.org/pdf/1607.03842#page=3)，奖励不确定时的访问频率与遗憾见 [Regan 与 Boutilier，式 (4)–(6)](https://www.cs.toronto.edu/~cebly/Papers/Regan_Boutilier_uai09.pdf#page=2)。本篇对固定候选的全部合法回退作外层最坏检验，未把每个历史的未知参数独立化。
- 保护基准所需的统计条件，可参照 [SPIBB](https://proceedings.mlr.press/v97/laroche19a.html) 与 [MCTS-SPIBB](https://proceedings.mlr.press/v202/castellini23a.html)。从中可借鉴的是在证据不足时约束动作和在规定的策略类内搜索。即使搜索在给定假设下随模拟次数增加而收敛，仍需另证本次有限预算的收益和回退保证。
- 简单最大割的困难性见 [Garey、Johnson 与 Stockmeyer](https://www.sciencedirect.com/science/article/pii/0304397576900591)，关联矩阵范数与最大割的关系见 [Hendrickx 与 Olshevsky，命题 2.1](https://arxiv.org/pdf/0908.1397#page=2)。这里需要额外建立的是在什么观测时序、共享误差和标注协议下，验证成本正好变成这类量。
- (10) 用最直接的逐次分摊。可对照 [Howard 等的时间一致置信序列](https://arxiv.org/abs/1810.08240)和 [离策略置信序列](https://proceedings.mlr.press/v139/karampatziakis21a.html)。(11) 采用 [Hoeffding 的有界和不等式](https://userpages.cs.umbc.edu/lomonaco/f08/643/hwk643/Hoeffding.pdf#page=3)与[序贯换测度引理](https://jmlr.org/papers/volume17/kaufman16a/kaufman16a.pdf#page=7)。

本文不作优先权认定。有限枚举覆盖表中所列模型。若真实出口只能被动到达、允许边走边改候选、真实标签取决于先前的承诺，或样本共享整个隐藏情景，就需要新的可辨认性和费用分析。对一般分区及正损失额度，精确准入的最低最坏费用尚未在这里刻画。
