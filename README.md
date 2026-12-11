# TNF-α 阻断与靶向抗细胞因子治疗革命（Feldmann–Maini，infliximab/cA2）

- **日期 / Date:** 2026-12-11 20:20（Asia/Shanghai）
- **学科 / Field:** Physiology or Medicine（生理学或医学，炎症免疫与靶向生物制剂）
- **状态 / Status:** Open — formal statement, NOT proved（开放命题，仅形式化占位，未证明）
- **许可 / License:** Apache-2.0

> 诚实边界：本仓库的「有望获奖」是基于公开研究热度与影响力的选题判断，**不构成获奖预测，不代表原创科研成果**；云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过，`sorry` 不代表已完成证明。

## 1. 研究背景

类风湿关节炎（rheumatoid arthritis, RA）是一种以滑膜慢性炎症、软骨与骨侵蚀为特征的自身免疫性疾病。在 Feldmann 与 Maini 之前，主流思路是用糖皮质激素、非甾体抗炎药（NSAID）与传统改善病情抗风湿药（DMARD，如甲氨蝶呤 MTX）广谱压制炎症，缺乏针对单一致病介质的靶向手段。1980 年代末，伦敦肯尼迪风湿病研究所（Kennedy Institute of Rheumatology）的 Ravinder N. Maini 与 Marc Feldmann 团队利用 RA 患者的关节组织样本，发现滑膜巨噬细胞与成纤维样滑膜细胞大量分泌肿瘤坏死因子 α（TNF-α），而 TNF-α 通过自分泌与旁分泌正反馈，驱动 IL-1、IL-6、IL-8、基质金属蛋白酶（MMP）与破骨细胞活化，构成整个炎症级联的上游「细胞因子枢纽」。他们由此提出：**阻断 TNF-α 这一个上游细胞因子，即可下调整个炎症网络**，并把 TNF-α 定义为 RA 的治疗靶点。

**里程碑工作：**
- **1992 年，概念验证（proof of principle）开放试验：** Maini 与 Feldmann 在伦敦 Charing Cross 医院，使用美国 Centocor 公司（后并入强生）开发的嵌合抗人 TNF-α 单克隆抗体 cA2（即 infliximab/Remicade），在 20 例活动性 RA 患者中首次给药，观察到症状与实验室指标的显著改善（I/II 期开放试验）。
- **1994 年，首个随机双盲安慰剂对照试验：** Elliott M.J., Maini R.N., Feldmann M. 等在 *Lancet* 344:1105–1110 发表 cA2 vs 安慰剂的随机双盲比较，这是首个在风湿病中检验 TNF 抑制剂的 RCT，确立了「靶向一个细胞因子即可有效」的概念。
- **1998 年，多次输注联合低剂量 MTX：** Maini 等在 *Arthritis & Rheumatism* 41(9):1552–1563 证明多次静脉输注 cA2 单用或联合低剂量每周 MTX 有效、耐受良好，3 与 10 mg/kg 剂量效果最佳，并观察到 cA2 与 MTX 的协同。
- **1999 年，III 期随机试验：** Maini, St Clair 等在 *Lancet* 354:1932–1939 发表 infliximab vs 安慰剂（均联用 MTX）的随机 III 期试验。
- **2000 年，ATTRACT 试验（影像终点）：** Lipsky P.E., van der Heijde D.M. 等在 *NEJM* 343:1596–1604 发表 ATTRACT 研究：428 例经 MTX 仍活动的 RA 患者，infliximab（3 或 10 mg/kg，每 4 或 8 周）联合口服 MTX 治疗 54 周，临床应答率 51.8% vs 单用 MTX 17.0%（P<0.001），且影像关节损伤进展在 infliximab 组基本停止（平均影像评分变化 7.0 vs 0.6，P<0.001），首次证明靶向治疗可**阻止结构性关节破坏**。
- **监管获批：** infliximab（Remicade）于 **1998-08-24** 获美国 FDA 首次上市批准（首个适应证为克罗恩病），随后于 1999 年获批用于 RA；其后适应证扩展至溃疡性结肠炎、强直性脊柱炎、银屑病与银屑病关节炎、葡萄膜炎等多种炎症性疾病。

**技术基础：** 嵌合抗体保留鼠源抗原结合区（可变区），但将鼠恒定区替换为人 IgG1 恒定区，以降低免疫原性、改善药代；该技术建立在 Köhler 与 Milstein 1975 年单克隆抗体杂交瘤技术之上（二人获 1984 年诺贝尔生理学或医学奖，本课题不重复该技术本身）。

## 2. 待解命题（开放目标）

本仓库以 Lean 4 stub 记录候选方向，`candidateStatement` 为占位、未形式化任何定理。核心开放问题包括：
1. **应答异质性与生物标志物：** 约三分之一患者对 anti-TNF 原发无应答，缺乏可预先区分应答者的可靠预测标志物，机制上为何同一细胞因子阻断在不同患者中效果迥异。
2. **继发失效与免疫原性：** 长期用药后抗药抗体（ADA）形成、药代清除加快导致疗效减退，如何预测与规避。
3. **靶点选择的理性化：** 为何 TNF-α 是该网络中可被单一阻断而获益的枢纽，而 IL-6、IL-17、IL-23 等其它节点适用于不同亚群；如何为个体患者理性选择正确的细胞因子靶点。

