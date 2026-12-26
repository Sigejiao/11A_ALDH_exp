# ALDH2 实验笔记

## 0. 实验对象

### 0.1 乙醇代谢

乙醇 — ADH → 乙醛 — ALDH2 → 乙酸

- ADH：Alcohol dehydrogenase，乙醇脱氢酶。
  - 功能：催化乙醇氧化为乙醛。
  - 同缩写：Antidiuretic hormone（抗利尿激素），调节人体水分平衡，不催化乙醇氧化。
- ALDH2：Aldehyde dehydrogenase 2，乙醛脱氢酶 2。
  - 功能：催化乙醛氧化为乙酸。
  - 定位：线粒体基质；是乙醇代谢产生乙醛的主要清除酶。
- ALDH1A1（常称 ALDH1）：Aldehyde dehydrogenase 1 family member A1，醛脱氢酶 1A1。
  - 定位：细胞质基质；由 9 号染色体上的 ALDH1A1 基因编码。
  - 功能：辅助氧化乙醛

参考：[NCBI ALDH1A1](https://www.ncbi.nlm.nih.gov/gene/216)、[ALDH 家族综述](https://pmc.ncbi.nlm.nih.gov/articles/PMC4128326/)。

### 0.2 ALDH2 rs671

- SNP：Single nucleotide polymorphism，单核苷酸多态性。
- rs671：dbSNP 中用于识别该变异的编号。
- 参考转录本：NM_000690.4。
  - NCBI RefSeq 成熟 mRNA 参考序列编号；.4 为序列版本号。
  - 成熟 mRNA 经过剪接，不能把其序号直接当成基因组 DNA 坐标。
- 编码序列变异：c.1510G>A。
  - c. 表示编码 DNA 坐标；以翻译起始密码子 ATG 的 A 为 c.1。
  - 第 1510 位由 G 变为 A。
- 氨基酸变异：p.Glu504Lys。
  - p. 表示蛋白质，Glu（谷氨酸）变为 Lys（赖氨酸）。
  - 1510 = 3 × 503 + 1，对应第 504 个密码子的第一位；GAA/GAG → AAA/AAG。
- GRCh38 参考基因组位置：chr12:111803962。
  - GRCh38 是参考基因组版本；chr12 为 12 号染色体。
  - 基因组坐标用于定位目标位点及其两侧 DNA，引物设计应以基因组 DNA 而非成熟 mRNA 为模板。
- 基因型：
  - GG：野生型纯合，通常酶活性正常。
  - GA：杂合，通常酶活性显著降低。
  - AA：变异型纯合，通常酶活性极低。

基因型不能单独决定饮酒反应或安全饮酒量。

#### rs671 与其他 ALDH2 变异

- rs671 是东亚人群中常见且研究充分的 ALDH2 功能变异，并非唯一变异。
- ClinVar 收录变异与临床意义的提交记录；dbSNP 收录短遗传变异。数据库中有记录不等于该变异影响酶活性，且同一变异可有多个提交记录。
- 同一 SNP 只限定特定位点的等位基因，并不保证其他位点或周围序列相同。Haplotype（单倍型）：同一条染色体上多个遗传变异的组合。
- ClinVar 的 SCV（单次提交）、RCV（同一变异与条件的汇总）、VCV（同一变异的汇总）不是不同的 DNA 变异；多个独立观察或提交可提供重复验证、频率统计与不同功能解释。ClinVar 提交可以是汇总观察、个案观察或功能实验，并不必然包含每个人的完整 DNA 序列。
  - 参考：[ClinVar 数据模型](https://www.ncbi.nlm.nih.gov/clinvar/docs/data_model/)。
- 2024 年研究报告其他可影响 ALDH2 催化功能的变异：rs747096195（p.Arg101Gly）、rs190764869（p.Arg114Trp）。
- 普通 PCR + Sanger 的分析范围是成功扩增并获得高质量测序的片段，可同时看到片段内其他可辨识变异；不能排除片段外的变异、等位基因脱落或普通 Sanger 不适合识别的结构变异。
- 若扩大检测目标，可比较多位点分型、多个编码外显子测序及更广范围的基因测序；后者必须明确覆盖区域与可识别的变异类型。现有实验仍以 rs671 为目标，尚未决定扩大范围。

参考：[ClinVar 数据库说明](https://www.ncbi.nlm.nih.gov/clinvar/intro/)、[Rwere et al., 2024](https://pubmed.ncbi.nlm.nih.gov/39075523/)。

参考：[NCBI ClinVar](https://www.ncbi.nlm.nih.gov/clinvar/variation/18390/?term=rs671)。

#### NCBI 序列浏览

- Graphics：图形化展示参考序列及功能注释（基因、蛋白质编码区域、外显子、功能结构域、修饰和已知变异）。横轴属于当前序列记录的坐标体系。
- FASTA：标题行（> 开头）及原始核苷酸序列；参考 mRNA 一般用 T 表示 U。
- GenBank：包含序列身份、FEATURES 注释（如 CDS、exon）和 ORIGIN 原始序列。
- 在 Graphics 中使用 Zoom to Sequence（A/T/G/C 图标）或放大所选区间可查看单个碱基。
- NM_000690.4 为成熟 mRNA 参考序列，含 UTR 而不含已剪除的内含子；转录本坐标不等于 c. 编码坐标或染色体坐标。基因组 DNA PCR 应在基因组参考序列中查看 rs671 两侧序列，不能直接将剪接后的 mRNA 当作实际模板。

参考：[NCBI NM_000690.4](https://www.ncbi.nlm.nih.gov/nucleotide/NM_000690.4)、[Sequence Viewer 操作指南](https://www.ncbi.nlm.nih.gov/tools/sviewer/navigation/)。

## 1. 取样

- 口腔上皮细胞：含有细胞核及基因组 DNA。
- 无菌口腔拭子：采集细胞样本。

## 2. 基因组 DNA 提取

目的：从细胞中释放 DNA，与其他细胞成分分离，减少 PCR 抑制物。与 PCR 的目标片段复制不同。

### 2.1 硅胶膜离心柱法（主路线）

#### 结合、洗涤、洗脱

- Lysis（裂解）：破坏细胞和细胞核，释放 DNA。
- Binding（结合）：离液盐及醇改变水合状态、离子环境，促进 DNA 吸附在硅胶膜上。
  - DNA 与硅胶膜表面通常均带负电。
  - 离心柱通过固相吸附分离 DNA，并非单纯依赖滤孔尺寸。
- Washing（洗涤）：去除残余蛋白质、盐和其他杂质。
- Elution（洗脱）：改变溶液环境，使 DNA 离开硅胶膜、进入溶液。

#### Proteinase K

- 英文：Proteinase K。
- 中文：蛋白酶 K。
- 功能：水解蛋白质，包括部分核酸酶。
- 是否需要：取决于具体提取方法及试剂盒。

### 2.2 TRIzol 法（其他路线）

- 原理：有机相分离。
- 主要成分：苯酚、异硫氰酸胍等。
  - 使蛋白质变性、抑制核酸酶，因此不一定另加蛋白酶 K。
- 经典酸性体系相分离：
  - 上层水相：主要为 RNA。
  - 中间相：富含 DNA。
  - 下层有机相：蛋白质及部分 DNA。
- 主要用于 RNA 提取，也可通过相应方法回收 DNA。
- 此前操作中使用的实际试剂及核酸类别待核实。
- 有危险化学品和废液处置要求。

### 2.3 Chelex 法（其他路线）

- Chelex：螯合树脂。
- 功能：结合多价金属离子，抑制部分依赖金属离子的核酸酶。
- 结合细胞裂解等过程获得粗提 DNA。
- 残留树脂可能螯合 PCR 所需的 Mg²⁺。

### 2.4 其他提取方法

| 方法 | 原理 | 特点 |
|---|---|---|
| 加热粗裂解 | 裂解、热变性 | 杂质可能抑制 PCR |
| 磁珠法 | 磁性固相吸附 | 适合批量处理、自动化 |

## 3. PCR 扩增

- PCR：Polymerase chain reaction，聚合酶链式反应。
- 功能：选择性扩增包含 rs671 的目标 DNA 片段。

### 3.1 反应体系

#### Taq DNA polymerase

- 中文：Taq DNA 聚合酶。
- 来源：*Thermus aquaticus*（嗜热水生栖热菌）。
- 功能：催化 DNA 链延伸；耐热。

#### Taq PCR Master Mix

通用 PCR 成分的预混液。

| 组分 | 功能 |
|---|---|
| Taq DNA polymerase | DNA 链合成 |
| dNTP（dATP、dTTP、dGTP、dCTP） | DNA 合成原料 |
| Mg²⁺ | 聚合酶辅助因子 |
| Buffer（缓冲体系） | 维持适宜的 pH、离子环境 |
| 稳定剂 | 维持酶活性 |

- 2× Master Mix：浓度为工作浓度的两倍，最终反应体系为 1×。
- 通常不包含模板 DNA、目标特异性引物。
- Dye Plus 等含上样指示染料的产品：指示染料不等于用于观察 DNA 的核酸染料。

### 3.2 Primer（引物）

- 人工合成的短链 DNA。
- Forward primer（正向引物）和 reverse primer（反向引物）：互补结合于目标区域两侧，限定扩增片段。
- 本实验需使 rs671 位于扩增区域内部。

#### 两条引物如何限定扩增范围

- 聚合酶由引物 3′ 端延伸，沿模板合成 5′→3′ 的新链，不会在对侧引物坐标自动停止。
- 第一轮：两条引物分别产生一端确定、可能越过目标区另一端的新链。
- 第二轮：第一轮新链作为模板，复制至其由上一轮引物限定的末端，出现两端确定的单链。
- 第三轮起：两端由引物限定的双链产物形成并指数扩增，逐渐占优势。
- 理论上也可选择整个基因两侧的引物进行扩增，但基因组 DNA 含内含子，长片段扩增需要适合的聚合酶和条件；引物限定的扩增范围与基因边界没有必然关系。

#### 引物设计

- 从参考基因组定位目标位点。
- 检查引物与目标区域的特异性，避免常见变异干扰引物结合。
- 工具：[NCBI Primer-BLAST](https://www.ncbi.nlm.nih.gov/tools/primer-blast/)。
- 可查找文献中已经验证的引物，但不能直接假定通用现货适用。
- 待确定：引物序列、片段长度、退火条件。
- 委托设计：明确物种（人）、模板（基因组 DNA）、目标（ALDH2 rs671）、参考版本（GRCh38 chr12:111803962 G>A）、用途（普通 PCR 扩增后 Sanger 分型，需同时扩增 G/A 两种等位基因）。询问正反向引物序列、预期片段大小、目标在片段中的位置及建议退火条件；设计与单纯合成是不同服务。

#### 引物合成与 OD

- OD：Optical density，光密度。
- 核酸吸收测量通常使用 260 nm 波长；合成寡核苷酸的 OD 量与吸光度、体积有关。
- 不同核苷酸序列的消光系数不同，OD 与 nmol 的换算依赖序列。
- 询价时关注 OD、nmol、碱基数、最低合成量、纯化级别。General Bio 的实际计价规则待核实。

### 3.3 温度循环

| 阶段 | 典型温度 | 功能 |
|---|---:|---|
| Denaturation（变性） | 约 95 ℃ | 双链 DNA 解离 |
| Annealing（退火） | 常见 55–65 ℃ | 引物与模板互补结合 |
| Extension（延伸） | 常见约 72 ℃ | Taq 聚合酶合成新链 |

温度为原理示例，不是本实验已验证参数。

#### PCR 仪（主路线）

可编程温度循环装置；控制反应体系温度，通常配有加热盖。

#### 恒温水浴（其他路线）

多个恒温水浴在原理上可以模拟温度循环，但热传递延迟、稳定性、人工转移、蒸发冷凝影响可靠性。

## 4. 琼脂糖凝胶电泳

### 4.1 原理与材料

- Agarose gel（琼脂糖凝胶）：DNA 分离介质。
- 电泳槽、电源：产生电场，带负电的 DNA 向正极迁移；在凝胶中按片段长度分离。
- DNA Marker：已知长度的 DNA 片段混合物，用于判断产物长度。
- TAE/TBE：提供导电和缓冲环境。
- 核酸染料：与核酸结合，提供可观察信号。
- 凝胶成像仪、蓝光透射仪：激发兼容染料并观察条带；与电泳仪功能不同。

### 4.2 PCR 产物验证

- 取少量 PCR 产物电泳，保留剩余产物用于纯化、测序。
- 普通电泳验证预期大小的条带，不直接区分 rs671 的 GG、GA、AA。
  - rs671 是单碱基替换，普通 PCR 产物长度相同。
- 出现异常条带时需排查非特异性扩增，不能直接判型。

## 5. PCR 产物纯化

- 功能：去除残余引物、游离 dNTP 等测序干扰物。
- 单一清晰条带：适当方法纯化 PCR 产物。
- 非特异性条带：排查 PCR，必要时进行目标凝胶条带回收纯化。
- 可由第三方测序机构完成。

## 6. Sanger 测序

- Sanger sequencing：Sanger 测序（双脱氧链终止测序）。
- 正向、反向测序分别使用一个测序引物、完成两次独立反应；不是同一反应同时加入两个引物。
- 输出：DNA 碱基序列、原始测序峰图（如 .ab1）。

参考：[Yale PCR 产物直接测序](https://research.yale.edu/cores/keck-dna/direct-sequencing-pcr-products)、[Cornell 测序常见问题](https://www.biotech.cornell.edu/core-facilities-brc/facilities/genomics-facility/qc-troubleshooting/sanger-sequencing)。

## 7. 序列比对与基因分型

### 7.1 Sanger 峰图判读（主路线）

| 基因型 | 编码方向峰图 | 反向链峰图 |
|---|---|---|
| GG | G 单峰 | C 单峰 |
| GA | G/A 重叠峰 | C/T 重叠峰 |
| AA | A 单峰 | T 单峰 |

- 比对参考序列时统一参考链方向。
- 关注目标位点及周围序列质量、双向结果一致性。
- 污染、非特异性扩增、等位基因脱落可能影响结果；低质量峰图不能强行分型。

### 7.2 其他分型路线

#### PCR-RFLP

- PCR–Restriction fragment length polymorphism，PCR-限制性片段长度多态性分析。
- 利用限制性内切酶切割差异，再通过凝胶电泳区分基因型。
- 与普通 PCR 后直接电泳不同，需要验证针对 rs671 的酶切方案。

#### 等位基因特异性 PCR（AS-PCR / ARMS-PCR）

- AS-PCR：Allele-specific PCR，等位基因特异性 PCR；ARMS：Amplification refractory mutation system，扩增阻滞突变系统。
- 原理：DNA 聚合酶从引物 3′ 端延伸。特异引物的 3′ 末端与目标等位基因配对，末端错配通常降低扩增效率，但不能保证完全不扩增。
- 双管方案：同一 DNA 样本分别使用 G 特异性引物与共用引物、A 特异性引物与共用引物完成两次 PCR，再电泳判读。

| G 特异产物 | A 特异产物 | 判型（对照及条带均合格时） |
|---|---|---|
| 有 | 无 | GG |
| 有 | 有 | GA |
| 无 | 有 | AA |
| 无 | 无 | 无效结果 |

- 无条带也可能是反应失败；需要独立扩增内控、已知基因型对照及无模板对照，验证引物不会交叉扩增。
- 优点：无需 Sanger 测序即可对已知 rs671 分型；不能发现未预设的其他变异。
- Tetra-primer ARMS-PCR（四引物扩增阻滞突变系统）：可在单管中设计不同长度的 G/A 特异产物与外引物内控产物，通过电泳区分；已有 ALDH2 rs671 研究实例，学校实验尚未验证该方案。
- 参考：[Genotyping of Single Nucleotide Substitutions](https://pmc.ncbi.nlm.nih.gov/articles/PMC1390795/)、[ALDH2 rs671 四引物 ARMS-PCR 研究](https://e-century.us/files/ijcem/10/3/ijcem0045624.pdf)。

#### TaqMan qPCR

- 利用等位基因特异性荧光探针分型。
- 需要实时荧光定量 PCR 仪及相应探针。
