# Anti-TNF-alpha Cytokine Blockade and the Targeted Anti-Cytokine Therapy Revolution (Feldmann–Maini, infliximab/cA2)

- **Date:** 2026-12-11 20:20 (Asia/Shanghai)
- **Field:** Physiology or Medicine (inflammation immunology and targeted biologics)
- **Status:** Open — formal statement, NOT proved
- **License:** Apache-2.0

> Honesty boundary: the "candidate" label here is a topic judgment based on public research heat and influence. It is **not a prize prediction and does not represent original research**; the cloud runtime has no Lean toolchain or Mathlib cache, `lake build` is not guaranteed to pass, and `sorry` does not mean a completed proof.

## 1. Research Background

Rheumatoid arthritis (RA) is an autoimmune disease characterized by chronic synovial inflammation and cartilage/bone erosion. Before Feldmann and Maini, treatment relied on broad immunosuppression with glucocorticoids, NSAIDs and conventional disease-modifying antirheumatic drugs (DMARDs such as methotrexate, MTX), with no way to target a single pathogenic mediator. In the late 1980s, Ravinder N. Maini and Marc Feldmann at the Kennedy Institute of Rheumatology, London, used RA joint-tissue samples and found that synovial macrophages and fibroblast-like synoviocytes secrete large amounts of tumor necrosis factor alpha (TNF-alpha); through autocrine and paracrine positive feedback TNF-alpha drives IL-1, IL-6, IL-8, matrix metalloproteinases (MMPs) and osteoclast activation, acting as an upstream "cytokine hub" of the whole inflammatory cascade. They proposed that **blocking this single upstream cytokine can down-regulate the entire inflammatory network**, defining TNF-alpha as a therapeutic target in RA.

