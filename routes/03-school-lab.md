# 路径 3：学校实验室自行实验

> 高中分子生物学探究项目｜版本 v0.4｜2026-12-26  
> 状态：总体流程已确定，具体提取/分型选型、试剂、引物与实验条件尚待验证。本设计不是已经验证的 SOP，也不是临床基因检测报告。

## 1. 研究问题

通过基因组 DNA 提取、PCR、琼脂糖凝胶电泳与 Sanger 测序，识别 ALDH2 基因 rs671 位点的基因型（GG、GA 或 AA），理解单核苷酸变异、等位基因和基因表达与酶功能之间的联系。

酒精代谢相关反应：

乙醇 —（ADH，乙醇脱氢酶）→ 乙醛 —（ALDH2，乙醛脱氢酶 2）→ 乙酸 → 后续代谢

| rs671 基因型 | 等位基因 | ALDH2 活性概况 |
|---|---|---|
| GG | ALDH2*1/*1 | 通常正常 |
| GA | ALDH2*1/*2 | 显著下降 |
| AA | ALDH2*2/*2 | 极低 |

rs671 是单核苷酸变异（SNP），对应参考转录本 NM_000690.4:c.1510G>A（p.Glu504Lys）。基因型不能独立预测个体饮酒反应或安全饮酒量。本项目不涉及饮酒实验。

## 2. 技术路线

```mermaid
flowchart TD
    A[口腔上皮细胞样本] --> B[基因组 DNA 提取]
    B --> C[目标位点 PCR 扩增]
    C --> D[少量产物进行琼脂糖凝胶电泳]
    C --> E[保留其余 PCR 产物]
    D --> F{条带符合预期且对照正常？}
    F -- 否 --> G[排查问题并重新验证]
    G --> C
    F -- 是 --> H[PCR 产物纯化]
    E --> H
    H --> I[Sanger 正向和反向测序]
    I --> J[峰图质控与参考序列比对]
    J --> K[判定 GG / GA / AA；质量不足则不判型]
```

| 阶段 | 原理与输出 | 验收条件 |
|---|---|---|
| 1. 取样 | 获取含基因组 DNA 的口腔上皮细胞 | 合规取样、样本标识清晰 |
| 2. DNA 提取 | 裂解释放 DNA，视方法进行纯化 | 取得可稳定供 PCR 使用的 DNA |
| 3. PCR | 正反向引物限定包含 rs671 的目标区域 | 获得目标扩增产物 |
| 4. 电泳 | 依据 DNA 片段长度检查 PCR 产物 | 预期大小的单一条带，对照正常 |
| 5. 纯化 | 去除残余引物、dNTP、盐等 | 符合测序机构送样要求 |
| 6. 测序 | Sanger 正向、反向各一次 | 获得序列及原始峰图（如 .ab1） |
| 7. 分型 | 比对参考序列，检查目标位点 | 双向结果一致且峰图质量合格 |

**在普通 PCR + Sanger 主路线中，电泳的作用是检查扩增结果，不是直接分型。** 普通 PCR 的 GG、GA、AA 产物长度通常一致，无法仅凭琼脂糖凝胶电泳区分该 SNP。电泳仅消耗少量产物，剩余产物用于纯化和测序；出现非特异性扩增时需要排查，不能直接判型。

## 3. 分阶段技术路线

以下按七个原理节点拆分；每个目录内分别记录一种技术或外包选项，而不是预先绑定全流程由学校完成。

| 阶段 | 方法与外包入口 |
|---|---|
| [样本采集](03-school-lab/01-sample-collection/README.md) | [口腔拭子采样](03-school-lab/01-sample-collection/buccal-swab.md)、[唾液样本采集](03-school-lab/01-sample-collection/saliva.md)、[机构采样 / 样本交接](03-school-lab/01-sample-collection/outsourcing.md) |
| [基因组 DNA 提取](03-school-lab/02-dna-extraction/README.md) | [快速裂解法](03-school-lab/02-dna-extraction/rapid-lysis.md)、[硅胶膜离心柱法](03-school-lab/02-dna-extraction/silica-column.md)、[Chelex 粗提法](03-school-lab/02-dna-extraction/chelex.md)、[TRIzol 法](03-school-lab/02-dna-extraction/trizol.md)、[磁珠法](03-school-lab/02-dna-extraction/magnetic-beads.md)、[DNA 提取外包](03-school-lab/02-dna-extraction/outsourcing.md) |
| [PCR 扩增](03-school-lab/03-pcr/README.md) | [普通 PCR](03-school-lab/03-pcr/conventional-pcr.md)、[双管等位基因特异性 PCR](03-school-lab/03-pcr/as-pcr.md)、[四引物 ARMS-PCR](03-school-lab/03-pcr/tetra-primer-arms.md)、[TaqMan qPCR](03-school-lab/03-pcr/taqman-qpcr.md)、[PCR 扩增及引物服务外包](03-school-lab/03-pcr/outsourcing.md) |
| [核酸电泳与扩增结果验证](03-school-lab/04-electrophoresis/README.md) | [普通琼脂糖凝胶电泳](03-school-lab/04-electrophoresis/agarose-gel.md)、[AS-PCR / ARMS-PCR 条带检测](03-school-lab/04-electrophoresis/as-pcr-gel.md)、[PCR-RFLP 酶切与电泳](03-school-lab/04-electrophoresis/rflp-gel.md)、[电泳质控外包](03-school-lab/04-electrophoresis/outsourcing.md) |
| [PCR 产物纯化](03-school-lab/05-pcr-purification/README.md) | [PCR 产物硅胶膜柱式纯化](03-school-lab/05-pcr-purification/silica-column.md)、[凝胶条带回收](03-school-lab/05-pcr-purification/gel-extraction.md)、[PCR 产物纯化外包](03-school-lab/05-pcr-purification/outsourcing.md) |
| [测序](03-school-lab/06-sequencing/README.md) | [Sanger 测序技术路线](03-school-lab/06-sequencing/sanger.md)、[Sanger 测序外包](03-school-lab/06-sequencing/outsourcing.md) |
| [序列比对与基因分型](03-school-lab/07-genotyping/README.md) | [Sanger 峰图判读](03-school-lab/07-genotyping/sanger-analysis.md)、[电泳条带分型](03-school-lab/07-genotyping/gel-based.md)、[荧光信号分型](03-school-lab/07-genotyping/fluorescence-based.md)、[分型分析及结果复核外包](03-school-lab/07-genotyping/outsourcing.md) |

## 4. 路线组合与选择

- 普通 PCR + 电泳质控 + 纯化 + Sanger 测序 + 峰图分型：原定优先方案。
- 双管 AS-PCR / 四引物 ARMS-PCR + 电泳 + 条带分型：备选，验证成功后可绕过纯化及常规测序。
- PCR-RFLP：普通 PCR 后增加限制性酶切与电泳分型，待验证。
- TaqMan qPCR：荧光检测与分型，可绕过独立电泳、纯化和测序，目前暂不采用。
- 任一阶段可根据设备、预算、合规及交付标准委托第三方，下一阶段从实际合格交付物开始。全流程外包另见[路径二](02-outsourcing.md)。不默认所有七个环节都必须执行。

## 5. 共用文档

- [设备、质量控制和执行前确认](03-school-lab/equipment-and-qc.md)
- [预算与跨路线成本比较](03-school-lab/budget.md)
- [技术手册的编写与验收标准](03-school-lab/manual-standard.md)
- [原理与技术笔记](../notes/technical-notes.md)（保留对应的七节点树形结构）

## 6. 资料

- [NCBI ClinVar：ALDH2 c.1510G>A（rs671）](https://www.ncbi.nlm.nih.gov/clinvar/variation/18390/?term=rs671)
- [NCBI Primer-BLAST](https://www.ncbi.nlm.nih.gov/tools/primer-blast/)
- [Yale Keck DNA Sequencing Facility：Direct sequencing of PCR products](https://research.yale.edu/cores/keck-dna/direct-sequencing-pcr-products)
- [Cornell Genomics Facility：Sanger sequencing troubleshooting](https://www.biotech.cornell.edu/core-facilities-brc/facilities/genomics-facility/qc-troubleshooting/sanger-sequencing)
- [Michigan State University：Sanger Sequencing Best and Worst Practices](https://rtsf.natsci.msu.edu/_assets/files/genomics/Sanger_Sequencing_Best_and_Worst_Practices_Guide_25April2024.pdf)

## 7. 版本记录

- v0.1（2026-12-26）：确定 PCR + Sanger 测序路线，补充 PCR 产物纯化、分样电泳、双向测序、质量控制与待确认清单。尚无实验数据。
- v0.3（2026-12-26）：依据既有教学实验手册及实验回顾，补充执行手册编写验收标准与既有训练衔接；未形成已验证 SOP。
- v0.4（2026-12-26）：按七节点拆分文件，每阶段单列外包与方法，共用规范和预算独立维护。未改变主路线或验证状态。