## 3. 预期贡献

- 开创「靶向单一致病细胞因子治疗慢性自身炎症」的范式，把 RA 从「不可逆致残」推进到「缓解、阻止结构破坏」的现实目标。
- 应用：RA、克罗恩病、溃疡性结肠炎、强直性脊柱炎、银屑病/银屑病关节炎、葡萄膜炎等免疫介导炎症性疾病（IMID）的生物制剂治疗；并为后续 IL-6、IL-17、IL-23、JAK 通路等靶向药物的研发提供范式。
- 方法学价值：证明「先在关节组织中定位上游细胞因子枢纽，再用单抗精准中和」的转化路径，是基础免疫学—临床概念验证—III 期试验—获批的完整范本。

## 4. 局限与风险

- 安全性：结核潜伏感染再激活、严重细菌/机会性感染、注射反应与免疫原性，需筛查与监测。
- 成本高昂、需长期静脉/皮下给药；部分患者原发无应答或继发失效。
- 本方向**尚未获得诺贝尔生理学或医学奖**；需区分：1984 年 Köhler–Milstein–Jerne 单抗技术奖、2018 年 Allison–Honjo 肿瘤免疫检查点奖、2025 年 Treg/外周耐受、2024 年 mRNA、2026 年光遗传学均不归属 anti-TNF 自身炎症治疗。

## 5. 关键资料 References

1. Elliott M.J., Maini R.N., Feldmann M., Kalden J.R., Antoni C., Smolen J.S., et al. "Randomised double-blind comparison of chimeric monoclonal antibody to tumour necrosis factor alpha (cA2) versus placebo in rheumatoid arthritis." *Lancet* 1994, 344:1105–1110.（首个随机双盲 cA2 试验）
2. Maini R.N., Breedveld F.C., Kalden J.R., Smolen J.S., Davis D., Macfarlane J.D., et al. "Therapeutic efficacy of multiple intravenous infusions of anti-tumor necrosis factor alpha monoclonal antibody combined with low-dose weekly methotrexate in rheumatoid arthritis." *Arthritis & Rheumatism* 1998, 41(9):1552–1563.
3. Maini R.N., St Clair E.W., Breedveld F., et al. "Infliximab (chimeric anti-tumour necrosis factor alpha monoclonal antibody) versus placebo in rheumatoid arthritis patients receiving concomitant methotrexate: a randomised phase III trial." *Lancet* 1999, 354:1932–1939.
4. Lipsky P.E., van der Heijde D.M., St Clair E.W., Furst D.J., et al. (ATTRACT Study Group). "Infliximab and methotrexate in the treatment of rheumatoid arthritis." *New England Journal of Medicine* 2000, 343:1596–1604. DOI: 10.1056/NEJM200011303432202.（428 例 54 周，临床 51.8% vs 17.0%，影像 7.0 vs 0.6）
5. 2000 Crafoord Prize（Royal Swedish Academy of Sciences）授奖词："for their definition of TNF-alpha as a therapeutic target in rheumatoid arthritis"（R. N. Maini 与 M. Feldmann）。https://www.crafoordprize.se/news/the-crafoord-prize-2000/
6. Kennedy Institute of Rheumatology 历史（1992 Charing Cross 概念验证试验、与 Fionula Brennan/Glen Buchan/Richard Williams 合作）：https://www.kennedy.ox.ac.uk/about/history/our-history
7. Schaible T. "Remicade (infliximab): 20 years of contributions to science and medicine." *Biologics* 2018（PMC6679695）：1998-08-24 FDA 首批准（克罗恩病）、首个用于慢性病的单抗。https://pmc.ncbi.nlm.nih.gov/articles/PMC6679695/
8. Feldmann M. "Development of anti-TNF therapy for rheumatoid arthritis." *Nature Reviews Immunology* 2002（综述，含上述 1994/1999 引文）。https://www.nature.com/articles/nri802
9. Feldmann 荣誉（可由权威来源核实）：2000 Crafoord Prize（与 Maini）、2003 Albert Lasker Award for Clinical Medical Research、2014 Gairdner Foundation International Award、2020 Tang Prize、2024 Royal Medal；Cameron Prize for Therapeutics (Edinburgh) 2002、EPO European Inventor of the Year 2007、Dr. Paul Janssen Award 2008、Ernst Schering Prize 2010。

> 注：荣誉仅记录可由上述权威/同行评议来源核实者；本方向未获诺贝尔生理学或医学奖。

## 6. 仓库结构

```
.
├── README.md        # 中文摘要（本文件）
├── README.en.md     # 英文摘要（与中文章节逐条对齐）
├── Topic.lean       # Lean 4 开放命题 stub（namespace NobelDaily；sorry 为开放目标）
├── lakefile.toml    # Lake 配置，lean_lib 名 NobelDaily
├── lean-toolchain   # leanprover/lean4:v4.37.0-rc1
├── .gitignore       # 忽略 /.lake、*.olean、*.ilean、lake-manifest.json
└── CHANGELOG.md     # 0.1.0 初始条目（中英双语）
```

## 7. 许可

本仓库内容采用 **Apache License 2.0**。引用本课题综述时请保留上述 References 出处。
