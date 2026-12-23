# 实验一 · 预习、回忆与课堂理解的五个方法问题

| 具体研究中的方法问题 | 抽象后的通用方法问题 | 可以借鉴的学科 |
| --- | --- | --- |
| 1. 预习、回忆时序和加文字的作用能否分开？ | 多项干预同时变化，如何识别单个成分的贡献？ | 教学设计、临床试验、因果推断 |
| 2. 如何区分记住图中要素、理解关系和迁移应用？ | 如何用不同任务验证相近概念确实可区分？ | 教育测量、阅读心理学、工程教育 |
| 3. 遮挡图下的脑电和重构图反映了哪些信息？ | 当外部输入和内部状态都能解释观测值，如何区分来源？ | 视觉科学、记忆研究、计算机视觉 |
| 4. 哪一段听讲活动与哪一条知识的掌握有关？ | 怎样把连续过程与稍后发生的离散结果对应起来？ | 叙事认知、学习分析、过程评价 |
| 5. 换一批学生或机制图后，发现还成立吗？ | 如何对人员、材料两类变异做抽样、推断与验证？ | 心理语言学、实验统计、机器学习 |

**建议优先读第 2、3 问。** 假如学生只记住了箭头的位置，换个版式后还能推断下游变化吗？如果不能，那么即使重构图很像，也缺少学生理解了机制的证据。

