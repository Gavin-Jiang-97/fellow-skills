# 错题集

这里收集了真实写作中犯过的错误，按主题分为五组，共 37 条。每条末尾的日期是当初记录的时间。

**怎么用**：先读错误写法，自己说出问题，再点开答案。每次读一组就够了，读完回头检查自己的稿件。与写作规范直接对应的错误，已收入[规范拓展版](guidelines_with_examples.md)，这里不再重复。

## 一、语法

语法错误最容易改，也最影响第一印象。

### 主谓不一致

❌ Next-generation wireless communications evolves toward...

<details>
<summary>看修改</summary>

✅ Next-generation wireless communication is evolving toward...

💡 主语是单数不可数名词时，谓语用单数。先找到真正的主语，再看动词。

*记录于 2026-05-15*

</details>

### 分词短语误用 and

❌ These signals are transmitted at periods of 5–160 ms and matching the millisecond-to-second variation timescale.

<details>
<summary>看修改</summary>

✅ These signals are transmitted at periods of 5–160 ms, matching the millisecond-to-second variation timescale.

💡 补充说明用“逗号 + 现在分词”。and 两边的结构要对等。

*记录于 2026-05-15*

</details>

### but 两边不对等

❌ Such interference exhibits moderate power but broadly spread in the angular domain.

<details>
<summary>看修改</summary>

✅ Such interference exhibits moderate power and is broadly spread across the angular domain.

💡 连词两边都要有完整的谓语。这里两个特点也没有转折关系，用 and 更准确。

*记录于 2026-05-15*

</details>

### require 后接过去分词

❌ what RF biases require compensated

<details>
<summary>看修改</summary>

✅ what RF biases require compensation

💡 require 后接名词或动名词，也可以写 need to be compensated。

*记录于 2026-05-15*

</details>

### 冠词遗漏或混乱

❌ dynamic channel component becomes poorly identifiable

<details>
<summary>看修改</summary>

✅ the dynamic channel component becomes poorly identifiable

💡 对每个可数名词短语问三件事：是否首次出现、是否唯一、是泛指还是特指。改写句子后要重新检查。

*记录于 2026-04-27、2026-05-15*

</details>

### 单词之间缺空格、标点残留

❌ conditionaldiffusion；channelparameters；and , so

<details>
<summary>看修改</summary>

✅ conditional diffusion；channel parameters；and so

💡 多见于 LaTeX 反复修改之后。每轮改完都通读一遍 PDF。

*记录于 2026-03-26*

</details>

## 二、用词

选词的标准是准确，其次是简单。

### 夸张的形容词与副词

❌ paramount / crucial / revolutionary / vital

<details>
<summary>看修改</summary>

✅ 用数据、约束和方法说明重要性

💡 重要性应由读者自己得出。形容词越重，读者越想找证据。

*记录于 2026-03-10*

</details>

### 领域外的比喻与行话

❌ 用 orthogonal 表示“互不相关”，用 leverage 表示“使用”，用 ecosystem 表示“系统”

<details>
<summary>看修改</summary>

✅ independent；use 或 apply；system 或 environment

💡 借来的词会带来多余的联想。orthogonal 在无线通信中有严格含义，只在真正正交时使用。

*记录于 2026-03-10*

</details>

### 高频 AI 味词

❌ delve / tapestry / testament / multifaceted / fosters / in summary

<details>
<summary>看修改</summary>

✅ examine 或 analyze；combination；shows；complex；promotes；直接给出结论

💡 这些词看起来有文采，却不增加信息。

*记录于 2026-03-10*

</details>

### 名词化堆砌

❌ perform an evaluation of...

<details>
<summary>看修改</summary>

✅ evaluate...

💡 动作藏进名词后，句子变长，力度变弱。把动词还给句子。

*记录于 2026-03-10*

</details>

### consume 用词不当

❌ the physical layer consumes pilots; the map consumes priors

<details>
<summary>看修改</summary>

✅ the physical layer uses pilots; the map relies on priors

💡 consume 含有“消耗掉”的意思，而先验和地图用过之后仍然存在。

*记录于 2026-03-23*

</details>

### 用短横线堆叠并列修饰语

❌ delay–angle support；birth–death status；time–frequency observations

<details>
<summary>看修改</summary>

✅ delay and angle support；birth/death status；time-frequency observations

💡 并列关系用 and 或斜线写明，较长的短横线留给数值范围，如 pp. 10–27。这是本仓库的偏好，以目标期刊的要求为准。

*记录于 2026-03-26*

