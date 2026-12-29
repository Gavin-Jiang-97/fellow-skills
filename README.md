# fellow-skills：写作、评审与鉴赏

一套面向 IEEE 无线通信论文的写作 skill，也是一份帮助我们提升鉴赏能力的学习材料。

> 💡 **什么是 Agent Skill？**
> 可以把它理解为给 AI 的一本“岗位手册”。它是一个文件夹，核心是 `SKILL.md`，写明什么时候用、该怎么做；需要的参考资料放在旁边，用到时再读。装好之后，AI 遇到相关任务就会翻开这本手册，不用你每次从头交代要求。

## 🎯 1 我们的愿景

**第一，将 AI 塑造成无线通信方向的顶尖撰稿人。** 它懂技术、守规范，能把作者的思想写清楚、写漂亮。

**第二，辅助每一位作者成为顶尖的写作鉴赏师。** AI 改完一段话，我们能品味出它好在哪里、差在哪里。

## 🏗️ 2 顶层架构

仓库由三部分组成：

| 部分 | 角色 | 什么时候用 |
|---|---|---|
| [`ieee_writer`](ieee_writer/SKILL.md) | ✍️ 撰稿人 | 已有研究内容和基本思路，想起草、组织或修改文字 |
| [`ieee_reviewer`](ieee_reviewer/SKILL.md) | 🔍 评审人 | 改了很多轮，想换一双眼睛重新检查论文 |
| [`writing_taste`](writing_taste/) | 🎨 鉴赏集 | 刚开始写第一篇论文，或想查漏补缺 |

三者可以这样衔接：用 `ieee_writer` 起草和修改，用 `ieee_reviewer` 换个视角检查，再把过程中的领悟沉淀到 `writing_taste`，慢慢品味、吸收和内化。

## 🧭 3 设计哲学

写好一篇论文分三步：先想清楚，再按规范写，最后评审与沉淀。每一步都有对应的模块负责。

```mermaid
flowchart LR
    S1["<b>① 想清楚再动笔</b><br/>ieee_writer / SKILL.md<br/>选定期刊，优化作者思路"]
    S2["<b>② 按三层规范写作</b><br/>ieee_writer / knowledge_base<br/>通用 → 专用 → 个人"]
    S3["<b>③ 评审与沉淀</b><br/>ieee_reviewer 提供评审<br/>writing_taste 积累精华"]
    S1 --> S2 --> S3
    S3 -.->|带着新的体会写下一稿| S1
```

**① 想清楚再动笔。** 这一步由 `ieee_writer` 中的 `SKILL.md` 负责，主要做两件事。一是核定目标期刊，并据此选用对应的专用规范。二是评估与优化作者 prompt 的思路，发现疑点或材料不足，就提出来和作者讨论。考虑到 AI 已经能理解较为抽象的要求，`SKILL.md` 只说明目标、原则和边界，不规定具体的 workflow（即历史版本的读取-定位-草拟-核查四步法）。

**② 按三层规范写作。** 这一步由 `knowledge_base` 负责。规范从共性到个性分为三层，AI 依次读取，每层对应的文件可以独立更新：

- 🧱 **通用规范**（`writing_guidelines.md`）搭骨架，AI 必读。它讲的是各类 IEEE 论文共同的写作规范，例如主张与证据相称、句段环环相扣、符号精简统一、仿真分析有理有据。
- 📐 **专用规范**（`venue_*.md`）显专业，按目标期刊选读。它分为 letter、trans 和 magazine 三类，分别对应不同的篇幅、结构和读者。目前已有 letter 规范，其余两类会陆续补充。
- 🖋️ **个人风格**（`style_profile.md`）留个性，最后读取。它记录作者偏好的语气、句式和用词，也列出需要避开的 AI 腔。

此外，`memory.md` 保存目标论文的术语体系，保证用词前后一致。例如，同样是描述接收到的信号，observation、snapshot 和 measurement 的含义略有差别。你可以在 `memory.md` 中选定最适合目标论文的一个，并写明它的含义。

