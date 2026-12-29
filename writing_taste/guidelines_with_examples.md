# 写作规范拓展版：道理与示例

这份材料写给人读。`ieee_writer` 里的规范告诉 AI 怎么写，这里讲清楚为什么这样写，并配上示例。1.1 至 4.1 的编号与[通用写作规范](../ieee_writer/knowledge_base/writing_guidelines.md)一致，方便对照。

**怎么用**：先读原句，自己说出哪里不好、想怎么改，再点开分析。答案不唯一，重要的是你能说出理由。标有“示意”的句子只用来说明写法，不代表真实结果。

## 第一类：通用表达

### 1.1 准确对应对象与机制

读者靠“谁通过什么影响了谁”来理解技术。中间少一环，读者就只能猜。

**案例一**

> Model-free methods exploit spatial correlations in channel measurements to infer location-to-channel mappings.

想一想：读完这句话，你知道已知什么、要推断什么吗？

<details>
<summary>看分析</summary>

**问题**：mapping 太抽象，看不出方法用了哪里的数据，又推断了哪里的信道。

**改后**：Model-free methods exploit channel data at measured locations and spatial correlations to infer channel characteristics at unmeasured locations.

**好在哪里**：输入（已测位置的信道数据）、依据（空间相关性）和输出（未测位置的信道特征）都写明了。

</details>

**案例二**

> 宽带信号提供精细指纹。

想一想：“宽带”和“精细”之间少了什么？

<details>
<summary>看分析</summary>

**问题**：从带宽直接跳到指纹，缺了中间机制。

**改后**：更大带宽提高时延分辨率，有助于提取更精细的信道指纹。

**好在哪里**：补上“时延分辨率”后，因果链完整了。“有助于”也说明这是间接收益。

</details>

### 1.2 主张与证据相称

审稿人会拿每一句主张去对照证据。说得过头，会失去信任；说得过弱，又会埋没工作的价值。

**案例一**：性能增益主要出现在低信噪比条件下，文中写道：

> 所提方法显著优于现有方法。

<details>
<summary>看分析</summary>

**问题**：把局部条件下的优势写成了全面优越。

**改后**：所提方法在低信噪比下优势明显。

**好在哪里**：加上条件后，主张反而更可信，也告诉读者这个方法该用在哪里。

</details>

**案例二**：某类经典方法没有纳入对比，文中写道：

> 该方法所属范式全面优于其他方法类别。

<details>
<summary>看分析</summary>

**问题**：没有比较过，就没有依据下这个结论。

**改后**：在所评估的系统设定与对比基线下，所提方法在精度与复杂度之间取得了更好的权衡。

**好在哪里**：优势限定在比较过的范围内，同时说清了优势是什么。

</details>

**案例三**（示意）

> A larger bandwidth may improve the delay resolution.

想一想：这里的 may 是严谨，还是多余？

<details>
<summary>看分析</summary>

**问题**：带宽越大，时延分辨率越高，这是确定的物理关系。加上 may，读者反而会疑惑作者在担心什么。

**改后**：A larger bandwidth improves the delay resolution.

**好在哪里**：克制不等于处处弱化。确定的事直接说，不确定的事才用 may。

</details>

### 1.3 句子与段落环环相扣

读者理解新信息时，需要先找到一个已知的落脚点。所以句首放旧信息，句尾放新信息，读起来最省力。

**案例**：下面四句是写得好的例子。

> Sixth-generation (6G) wireless networks are envisioned to support ultra-high data rates by using millimeter-wave (mmWave) communications. However, mmWave signals suffer from severe path loss and blockage, which has motivated the emergence of reconfigurable intelligent surfaces (RISs). By passively reflecting incident signals, an RIS can reconfigure the propagation environment, yet its performance gain relies heavily on accurate channel state information (CSI). Acquiring such CSI is challenging due to the lack of active radio-frequency chains, resulting in prohibitive pilot overhead.

想一想：每一句的开头，接住了上一句的哪个词？

<details>
<summary>看分析</summary>

**接力过程**：6G → mmWave → RIS → CSI → pilot overhead。

**好在哪里**：每句句尾抛出的新概念，都在下一句句首被接住。四句话从宏大背景一路收窄到具体问题，读者始终知道自己在哪里。

**再进一步**：这是链式推进。列举贡献或对比同类方法时，更适合用平行推进，让几句话共用同一个主题。

</details>

### 1.4 控制单句信息量

人一次能处理的信息有限。一句话里同时出现几个对象和几个原因，读者就要停下来自己配对。

**案例**

> Conventional time-of-arrival (ToA), angle-of-arrival (AoA), or multi-base-station methods are constrained by synchronization requirements, line-of-sight (LoS) availability, or hardware overhead.

