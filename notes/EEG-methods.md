# 实验一 · EEG 分析依据、期刊核验与 WoS 检索

[回到研究手记](../record.md) · [方法图解](#方法图解) · [手记复核](#手记复核) · [原有五问和 11 篇选读](experiment-1-methods.md) · [方法依据](#方法依据) · [检索式](#检索式)

**目标是用课题组已有资料回答四组对比。** 优先核对 EEG 处理与统计，之后再讨论机制。本文为方法选读与核对记录，已对照期刊、论文题录以及可见的摘要或相关方法段，没有把目录中的论文都计作全文精读。最后核查于 2026-12-23。

## 方法图解

*AI 方法笔记。图中以 R2 与 R3 为例，演示如何比较同一个学生两次听讲时的脑电。实际能走到哪一步，取决于事件标记、材料和有效试次。*

### 同一段 EEG 能回答哪两类问题？

先把脑电对到各个讲解事件。想知道某个频带的活动强弱，可以汇总功率。想知道学生听到两段内容时，脑电模式有多像，就要保留各电极之间的差异。后一个问题还需要两份参照，分别描述画面和知识关系。

```mermaid
flowchart TB
    accTitle: 从讲授 EEG 到功率与表征
    accDescr: 同一学生在每个阶段分别计算功率和多导模式。将 EEG、视觉和知识三张差异矩阵按相同的事件对排列，再用偏相关检验。
    segment["按讲解事件分段的 EEG"] --> power["汇总频带功率"]
    power --> strength(["θ 或 α 活动有多强？"])
    segment --> patterns["各事件的多导模式"]
    patterns --> neural["EEG 差异矩阵"]
    image["实际可见的画面"] --> visual["视觉差异矩阵"]
    idea["知识节点及关系"] --> knowledge["知识差异矩阵"]
    neural --> align["对齐三张矩阵中的事件对"]
    visual --> align
    knowledge --> align
    align --> rsa(["控制视觉差异后，<br/>脑电还反映知识关系吗？"])
    classDef feature fill:#dbeafe,stroke:#2563eb,color:#1e3a5f
    classDef target fill:#dcfce7,stroke:#16a34a,color:#14532d
    class neural,visual,knowledge feature
    class strength,rsa target
```

**怎样读差异矩阵（RDM）？** 假设 A、B 是两段画面很像、讲的原理却不同的内容，A、C 画面差异大、原理却相近。视觉模型会把 A、B 排得更近，知识模型会把 A、C 排得更近。把脑电的排序与这两种预测比较，才有机会区分它们。这个例子只演示思路，正式分析需要足够多的有效事件对。

[Weber 等（2024）](https://doi.org/10.1016/j.isci.2024.111149)示范怎样计算多导模式间的距离。[Kim 等（2026）图 3](https://doi.org/10.1167/jov.26.8.2)示范怎样控制其他模型。把箭头和逻辑关系转成距离是本项目的设想，具体规则还需验证。若视觉和知识模型排序完全相同，偏相关无法把两者分开。

### 得到 RSA 系数后，怎样比较 R2 和 R3？

```mermaid
flowchart TB
    accTitle: 从个人 RSA 系数到条件差异
    accDescr: 同一学生在 R2 和 R3 各自计算控制视觉距离后的知识表征系数。每名学生贡献一个配对差值，再跨学生检验并复核多重比较。
    r2["R2 · 预习并回忆后听讲"] --> k2["R2 知识表征系数"]
    r3["R3 · 直接听讲"] --> k3["R3 知识表征系数"]
    k2 --> contrast["同一学生的两次系数相减<br/>Δ = R2 − R3"]
    k3 --> contrast
    contrast --> group["汇集每名学生的一个差值"]
    group --> test["配对检验与均差的置信区间"]
    test --> adjust["按事先划定的检验范围校正"]
    classDef paired fill:#dbeafe,stroke:#2563eb,color:#1e3a5f
    classDef summary fill:#dcfce7,stroke:#16a34a,color:#14532d
    class k2,k3 paired
    class contrast summary
```

两次都用同一定义的系数，例如控制视觉距离后的 EEG 与知识距离的 Spearman 偏相关。**每名学生贡献一个差值**。矩阵的许多格子共用了同一事件，不能把它们当成独立的学生。要回答两次听讲是否有差异，应直接检验差值。单看 R2 显著、R3 不显著，仍无法回答这个问题。[Nili 等，2014](https://doi.org/10.1371/journal.pcbi.1003553) · [Nieuwenhuis 等，2011](https://doi.org/10.1038/nn.2886)

如果要分析**逐题正误**，保留每个学生每道题的记录，用[二项逻辑混合模型](https://doi.org/10.1016/j.jml.2007.11.007)。每名学生有多个事件的**连续脑电指标**时，可考虑[线性混合模型](https://doi.org/10.1016/j.jml.2007.12.005)。这两类数据都可以直接分析，无须先算 RSA。

## 手记复核

- **术语与分类**　手记里的“事件相关点位”应为“事件相关电位”（ERP）。它描述与事件对齐的电位变化，和频谱、时频功率分开看。[Clayson 与 Miller，2017](https://doi.org/10.1016/j.ijpsycho.2016.09.005)
- **学习效果**　[Feng 等（2025）](https://doi.org/10.1002/advs.202416610)图 1F 报告 LH 与 HL 的差异检验 p = .304。写作时建议把“≈”读作“未检出显著差异”，两组是否等效仍无定论。
- **教学阶段的联系**　图 5F 的 p = .030 对应回忆当时。图 7A 用随后讲授时的信号去匹配先前的回忆，p = .077。图 7C 检验不同阶段两个表征强度的相关。三者都不足以证明两个阶段相互促进。
- **pISC 与成绩**　图 7F 的行为 pISC 衡量两人正确回忆内容的重合程度，不能据此推断哪位学生得分更高。图 7D、7E 的统计疑点见[原文精读与复算](Feng-2025.md)。
- **方法的适用范围**　[Davidesco 等（2023）](https://doi.org/10.1177/09567976231163872)研究多人脑电同步，手记中可借鉴的是讲解片段与题号的对应。RSA 里说的“独立贡献”限于控制已纳入模型后的统计关联，因果解释还需要额外证据。

<details>
<summary>2026-12-23 · 四组对比的适用条件、方法出处与统计复核（AI 补记）</summary>

课题组提供选题和数据，先按现有实验回答四个问题。所有方法都要先核对原文和数据条件，目前没有本项目实测结果。

[四组对比的检索入口](#四组对比) · [Feng 原文精读](Feng-2025.md)

**保底版 · 四组问题全部保留**

- **R2 − R3**　完整图讲授时，预习并回忆后与直接听讲的视觉和语义表征有何差异？ 预习、回忆、测验和熟悉度一起变化。只能比较两套学习经历。
- **R1 − R4**　遮挡图回忆时，预习后与听讲后的图像提取、知识表征有何差异？ R4 在回忆后测之后。没有另行补答时，仅凭静默 EEG 不能判断具体内容是否提取正确。
- **R5 − R1**　讲前回忆时，图文相对纯图预习，图像提取和知识关系重建有何差异？ 文字是否额外给出关键关系、遮挡后还剩哪些线索。
- **R6 − R2**　完整图讲授时，图文相对纯图预习，视觉、语义及知识关系表征有何差异？ 检查材料、讲解内容和已有知识的可比性，不能仅从功率推断知识建构。

同一学生三条流程。H-only 和 HL 暂按无预习流程的两个评价节点理解，待核对实验脚本。口头回忆 L 与 R1、R4、R5 的静默回忆分别记录。四组对比均应交代可用证据、效应方向、区间和无法判定的部分。若关键标记不足，保留该问题，说明缺口，不能用另一种指标替它作答。

**进阶版暂存。** 四组问题完成后，若时间允许再向课题组提出拓展。本轮不增加研究问题、采集任务或额外模型。分析顺序为 EEG 处理和指标提取 → 表征相似性分析（RSA）→ 统计检验 → 统计复核 → 神经、心理和教育解释。

**第一步　EEG 数据如何支持四组比较**

- **事件对齐与质控**　区分图初现、持续讲解和遮挡提示。把知识事件、题号和 EEG 时间对应起来。逐条件记录坏导、伪迹、参考、滤波和保留量，按需检查独立成分分析（ICA）。 [E1 Pernet 等 2020](https://doi.org/10.1038/s41593-020-00709-0)、[E7 Pedroni、Bahreini、Langer 2019](https://doi.org/10.1016/j.neuroimage.2019.06.046)、[E5 Davidesco 等 2023](https://doi.org/10.1177/09567976231163872)
- **频谱与时频**　对可比片段估计功率谱密度，按频带汇总。关心变化过程时看时频功率。额中线 θ 和后部 α 先作为候选指标，电极、窗口和频段边界待定。 [E2 Keil 等 2022](https://doi.org/10.1111/psyp.14052)、[E4 Xie 等 2025](https://doi.org/10.1038/s41539-025-00376-5)
- **事件相关电位（ERP）**　有可靠触发、可比基线及足够有效试次时，比较图初现或遮挡提示锁定的电位。检查测量可靠性。 [E6 Keil 等 2014](https://doi.org/10.1111/psyp.12147)、[E3 Clayson、Miller 2017](https://doi.org/10.1016/j.ijpsycho.2016.09.005)
- **多通道 EEG 表征差异矩阵（RDM）**　对同一学生、同一 R 段的每个事件保留多导向量。图初现可用电位，持续阶段可另评估功率模式。按事件对计算 1 − Pearson 相关，得到一张距离表。两类特征分开验证。 [M1 Weber 等 2024](https://doi.org/10.1016/j.isci.2024.111149)、[M4 Lee 等 2022](https://doi.org/10.1162/jocn_a_01871)、[M6 Liu 等 2023](https://doi.org/10.1038/s41539-023-00209-3)
- **视觉、语义与知识关系模型**　用实际可见画面建视觉模型。概念相近程度与节点、箭头方向、上下游路径分别定义。原文提供了分离外观与概念、表征事件关系的先例。具体机制图评分规则仍是本项目设想。 [Bracci 与 Op de Beeck，2016](https://doi.org/10.1523/JNEUROSCI.2314-15.2016)、[M2 Kim 等 2026](https://doi.org/10.1167/jov.26.8.2)、[M7 Bellmund 等 2022](https://doi.org/10.1038/s41467-022-30984-3)
- **RSA 与偏秩相关**　对齐三类矩阵的事件编号，取共同有效的非对角事件对。比较 EEG 与知识距离的 Spearman 相关，另控制视觉距离并反向检验。若模型排序重合，不能估计各自独立的关系。 [M2 Kim 等 2026](https://doi.org/10.1167/jov.26.8.2)、[M3 Nili 等 2014](https://doi.org/10.1371/journal.pcbi.1003553)、[M5 Dobs 等 2019](https://doi.org/10.1038/s41467-019-09239-1)

**两类输出不要混用。** 区域平均功率描述活动强弱，多导模式描述不同事件之间的相似性。这里采用后者配合可区分的内容模型，直接检验表征问题。相关距离需要非恒定向量。先核对每图是否重复，能否按独立重复检查矩阵可靠性。单次呈现不能套用重复试次的信度。若只有整段回忆起止，不能假定某一秒对应某一节点。

**第二步　统计分析与复核**

- **每人每段一个 EEG 或 RSA 系数**　按上述方向先算被试内差值，报告有效人数、均差、95% 置信区间及效应量。差值符合条件时用配对 t 检验。满足可交换性或独立差值在零假设下对称时，可按设计做配对置换或符号翻转。 [S1 Lakens 2013](https://doi.org/10.3389/fpsyg.2013.00863)、[S2 Winkler 等 2014](https://doi.org/10.1016/j.neuroimage.2014.01.060)
- **同一学生多事件的连续 EEG 指标**　线性混合效应模型（LME）考虑学生和材料的重复测量，核对条件与材料能否分开估计。 [S3 Baayen、Davidson、Bates 2008](https://doi.org/10.1016/j.jml.2007.12.005)、[Westfall 等，2014](https://doi.org/10.1037/xge0000014)
- **记忆、理解、应用逐题正误**　二项逻辑混合模型（GLMM）。比较记忆与理解增益时直接检验条件 × 时点 × 题型。考察脑行为联系时另问 EEG 指标 × 题型。 [S4 Jaeger 2008](https://doi.org/10.1016/j.jml.2007.11.007)、[S9 Nieuwenhuis、Forstmann、Wagenmakers 2011](https://doi.org/10.1038/nn.2886)、[E5 Davidesco 等 2023](https://doi.org/10.1177/09567976231163872)
- **多电极、多时间或时频搜索**　有明确邻接关系和可交换单位时，考虑簇置换。显著簇不单独确定加工开始的毫秒或脑区。 [S5 Maris、Oostenveld 2007](https://doi.org/10.1016/j.jneumeth.2007.03.024)、[S6 Sassenhagen、Draschkow 2019](https://doi.org/10.1111/psyp.13335)
- **多项候选检验**　若预先只定一个主指标并把四个对比列为同一检验族，可用 Holm。视觉与关系都作为主要证据时须把增加的检验纳入预设范围。探索性分析按依赖条件考虑 BH-FDR 等方法。 [S7 Holm 1979](https://www.jstor.org/stable/4615733)、[S8 Benjamini、Hochberg 1995](https://doi.org/10.1111/j.2517-6161.1995.tb02031.x)、[S10 Benjamini、Yekutieli 2001](https://doi.org/10.1214/aos/1013699998)

**复核顺序。** 先检查独立单位、有效事件数、时点和配对方向，再复算系数、区间、原始与校正后的 p 值。矩阵里的事件对共用事件，不能按独立学生计算显著性。单段相关是否高于零，与同一学生两段系数是否不同，是两个问题。前者需要适配矩阵及时间结构的零模型。后者以配对差或相应模型对比为准。依据见 [M3 Nili 等 2014](https://doi.org/10.1371/journal.pcbi.1003553)、[S2 Winkler 等 2014](https://doi.org/10.1016/j.neuroimage.2014.01.060)、[S9 Nieuwenhuis、Forstmann、Wagenmakers 2011](https://doi.org/10.1038/nn.2886)、[Schütt 等，2023](https://doi.org/10.7554/eLife.82566)。

**第三步　解释与文献取舍**

- **神经层面。** θ 可能涉及控制或记忆过程，α 可能涉及注意与抑制，方向依任务而变。头皮电极不能直接代替 Feng 的 fNIRS 脑区。见 [I1 Cavanagh、Frank 2014](https://doi.org/10.1016/j.tics.2014.04.012)、[I2 Klimesch 2012](https://doi.org/10.1016/j.tics.2012.10.007)、[I3 Herweg、Solomon、Kahana 2020](https://doi.org/10.1016/j.tics.2019.12.006)、[I4 Feng 等 2025](https://doi.org/10.1002/advs.202416610)。
- **心理层面。** 区分可见线索、正确提取、要素记忆与关系理解。重构相似度和内容重合度都不能代替个人理解成绩。见 [Moccia 等，2025](https://doi.org/10.1111/ejn.70194)、[McCrudden 等，2007](https://doi.org/10.1016/j.cedpsych.2005.11.002)。
- **教育层面。** 结合预习前后、额外测验、反馈及文字新增信息解释四组差异。预习后的前测不能估计预习前到预习后的总变化。见 [Schutte 等，2026](https://doi.org/10.1002/acp.70299)、[Chandler 与 Sweller，1991](https://doi.org/10.1207/s1532690xci0804_2)、[Butler，2010](https://doi.org/10.1037/a0019902)。
- [手记复核](#手记复核)汇总了 Feng 图 1、5、7 的证据边界与术语校对。

**分区核对。** 按 [2026 年 6 月发布的 2025 年度 JIF 分区表](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf)，上轮 11 篇中查到 SCIE Q1 一篇、SSCI Q1 三篇，另五篇在所核学科为 Q2 或 Q3，余下两篇分别为会议论文、当期无 JIF 分区的期刊论文。Feng 另计。优先读与方法直接匹配的高分区研究和学会指南，保留 Holm 等方法原始出处。发表年分区需另查。尚未用机构 WoS 实检。

后续每次采用方法，补记原文链接、支持的具体步骤、与本实验不同之处及最终取舍。没有直接文献支持的参数或指标，保留为待验证设想。

</details>

## 先读哪几篇

1. **预处理。** E1 说明应报告哪些信息，E7 示范如何检查清理质量。若先看讲课中的功率，读 E2 和 E4。需要把讲课片段和题目对应起来时看 E5 图 3。
2. **RSA。** 先读 M1 如何用多导 EEG 构建矩阵，再读 M2 图 3 如何分离模型贡献，最后用 M3 复核推断单位。研究连续讲解的功率模式时，另读 M4。图初现的电位和持续讲解的功率是两种候选特征。
3. **统计。** 每人每段一个指标看 S1、S2。每人多图、多题看 S3、S4。多重比较按问题查 S5–S10，以数据结构和检验假设决定取舍。
4. **解释。** I1–I3 给出频带解释及其边界。I4 对应原教学范式，再用原导读中的 McCrudden 和 Davidesco 核对行为测量与时间顺序。

## 上一轮 11 篇论文的期刊核验

以 [Clarivate 2026 年 6 月发布的 JCR](https://clarivate.com/news/clarivate-releases-journal-citation-reports-2026/) 为时间基准，核对 [UEFISCDI 公开目录](https://uefiscdi.gov.ro/scientometrie-reviste-0) 所列 [JCR 2025 年度分区表](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf)。点击分区可定位 PDF 页。读取 **Edition 与 JIF Quartile** 两列，右侧的 AIS Quartile 是另一指标。例如 Journal of Neuroscience 在神经科学类的 JIF 为 Q2，AIS 为 Q1。

本表用 **SCIE 收录且所列学科 JIF 为 Q1** 解释“SCI Q1”，单列 SSCI。多类别期刊列出相关学科，未取最高分区替代所有学科。依据是公开分区表，未从机构 JCR 账户逐刊导出，未回溯各论文的发表年分区。若课题组按发表年考核，需按指定年份和学科另查。[分区定义](https://supportcenter.clarivate.com/s/article/Journal-Citation-Reports-Quartile-rankings-and-other-metrics?language=en_US)

| 上一轮论文 | 期刊或会议 | 2025 年度核对结果 | 适合引用的范围 |
| --- | --- | --- | --- |
| [Schutte 等，2026](https://doi.org/10.1002/acp.70299) | Applied Cognitive Psychology | [实验心理学 SSCI Q3](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=817) | 测验时序与反馈，与预习后口述有别。 |
| [Chandler 与 Sweller，1991](https://doi.org/10.1207/s1532690xci0804_2) | Cognition and Instruction | [教育心理学 SSCI Q3](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=815)、[实验心理学 SSCI Q3](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=817) | 实验 5–6 区分文字冗余和新增信息。 |
| [McCrudden 等，2007](https://doi.org/10.1016/j.cedpsych.2005.11.002) | Contemporary Educational Psychology | [教育心理学 SSCI Q1](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=815) | 区分要点与因果链。 |
| [Butler，2010](https://doi.org/10.1037/a0019902) | Journal of Experimental Psychology: Learning, Memory, and Cognition | [心理学 SCIE Q2](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=801)、[实验心理学 SSCI Q2](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=818) | 原题与新推理题。 |
| [Bracci 与 Op de Beeck，2016](https://doi.org/10.1523/JNEUROSCI.2314-15.2016) | Journal of Neuroscience | [神经科学 SCIE Q2](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=670) | 形状和类别的区分，fMRI。 |
| [Moccia 等，2025](https://doi.org/10.1111/ejn.70194) | European Journal of Neuroscience | [神经科学 SCIE Q3](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=668) | EEG 提取线索重叠，方法 2.5 使用解码。 |
| [Scotti 等，2023](https://proceedings.neurips.cc/paper_files/paper/2023/hash/4ddab70bf41ffe5d423840644d3357f4-Abstract-Conference.html) | NeurIPS 主会 | 会议论文，无期刊分区 | fMRI 重构评价，仅作背景。 |
| [Davidesco 等，2023](https://doi.org/10.1177/09567976231163872) | Psychological Science | [多学科心理学 SSCI Q1](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=824) | 讲授片段与题号对应。 |
| [Baldassano 等，2017](https://doi.org/10.1016/j.neuron.2017.06.041) | Neuron | [神经科学 SCIE Q1](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=672) | 连续事件分段，fMRI。 |
| [Westfall 等，2014](https://doi.org/10.1037/xge0000014) | Journal of Experimental Psychology: General | [实验心理学 SSCI Q1](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=818) | 区分学生和材料的抽样单位。 |
| [Schütt 等，2023](https://doi.org/10.7554/eLife.82566) | eLife | [生物学 ESCI，无 JIF 分区](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=64) | 双重抽样的 RSA 推断。当前分区不能回推 2023 年的收录状态。 |

按上表所核学科，**1 篇为 SCIE Q1，3 篇为 SSCI Q1，5 篇为 Q2 或 Q3，2 篇无适用的 JIF 分区**。Feng（2025）是单独精读的起始论文，未计入 11 篇。协会指南、方法首发论文和贴近任务的案例各有用途。引用前先核实该文实际做过哪一步。对 eLife 另见[期刊说明](https://elifesciences.org/inside-elife/16afe6ec/update-on-elife-s-indexing-status-at-web-of-science)。

## 方法依据

[研究手记](../record.md)按方法就近引用原文，以下编号供本页查找。期刊分区帮助安排阅读顺序。方法是否能用，还要核对样本单位、任务、特征、统计对象与本实验是否匹配。E、M、S、I 依次索引脑电处理、矩阵分析、统计与结果解释。

### E　EEG 处理与指标

| 编号与文献 | 期刊和对应学科 JIF 分区 | 优先读什么 |
| --- | --- | --- |
| **E1**　Pernet 等（2020）[Issues and recommendations from the OHBM COBIDAS MEEG committee for reproducible EEG and MEG research](https://doi.org/10.1038/s41593-020-00709-0) | Nature Neuroscience · [神经科学 SCIE Q1](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=671) | OHBM 可复现性建议。查记录、预处理、剔除和分析报告应保留什么信息。 |
| **E7**　Pedroni、Bahreini、Langer（2019）[Automagic: Standardized preprocessing of big EEG data](https://doi.org/10.1016/j.neuroimage.2019.06.046) | NeuroImage · [神经科学 SCIE Q1](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=672) | 对比坏道识别、独立成分分析（ICA）伪迹校正与质量评价。可借质量指标，不限定软件。 |
| **E6**　Keil 等（2014）[Committee report: Publication guidelines and recommendations for studies using electroencephalography and magnetoencephalography](https://doi.org/10.1111/psyp.12147) | Psychophysiology · [神经科学 SCIE Q3](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=674)、[心理学 SCIE Q2](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=802)、[实验心理学 SSCI Q1](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=819) | 脑电与脑磁图报告指南。查参考、滤波、分段、伪迹处理和 ERP 报告。 |
| **E2**　Keil 等（2022）[Recommendations and publication guidelines for studies using frequency domain and time‐frequency domain analyses of neural time series](https://doi.org/10.1111/psyp.14052) | Psychophysiology · [神经科学 SCIE Q3](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=674)、[心理学 SCIE Q2](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=802)、[实验心理学 SSCI Q1](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=819) | 频域与时频指南。查分段、窗长、功率估计、基线和频带选择的依据。 |
| **E4**　Xie 等（2025）[EEG analysis of brain dynamics in a simulated multi-task and multi-stage learning environment](https://doi.org/10.1038/s41539-025-00376-5) | npj Science of Learning · [神经科学 SCIE Q2](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=673)、[实验心理学 SSCI Q1](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=819) | 模拟课堂案例。看讲课、测验等阶段如何用 Welch 法估计频带功率。阶段和任务与本项目不同。 |
| **E3**　Clayson、Miller（2017）[Psychometric considerations in the measurement of event-related brain potentials: Guidelines for measurement and reporting](https://doi.org/10.1016/j.ijpsycho.2016.09.005) | International Journal of Psychophysiology · [神经科学 SCIE Q2](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=669)、[实验心理学 SSCI Q1](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=818) | ERP 测量可靠性。先判断每个条件的有效试次能否支持稳定估计。 |
| **E5**　Davidesco 等（2023）[The Temporal Dynamics of Brain-to-Brain Synchrony Between Students and Teachers Predict Learning Outcomes](https://doi.org/10.1177/09567976231163872) | Psychological Science · [多学科心理学 SSCI Q1](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=824) | 图 3 依据讲稿把讲授片段对到题号。原文分析多人同步，此处只借对题设计。 |

### M　从多导特征到表征相似性分析（RSA）

| 编号与文献 | 期刊和对应学科 JIF 分区 | 优先读什么 |
| --- | --- | --- |
| **M1**　Weber 等（2024）[Correlates of implicit semantic processing as revealed by representational similarity analysis applied to EEG](https://doi.org/10.1016/j.isci.2024.111149) | iScience · [综合科学 SCIE Q1](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=654) | 看方法中每时点的 64 导电位、1 − Pearson r 及分半可靠性。该文有重复试次，并先对人平均部分矩阵。不能直接照搬其群体检验。 |
| **M2**　Kim 等（2026）[Disentangling objects' contextual associations from perceptual and conceptual attributes using time-resolved neural decoding](https://doi.org/10.1167/jov.26.8.2) | Journal of Vision · [眼科学 SCIE Q2](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=706) | 图 3 以偏 Spearman 相关比较知觉、概念、情境模型与 EEG。神经距离与我们的选择须分开交代。 |
| **M3**　Nili 等（2014）[A Toolbox for Representational Similarity Analysis](https://doi.org/10.1371/journal.pcbi.1003553) | PLoS Computational Biology · [数学与计算生物学 SCIE Q1](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=577)、[生化研究方法 SCIE Q2](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=51) | RSA 通用方法。理解模型矩阵、模型比较与噪声上限，区分被试和刺激推断。 |
| **M4**　Lee 等（2022）[Neural Reinstatement of Overlapping Memories in Young and Older Adults](https://doi.org/10.1162/jocn_a_01871) | Journal of Cognitive Neuroscience · [神经科学 SCIE Q3](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=670)、[实验心理学 SSCI Q2](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=818) | EEG 编码与提取的时空功率向量相关。支持功率模式可比较，课堂讲解段的定义仍是迁移。 |
| **M5**　Dobs 等（2019）[How face perception unfolds over time](https://doi.org/10.1038/s41467-019-09239-1) | Nature Communications · [综合科学 SCIE Q1](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=655) | MEG 先例。用低层视觉特征模型控制对人脸维度的解释，借其控制策略。 |
| **M6**　Liu 等（2023）[Seeking the neural representation of statistical properties in print during implicit processing of visual words](https://doi.org/10.1038/s41539-023-00209-3) | npj Science of Learning · [神经科学 SCIE Q2](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=673)、[实验心理学 SSCI Q1](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=819) | 方法的 RSA 小节用多导 EEG 的 1 − Pearson r、下三角秩相关与部分相关。刺激是文字。 |
| **M7**　Bellmund 等（2022）[Mnemonic construction and representation of temporal structure in the hippocampal formation](https://doi.org/10.1038/s41467-022-30984-3) | Nature Communications · [综合科学 SCIE Q1](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=655) | 功能磁共振案例。用事件间时间结构作关系模型，仅借其建模思路，未验证机制图的箭头编码。 |

### S　统计与复核

| 编号与文献 | 期刊和对应学科 JIF 分区 | 优先读什么 |
| --- | --- | --- |
| **S1**　Lakens（2013）[Calculating and reporting effect sizes to facilitate cumulative science: a practical primer for t-tests and ANOVAs](https://doi.org/10.3389/fpsyg.2013.00863) | Frontiers in Psychology · [多学科心理学 SSCI Q1](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=822) | 配对 t 检验及效应量。确认标准化分母，报告配对差和不确定性。 |
| **S2**　Winkler 等（2014）[Permutation inference for the general linear model](https://doi.org/10.1016/j.neuroimage.2014.01.060) | NeuroImage · [神经科学 SCIE Q1](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=672) | 置换与符号翻转的假设。需考虑依赖结构、可交换性与干扰变量。 |
| **S3**　Baayen、Davidson、Bates（2008）[Mixed-effects modeling with crossed random effects for subjects and items](https://doi.org/10.1016/j.jml.2007.12.005) | Journal of Memory and Language · [心理学 SCIE Q1](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=801)、[实验心理学 SSCI Q1](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=818) | 连续结果的交叉随机效应。依据学生、材料实际重复方式选择模型。 |
| **S4**　Jaeger（2008）[Categorical data analysis: Away from ANOVAs (transformation or not) and towards logit mixed models](https://doi.org/10.1016/j.jml.2007.11.007) | Journal of Memory and Language · [心理学 SCIE Q1](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=801)、[实验心理学 SSCI Q1](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=818) | 对错数据的二项逻辑混合模型，避免把试题当独立学生。 |
| **S5**　Maris、Oostenveld（2007）[Nonparametric statistical testing of EEG- and MEG-data](https://doi.org/10.1016/j.jneumeth.2007.03.024) | Journal of Neuroscience Methods · [神经科学 SCIE Q3](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=670) | EEG 簇置换的经典方法原文。仅用于成片搜索时间、电极等问题。 |
| **S6**　Sassenhagen、Draschkow（2019）[Cluster‐based permutation tests of MEG/EEG data do not establish significance of effect latency or location](https://doi.org/10.1111/psyp.13335) | Psychophysiology · [神经科学 SCIE Q3](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=674)、[心理学 SCIE Q2](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=802)、[实验心理学 SSCI Q1](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=819) | 显著簇的解释边界，不能据此确定精确起点或单电极定位。 |
| **S7**　Holm（1979）[A Simple Sequentially Rejective Multiple Test Procedure](https://www.jstor.org/stable/4615733) | Scandinavian Journal of Statistics · [统计与概率 SCIE Q3](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=927) | Holm 原始方法。在预定义检验族内控制至少一次误报的概率。 |
| **S8**　Benjamini、Hochberg（1995）[Controlling the False Discovery Rate: A Practical and Powerful Approach to Multiple Testing](https://doi.org/10.1111/j.2517-6161.1995.tb02031.x) | Journal of the Royal Statistical Society Series B: Statistical Methodology · [统计与概率 SCIE Q1](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=926) | BH 原始方法，控制错误发现率。原文针对独立检验，不给任意相关的检验自动背书。 |
| **S10**　Benjamini、Yekutieli（2001）[The control of the false discovery rate in multiple testing under dependency](https://doi.org/10.1214/aos/1013699998) | The Annals of Statistics · [统计与概率 SCIE Q1](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=923) | 给出 BH 在特定正依赖下的条件及一般依赖下的保守修正。 |
| **S9**　Nieuwenhuis、Forstmann、Wagenmakers（2011）[Erroneous analyses of interactions in neuroscience: a problem of significance](https://doi.org/10.1038/nn.2886) | Nature Neuroscience · [神经科学 SCIE Q1](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=671) | 直接检验交互或效应差。两项检验显著性不同不能代替差异检验。 |

### I　行为与神经解释

| 编号与文献 | 期刊和对应学科 JIF 分区 | 优先读什么 |
| --- | --- | --- |
| **I1**　Cavanagh、Frank（2014）[Frontal theta as a mechanism for cognitive control](https://doi.org/10.1016/j.tics.2014.04.012) | Trends in Cognitive Sciences · [神经科学 SCIE Q1](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=674) | 额中线 θ 与认知控制的理论综述。不能把 θ 当作记忆成绩。 |
| **I2**　Klimesch（2012）[Alpha-band oscillations, attention, and controlled access to stored information](https://doi.org/10.1016/j.tics.2012.10.007) | Trends in Cognitive Sciences · [神经科学 SCIE Q1](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=674) | α 与注意选择、抑制和已储存信息提取。注意排除视觉输入差异。 |
| **I3**　Herweg、Solomon、Kahana（2020）[Theta Oscillations in Human Memory](https://doi.org/10.1016/j.tics.2019.12.006) | Trends in Cognitive Sciences · [神经科学 SCIE Q1](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=674) | 记忆相关 θ 的方向并不恒定。区分频带振荡与宽带功率变化。 |
| **I4**　Feng 等（2025）[A Rapid Cortical Learning Process Supporting Students’ Knowledge Construction During Real Classroom Teaching](https://doi.org/10.1002/advs.202416610) | Advanced Science · [综合材料科学 SCIE Q1](https://uefiscdi.gov.ro/resource-832709-JCR-2025.iunie-2026.site.pdf#page=560) | 图 1、2、5、7。教学流程和知识结构的理论来源，使用 fNIRS，不提供 EEG 的采样或时间窗参数。 |

## 检索式

在 Web of Science Core Collection 的 Advanced Search → Query Builder 一次粘贴一条。下列均按[字段说明](https://webofscience.zendesk.com/hc/en-us/articles/26916347018257-Web-of-Science-Core-Collection-Advanced-Search-Field-Tags)和[检索规则](https://webofscience.zendesk.com/hc/en-us/articles/25350084904721-Search-Rules)编写。TS 搜主题，DO 查 DOI。已检查语句结构，尚未在机构 WoS 实际提交，不报告命中数。

- 先查原文可用 `DO=(10.1016/j.isci.2024.111149)`。核验 SCI Q1 时，先在 [Master Journal List](https://mjl.clarivate.com/) 核对 SCIE，再在 [JCR](https://jcr.clarivate.com/) 按年份、类别核对 JIF Quartile。教育心理学另查 SSCI。
- 01–04 是相近任务的检索入口。03 若命中过少，可去掉末尾整组 EEG 限定，再用 08、09 独立找脑电方法。04 先找材料与讲授设计，若要收窄，可在右括号之后加 ` AND TS=(EEG OR electroencephalogra*)`。术语 pretesting 可能指没学过就猜题，筛选时核对学习顺序。
- 上轮五问分别可查 01、03、04、15（教学因素），16（记忆与理解），02、08、09（信息来源），10（连续过程），11–14（可靠性与统计）。核对案例时，先看论文是否实际使用或评估了目标方法。

### 四组对比

**01　R2 对 R3 · 有无预习和讲前回忆，讲授时的视觉与语义表征**

```text
TS=((EEG OR electroencephalogra*) AND (lecture* OR classroom* OR "video learning" OR "multimedia learning") AND (prelearn* OR "prior knowledge" OR pretest* OR "advance organizer*" OR "retrieval practice" OR "prior exposure"))
```

**02　R1 对 R4 · 不同学习经历下的图像提取，区分外部线索**

```text
TS=((EEG OR electroencephalogra*) AND ("memory retrieval" OR "cued recall" OR reinstatement OR "pattern completion") AND (visual OR pictur* OR image* OR object*) AND (cue* OR occlu* OR mask* OR "encoding-retrieval similarity"))
```

**03　R5 对 R1 · 图文与纯图预习对提取和关系重建的影响**

```text
TS=(("text-picture" OR "picture-text" OR "diagram* and text" OR "multimedia learning" OR "redundancy effect") AND (recall OR retrieval OR "memory integration" OR "relational memory" OR "causal reasoning") AND (EEG OR ERP OR electroencephalogra* OR "event-related potential*"))
```

**04　R6 对 R2 · 预习材料对后续讲授的影响**

```text
TS=(("pre-training" OR pretrain* OR prelearn* OR "advance organizer*" OR "prior knowledge" OR preview*) AND (diagram* OR "multimedia learning" OR "text-picture" OR "illustrated text") AND (lecture* OR instruction* OR comprehension OR "knowledge construction" OR "mental model*"))
```

### EEG 处理、RSA 与统计

**05　EEG 预处理与质量控制**

```text
TS=((EEG OR electroencephalogra*) AND (preprocess* OR artifact* OR artefact* OR rereferenc* OR "bad channel*") AND (guideline* OR recommendation* OR reproducib* OR "quality control"))
```

**06　频带功率与时频分析**

```text
TS=((EEG OR electroencephalogra*) AND (lecture* OR classroom* OR "video learning" OR "memory encoding" OR "memory retrieval") AND (theta OR alpha) AND ("spectral power" OR "power spectral density" OR "time-frequency" OR oscillation*))
```

**07　图像初现 ERP 与试次可靠性**

```text
TS=(("event-related potential*" OR ERP) AND (reliability OR "trial count*" OR "number of trials" OR "measurement error") AND (visual OR picture* OR image* OR "signal-to-noise"))
```

**08　多通道 EEG 特征如何构成神经 RDM**

```text
TS=((EEG OR electroencephalogra*) AND ("representational similarity analysis" OR "representational dissimilarity matri*") AND (multivariate OR "correlation distance" OR topograph* OR "spatial pattern*" OR "power pattern*"))
```

**09　视觉、语义与关系模型，偏相关和模型比较**

```text
TS=(("representational similarity analysis" OR "representational dissimilarity matri*") AND (visual OR perceptual) AND (semantic OR conceptual OR relational) AND ("partial correlation*" OR "partial Spearman" OR "variance partitioning" OR "multiple regression" OR "model comparison"))
```

**10　记忆和理解题与讲解片段对齐**

```text
TS=((EEG OR electroencephalogra*) AND (classroom* OR lecture* OR "educational video*" OR "naturalistic learning") AND ("subsequent memory" OR "learning outcome*" OR "test performance" OR comprehension OR "question-level" OR "event segmentation"))
```

**11　配对比较与重复测量置换**

```text
TS=((EEG OR MEG OR neuroimag*) AND ("paired sample*" OR "within-subject*" OR "repeated measure*") AND ("permutation test*" OR "sign flipping" OR exchangeability OR "effect size*"))
```

**12　连续 EEG 与逐题正误的混合模型**

```text
TS=(("mixed-effects model*" OR "mixed effects model*" OR "logit mixed model*" OR GLMM OR "crossed random effects") AND (EEG OR ERP OR psycholinguistic* OR "item accuracy" OR "binary response*") AND (item* OR trial* OR stimulus OR stimuli))
```

**13　簇置换、Holm 与 FDR 的适用范围**

```text
TS=((EEG OR MEG OR ERP) AND ("multiple comparison*" OR "multiple testing" OR "mass univariate") AND ("cluster-based permutation" OR "false discovery rate" OR "familywise error" OR Holm OR "Benjamini-Hochberg"))
```

**14　统计复核与 RSA 可靠性，按人和材料推断**

```text
TS=(("representational similarity analysis" OR "representational geometries" OR "stimulus sampling") AND (reliability OR "noise ceiling" OR bootstrap* OR generaliz* OR generalis* OR "statistical power" OR "cross-validation"))
```

### 解释与设计复核

**15　预习、提取时序和图文信息量的解释**

```text
TS=(("retrieval practice" OR "pretesting effect" OR prequestion* OR "test-enhanced learning" OR "redundancy effect") AND (posttest* OR restud* OR feedback OR diagram* OR "multimedia learning" OR lecture*))
```

**16　记忆、理解与应用的评价依据**

```text
TS=(("causal diagram*" OR "causal chain*" OR "science text*" OR "mechanistic reasoning") AND (recall OR retention OR memor*) AND (comprehension OR transfer OR inferen* OR "mental model*"))
```

**17　神经解释的边界**

```text
TS=((EEG OR electroencephalogra*) AND ("frontal theta" OR "frontal midline theta" OR "posterior alpha" OR "alpha oscillation*") AND ("cognitive control" OR attention OR inhibition OR "episodic memory" OR "memory retrieval"))
```

## 我的注解