</details>

### 反复使用同一个比喻

❌ 在多个小节里反复出现 symbiotic loop、bridge、bridging

<details>
<summary>看修改</summary>

✅ 直接写出两者的关系，如 mutual dependence

💡 比喻第一次出现有画面感，反复出现就成了套话。直接说明谁为谁提供了什么，更清楚。

*记录于 2026-03-26*

</details>

### 近义表达重叠

❌ moving objects or dynamic-environment conditions

<details>
<summary>看修改</summary>

✅ moving objects

💡 一个词已经说清，就不必再叠一个。读者会以为 or 后面是另一件事。

*记录于 2026-04-27*

</details>

### 介词没有表达真实关系

❌ Relative to the quasi-static map；Relative to the physical layer

<details>
<summary>看修改</summary>

✅ Based on the quasi-static map；To assist the physical layer

💡 先想清楚两者是依据、辅助、条件还是比较关系，再选介词。

*记录于 2026-04-27*

</details>

### 词组看不出机制

❌ stochastic refinement

<details>
<summary>看修改</summary>

✅ model refinement，并说明用实测数据校准统计模型的参数

💡 读者只看词面就应大致明白它做什么。做不到，就换更直白的中心词，再补一句解释。

*记录于 2026-04-27*

</details>

### 标签过于抽象

❌ This intermediate role gives rise to two paradigms.

<details>
<summary>看修改</summary>

✅ This intermediate role leads to two interaction patterns between dynamic CKM construction and physical-layer processing.

💡 paradigms 放在哪里都行，interaction patterns 才说出了这里的技术关系。

*记录于 2026-04-27*

</details>

### 动词搭配不合对象

❌ CSI acquisition cannot keep pace with the dimensionality increase and dynamics of next-generation channels

<details>
<summary>看修改</summary>

✅ CSI acquisition scales poorly with the growing dimensionality and rapid variation of next-generation channels

💡 keep pace with 适合比较两个都在前进的对象。信道维度与获取过程不是这种关系。

*记录于 2026-04-09*

</details>

### 用 deviate 描述两个对象不一致

❌ the map prior may deviate from the instantaneous channel

<details>
<summary>看修改</summary>

✅ the map prior may not match the instantaneous channel

💡 deviate 的画面是一个对象偏离自己的轨迹。这里是两个对象对不上，应写 not match，或用名词 mismatch。

*记录于 2026-05-20*

</details>

### 缩写首次出现没有全称

❌ 直接写 CKM / RT-GSHCM / STO

<details>
<summary>看修改</summary>

✅ 先写 channel knowledge map (CKM)，之后再用 CKM

💡 作者熟悉的缩写，读者可能第一次见。

*记录于 2026-04-27*

</details>

## 三、句段衔接

好的衔接让读者感觉不到衔接。

### 段首使用机械过渡词

❌ Furthermore / Moreover / Additionally / In conclusion

<details>
<summary>看修改</summary>

✅ 接住上一段的关键词或结论，自然展开

💡 过渡词只能提示关系，不能制造关系。去掉它之后若读不通，问题出在逻辑上。

*记录于 2026-03-10*

</details>

### 破折号和冒号过多

❌ 用破折号连续插入补充说明，或用冒号生硬地引出解释

<details>
<summary>看修改</summary>

✅ 改用从句、并列句，或拆成两句

💡 频繁的停顿会打断阅读，也是常见的 AI 腔。

*记录于 2026-03-23*

</details>

### it / they 指代不清

❌ 前文出现多个技术名词后，继续使用 it 或 they

<details>
<summary>看修改</summary>

✅ 重复具体对象，如 the quasi-static map、the base station

💡 在学术写作里，重复一个名词好过让读者猜。

*记录于 2026-04-09*

</details>

### 句首抛出没有铺垫的新概念

❌ Weak, spatially diffuse co-link interference is suppressed by subspace projection.

<details>
<summary>看修改</summary>

✅ This hierarchy follows the different spatial structures of the two interference types. Because co-link interference is generated by neighboring uplink users and arrives through rich-scattering paths, it is usually weaker and more spatially diffuse. Such interference is therefore better suppressed by subspace projection.

💡 先接住上文的 hierarchy，再说明干扰的来源和特点，最后给出处理方法。读者每一步都有落脚点。

*记录于 2026-04-28*

</details>

### 一句话引入过多新概念

❌ 在一句话里同时引入干扰类型、空间特征和处理方法

<details>
<summary>看修改</summary>