**③ 评审与沉淀。** 撰写论文的过程中，`ieee_reviewer` 可以从相对独立的视角提供评审意见。写作中领悟到的精华，则沉淀到 `writing_taste`。我们学习写作，既需要具体直观的例子，也需要知道为什么，所以这里为每条规范配上了解析和示例。

> 🔗 **规范与解析一一对应。** 通用写作规范有两个版本：`writing_guidelines.md` 是给 AI 读的精简版，`guidelines_with_examples.md` 是给人读的解析版。两者编号一致，例如看到规范 1.3 不太明白，直接翻到解析版的 1.3 就能找到道理和示例。

三个步骤在仓库中的位置如下，注释里的序号与上文对应：

```text
fellow-skills/
├── README.md
├── LICENSE
├── ieee_writer/                      # 撰稿人（给 AI 用）
│   ├── SKILL.md                      # ① 确定期刊，评估与优化Prompt
│   └── knowledge_base/               # ② 三层写作规范
│       ├── writing_guidelines.md     #    第一层：通用规范，AI必读
│       ├── venue_letter.md           #    第二层：专用规范，投 letter 时读
│       ├── style_profile.md          #    第三层：个人风格与防AI腔
│       └── memory.md                 #    目标论文的术语体系
├── ieee_reviewer/                    # ③ 评审人（给 AI 用）
│   ├── SKILL.md                      #    选择评审模式
│   └── references/
│       ├── major-track.md            #    大修：贡献、推导、证据等
│       └── minor-track.md            #    小修：语法、符号、引用等
└── writing_taste/                    # ③ 鉴赏集（给人读）
    ├── guidelines_with_examples.md   #    规范解析与鉴赏/测试集，编号与第一层一致
    └── error_log.md                  #    错题集：先判断，再看修改
```

## 🛠️ 4 使用方法

### 4.1 安装

下载仓库后，把 `ieee_writer` 和 `ieee_reviewer` 两个文件夹放进 AI 工具的 `skills` 目录即可。`writing_taste` 是给人读的，不用安装。

`skills` 目录有两种位置，以 Windows 为例：

| 位置 | Claude Code | Codex | 生效范围 |
|---|---|---|---|
| 💻 系统用户文件夹 | `C:\Users\<用户名>\.claude\skills\` | `C:\Users\<用户名>\.agents\skills\` | 你的所有论文 |
| 📄 论文工作区 | `<论文文件夹>\.claude\skills\` | `<论文文件夹>\.agents\skills\` | 只对这一篇论文 |

**该放哪里？** 关键看内容是通用的，还是为某篇论文定制的。`writing_guidelines.md` 和 `venue_letter.md` 比较通用，适合放在系统用户文件夹，所有论文共用。`style_profile.md` 和 `memory.md` 往往要随论文调整，适合放在论文工作区。你可以按自己的情况选一种：

- **多篇论文共用**：把两个 skill 完整装进系统用户文件夹，再在每篇论文的工作区单独放一份 `style_profile.md` 和 `memory.md`。调用时加一句“请以论文工作区中的 `style_profile.md` 和 `memory.md` 为准”。
- **单篇论文专用**：把两个 skill 装进这篇论文的工作区，直接修改里面的文件。

> ⚠️ 同一个 skill 不要两处都装。在 Claude Code 中，同名 skill 会优先使用系统用户文件夹里的版本，你在论文工作区做的定制就不会生效。

### 4.2 ieee_writer

告诉它三件事就可以开始：投哪本期刊，想表达什么思路，手头有什么材料。它的工作主线是：

```mermaid
flowchart TD
    A["确定目标期刊"] --> B["评估作者思路"]
    B --> C{"思路清晰、<br/>材料充分？"}
    C -- "否" --> D["指出疑点，<br/>与作者讨论"]
    D -- "作者补充或调整" --> B
    C -- "是" --> E["读取 knowledge_base<br/>中的三层写作规范"]
    E --> F["完成起草或修改"]