2026-12-23 核对。设计判断依据[研究手记](../record.md)和[实验一流程](https://github.com/Zephyr-Dawn/Preview-review-EEG-study/blob/main/README.md)。下列论文按题录、摘要或相关原文段落核验，题名链接到 DOI 或会议原文。每篇先说明原研究的做法，再说明可借鉴之处。迁移建议尚未在本项目中验证。

## 1. 现有比较能把哪些教学因素分开？

**已有与缺口。** 三次被试内流程已有四组对比。无预习流程到讲授后测是 H-only，继续回忆后是 HL，两者共享前半程。R2 对 R3 同时改变预习、讲前回忆、测试经历和图片熟悉度。R1 对 R4 还改变了学习来源。它们适合比较整套经历，难以单独判断回忆早晚的作用。R5 对 R1、R6 对 R2 较适合研究加文字的影响，但文字若额外提供了因果关系，差别就包含信息量。

**要学的方法。** 临床多成分干预用析因设计区分成分及交互，用等时长的主动对照排除额外练习机会。多媒体教学研究比较文字重复图意和补充新信息的不同效果。若关注讲前和讲后回忆，关键是两边先有可比的学习经历。首次接触前猜题与预习后的提取是不同任务。

**检索词**　析因设计、提取练习时序、图文冗余效应 · `factorial design` · `retrieval practice timing` · `pretesting vs posttesting` · `diagram text redundancy`

- Bart G. Schutte、Tristan H. S. de Jonge、Emmy Müller、Margot van Wermeskerken（2026）。[When to Quiz in Instructional Videos? Effects on Learning and Self-Regulated Learning in Secondary Education](https://doi.org/10.1002/acp.70299)。对照视频前测、后测与不测，并考察反馈及测过和未测过的内容。可借鉴其对照逻辑，判断收益是否局限于练过的题。
- Paul Chandler、John Sweller（1991）。[Cognitive Load Theory and the Format of Instruction](https://doi.org/10.1207/s1532690xci0804_2)。实验 5 比较单独血液循环图、图文分开及图文整合，实验 6 改变图能否独立读懂。可据此判断 LH+T 的文字究竟重复了什么、补充了什么。

## 2. 记住与理解怎样分别测量？

**已有与缺口。** 每次 18 题，记忆、理解、应用各 6 题。分类已定，题目是否需要不同的认知活动还要看题干、选项和重复程度。图文预习后的前测已经受过预习影响，用它作起点得到的是后续课堂增益。

**要学的方法。** 教育测量用区分效度检验不同分数是否反映不同能力。阅读研究分开测事实回忆和跨句推理，工程教育用新情境诊断考查迁移。例如同一条因果链分别问“出现过什么节点”“改变上游会怎样，为什么”“换一个系统还能否判断故障”。要论证理解比记忆更受益，需直接比较两类题的增益差，不能只看哪一类显著。

**检索词**　区分效度、因果链理解、推理题、学习迁移 · `discriminant validity` · `causal diagram comprehension` · `inferential questions` · `transfer of learning`

- Matthew T. McCrudden、Gregory Schraw、Stephen Lehman、Anne Poliquin（2007）。[The effect of causal diagrams on text learning](https://doi.org/10.1016/j.cedpsych.2005.11.002)。实验 1 分开测科学文本的主要观点记忆和五条因果序列的理解。最适合借鉴同一材料分别评价“记住节点”和“理解作用路径”的思路。
- Andrew C. Butler（2010）。[Repeated testing produces superior transfer of learning relative to repeated studying](https://doi.org/10.1037/a0019902)。一周后的测验跨实验分别采用原题、同领域新推理题和跨领域推理题。可用新问题判断学生能否迁移，避免重复作答带来的熟悉感被解释成理解。

## 3. 怎样分开视觉输入、记忆提取和知识关系？

**已有与缺口。** 手记提出用表征相似性分析（RSA）比较图像外观、知识关系与脑电模式。如果图形越像的材料恰好机制也越像，仅靠偏相关很难分开两种解释。遮挡面积相同也可能留下完全不同的线索。缺少独立补答时，不能确认学生在静默回忆中补对了哪条关系。

**要学的方法。** 视觉科学用交叉刺激设计，让外观和概念给出不同预测，例如换版式保留机制，或保留版式改变箭头。记忆研究改变提取线索与学习材料的重叠程度，检验学习时的脑活动模式是否再现。计算机视觉分层评价重构质量。迁移到机制图时，可分别看外观、节点和有向关系，再用独立推理题检验理解。

**检索词**　线索重叠、神经模式再现、表征相似性分析、重构评价 · `cue overlap` · `neural pattern reinstatement` · `shape category dissociation RSA` · `image reconstruction metrics`

- Stefania Bracci、Hans Op de Beeck（2016）。[Dissociations and Associations between Shape and Category Representations in the Two Visual Pathways](https://doi.org/10.1523/JNEUROSCI.2314-15.2016)。用 54 张图把形状与类别交叉，再比较各自与脑活动的对应。可将这两个维度换成版式与机制关系。
- Arianna Moccia、Matthew Plummer、Ivor Simpson、Alexa M. Morcom（2025）。[The Effects of External Cue Overlap and Internal Goals on Selective Memory Retrieval as Revealed by Electroencephalographic (EEG) Neural Pattern Reinstatement](https://doi.org/10.1111/ejn.70194)。两个实验分别用文字和线描图提示回忆，考察学习期模式的再现。可借鉴到 R3 → R4，检验看得见的部分能否解释跨阶段相似。R1 → R2、R5 → R6 顺序相反。
- Paul Scotti、Atmadeep Banerjee、Jimmie Goode、Stepan Shabalin、Alex Nguyen、Ethan Cohen、Aidan Dempster、Nathalie Verlinde、Elad Yundler、David Weisberg、Kenneth A. Norman、Tanishq Abraham（2023）。[Reconstructing the Mind's Eye: fMRI-to-Image with Contrastive Learning and Diffusion Priors](https://proceedings.neurips.cc/paper_files/paper/2023/hash/4ddab70bf41ffe5d423840644d3357f4-Abstract-Conference.html)。表 1 分开评价低层图像相似、高层特征和图像检索。可借鉴其评价分层，另加机制图关系方向的正确性。该文用功能磁共振重构看过的图像，不能据此推定 EEG 可以重构理解。

## 4. 如何把讲解过程与学习结果对上？

**已有与缺口。** 已计划同步音频、画面和切图时间。换页和知识转换可以发生在不同时间，一道理解题也可能需要多个片段。R4 位于回忆后测之后，不能解释为对这次已完成测验的前瞻预测。

**要学的方法。** 叙事认知比较人工标注的事件边界与数据识别的事件边界。学习分析把过程记录与逐题表现匹配。后续记忆范式比较当时的活动与稍后能否答对。更有辨别力的问题是，某段脑电与对应题目的联系，是否强于它和其他题目的联系？这样的对应能支持内容特异的关联，单凭它仍难确认因果中介。

**检索词**　知识事件分段、后续记忆效应、逐题学习结果 · `event segmentation` · `subsequent memory effect` · `lecture EEG question-level learning`

- Ido Davidesco、Emma Laurent、Henry Valk、Tessa West、Catherine Milne、David Poeppel、Suzanne Dikker（2023）。[The Temporal Dynamics of Brain-to-Brain Synchrony Between Students and Teachers Predict Learning Outcomes](https://doi.org/10.1177/09567976231163872)。图 3 根据逐字稿为每道题定位相关讲授片段，区分听讲前后作答情况。适合先核对 R2、R3 的讲解片段与题号。原文的师生同步分析另需教师数据。
- Christopher Baldassano、Janice Chen、Asieh Zadbood、Jonathan W. Pillow、Uri Hasson、Kenneth A. Norman（2017）。[Discovering Event Structure in Continuous Narrative Perception and Memory](https://doi.org/10.1016/j.neuron.2017.06.041)。从连续脑活动中识别事件，并研究其在自由回忆中的重现。可借鉴独立界定事件的思路，检验教学分段与学生加工是否对应。

## 5. 结论可以推广到哪些学生和材料？

**已有与缺口。** 计划 8–10 人预实验、正式暂定 24 人，材料与顺序平衡。即使每名学生完成三次，独立学生仍是 24 人。还缺能独立抽取的机制图数量、材料轮换方式和主要效应的预期大小，目前无法判断 24 人是否够用。

**要学的方法。** 心理语言学把读者和句子都视为抽样来源，交叉随机效应模型分别考虑人与材料的差异。实验统计用双重抽样的功效分析评估人数和材料数。机器学习按学生或材料留出验证，区分对新学生、新图以及两者都新的推广。

**检索词**　被试与材料交叉随机效应、刺激抽样、跨被试泛化 · `crossed random effects` · `stimulus sampling statistical power` · `two-factor bootstrap RSA` · `cross-subject generalization`

- Jacob Westfall、David A. Kenny、Charles M. Judd（2014）。[Statistical power and optimal design in experiments in which samples of participants respond to samples of stimuli](https://doi.org/10.1037/xge0000014)。比较五种人和刺激共同抽样的设计。可用来考虑增加受试者和增加独立机制图各能减少哪类不确定性。
- Heiko H. Schütt、Alexander D. Kipnis、Jörn Diedrichsen、Nikolaus Kriegeskorte（2023）。[Statistical inference on representational geometries](https://doi.org/10.7554/eLife.82566)。研究同时涉及新被试和新刺激的模型验证与不确定性估计。适合判断知识关系模型能否推广，避免把同一材料的相邻时间窗当成新图。

---

设计核对工具参考文献（不计入 11 篇选读）为 Timothy Kassis、Vinayak Agarwal、Yuhuan He、Darshil Patel、Aubrey M. Brueckner（2026），[Scientific Agent Skills: A Library of Procedural Knowledge for Research Agents](https://doi.org/10.48550/arXiv.2609.00065)，v2。

## 我的注解
