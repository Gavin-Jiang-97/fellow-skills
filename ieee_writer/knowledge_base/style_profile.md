# Style Profile

个人写作风格与防 AI 腔手册。

## 总体方针

把每篇论文既当作学术成果，也当作一件艺术品、一份承载爱的作品。它应有技术深度，让目标读者读得懂、有共鸣，能启发后续工作，并广泛传播、影响深远。

## 个人写作风格

**整体语气**

- 专业、具体、有技术含量，逻辑通畅，目标读者容易理解；magazine 稿件还应有前瞻性。
- 非技术概念用简明英文（simple first），技术概念用标准术语。
- 将中文材料重写为自然的学术英语：把堆叠的表述改写为明确的对比、因果或推论关系，补全主语，把空泛的总结写具体。

**句子与段落**

- 使用简洁的分句结构，减少修饰语堆叠。
- 段落首句能独立成立，让审稿人快速抓住该段主旨。
- 附近有多个技术名词时，用明确名词替换 it / they。This / These 只用于段内紧承前句，或 This section、This article 等标准引导，不跨小节回指，也不省略其后的名词；搭配含义宽泛的抽象名词时，补足限定对象（如 This stability of ...）。
- 检查每个可数名词短语该用 a/an、the 还是零冠词。

**用词与命名**

- 用能说明机制的直白中心词，再解释它如何校准、推断或更新。例如，不写含义不明的 stochastic refinement，而是写明如何用实测数据校准模型参数。
- 交互关系、方法和对比项的名称要直接反映技术关系。例如，只有两种交互关系时用 interaction patterns，不笼统称为 paradigms。
- 动词的核心意象要与主宾结构匹配。例如，两个对象不一致用 mismatch，不用表示单一对象偏离自身轨迹的 deviate；给定边界条件下的确定性关系用 determined by。

**综述组织**

- 几个代表性方法的 scope 明显不对等时，合并铺垫性工作，以覆盖范围更广的方法为主体展开。
- 同级子节采用统一的高层比较轴，再展开实现细节；标题确定比较轴后，正文开头两句立即点明这一比较轴。

## 防 AI 腔

避免以下写法：

- 用破折号或冒号频繁引出解释和补充；改用从句、并列句，或拆成两句自然衔接。
- 口语化表达，例如 leaves performance on the table。
- 夸张的形容词与副词，例如 paramount / revolutionary / groundbreaking / vital。
- 过度宣称，例如 completely eliminates / This guarantees。
- 领域外隐喻和商业化表达，例如 ecosystem / game-changer / next-generation solution。
- 高频 AI 味词，例如 coupling / closed-loop。
- 需要突出核心区别时，使用削弱对比的修饰语，例如 additional value。
- 没有量化依据的最高级，例如 most valuable / most basic / best；改用 typical、well-known、emerging 等中性表述。
- 防御性写作，例如在宏观引言中提前塞入窄场景的免责限定，或在结论处用自我削弱的兜底句冲淡立意。
- 生造或堆砌抽象复合词；优先使用直白的学术表述。
