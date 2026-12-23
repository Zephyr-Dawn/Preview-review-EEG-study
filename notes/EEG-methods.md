# 实验一 · EEG 分析依据、期刊核验与 WoS 检索

[回到研究手记](../record.md) · [原有五问和 11 篇选读](experiment-1-methods.md) · [方法依据](#方法依据) · [检索式](#检索式)

**目标是用课题组已有资料回答四组对比。** 优先核对 EEG 处理与统计，之后再讨论机制。本文为方法选读与核对记录，已对照期刊、论文题录以及可见的摘要或相关方法段，没有把目录中的论文都计作全文精读。最后核查于 2026-12-23。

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

下列编号与 [record.md](../record.md) 对应。期刊分区帮助安排阅读顺序。方法是否能用，还要核对样本单位、任务、特征、统计对象与本实验是否匹配。E、M、S、I 依次索引脑电处理、矩阵分析、统计与结果解释。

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