```

评估思路是一个循环。逻辑不清或材料不足时，它会指出具体疑点，等你补充或调整后再评估一遍，直到思路清晰才动笔。

知识库中的四份文件各管一件事：

| 文件 | 作用 |
|---|---|
| [writing_guidelines.md](ieee_writer/knowledge_base/writing_guidelines.md) | 通用写作规范，适用于各类 IEEE 稿件 |
| [venue_letter.md](ieee_writer/knowledge_base/venue_letter.md) | letter 专用规范，投 letter 时才读；其他期刊类型的规范会陆续补充 |
| [style_profile.md](ieee_writer/knowledge_base/style_profile.md) | 个人写作风格与防 AI 腔手册，建议改成你自己的版本 |
| [memory.md](ieee_writer/knowledge_base/memory.md) | 术语定义，按目标论文的需要补充 |

一个调用示例：

```text
/ieee_writer
目标期刊是 IEEE Wireless Communications Letters。
我的方法章节思路是：先说明低信噪比下的估计困难，再解释为什么先去噪、后估计，最后介绍算法的输入、步骤与输出。
机制和实验结果见附件。请先检查这条逻辑，有疑问先指出，没问题再起草。
```

如果只想听意见，加一句“暂时不要修改文件”即可。

### 4.3 ieee_reviewer

请提供目标期刊、论文阶段、稿件材料，并选择 `--major`、`--minor` 或 `--both`。如果没有选模式，技能会先询问。`--major` 可阅读 PDF，但 LaTeX 源文件更便于核对；`--minor` 和 `--both` 需要 LaTeX 源文件，才能给出可操作的行级修改位置。

| 模式 | 重点检查什么 | 会生成什么 |
|---|---|---|
| `--major` | 12 个维度的大问题：贡献边界、理论推导链条、方法假设、主张与证据、仿真是否充分，以及论文是否符合目标期刊。 | `review_major.md`：问题、依据和修订方向。 |
| `--minor` | 按稿件顺序逐位置检查 14 类细节，如语法、措辞、数学记号、交叉引用、图表说明和图文一致性。 | `review_minor.md`：可定位的修改清单；作者可选择要执行的类别。 |
| `--both` | 先 major，再检查仍需保留的文字；不在即将重写的段落上反复校对。 | 两份评审文件和简短衔接说明。 |

两个模式都先产出 Markdown 评审结果或修改计划，作者确认后再改论文正文。例如：

```text
/ieee_reviewer --major
目标期刊是 IEEE Transactions on Wireless Communications。
请检查论文贡献、推导逻辑与仿真证据，先给出有原文依据的评审意见，不修改稿件。
```

```text
/ieee_reviewer --minor
目标期刊是 IEEE Wireless Communications Letters。
LaTeX 源文件路径：<你的 main.tex 路径>。
请逐位置检查语言、符号、交叉引用和图文一致性，先生成可审核的修改清单。
```

AI reviewer 的“大修”或“拒稿”判断不等同于真实期刊决定。我曾让它审阅一篇已被 IEEE TWC 接收的论文，它仍判断为“大修”。请重点看每条意见是否指出了真实问题、是否有稿件证据、解决后能否提高论文质量；拿不准的难题可以与合作者或导师讨论。

### 4.4 writing_taste

这里沉淀的是我们在改论文过程中领悟到的东西。它既是我们自己的错题集，也是博采众长的写作知识库，由大家一起积累，也供大家慢慢品味和吸收。

| 文件 | 内容 | 适合怎么读 |
|---|---|---|
| [guidelines_with_examples.md](writing_taste/guidelines_with_examples.md) | 通用规范与 letter 规范的解析和示例 | 写第一篇论文时通读，建立基本印象 |
| [error_log.md](writing_taste/error_log.md) | 真实写作中犯过的错误，按主题整理 | 每次读一组，对照自己的稿件查漏补缺 |

## 🔄 5 更新与维护

### 5.1 谁来维护什么

仓库会持续更新，也留出了个人维护的空间。

| 模块 | 我们会怎么更新 | 你可以怎么维护 |
|---|---|---|
| `writing_guidelines.md` | 逐步优化通用写作规范 | 大家一起维护 |
| `venue_letter.md` 等专用规范 | 目前只有 letter，后续会加入 trans（长篇期刊论文）和 magazine 规范 | 大家一起维护 |
| `style_profile.md` | 提供一份参考 | 个人维护自己的写作风格 |
| `memory.md` | 提供基本格式 | 个人维护目标论文的术语体系 |
| `writing_taste/` | 陆续加入值得学习与品鉴的新案例 | 大家一起维护 |

### 5.2 怎样与本地版本结合

仓库更新后，建议直接让 AI 帮你合并。把仓库链接发给它，请它将新版内容与本地 skill 有机结合，并保留你自己维护的 `style_profile.md`、`memory.md` 和 `error_log.md`。遇到大版本更新，可以先让 AI 出一份合并计划，看过之后再动手。

## 🌱 6 仓库建立的初衷

以前，老师会把论文改得满页红笔，很多问题会被一遍遍指出。随着课题组规模扩大，这种高密度、一针见血的反馈越来越难得。我们希望把其中可以复用的部分沉淀下来，让大家在 AI 时代也能自主检查论文。

用袁老师的话说：“学术写作，80%是八股文。”相信大家写过几篇期刊论文后，也会深有同感。结构怎么搭，引言怎样铺垫，系统模型写到什么程度，哪些词一看就有 AI 腔，这些都不必每次从零摸索。把它们交给工具，我们才能专注于真正重要的判断：问题是否成立，场景是否实际，贡献是否清楚，证据是否充分。

仓库原名 `Digital-Mentor`，现名 `fellow-skills` 有两层含义：一是由多个团队的同行伙伴（fellows）共同维护；二是其中的核心写作与评审理念，沉淀自 IEEE Fellow 袁晓军教授与 IEEE Fellow 王昕教授的学术指导与传授。

## 🙏 7 致谢

**袁晓军教授团队（电子科技大学）**：本项目的灵感来自 **[黄以诺（@ElysionHuang）](https://github.com/ElysionHuang)**在科研群分享的“蒸馏老板和同事”Skill，目前由电子科技大学袁晓军老师团队 **[黄以诺（@ElysionHuang）](https://github.com/ElysionHuang)**、**[姜文俊（@Gavin-Jiang-97）](https://github.com/Gavin-Jiang-97)** 与 **[刘晨晨（@Oriens1）](https://github.com/Oriens1)** 等成员维护与迭代，逐步探索它在会议、期刊和综述论文写作中的用法。

**王昕教授团队（复旦大学）**：感谢复旦大学王昕老师团队的 **[代鑫泓（@XinhongDai）](https://github.com/XinhongDai)** 分享并贡献了关于克制主张（soft claim）、坦诚交代假设边界与工作局限以及区分信息来源等写作风格。

[ARIS（Auto-claude-code-research-in-sleep）](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep)：它关于外部评审和避免作者、写作 AI 同时陷入既有叙述的思路，启发了本仓库的 reviewer 技能。当前 `ieee_reviewer` 以相对独立的视角审查IEEE无线通信论文中的大问题与细节问题，帮助作者发现自己在多轮修改中可能忽略的缺口。

[AI-Vibe-Writing-Skills](https://github.com/donghuixin/AI-Vibe-Writing-Skills)：它启发了本仓库对写作风格、术语记忆和历史错误的整理方式。

## 💬 8 写在最后

Karpathy 分享过一个值得我们警醒的话：“You can outsource your thinking, but you can't outsource your understanding.” 换句话说，如果 AI 帮你改完一段话，你已经无法判断它是更合适还是不合适，这是一个危险信号，说明我们自己的审美和理解没有跟上。在 AI 时代，我们可以不再亲自做每一道繁琐工序，但仍然要成为那个能做出判断与选择的人。

如果发现AI的修改或建议让你难以判断，静下心来，相信自己，单独拎出该点分析下；或者询问同门；或者先把它放一放，可能某个时刻灵感来临，问题已然迎刃而解。这也是我们建立 [`writing_taste`](writing_taste/guidelines_with_examples.md) 的原因。愿它陪你慢慢练出自己的眼光。

欢迎在 [GitHub Issues](https://github.com/Gavin-Jiang-97/fellow-skills/issues) 分享使用中发现的问题或改进建议。
