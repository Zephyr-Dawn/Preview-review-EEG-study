# 实验一 · 研究手记

[研究目的](#研究目的) · [文献支持](#文献支持) · [EEG 处理](#eeg-处理) · [RSA 表征相似性分析](#rsa-表征相似性分析) · [统计分析](#统计分析)

## 研究目的

### 探究问题

**一、对教学方式影响的探究**：（什么时候预习、复习）

- **R2 vs R3**，比较预习 + 回忆后讲授和直接讲授对视觉及语义神经表征的影响；
- **R1 vs R4**，比较讲授前回忆与讲授后回忆下，图像记忆提取与知识表征的差异；

**二、对预习材料影响的探究**：（怎么预习）

- **R5 vs R1**，比较单独图片预习与图文预习对记忆提取以及知识关系重建的影响；
- **R6 vs R2**，比较单独图片预习与图文预习对讲授过程中知识表征与建构的影响；

### 文献支持

> Feng 等（2025） · [A Rapid Cortical Learning Process Supporting Students’ Knowledge Construction During Real Classroom Teaching](https://doi.org/10.1002/advs.202416610)

**实验条件**　LH vs H-only vs HL

- **LH**（混合式教学，预习 + 回忆 + 讲授，文献中指示低结构化 → 高结构化教学）
- **H-only**（无预习直接讲授，文献中指示仅依赖高结构化教学）
- **HL**（无预习但讲授后回忆，复习）

**文献展示研究结果**

- LH 组学习效果 > H-only 组
- LH 组学习效果 ≈ HL 组

**文献 RSA 分析主要结论**

1. LH 组知识结构主要在 MFC（额中皮层）表征，H-only 组知识结构主要在 TPJ（右侧颞顶联合区）表征；
2. LH 组 MFC 中发现显著边界效应反转，H-only 组 TPJ 发现显著边界效应——LH 组进行知识重构；
3. LH 组 MFC 在回忆阶段与讲授阶段的知识结构显著正相关；HL 组讲授阶段 TPJ 与回忆阶段 MFC 知识表征显著正相关——教学阶段相互促进

**pISC 分析结论**

LH 组行为 pISC 与 MFC pISC 负相关，学生之间学习知识的重构方式不同 → 学习表现好

## 数据处理方法

[方法图解](notes/EEG-methods.md#方法图解) · [方法文献](notes/EEG-methods.md#方法依据) · [检索式](notes/EEG-methods.md#检索式)

### EEG 处理

**行为分析**

> Feng 等（2025）图 1 · [A Rapid Cortical Learning Process Supporting Students’ Knowledge Construction During Real Classroom Teaching](https://doi.org/10.1002/advs.202416610)

**EEG 频谱与时频分析**

> Keil 等（2022） · [Recommendations and publication guidelines for studies using frequency domain and time‐frequency domain analyses of neural time series](https://doi.org/10.1111/psyp.14052)

**额中 θ 功率** —— 记忆加工与认知控制相关活动

> Herweg 等（2020） · [Theta Oscillations in Human Memory](https://doi.org/10.1016/j.tics.2019.12.006)
>
> Cavanagh 与 Frank（2014） · [Frontal theta as a mechanism for cognitive control](https://doi.org/10.1016/j.tics.2014.04.012)

**顶枕区 α 功率** —— 视觉加工与注意力变化

> Klimesch（2012） · [Alpha-band oscillations, attention, and controlled access to stored information](https://doi.org/10.1016/j.tics.2012.10.007)

**事件相关点位 ERP**

> Clayson 与 Miller（2017） · [Psychometric considerations in the measurement of event-related brain potentials: Guidelines for measurement and reporting](https://doi.org/10.1016/j.ijpsycho.2016.09.005)

**脑活动与成绩的关联性**

> Davidesco 等（2023）图 3 · [The Temporal Dynamics of Brain-to-Brain Synchrony Between Students and Teachers Predict Learning Outcomes](https://doi.org/10.1177/09567976231163872)

### RSA 表征相似性分析

> Nili 等（2014） · [A Toolbox for Representational Similarity Analysis](https://doi.org/10.1371/journal.pcbi.1003553)

根据图片视觉特征、知识节点及逻辑关系分别构建 **视觉 RDM** 和 **知识 RDM**。

> Bracci 与 Op de Beeck（2016） · [Dissociations and Associations between Shape and Category Representations in the Two Visual Pathways](https://doi.org/10.1523/JNEUROSCI.2314-15.2016)
>
> Feng 等（2025）图 2 · [A Rapid Cortical Learning Process Supporting Students’ Knowledge Construction During Real Classroom Teaching](https://doi.org/10.1002/advs.202416610)

**Q：我最后拿到的数据是只有脑电的EEG数据，还是会有关于图片、视觉的数据？我只能构建EEG RDM还是可以构建出视觉、知识RDM进行综合分析？**

提取各知识事件对应的多通道 EEG 特征，计算事件间的相关距离，构建 **EEG RDM**。

> Weber 等（2024） · [Correlates of implicit semantic processing as revealed by representational similarity analysis applied to EEG](https://doi.org/10.1016/j.isci.2024.111149)

采用 **Spearman 偏相关分析**，控制视觉差异后计算 EEG 与知识关系的表征相似性，反向计算视觉表征指标。

> Liu 等（2023） · [Seeking the neural representation of statistical properties in print during implicit processing of visual words](https://doi.org/10.1038/s41539-023-00209-3)
>
> Kim 等（2026）图 3 · [Disentangling objects' contextual associations from perceptual and conceptual attributes using time-resolved neural decoding](https://doi.org/10.1167/jov.26.8.2)

### 统计分析

**配对 t 检验 / 配对置换检验**：比较同一被试不同实验条件下的 EEG 指标和 RSA 系数。

> Lakens（2013） · [Calculating and reporting effect sizes to facilitate cumulative science: a practical primer for t-tests and ANOVAs](https://doi.org/10.3389/fpsyg.2013.00863)
>
> Winkler 等（2014） · [Permutation inference for the general linear model](https://doi.org/10.1016/j.neuroimage.2014.01.060)

**二项逻辑混合效应模型 GLMM**：分析教学条件、测验时点及题型对逐题作答正确率的影响。

> Jaeger（2008） · [Categorical data analysis: Away from ANOVAs (transformation or not) and towards logit mixed models](https://doi.org/10.1016/j.jml.2007.11.007)

**线性混合效应模型 LME**：分析教学条件对连续型脑电指标的影响，考虑被试、材料及实验场次差异。

> Baayen 等（2008） · [Mixed-effects modeling with crossed random effects for subjects and items](https://doi.org/10.1016/j.jml.2007.12.005)

**基于簇的置换检验**：分析多电极、时间和频率维度上的条件差异。

> Maris 与 Oostenveld（2007） · [Nonparametric statistical testing of EEG- and MEG-data](https://doi.org/10.1016/j.jneumeth.2007.03.024)

**RSA 偏相关分析**：区分视觉特征与知识关系对脑电表征的独立贡献。

> Kim 等（2026）图 3 · [Disentangling objects' contextual associations from perceptual and conceptual attributes using time-resolved neural decoding](https://doi.org/10.1167/jov.26.8.2)

**多重比较校正**：预设主要对比采用 Holm 校正，大规模探索性检验采用 BH-FDR 校正。

> Holm（1979） · [A Simple Sequentially Rejective Multiple Test Procedure](https://www.jstor.org/stable/4615733)
>
> Benjamini 与 Hochberg（1995） · [Controlling the False Discovery Rate: A Practical and Powerful Approach to Multiple Testing](https://doi.org/10.1111/j.2517-6161.1995.tb02031.x)