想一想：哪种方法受哪项限制？

<details>
<summary>看分析</summary>

**问题**：语法没有错，但三类方法对着三项限制，读者分不清谁对应谁，也不能只凭排列顺序一一配对。

**怎么改**：按实际关系分别说明，或只保留与研究动机最相关的一项。例如，动机只与同步有关时，可以写：ToA-based positioning typically requires tight synchronization between the transmitter and the receiver.

**好在哪里**：一句话只讲一件事，读者不用猜。

</details>

### 1.5 统一术语与缩写

中小学作文鼓励换词，学术论文正好相反。读者看到新词，会以为出现了新概念。

**案例**：同一篇论文里，下面每组词都指同一个对象。

> channel measurements / channel observations
>
> power angle profile / spatial spectrum / angular spectrum
>
> channel knowledge / channel descriptors

<details>
<summary>看分析</summary>

**问题**：读者需要反复确认它们是不是一回事。

**怎么改**：每组选最准确的一个，全文统一，例如 channel measurements、power angle profile 和 channel knowledge。摘要、图题和表头也不例外。

**好在哪里**：读者的注意力留给了技术内容。

</details>

### 1.6 删除冗余表达

判断方法很简单：删掉它，意思变了吗？没变，就删。

**案例一**

> 根据式（8）的观测模型，在上述给定条件下，可以得到……

<details>
<summary>看分析</summary>

**问题**：“根据式（8）的观测模型”已经说明了依据，“在上述给定条件下”是重复。

**改后**：根据式（8）的观测模型，可以得到……

</details>

**案例二**

> 现有研究通过仿真或实验进行了评估。

<details>
<summary>看分析</summary>

**问题**：几乎所有论文都通过仿真或实验评估，这句话放在哪里都成立，等于什么都没说。

**怎么改**：直接删去，或写出有区分度的信息，例如用了什么数据、在什么条件下评估。

</details>

### 1.7 明确中心词与修饰关系

技术名称是读者对方法的第一印象。中心词错了，读者会把配角当成主角。

**案例一**：方法的主体是 decoupled diffusion model (DDM)，reverse mean propagation (RMP) 是其中的一个机制，文中写道：

> conditional DDM based RMP

<details>
<summary>看分析</summary>

**问题**：这个写法的中心词是 RMP，DDM 成了它的基础，主次颠倒。

**改后**：conditional DDM with RMP

**好在哪里**：中心词是 DDM，with 引出它的组成部分，与实际架构一致。

</details>

**案例二**

> 表头：Two-Stage Bayesian
>
> 正文：physical-layer design

<details>
<summary>看分析</summary>

**问题**：前者以形容词收尾，读者不知道 Bayesian 什么；后者太宽，不清楚设计的对象。

**改后**：Two-Stage Bayesian Inference；physical-layer algorithm design

**好在哪里**：名称补全后，脱离上下文也看得懂。

</details>

### 1.8 不预设读者了解文内概念

作者天天和自己的模型打交道，容易忘记读者是第一次见到它。

**案例**：摘要中写道：

> Existing methods do not address channel knowledge prediction for unmeasured grids.

<details>
<summary>看分析</summary>

**问题**：grid 是正文为了建模才引入的概念，读摘要的人还不知道空间被划成了网格。

**改后**：Existing methods do not address channel knowledge prediction at unmeasured locations.

**好在哪里**：location 是读者本来就懂的概念。

</details>

### 1.9 坦诚交代假设与局限

主动说出局限，审稿人会觉得作者想得周全；等审稿人来指出，就成了漏洞。

**案例**（示意）：结论中写道：

> 未来工作将考虑更复杂的场景。

想一想：这句话能放进多少篇论文里？

<details>
<summary>看分析</summary>

**问题**：没说现在的边界在哪里，也没说复杂在哪里。

**改后**：本文的验证基于准静态信道。在高动态环境中，信道变化会削弱先验信息的作用，如何及时更新先验是后续的研究方向。

**好在哪里**：先交代当前前提，再说明前提放宽后会出现什么困难，未来工作自然就有了内容。

</details>

## 第二类：贡献与结果

### 2.1 把贡献与结果说清楚

很多读者只看摘要和贡献段。每项贡献都应让人一眼找到。

**案例**（示意）

> A framework is proposed to construct the CKM, and a denoising module is developed to suppress measurement noise, while simulation results show that the framework outperforms the baselines and that removing the module increases the error.

<details>
<summary>看分析</summary>

**问题**：框架、模块、与基线的比较和消融实验挤在一句里，被动语态也让“谁做了什么”变得模糊。

