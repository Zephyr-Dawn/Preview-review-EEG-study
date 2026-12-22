# 预习、复习与课堂学习的 EEG 研究

研究学生听讲、回忆时如何加工图像和知识关系，以及这些加工与记忆、理解成绩的联系。当前处于论文阅读和分析方案讨论阶段，尚无本项目的实测结论。

| 接续工作 | 从这里打开 |
| --- | --- |
| 继续写个人笔记 | [record.md](record.md) |
| 阅读 Feng 等（2025） | [论文 PDF](<Feng 等 - 2025 - A Rapid Cortical Learning Process Supporting Students’ Knowledge Construction During Real Classroom.pdf>) · [期刊原文](https://doi.org/10.1002/advs.202416610) |
| 看论文图解、试算 RSA 和多重比较校正 | [实验一精读与检索.html](实验一精读与检索.html)，克隆到本地后用浏览器打开 |
| 核对方法、原文页码和检索式 | [实验一研究记录-AI交互记录.md](实验一研究记录-AI交互记录.md) |

## 当前进度

实验方案为同一学生参加三次。图片预习后先做 R1 遮挡图回忆，再做 R2 完整图讲授。无预习时先做 R3 讲授，再做 R4 回忆。图文预习对应 R5 回忆和 R6 讲授。H-only 和 HL 共用无预习流程，评价时点不同。

| 待比较 | 研究问题 |
| --- | --- |
| R2 与 R3 | 讲授前是否经历过预习和回忆 |
| R1 与 R4 | 自学后与听讲后的提取差异 |
| R5 与 R1 | 预习时增加文字对回忆的影响 |
| R6 与 R2 | 增加文字对随后听讲的影响 |

下次阅读先核对 Feng 图 5F、7A、7F。回忆期内部匹配和跨阶段匹配的报告值分别为 p = .030 和 .077。行为 pISC 衡量回忆内容的重叠，不能代替个人成绩。图 7D/E 的显著性仍待核实。个人笔记保留原有表述，复核意见见研究记录。

分析前还要确认逐图触发、讲解与题号的对应、重复呈现次数，以及静默回忆后有没有逐图作答。R4 在回忆后测之后。先检查 R2、R3 能否按讲解片段与题目对齐，再确定表征相似性分析（RSA）和统计方案。页面中的数字示例只用于演算。

## 两台电脑如何接续

Windows 主机负责采集资料、编写代码和运行分析。Mac 用于读论文、写 `record.md`、审阅代码和核对方案。两端共用 `main`。换电脑前先提交并推送，在另一端开工前先拉取。GitHub 同步已推送的文件，聊天上下文通过本页和研究记录衔接。

Mac 首次下载，在终端执行

```bash
git clone https://github.com/Zephyr-Dawn/Preview-review-EEG-study.git
cd Preview-review-EEG-study
open "实验一精读与检索.html"
```

以后在仓库目录开始工作时执行 `git pull --ff-only`。只改了个人笔记时，用以下命令保存进度。向 GitHub 推送需要该设备已登录有写权限的账号。

```bash
git add -- record.md
git diff --cached
git commit -m "更新实验一阅读笔记"
git push
```

如果两台电脑同时改了笔记，先保留两边修改再逐段合并，不要强推。给下一次会话留一句读到的图号、尚存疑问和下一步即可。

## 共享范围

这是公开仓库。只提交可公开的论文、阅读记录、方法讨论和不含真实数据的代码。原始演示稿、真实 EEG、被试信息、逐题记录、音视频、实验日志和数据衍生物仅在本地保存。建议将它们放在仓库之外或已忽略的 `local-only/` 下。

[.gitignore](.gitignore) 默认忽略新文件，放行当前材料、`notes/` 中的 Markdown，以及根目录、`analysis/`、`src/`、`scripts/`、`tests/` 下的常用源码。新增开放论文时，先核对分发许可及私人批注，再按具体文件名放行。提交前检查暂存区，已跟踪的文档和源码仍可能包含敏感内容。

论文及精读页中的论文图来自 Xiaodan Feng 等，*A Rapid Cortical Learning Process Supporting Students’ Knowledge Construction During Real Classroom Teaching*，Advanced Science 12, 2416610（2025），© 2025 The Authors，[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。论文 PDF 保持原样，页面按图框提取图 1–8。该许可仅指原文相应内容。
