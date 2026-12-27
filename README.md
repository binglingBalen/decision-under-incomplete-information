# 复杂系统的目标、信息与计算代价

**一个复杂系统为了完成某个指定目标，究竟必须进行多少信息交互、保留多少有效结构、消耗多少真实资源？这些代价能否直接从问题本身的数学结构中推导出来？**

这是一个数学研究仓库。我们从算术张量几何、不完全信息决策与编码问题出发，研究怎样从一项任务的结构推出可验证的资源下界，再构造一份真正能达到它的方案。陌生游戏、分布式感知、资料存储和多方协作都可以用来检验这些结论。

## 一个可以手算的入口

把 12 位记录写成三份摘要。每份单独能读出由设计者事先选定的 6 位，任意两份合起来必须还原全部。三份各写 6 位够吗？

**最少要写 21 位。** 三份各自读出的位数相加是 18。原文只有 12 位，重复保留的位置至少贡献 6 位两两重合。每一对要共同恢复 12 位，还要为双方已经重复知道的内容付费。三个两两下界相加，每份长度算了两次，因此总长至少是 $(3\times12+6)/2=21$。选好三组位置，每份另存一个精心选择的异或值就能取等。若外部规定三份都要读出相同的 6 位，则最低总长变为 27 位。[查看 7＋7＋7 的具体写法](./02-shared-recovery.md#example)。

如果能读哪些位置由摘要内容决定，上面的交集论证就可能失效。同样的交付要求，只改变信息何时确定，就会改变可用的数学工具。

## 一次观察值多少钱？

两个寄存器存着一对比特，写法是 $`(x,y)`$ 或 $`(x\oplus y,y)`$，两种等可能。两种写法都可逆。现在要把寄存器改写为 $`(x,y)`$。选指令时看不到内容，只能事先选好一串行加法，因此得先认出写法。

直接买一次能区分写法的精确报价要花 8。也可以每次花 1，在独立样本上等概率翻转一个原文位，观察哪些寄存器会受影响，但不知道翻了哪一位。每次实际写入再花 1。要求零错，每条路径总费不超过 11。

- 每次抽样只看预选的一组中是否有寄存器受影响，最优期望总费为 $`29/4`$。
- 同价看到全部受影响的寄存器，最优期望总费降到 4。
- 把第二种写法改为 $`(y,x)`$，两种写法给出的匿名观察同分布，报价也相同。无论买多少次都无法保证成功。

为什么是 4？看完整影响集时，每次有一半机会认出写法。最多试两次，仍不明才买报价。两次抽样、补买报价和最终写入的期望费用相加为 $`1+1/2+8/4+1/2=4`$。[两寄存器例](./16-approximate-quotes.md#bridge)证明这已经最省，并解释另两种情形。

## 研究稿与可复算工具

| 研究稿 | 解决的问题 | 可以直接复核的工具 |
|---|---|---|
| 01 · [陌生游戏中，哪些规则可以忘记？](./01-memory-and-recall.md) | 面对多种合格动作，提示按顺序消失，任务稍后揭晓。记忆和回查可以怎样交换？ | [冲突组判据](./01-memory-and-recall.md#sec1)、[分数覆盖与记忆界](./01-memory-and-recall.md#sec3)、[同边缘反例](./01-memory-and-recall.md#sec4)、[三门控制器枚举](./01-memory-and-recall.md#sec7) |
| 02 · [同一份信息，要为多少种用途付费？](./02-shared-recovery.md) | 各份单拿要有用，多份合起来又要能恢复全部。哪些局部下界可以同时达到？ | [接收组必要条件](./02-shared-recovery.md#fixed)、[位率公式与非均匀价格](./02-shared-recovery.md#symmetric)、[位置随内容变化的下界](./02-shared-recovery.md#adaptive)、[多种合格答案的几何下界](./02-shared-recovery.md#goals)、[确定性构造器与核验](./02-shared-recovery.md#verification) |
| 03 · [只要行动合格，究竟需要传多少信息？](./03-actions-and-communication.md) | 何时能把合格行动换成独立比特？时序、共同承诺和读者之间的发言要付多少？ | [双向转换](./03-actions-and-communication.md#conversion)、[多层公式](./03-actions-and-communication.md#timing)、[广播费用](./03-actions-and-communication.md#talk)、[张量与真实通信的差距](./03-actions-and-communication.md#geometry) |
| 04 · [比较两个方案，必须把它们分别算完吗？](./04-computing-differences.md) | 只付费读取未知过程的局部转移，怎样发现可以消去的部分？ | [必要行集](./04-computing-differences.md#support)、[含发现费的两倍保证](./04-computing-differences.md#discovery)、[严格分离](./04-computing-differences.md#separation)、[有理数复算](./04-computing-differences.md#code) |
| 05 · [改完以后，随时退回旧方案就安全吗？](./05-errors-and-fallback.md) | 共享预测误差能消掉多少？如何同时核证完整替换和允许的回退方式？ | [差分误差](./05-errors-and-fallback.md#errors)、[联合准入](./05-errors-and-fallback.md#rollback)、[查询与最大割](./05-errors-and-fallback.md#cut)、[真实标注](./05-errors-and-fallback.md#labels)、[穷举校验](./05-errors-and-fallback.md#code) |
| 06 · [能认出多少后继，值得花多少次试验？](./06-shared-feedback.md) | 一次试验能帮助很多候选时，为了既安全又能发现改善，最少要花多少？ | [三种程序的匹配费用](./06-shared-feedback.md#result)、[直接构造](./06-shared-feedback.md#construct)、[必要费用](./06-shared-feedback.md#lower)、[重复定位](./06-shared-feedback.md#revisit)、[有限分离](./06-shared-feedback.md#numbers) |
| 07 · [让接收者自己选答，能省下多少通信？](./07-choosing-answers.md) | 当交付的位置可以选择，但几人的结果要共同合格，事先固定位置会浪费多少信息？ | [列表与信息下界](./07-choosing-answers.md#list)、[严格分离](./07-choosing-answers.md#separation)、[组合判据](./07-choosing-answers.md#boundary)、[从零建表](./07-choosing-answers.md#verify) |
| 08 · [找到一处改善、核证一整套改动、算出全部价值，各要付多少？](./08-discovery-and-certification.md) | 控制器可以多次偏离，还可以中途交还。一批试验怎样覆盖全部改动？ | [提前停止](./08-discovery-and-certification.md#early)、[按秩标注](./08-discovery-and-certification.md#sample)、[改进和回退](./08-discovery-and-certification.md#safety)、[四种最低费用](./08-discovery-and-certification.md#family)、[精确核对](./08-discovery-and-certification.md#compute) |
| 09 · [知道每一组消息能恢复多少，还缺什么信息？](./09-labelled-recovery.md) | 给定带编号的联合恢复要求，能否用同一套消息实现？哪些单独读出能力已被强制留下？ | [有限精确判据](./09-labelled-recovery.md#criterion)、[共同构造](./09-labelled-recovery.md#construct)、[最低保证](./09-labelled-recovery.md#forced)、[渐近边界](./09-labelled-recovery.md#limit)、[伙伴信息与表示](./09-labelled-recovery.md#partner)、[复算](./09-labelled-recovery.md#verify) |
| 10 · [只换两个开关，为什么至少要走十步？](./10-reconfiguration-and-repair.md) | 每一步都须保护指定关系，怎样证明最少步数？执行到中途，规则改了一项，还能保留多少工作？ | [四灯例](./10-reconfiguration-and-repair.md#example)、[最低费用](./10-reconfiguration-and-repair.md#gate)、[中途接续](./10-reconfiguration-and-repair.md#cost)、[素数窗口](./10-reconfiguration-and-repair.md#window)、[修复](./10-reconfiguration-and-repair.md#repair)、[复算](./10-reconfiguration-and-repair.md#verify) |
| 11 · [从一份恢复表到最低费用，还要问多少次？](./11-observation-and-prices.md) | 同一份记录可以隐藏不同的执行代价。怎样用询价或带噪观察把它们分开？ | [承诺顺序](./11-observation-and-prices.md#completion)、[硬门槛询价](./11-observation-and-prices.md#quotes)、[格距](./11-observation-and-prices.md#grid)、[带噪检验](./11-observation-and-prices.md#tests)、[切分秩反例](./11-observation-and-prices.md#rank)、[复算](./11-observation-and-prices.md#verify) |
| 12 · [单价有限，改价能省多少次询问？](./12-priced-queries.md) | 只看一个最小费用，能否复原全部合格集合？根据上次回答改价能省多少？ | [三档精确解](./12-priced-queries.md#three)、[链的价格](./12-priced-queries.md#chains)、[通信](./12-priced-queries.md#bits)、[指数差](./12-priced-queries.md#exp)、[复算](./12-priced-queries.md#verify) |
| 13 · [码率几乎取等，哪些恢复结论还能保留？](./13-recovery-beyond-equality.md) | 保持全部高层读出比例，只增加极少码本容量，单份保证会不会消失？ | [双组后验界](./13-recovery-beyond-equality.md#pair)、[四消息外界](./13-recovery-beyond-equality.md#four)、[十二个标签](./13-recovery-beyond-equality.md#exception)、[补读费用](./13-recovery-beyond-equality.md#partner)、[复算](./13-recovery-beyond-equality.md#verify) |
| 14 · [读者不能离线，换一种写法要写多少次？](./14-rewriting-with-readers.md) | 改写每一槽后仍须按权限读出，多少临时空间和实际写入不可省？ | [单读者](./14-rewriting-with-readers.md#one)、[双向实现](./14-rewriting-with-readers.md#realization)、[完全图](./14-rewriting-with-readers.md#clique)、[逐次揭晓](./14-rewriting-with-readers.md#online)、[复算](./14-rewriting-with-readers.md#verify) |
| 15 · [一次观察可以为多少个候选付账？](./15-shared-samples.md) | 同一翻转可以检查多组。看得到哪些共同事件，哪些组值得额外精查？ | [同层批次](./15-shared-samples.md#batch)、[异价精查](./15-shared-samples.md#prices)、[价格排列](./15-shared-samples.md#permutation)、[有限规划](./15-shared-samples.md#approx)、[复算](./15-shared-samples.md#verify) |
| 16 · [只看到带误差的最低报价，还能找出合格方案吗？](./16-approximate-quotes.md) | 只交付一份合格解时，报价误差怎样改变最少询问数？ | [对齐截断](./16-approximate-quotes.md#grid)、[固定误差比](./16-approximate-quotes.md#power)、[下界](./16-approximate-quotes.md#lower)、[观察与写入](./16-approximate-quotes.md#bridge)、[复算](./16-approximate-quotes.md#verify) |

以上十六篇、[第二篇补论　收到几份消息，能确定多少原文？](./02a-erasure-and-rate.md) 和[第二篇续论　合在一起，能多排除多少可能？](./02b-joint-observations.md)都含可独立执行的 Python 3.10+ 标准库代码和预期输出。按文中顺序运行完整代码块，保留断言。第 2 篇的构造器区分已证不可能、已找到编码与当前未决三种情况。

### 十八条目前可以用的结论

- **顺序会改变代价。** 三道门各禁一个按钮，提示消失后才点名。最终只留两位，整段看完再压缩的最低平均回查率为 $14/81$。若每一步都只能留两位，最低是 $15/81$。中途允许五个状态即可恢复前一结果。这里要求每次都答对，按 27 种配置与三种点名等权计费。
- **单独使用有一道门槛。** 将独立公平比特编成 $m$ 份固定长度的确定摘要，要求任意 $k$ 份无错恢复原文，不另要求更小组完整恢复， $m\gt k\ge2$。若总位率要趋近 $m/k$，各份能同时保证的平均单独读出比例至多为 $1/m$，且能达到。即使各份自己选择读哪些位置，超过这条线也要付出正的一阶额外费用。
- **只要求答案合格，也能推导资源下界。** 给 200 位二元资料做三份摘要，每份单独回答最多错 25 位，任意两份合答最多错 2 位。分别按每种要求计数，只能推出总长至少 285 位。把它们放进同一个几何与熵不等式中，下界提高到 293 位。[一份 410 位的构造](./02-shared-recovery.md#goals)说明问题可行，最小值仍未定。

- **一位任务信息的价值取决于时刻。** 用三份定长摘要回答精度不同的任务。若等到写完才知道需用一份还是两份，合计至少 1455 位。在写入前告知这个选择，连同回传的一位也只需至多 1414 位。[证明及假设](./02-shared-recovery.md#timing)中没有给编码者透露接收者身份。

- **表示代价与发送代价可以严格分开。** 单位等边三角形上，一个源和两个读者解决同一非平凡任务。允许逐点线性限制的几何谱值与只走三条边的定长点对点通信最低费，渐近分别为单人价格的 1.5 倍、2 倍。[两种模型的严格比较](./03-actions-and-communication.md#geometry)指出了差别的来源。

- **寻找差异也可以计价。** 两个方案汇入同一个未知随机过程，若未读行可自由替换为直接出口，[精确差值的最小行证书](./04-computing-differences.md#support)由非零净访问量决定。即使有环、读价不同，也能以至多两倍证书费用找出差值。另有一族固定相差 $1/5$ 的输入，判断优劣只需 $2M$ 次查询，两值共享全部工作仍需 $M^2+4M$ 次。

- **整套替换打平，局部回退仍可能造成损失。** 在[三点模型](./05-errors-and-fallback.md#cut)中，这个损失最多可达 $1/3$。一类同时验证问题恰好化为图上的最大割。仅估计最坏损失、估计全部分支规则的收益差、精确判定是否过线，仅能逐点精查时，哪怕只有一条边也可分别需要 0、1、2 次查询。

- **标注能否复用，取决于观察方式。** 在[八个选择位的共享出口试验](./06-shared-feedback.md#numbers)里，所有世界的误放上限为 5%，最佳改善达到 $1/64$ 时的遗漏上限也是 5%。看得见全部出口身份时，4,726 次标注足够。隐藏身份后，任何合格程序的整数硬预算至少为 20,941。若能主动指定并重访出口，最优费用又会改变。

- **可选答案能改变最低通信费。** 公用加单独线路，要求各人交付若干个正确原位，并限制共同交付的位置。两人时固定选位总能达到最优。一个[三人例子](./07-choosing-answers.md#finite)中，固定选位最低收费 106,000，允许根据消息选位只需至多 105,666。这里计加权位数，未计建表费。

- **回退时机能改变核证费的阶。** [同一份两次改动的任务](./08-discovery-and-certification.md#family)有 $r$ 个专用分支，各需读一行，共同部分长 $r^2$。固定精度与置信水平，找一份合格改善、同时估准所有增益、同时估准所有绝对价值，最低费用分别为 $\Theta(r)$、 $\Theta(r\ln r)$、 $\Theta(r^2)$。若须取得门槛的四分之三且任意交还都无损，把交还决定从看到分支前移到看到分支后，最低费用从 $\Theta(r)$ 变成 $\Theta(r\ln r)$。

- **哪些消息一起到达，不能随便平均。** [四份消息的例子](./09-labelled-recovery.md#four)中，每份位率为 $(1-d)/2$，任意两份擦除比例至多为 $d$。只丢第一份时仍擦除 $d$，只丢其他任何一份都能完整恢复。仅要求各类受影响位置的比例非负，会得到 $d\le 1/4$。再计入第一份消息必须承载的信息，确切上限为 $1/5$，五位原文就能实现。

- **只改一个可用资源，最短路就可能改变。** [四盏灯的例子](./10-reconfiguration-and-repair.md#example)里，要把 5 换成 31，同时保持一盏灯熄灭、三盏灯点亮。使用列明的 20 个素数，至少需要 10 步。加一个可以暂时开启的 61 只要 4 步。若 61 在起终点都开着，只需 2 步。

- **所有统一报价相同，硬性要求仍能把方案分开。** [两套保护系统](./11-observation-and-prices.md#prices)无论怎样调整统一单价与漏保罚款的比例，最低总报价都相同。但在 500 个位置中至少保护 486 个，一套最少要走 14 步，另一套只需 10 步。若能给不同资源分别定价，[定理 3](./11-observation-and-prices.md#quotes)给出恢复整个可行集合族的精确最坏询价次数。

- **价格单独固定还不够。** 四个编号，只要求空组失败、全组合格和单调性。单价限于 1、5、9，精确返回最低费用，恢复整张表的最坏问数是[预排 8 次、改价 6 次](./12-priced-queries.md#three)。同样三档价，若价格全部预排，每问只回一位，[分界点也预排时恰需 14 问，能根据前答选分界点时至多 10 问](./12-priced-queries.md#onebit)。

- **单份保证可以不连续。** 对 $`t\ge3`$ 的四个等长二元分块，指定任意两份、三份及四份的读出比例为 $`1/2,3/4,1`$。每份至多 $`2^t`$ 个标签时，每份的每个标签都恰好确定 $`t`$ 位。各多给至多 12 个标签，就能[逐输入保持同一高层表](./13-recovery-beyond-equality.md#exception)而单份均读不出一位。

- **校验可以复用，也可以换版本。** 有限域线性主存、单一读者、固定直接改写顺序、始终须读出全部原文时，[最小缓冲容量](./14-rewriting-with-readers.md#one)恰为主存峰值秩亏。在另一套[五环读者目录](./14-rewriting-with-readers.md#binary)中，临时校验不换版本要 14 写，改一次只需 13 写。

- **高价放在哪里可能比标价表更重要。** 在[完整影响集的观察实验](./15-shared-samples.md#permutation)中，固定候选、精查价格多重集和两种错误额度，只把高价从分散的位置挪到一组密集相关的候选，两种最优费用之比就能随底层编号数呈指数增长。同层批次的另一接口只需用单价排序计算量级。

- **容差可以改变费用的阶。** 在[带误差的最低标量报价](./16-approximate-quotes.md#power)中，允许逐项改价，回答误差可随问题与历史变化。强世界至少有一项达到余量 $`g`$，要求找出一份非负项，错误额度固定。固定 $`h=\lfloor g/(2e)\rfloor\ge1`$，完整参数盒上最少硬问数和最坏期望问数都为 $`\Theta_h(N^{1/h})`$。 $`e`$ 是每次的绝对误差上限。

[第二篇补论](./02a-erasure-and-rate.md#scope) 把“任意 $k$ 份完整恢复”放宽为允许少量或大量擦除。它区分单份最优、各层同时最优及渐近码率，给出[少于门槛的界](./02a-erasure-and-rate.md#below)、[有限块高层折线](./02a-erasure-and-rate.md#above)与[一个 12 位反例](./02a-erasure-and-rate.md#test)。[第二篇续论](./02b-joint-observations.md)接着给出[联合观察的有限误差界](./02b-joint-observations.md#change)、[单份用满时的最低费用](./02b-joint-observations.md#cost)和[高层渐近区域](./02b-joint-observations.md#curve)。用[五份各九位](./02b-joint-observations.md#example)的构造可以手算所有层，还能检查几个单独可行的数字能否共用一套编码。这里的数学主张按文中模型理解，不作优先权声明。

[第一篇 v0.2 勘误](./01-memory-and-recall.md#sec4) 修正了对相关线索的判断。单条线索分布不变，改变它们的联合分布，可以使最佳平均回查费上升或下降。原有的记忆下界和三门数表不变。

## 理论怎样连接

我们先固定合法输入、信息到达顺序、交付质量、允许操作和计费单位。对每份合格程序同时记录资源用量，再看哪些用量组合无法继续改进。同一个目标，若输入已在手边或必须从远处取得，代价可以不同。仅凭输入输出值，推不出所有实现的时间与能耗。

| 数学对象 | 能回答的一个问题 | 需要警惕的断点 |
|---|---|---|
| 张量、物理位置与允许的局部变换 | 哪些共同信息必须通过空间传送？ | 从合格决策到特定张量的归约需要证明 |
| 接受关系与冲突集合 | 不同世界能否共用同一个答案？ | 两两相容未必有全体共同解 |
| 流式状态与更新规则 | 足够小的答案能否在有限记忆中连续生成？ | 最终容量不决定中途峰值 |
| 多份摘要与交付组合 | 满足各个局部目标是否还要保留额外结构？ | 各组最优方案未必来自同一套编码 |
| 真实操作与核证 | 一份数学构造在具体接口上要支付哪些费用？ | 记忆位、传输位、回查次数、建表与验证应分项计价 |

第 9 至 11 篇可以连起来读。[第九篇](./09-labelled-recovery.md#criterion)从恢复要求反推，翻转原文一位时可能改变哪些消息。[第十篇](./10-reconfiguration-and-repair.md#gate)把一次转换中无法绕过的中间状态化成集合覆盖问题。[第十一篇](./11-observation-and-prices.md#bridge)把受影响的消息编号用作保护关系，分别计算识别、定价和执行的代价。这个构造需要明确的开关规则，不能直接当作重写原始编码的通信费用。

第 12 至 16 篇把这条思路分成三个可独立检验的问题。

1. **必须知道多少？** [第十三篇](./13-recovery-beyond-equality.md#pair)从多份消息合读的表现反推单份信息，检验码率只多一点时哪些结论会失效。
2. **能买到什么证据？** [第十二篇](./12-priced-queries.md#chains)要求辨认所有合格组。[第十五篇](./15-shared-samples.md#batch)和[第十六篇](./16-approximate-quotes.md#range)只需交付一组，前者能观察同一份随机样本，后者只能调整价格，得到带误差的最低费用。
3. **能否按这个代价执行？** [第十四篇](./14-rewriting-with-readers.md#realization)给出标签变化与逐槽写入的双向构造。观察费、生成报价的计算费和实际写入费须分别核算。

研究起点包括 [Arithmetic Tensor Geometry](https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/preprints/Arithmetic-tensor-geometry-December-11-2026/build/main.tex#L234) 和 [soyo174 的博弈决策系列](https://github.com/soyo174/tensor-geometry-game-search/tree/87e9afacd85de7fd0d14d099dfdf4d1445f60fba)。前者涉及几何位置、张量与算术近似，后者研究从博弈规则到合格策略的结构。各研究稿分别给出自己的假设、证明和来源。它们的编码结论有独立的组合与信息论证明，不以张量谱直接代替程序代价。

## 下一步

1. **相关约束下的差值。** 两个方案共用的后继受参数、守恒关系或承诺约束时，最小证书怎样变化？能否连发现、算术和核证都省下来？
2. **从恢复原文到完成任务。** 已有单源、全部输入已到齐时的转换定理。若输入分散、交付有期限，怎样在保留全部承诺的前提下，减少预计算和状态更新的开销？
3. **找到、验证和改进。** 只能从起点取样时，定位可复用的观测也要付费。若还要求保留指定比例的改善、保住未来每种允许的承诺，何时值得重访，何时可以安全删除一份方案？
4. **从共同实现到真实操作。** 在[四消息的指定表](./13-recovery-beyond-equality.md#four)中， $`d=0.213`$ 处的必要位率上界仍比所需位率高 $`1/2000`$，这张表能否在渐近无额外码率时实现？一般精查价格与完整影响集并存时，如何在每次购买后更新最有用的证据？当可承受的误差随候选规模变化，能否把第十六篇的上下界统一起来？

每一篇都区分数学证明、有限枚举与开放问题。数值核对只能证明所列算例。这里不把信息界换算成未经实测的游戏胜率、模型性能或硬件提速。