✅ 先交代来源与特征，再用下一句引出处理方法

💡 一句话只完成一次交接。

*记录于 2026-04-28*

</details>

### 相邻句子意思重复

❌ Deep-learning-based approaches offer another avenue. Deep-learning-based approaches also provide a promising alternative.

<details>
<summary>看修改</summary>

✅ Data-driven approaches offer another avenue.

💡 AI 多轮改写后尤其常见。写完后专门查一遍相邻的句子。

*记录于 2026-03-26*

</details>

### 动机例子之后缺少目的句

❌ 刚给出数值例子，下一段就直接切入相邻概念

<details>
<summary>看修改</summary>

✅ 先用一句话说明例子证明了什么，再交代为什么接下来要区分概念

💡 例子不会自己说话。作者要替读者点明结论，再带他往下走。

*记录于 2026-05-10*

</details>

## 四、主张分寸

说得过头和说得过弱，都是没有对准证据。

### 绝对化断言

❌ This proves that...

<details>
<summary>看修改</summary>

✅ These results show that...，并写明适用条件

💡 仿真能支持结论，通常不能证明普遍成立。有严格推导时，才用 prove。

*记录于 2026-03-10*

</details>

### 没有依据的程度副词

❌ substantially reduces overhead；significantly outperforms

<details>
<summary>看修改</summary>

✅ 有数据时写出降低或提升了多少，以及在什么条件下；没有数据时删去程度副词

💡 不要一律改成 can 或 may。证据充分就直接陈述，证据不足就缩小范围。

*记录于 2026-03-26*

</details>

### 修饰语削弱了对比

❌ provides additional value beyond the quasi-static CKM alone

<details>
<summary>看修改</summary>

✅ provides value beyond the quasi-static CKM alone

💡 beyond 已经表达了“超出”，additional 反而让核心区别听起来像锦上添花。

*记录于 2026-04-27*

</details>

## 五、结构与标题

标题是读者的地图，地图要按同一把尺子画。

### 综述标题层级过细

❌ 直接用实现细节给综述小节命名

<details>
<summary>看修改</summary>

✅ 先按信息条件、建模方式或问题设定分类，再在正文中介绍具体算法

💡 读者先要知道分了几类、按什么分，才能记住每类里有什么。

*记录于 2026-04-09*

</details>

### 章节开头与第一小节重复

❌ 两处解释同一个动机

<details>
<summary>看修改</summary>

✅ 合并成一到两段连续叙述，再进入具体问题

💡 同样的话说两遍，读者会以为自己漏看了区别。

*记录于 2026-04-09*

</details>

### 同级标题的比较轴不统一

❌ Scatterer-Position-Conditioned Generation / Measurement-Guided Hybrid Modeling / RF/Pose-Aware Bayesian Inference

<details>
<summary>看修改</summary>

✅ Known Dynamic-Scatterer Positions for Generative Map Construction / Measurement-Guided Hybrid Modeling of Quasi-Static and Dynamic Clusters / Limited-Pilot-Driven Multi-Factor Dynamic Channel Estimation

💡 改后的标题都说明了依据什么信息、处理什么对象，读者可以直接比较。

*记录于 2026-05-04*

</details>

### 标题与正文的分类标准不同

❌ 标题强调一组比较轴，正文开头却换成另一组

<details>
<summary>看修改</summary>

✅ 正文前两句立即解释标题对应的前提、对象或估计目标

💡 标题是承诺，正文开头要先兑现。

*记录于 2026-05-04*

</details>

### 对比项命名不对仗

❌ 用 grid-based 与另一条命名轴上的说法对比

<details>
<summary>看修改</summary>

✅ grid-based / grid-less

💡 名称成对，对比关系一眼可见。

*记录于 2026-04-27*

</details>

### 正文重复图注中的配置

❌ 图注已给出阵列规模、频率和散射体数量，正文又写一遍

<details>
<summary>看修改</summary>

✅ 正文只解释比较对象、主要趋势和工程含义

💡 magazine 和综述可以把配置写进图注；其他论文在仿真章节开头统一介绍。无论放在哪里，只写一次。

*记录于 2026-05-10*

</details>

### magazine 写成项目申请书

❌ 在 magazine 正文中展开 Bayesian hierarchical models、deep unfolding layers 等算法细节

<details>
<summary>看修改</summary>

✅ 点到算法类别即可，把篇幅留给问题结构、相互关系和开放问题

💡 magazine 的读者想看清方向，算法细节留给 journal 论文。

*记录于 2026-03-26*

</details>