**改后**：We propose a framework to construct the CKM. Within this framework, we develop a denoising module to suppress measurement noise. Simulations show that the framework achieves a lower estimation error than the evaluated baselines. The ablation study further shows that removing the denoising module increases the error.

**好在哪里**：每项贡献各有位置，we 点明了作者的工作，与基线的比较和方案内部的比较也分开了。

</details>

## 第三类：系统模型与方法

### 3.1 系统模型准确、无冗余

系统模型的任务是让读者看懂后面的方法。用不上的内容，写得再对也是负担。

**案例**：论文沿用已有的 MIMO-OFDM 模型，创新点在信道估计算法。系统模型要不要从 OFDM 原理讲起？

<details>
<summary>看分析</summary>

不需要。交代观测方程、信道假设和估计目标即可。目标读者熟悉 OFDM，重讲一遍只会推迟他们看到创新点。如果新的建模思路本身就是贡献，则应当展开。

</details>

### 3.2 精简符号体系

每个新符号都要占用读者的记忆。引入之前先问一句：后面真的会用到吗？

**案例一**：算法始终逐路径使用导向矢量 $\mathbf{a}_l$，从未做整体矩阵运算。要不要定义 $\mathbf{A}=[\mathbf{a}_1,\ldots,\mathbf{a}_L]$ ？

<details>
<summary>看分析</summary>

不需要。这个矩阵后文用不到，读者却会记着它，等它出现。

</details>

**案例二**：观测写为 $\mathbf{y}_{k,m,n,t}$，每个时隙的处理方式完全相同。下标 $t$ 能省吗？

<details>
<summary>看分析</summary>

可以。此时 $t$ 只说明公式适用于每个时隙，不参与运算。首次省略时写明：为简洁起见，以下省略时隙下标 $t$，所有变量均指时隙 $t$ 内的量。之后统一写 $\mathbf{y}_{k,m,n}$。

如果涉及时变信道、跨时隙递推或不同时隙的比较，就必须保留 $t$。

</details>

### 3.3 符号直观易记

好的符号不用翻回去查。读者看到字母，就能想起它代表什么。

**案例**：请为用户数、收发天线数、上下行信道矩阵及其元素选择符号。

<details>
<summary>看一种选法</summary>

- 用户数记为 $K$，用户索引记为 $k$。
- 发射和接收天线数记为 $M_{\mathrm{t}}$ 和 $M_{\mathrm{r}}$。
- 上行信道矩阵记为 $\mathbf{H}^{(\mathrm{UL})}$，其元素记为 $h_{i,j}^{(\mathrm{UL})}$；下行把 $\mathrm{UL}$ 换成 $\mathrm{DL}$。
- 位置记为 $\mathbf{p}$，对应 position。

**好在哪里**：大小写对应数量与索引，矩阵与元素共用字母，索引在下标、方向在上标，规律一看就懂。

</details>

### 3.4 就近定义符号

定义离使用太远，读者就得来回翻页。

**案例**：天线数 $M$ 和算法的迭代索引 $i$，分别应该在哪里定义？

<details>
<summary>看分析</summary>

天线数是系统共有的量，在介绍阵列模型时定义。迭代索引只属于算法，介绍迭代步骤时再定义。提前写进系统模型，读者看到算法时多半已经忘了。

</details>

### 3.5 规范数学字体

字体本身就在传递信息。规范的字体能让读者不看文字就分清标量、向量和矩阵，也能分清索引和缩写。

**案例**： $S_{src}$ 中的 src 表示 source， $\mathbf{p}_{i,Tx}$ 中的 $i$ 是索引、Tx 表示发射端。哪里需要改？

<details>
<summary>看分析</summary>

**改后**： $S_{\mathrm{src}}$ 和 $\mathbf{p}_{i,\mathrm{Tx}}$。

**道理**：词语和缩写用正体，变量和索引用斜体。写成斜体的 src，看起来像三个变量相乘。向量、矩阵和张量则可分别记为 $\mathbf{h}$、 $\mathbf{H}$ 和 $\mathcal{H}$。

</details>

### 3.6 方法章节层层展开

先让读者明白为什么这样设计，再讲具体怎么做。知道了目的，公式才有意义。

**案例**：一个方法先去噪，再估计信道。下面哪种写法更好？

> 写法一：先列去噪公式，再列估计公式，最后说明这样做能提高低信噪比下的性能。
>
> 写法二：先说明噪声会怎样影响估计，因此需要先去噪；再依次介绍两步的计算；最后用伪代码串起输入、更新步骤和停止条件。

<details>
<summary>看分析</summary>