**Milestones:**
- **1992, open-label proof-of-principle trial:** Maini and Feldmann, at Charing Cross Hospital, London, used the chimeric anti-human TNF-alpha monoclonal antibody cA2 (infliximab/Remicade) developed by Centocor (later part of Johnson & Johnson) in 20 patients with active RA, observing marked improvement in symptoms and laboratory markers (phase I/II open trial).
- **1994, first randomized double-blind placebo-controlled trial:** Elliott M.J., Maini R.N., Feldmann M. et al. published the cA2 vs placebo randomized double-blind comparison in *Lancet* 344:1105–1110, the first RCT testing a TNF inhibitor in a rheumatic disease, establishing the concept that targeting one cytokine works.
- **1998, repeated infusions plus low-dose MTX:** Maini et al. showed in *Arthritis & Rheumatism* 41(9):1552–1563 that repeated intravenous cA2 alone or with low-dose weekly MTX was effective and well tolerated, best at 3 and 10 mg/kg, with synergy between cA2 and MTX.
- **1999, phase III randomized trial:** Maini, St Clair et al. published infliximab vs placebo (both with MTX) in a randomized phase III trial in *Lancet* 354:1932–1939.
- **2000, ATTRACT trial (radiographic endpoint):** Lipsky P.E., van der Heijde D.M. et al. published ATTRACT in *NEJM* 343:1596–1604: 428 patients with active RA despite MTX received infliximab (3 or 10 mg/kg every 4 or 8 weeks) plus oral MTX for 54 weeks; clinical response 51.8% vs 17.0% on MTX alone (P<0.001), and radiographic joint damage progression was essentially halted in the infliximab arm (mean change 7.0 vs 0.6, P<0.001), the first proof that targeted therapy can **stop structural joint destruction**.
- **Regulatory approval:** infliximab (Remicade) received its first US FDA marketing approval on **1998-08-24** (first indication: Crohn's disease), followed by RA approval in 1999; indications later expanded to ulcerative colitis, ankylosing spondylitis, psoriasis and psoriatic arthritis, uveitis and other inflammatory diseases.

**Technical basis:** the chimeric antibody retains the murine antigen-binding (variable) region but replaces the murine constant region with a human IgG1 constant region to reduce immunogenicity and improve pharmacokinetics; this rests on Köhler and Milstein's 1975 monoclonal-antibody hybridoma technology (1984 Nobel Physiology or Medicine Prize, not the subject of this repository).

## 2. Open Problem (Open Goal)

This repository records the candidate topic as a Lean 4 stub; `candidateStatement` is a placeholder and no theorem is formalized. The open problems include:
1. **Response heterogeneity and biomarkers:** about one third of patients are primary non-responders to anti-TNF; there is no reliable pre-treatment biomarker predicting responders, and why the same cytokine blockade works so differently across patients remains unclear.
2. **Secondary loss of response and immunogenicity:** anti-drug antibodies (ADA) over long-term treatment accelerate clearance and reduce efficacy; how to predict and avoid this.
3. **Rational target selection:** why TNF-alpha is the hub that benefits from single blockade while IL-6, IL-17, IL-23 and other nodes suit different subgroups; how to rationally choose the correct cytokine target per patient.

## 3. Expected Contributions

- Pioneered the paradigm of "targeting a single pathogenic cytokine to treat chronic autoinflammation", moving RA from "irreversible disability" to the realistic goals of remission and halting structural damage.
- Applications: biologic therapy for RA, Crohn's disease, ulcerative colitis, ankylosing spondylitis, psoriasis/psoriatic arthritis, uveitis and other immune-mediated inflammatory diseases (IMIDs); it provided the template for later IL-6, IL-17, IL-23 and JAK-pathway targeted drugs.
- Methodological value: demonstrating the translational path "locate the upstream cytokine hub in joint tissue, then neutralize it precisely with a monoclonal antibody" — a complete model from basic immunology to clinical proof-of-concept, phase III trial and approval.

## 4. Limitations and Risks

- Safety: reactivation of latent tuberculosis, serious bacterial/opportunistic infections, infusion reactions and immunogenicity; screening and monitoring are required.
- High cost, long-term IV/subcutaneous dosing; some patients are primary non-responders or develop secondary loss of response.
- This direction has **not received the Nobel Physiology or Medicine Prize**; distinguish it from the 1984 Köhler–Milstein–Jerne monoclonal-antibody prize, the 2018 Allison–Honjo tumor immune-checkpoint prize, 2025 Treg/peripheral tolerance, 2024 mRNA and 2026 optogenetics, none of which belongs to anti-TNF autoinflammatory therapy.

## 5. Key References

1. Elliott M.J., Maini R.N., Feldmann M., Kalden J.R., Antoni C., Smolen J.S., et al. "Randomised double-blind comparison of chimeric monoclonal antibody to tumour necrosis factor alpha (cA2) versus placebo in rheumatoid arthritis." *Lancet* 1994, 344:1105–1110. (First randomized double-blind cA2 trial.)
2. Maini R.N., Breedveld F.C., Kalden J.R., Smolen J.S., Davis D., Macfarlane J.D., et al. "Therapeutic efficacy of multiple intravenous infusions of anti-tumor necrosis factor alpha monoclonal antibody combined with low-dose weekly methotrexate in rheumatoid arthritis." *Arthritis & Rheumatism* 1998, 41(9):1552–1563.
3. Maini R.N., St Clair E.W., Breedveld F., et al. "Infliximab (chimeric anti-tumour necrosis factor alpha monoclonal antibody) versus placebo in rheumatoid arthritis patients receiving concomitant methotrexate: a randomised phase III trial." *Lancet* 1999, 354:1932–1939.
4. Lipsky P.E., van der Heijde D.M., St Clair E.W., Furst D.J., et al. (ATTRACT Study Group). "Infliximab and methotrexate in the treatment of rheumatoid arthritis." *New England Journal of Medicine* 2000, 343:1596–1604. DOI: 10.1056/NEJM200011303432202. (428 patients, 54 weeks; clinical 51.8% vs 17.0%; radiographic 7.0 vs 0.6.)
5. 2000 Crafoord Prize (Royal Swedish Academy of Sciences) citation: "for their definition of TNF-alpha as a therapeutic target in rheumatoid arthritis" (R. N. Maini and M. Feldmann). https://www.crafoordprize.se/news/the-crafoord-prize-2000/
6. Kennedy Institute of Rheumatology history (1992 Charing Cross proof-of-principle trial; collaboration with Fionula Brennan, Glen Buchan, Richard Williams): https://www.kennedy.ox.ac.uk/about/history/our-history
7. Schaible T. "Remicade (infliximab): 20 years of contributions to science and medicine." *Biologics* 2018 (PMC6679695): first FDA approval 1998-08-24 (Crohn's disease), first monoclonal antibody approved for a chronic condition. https://pmc.ncbi.nlm.nih.gov/articles/PMC6679695/
8. Feldmann M. "Development of anti-TNF therapy for rheumatoid arthritis." *Nature Reviews Immunology* 2002 (review; includes the 1994/1999 citations). https://www.nature.com/articles/nri802
9. Feldmann honors (verifiable from authoritative sources): 2000 Crafoord Prize (with Maini), 2003 Albert Lasker Award for Clinical Medical Research, 2014 Gairdner Foundation International Award, 2020 Tang Prize, 2024 Royal Medal; Cameron Prize for Therapeutics (Edinburgh) 2002, EPO European Inventor of the Year 2007, Dr. Paul Janssen Award 2008, Ernst Schering Prize 2010.

> Note: only honors verifiable from authoritative/peer-reviewed sources are recorded; this direction has not received the Nobel Physiology or Medicine Prize.

## 6. Repository Structure

```
.
├── README.md        # Chinese abstract (this file's counterpart)
├── README.en.md     # English abstract (section-aligned with the Chinese)
├── Topic.lean       # Lean 4 open-problem stub (namespace NobelDaily; sorry is an open goal)
├── lakefile.toml    # Lake config; lean_lib named NobelDaily
├── lean-toolchain   # leanprover/lean4:v4.37.0-rc1
├── .gitignore       # ignores /.lake, *.olean, *.ilean, lake-manifest.json
└── CHANGELOG.md     # 0.1.0 initial entry (bilingual)
```

## 7. License

Contents are licensed under **Apache License 2.0**. Please retain the References above when citing this survey.
