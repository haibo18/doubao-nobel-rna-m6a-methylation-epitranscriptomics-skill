# m6A 可逆 RNA 甲基化与 RNA 表观遗传（epitranscriptomics）化学

- 日期 / date: 2026-12-07 07:11 (Asia/Shanghai)
- 学科 / field: Chemistry（化学生物学 / 核酸化学交叉）
- 状态 / status: Open — 形式化表述，未证明 / formal statement, NOT proved
- 主要研究者 / principal figure: Chuan He（何川，University of Chicago；HHMI Investigator）

## 研究背景

N6-甲基腺苷（m6A）是哺乳动物信使 RNA（mRNA）中最普遍的内部碱基修饰。m6A 作为一种可被酶写入、擦除并被特定蛋白识别的化学标签，构成了一层不改变核酸序列即可调控基因表达的表观遗传层级，该领域后来被称为 RNA 表观转录组（epitranscriptomics）。

2010 年前后，Chuan He 提出 RNA 上的化学修饰可以是可逆、受生化调控的，并能实时调节基因表达这一功能范式。2011 年，Jia、Fu、Zhao、Dai、Zheng、Yang、Yi、Lindahl、Yang 与 He 报道 FTO（fat mass and obesity-associated protein）是首个已知的 RNA 去甲基化酶，可氧化去除 m6A 上的甲基，由此确立了“可逆 RNA 甲基化”的概念。2012 年，Dominissini 等与 Meyer 等分别在转录组范围绘制出 m6A 图谱：m6A 位点在人鼠之间高度保守，富集于停密码子附近、3′ 非翻译区与长内部外显子。2014 年，Liu 等鉴定出 METTL3–METTL14 复合体介导核内 RNA 的 N6-腺苷甲基化（writer 核心）；Wang 等报道 m6A 依赖性的 mRNA 稳定性调控；YTHDF2 被鉴定为首个 m6A 阅读蛋白（reader）。

在酶学层级上，writer 以 S-腺苷甲硫氨酸（SAM）为甲基供体沉积甲基；eraser（FTO、ALKBH5 等）以 α-酮戊二酸、Fe(II) 与分子氧为辅因子氧化去甲基化；reader（YTH 结构域家族等）识别修饰位点并影响 mRNA 命运（稳定性、翻译效率、剪接与转运）。该方向横跨核酸化学、酶催化、表观遗传与分子生物学，是近年化学生物学中高引用、高影响力的主线之一。

Chuan He 现为芝加哥大学 John T. Wilson 杰出服务讲席教授、霍华德·休斯医学研究所（HHMI）研究员；2023 年获 Wolf Prize in Chemistry，并获 2023 Tetrahedron Prize for Creativity in Bioorganic and Medicinal Chemistry、Paul Marks Prize for Cancer Research，2026 年当选美国国家科学院院士。

## 待解命题

本仓库把该方向抽象为一个开放目标（open goal）：在给定转录组上下文、writer/eraser/reader 酶活条件与辅助因子（SAM、α-KG、Fe(II)、O2）浓度下，刻画 m6A 位点的沉积、去除与识别所遵循的化学动力学与调控层级，并界定哪些调控结论可从酶学机制推出、哪些仍依赖转录组与细胞环境。

形式化占位命题见 Topic.lean 中的 candidateStatement；当前为 True 占位，theorem candidate 以 sorry 标记为未完成证明。

## 预期贡献

- 厘清甲基转移酶/去甲基化酶/阅读蛋白三类机器在 m6A 动态循环中的化学分工与计量关系。
- 为 m6A 失调相关疾病（如部分子宫内膜癌、急性髓系白血病、胶质母细胞瘤等肿瘤模型中报道的异常）提供以酶化学为基础的机制解释框架。
- 支撑 RNA 修饰检测与测绘方法学（抗体富集、位点定量）以及靶向 m6A 效应物的候选药物开发。

## 应用场景与方法/工艺要点

- 疾病机制与靶点：在肿瘤与发育模型中比较 writer/eraser/reader 表达或酶活异常对 m6A 谱与 mRNA 命运的影响，识别可干预节点。
- 酶活测定：SAM 依赖的甲基转移反应、α-KG/Fe(II)/O2 依赖的氧化去甲基化反应的体外重组与动力学测定。
- 转录组测绘：抗体介导的 m6A 富集配合高通量测序（m6A-seq 类流程），在保留位点坐标的条件下定量修饰分布。
- 阅读蛋白鉴定：体外结合实验与结构表征，测定 reader 对 m6A 修饰与未修饰 RNA 基序的结合偏好。

> 上述为方法学与研究场景描述；本仓库不代表任何已上市药物、成熟生产线或已验证的临床工艺。

## 局限与风险

- “有望获奖”是基于公开研究热度、引文影响力与既有里程碑/荣誉的选题判断，不构成获奖预测，也不代表本仓库提出了原创科研成果。
- m6A 功能研究中存在抗体特异性、位点定量噪声、体外酶活与体内生理状态差异等争议；部分生物学结论在不同细胞类型与模型间尚未完全一致。
- 该方向处于化学、化学生物学与生理学/医学的交叉地带，奖项归属类别存在不确定性。
- 云端环境未安装 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过；Topic.lean 中的 sorry 不代表已完成证明，文件未在云端编译验证。
- 本仓库不存储、不提交任何凭证、token 或密码。

## 关键资料 References

- Chuan He 课题组（芝加哥大学化学系，RNA methylation 页）：https://chemistry.uchicago.edu/chuan-he
- Dominissini D. et al., Topology of the human and mouse m6A RNA methylomes revealed by m6A-seq, Nature 485:201–206 (2012)：https://www.nature.com/articles/nature11112/
- Song 等，Chemical Biology of Nucleic Acid Modifications — Celebrating the Groundbreaking Contributions of Chuan He, Israel Journal of Chemistry (2024)：https://onlinelibrary.wiley.com/doi/full/10.1002/ijch.202400036
- 芝加哥大学：Chuan He 当选美国国家科学院院士（2026，含荣誉与里程碑概述）：https://chemistry.uchicago.edu/news/university-chicago-chemist-chuan-he-elected-national-academy-sciences
- ChemistryViews：2023 Wolf Prize in Chemistry Announced（Chuan He / Hiroaki Suga / Jeffery W. Kelly）：https://www.chemistryviews.org/2023_wolf_prize_in_chemistry_announced
- RNA N6-methyladenosine methylation in post-transcriptional gene expression regulation（writer/eraser/reader 综述，PMC）：https://pmc.ncbi.nlm.nih.gov/articles/PMC4511210/
- m6A Modification in Coding and Non-coding RNAs: Roles and Therapeutic Implications in Cancer, Cancer Cell：https://www.cell.com/cancer-cell/fulltext/S1535-6108(20)30093-3

## 仓库结构

- README.md：中文摘要（本文件）
- README.en.md：英文摘要，与中文章节逐条对齐
- Topic.lean：Lean 4 开放命题 stub（namespace NobelDaily）
- lakefile.toml：Lake 工程配置，默认目标与 lean_lib 名为 NobelDaily
- lean-toolchain：Lean 工具链版本
- .gitignore：忽略构建产物与清单文件
- CHANGELOG.md：版本变更记录（中英双语）

## 许可 / License

本仓库内容采用 Apache-2.0 许可证。参考文献的著作权归原作者与出版方所有。