写法二更好。写法一让读者带着“为什么要这样算”的疑问看完全部公式，到最后才得到答案。写法二先给出困难和思路，每个公式出现时，读者已经知道它要解决什么问题。

</details>

### 3.7 补全逻辑与推导

作者觉得显然的一步，往往就是读者卡住的地方。

**案例**：展开求和式后，交叉项不见了，文中只写道：

> 经简化可得……

<details>
<summary>看分析</summary>

**问题**：交叉项能消去，是因为用了某个假设。不说出来，读者无法判断推导是否成立。

**改后**：由于不同分量互不相关，交叉项的期望为零，因此……

**好在哪里**：常规计算可以省，决定结论成立的条件不能省。

</details>

## 第四类：仿真

### 4.1 按“图表内容—数值分析—解释或归纳”描述结果

读者看图时会依次问三个问题：这是什么图？结果怎么样？为什么会这样？按这个顺序写，正好逐一回答。

**案例**（示意）

> Fig. x shows the simulation results. The proposed algorithm performs much better than the benchmarks, which demonstrates its superiority.

想一想：读完之后，你知道好了多少、为什么好吗？

<details>
<summary>看分析</summary>

**问题**：没说图中画的是什么，没有数值，也没有解释。

**改后**（数值仅作示意）：

*图表内容*：Fig. x shows the estimation NMSE versus the number of iterations.

*数值分析*：Algorithm 1 converges within about 5 iterations to −22.1 dB. It outperforms the benchmarks without the quasi-static prior, without synchronization error estimation, and without dynamic parameter estimation by 5.3 dB, 3.8 dB, and 10.5 dB, respectively. Its NMSE is 0.8 dB higher than that of the benchmark with perfect prior and synchronization.

*解释*：This gap results from the representation error of the grid-level CKM and from the estimation of the group delay.

**好在哪里**：每个比较都有数字，与理想情况的差距也如实写出并解释了原因。

</details>

## Letter 专用

以下两条对应 [letter 专用写作规范](../ieee_writer/knowledge_base/venue_letter.md)。

### Letter 1 理顺引言结构

引言要让读者依次相信三件事：问题重要，别人还没解决，本文能推进一步。

**案例一**：文献综述之后的一段，先交代材料共享条件和方法假设，再给出本文目标，最后用 First、Second、Third 列出步骤。读者会有什么感觉？

<details>
<summary>看分析</summary>

**问题**：读者还不知道缺口在哪里，就被带进了方法细节。假设出现得太早，打点又打断了叙述。

**怎么改**：用 Despite these advances 这类有实际转折意义的过渡开头，先讲清尚未解决的问题。下一段再介绍问题设定和框架，按顺序说明各部分的作用。方法假设放到 System Model 或 Problem Formulation 中。

**一条清楚的思路**：现有方法仍需新场景的测量 → 跨场景部署因此依赖现场数据采集 → 尚未解决的是如何减少这种依赖 → 下一段介绍本文的方法。

</details>

**案例二**：贡献段的第一句应该写什么？

> 写法一：We first extract multipath features from the sparse measurements.（示意）
>
> 写法二：In this letter, we consider angle-delay CKM construction in MIMO-OFDM systems based on sparse channel measurements and environment information.

<details>
<summary>看分析</summary>

写法二更好。它先交代了系统、任务和已知条件，读者知道要解决什么问题，才能理解方法为什么这样设计。写法一直接进入第一步，读者会问：提取特征是为了什么？

</details>

### Letter 2 准确呈现研究背景

重要性来自具体需求，不来自形容词。

**案例**：介绍无线定位时写道：

> 无线定位是通信系统的原生能力。

<details>
<summary>看分析</summary>

**问题**：说法笼统，也没有回答“为什么现在要研究它”。4G 系统已经支持无线定位，仅说通信系统具备这项能力，体现不出新意。

**怎么改**：从通感一体化对环境感知的需求切入，说明新需求对定位提出了什么新要求。

**好在哪里**：分清了早已具备的能力和当前受到关注的需求。

</details>



### 用仿真支撑方法价值

设计仿真时，先问自己：论文最核心的主张是什么？哪张图能证明它？

横向比较回答“比别人好多少”，应选择相关基线，比较性能、复杂度或鲁棒性。纵向分析回答“为什么好、什么时候好”，可以比较模块、参数和运行条件。新方向缺少标准基线时，可以加强消融和敏感性分析，但可行的对比仍然要做。

<details>
<summary>看一个例子</summary>

方法包含一个去噪模块。除了与基线比较估计误差，还可以移除去噪模块，观察误差随信噪比的变化。如果差距主要出现在低信噪比区域，就能说明这个模块在哪里起作用。

</details>
