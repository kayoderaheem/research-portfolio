# Research Portfolio

An automated research-problem discovery and decision system for computational biology and precision medicine.

Every day, this repository scans major open scholarly, biomedical, preprint, clinical-trial, and functional-genomics databases; asks GitHub Copilot to propose a small set of evidence-linked research directions; checks the result against strict scientific and safety rules; and publishes up to three `[Idea]` issues for human review. It keeps a ledger so the same records and ideas are not repeatedly proposed.

The organizing intuition comes from Michael A. Fischbach's 2024 *Cell* commentary, ["Problem choice and decision trees in science and engineering"](https://doi.org/10.1016/j.cell.2024.03.012). This is an independent bioinformatics adaptation, not an official implementation or affiliation.

## What the automation does

```text
Weekly schedule or manual run
             │
             ▼
 Multi-database evidence scan
             │
             ▼
 Remove previously seen and duplicate papers
             │
             ▼
 GitHub Copilot proposes structured candidates
        (read-only job)
             │
             ▼
 Deterministic scientific and citation checks
             │
             ▼
 Separate publisher creates 0–3 labeled issues
             │
             ▼
 Persistent ledger prevents repetition
```

The scan rotates through four editable focus areas:

- cancer drug response and resistance;
- single-cell and spatial treatment response;
- multimodal precision medicine;
- perturbation models and virtual cells.

### Database coverage

The default scan connects to:

- **Europe PMC**, including PubMed and other biomedical feeds;
- **arXiv** for quantitative-biology and computational preprints;
- **OpenAlex** for broad cross-disciplinary scholarship;
- **Crossref** for publisher-deposited DOI records;
- **Semantic Scholar** for semantic scholarly search;
- **bioRxiv and medRxiv** for biology and health-science preprints;
- **ClinicalTrials.gov** for registered studies;
- **NCBI GEO** for public functional-genomics datasets.

Results are deduplicated across databases by DOI, accession, identifier, and title similarity. The final evidence bundle is balanced across sources so a large general index cannot displace specialist trial or dataset records. Closed databases such as Scopus, Web of Science, and subscription-only resources require separate licenses and credentials and therefore cannot be queried anonymously.

Each published issue includes the observation, scientific problem, falsifiable question, hypothesis and competing explanation, impact function, fixed anchor, floating parameters, scientific and technical assumptions, data and leakage plan, strong baselines, validation plan, an early discriminating test, and positive/ambiguous/negative branches.

## Use it

### Automatic weekly use

Once GitHub Copilot is available to Actions for the repository owner, no routine action is required. [`Generate Research Ideas`](.github/workflows/generate-research-ideas.yml) runs every day at 14:17 UTC. If fewer than four new eligible sources are found, it publishes nothing rather than manufacture a weak idea.

### Run it now or choose a topic

1. Open the repository's **Actions** tab.
2. Select **Generate Research Ideas**.
3. Choose **Run workflow**.
4. Optionally enter a focus such as `spatial transcriptomics treatment resistance` and choose a 7-, 14-, or 30-day lookback.

The workflow creates public GitHub issues labeled `research-idea`, `ai-generated`, and `needs-human-review`. Review an idea before committing resources; automation proposes candidates, not scientific truth.

### Change what it studies

Edit [`config/research-focus.json`](config/research-focus.json). Each focus area has:

- a plain-language name;
- search terms used across the connected databases;
- priority questions that guide proposal generation.

Changes are checked automatically before they reach the default branch.

## How quality is protected

The workflow follows a least-privilege publishing design:

1. The Copilot job can read sources and existing issue titles but cannot create issues or change repository files.
2. Its output must be strict structured data. A regular Python checker rejects unknown citations, repeated ideas, missing fields, weak assumption maps, missing independent validation, invalid time ranges, and out-of-range scores.
3. Only a separate publishing job receives issue-writing permission, and it can create no more than three candidates per run.
4. Source links in issues come from the trusted literature bundle, not from text invented by the model.
5. The ledger at [`.research-ideas/ledger.json`](.research-ideas/ledger.json) records reviewed sources and generated ideas.

The bioinformatics checks explicitly require patient- or donor-level independence where applicable, leakage-resistant preprocessing and evaluation, strong simple and established baselines, uncertainty and calibration when relevant, external or orthogonal validation, and cautious treatment of retrospective clinical claims.

## Compare promising ideas

The optional [`Research Problem-Choice Review`](.github/workflows/research-elo.yml) compares two or more open `[Idea]` issues. Run it manually with an issue number after reviewing the generated candidates. It identifies the stronger current investment, the main assumption that could reverse that choice, and the cheapest next test. Ratings organize attention; they do not establish novelty, truth, or clinical value.

<!-- RESEARCH_ELO_START -->
### Current comparative ranking

Ratings organize attention; the scientific reasoning and earliest decision-changing test matter more than small score differences.

| Rank | Research idea | Rating | Comparisons | Record |
|---:|---|---:|---:|---:|
| 1 | [#129 — [Idea] Calibrated functional–clinical classification of KCNH2 variants for long-QT management](https://github.com/kayoderaheem/research-portfolio/issues/129) | **1647** | 15 | 14W / 0D / 1L |
| 2 | [#33 — [Idea] Identifiability limits of conserved and context-specific drug responses](https://github.com/kayoderaheem/research-portfolio/issues/33) | **1641** | 15 | 14W / 0D / 1L |
| 3 | [#30 — [Idea] Population-calibrated multimodal prediction of thiopurine toxicity](https://github.com/kayoderaheem/research-portfolio/issues/30) | **1638** | 15 | 14W / 0D / 1L |
| 4 | [#144 — [Idea] Representation coverage gates unseen genetic perturbation prediction](https://github.com/kayoderaheem/research-portfolio/issues/144) | **1637** | 16 | 14W / 0D / 2L |
| 5 | [#70 — [Idea] Site-transportable decision value of CTA phenotype beyond clinical risk for prolonged EVAR hospitalization](https://github.com/kayoderaheem/research-portfolio/issues/70) | **1629** | 13 | 12W / 0D / 1L |
| 6 | [#100 — [Idea] Decision-preserving transport of ex vivo endocrine sensitivity across institutions](https://github.com/kayoderaheem/research-portfolio/issues/100) | **1624** | 11 | 11W / 0D / 0L |
| 7 | [#150 — [Idea] Test whether acquired RAS reactivation selects BRAF–RAS co-inhibition in colorectal cancer](https://github.com/kayoderaheem/research-portfolio/issues/150) | **1621** | 15 | 13W / 0D / 2L |
| 8 | [#24 — [Idea] External calibration of multimodal HCC surveillance triage](https://github.com/kayoderaheem/research-portfolio/issues/24) | **1620** | 23 | 16W / 1D / 6L |
| 9 | [#171 — [Idea] Test whether perturbation models identify dose-specific transcriptional effects](https://github.com/kayoderaheem/research-portfolio/issues/171) | **1615** | 12 | 11W / 0D / 1L |
| 10 | [#36 — [Idea] Reference-invariant identification of direct perturbation effects in single-cell models](https://github.com/kayoderaheem/research-portfolio/issues/36) | **1614** | 16 | 13W / 0D / 3L |
| 11 | [#86 — [Idea] Age-calibrated incremental value of testosterone and creatinine beyond PSA for prostate biopsy triage](https://github.com/kayoderaheem/research-portfolio/issues/86) | **1612** | 17 | 13W / 1D / 3L |
| 12 | [#126 — [Idea] Clinical decision value and site calibration of multimodal AI-ECG for occlusion myocardial infarction triage](https://github.com/kayoderaheem/research-portfolio/issues/126) | **1611** | 16 | 13W / 0D / 3L |
| 13 | [#151 — [Idea] Test whether time-gated PAK1 perturbation separates squamous cancer resistance from growth effects](https://github.com/kayoderaheem/research-portfolio/issues/151) | **1609** | 16 | 13W / 0D / 3L |
| 14 | [#80 — [Idea] External validation of a multimodal cerebral venous thrombosis rule-out pathway](https://github.com/kayoderaheem/research-portfolio/issues/80) | **1604** | 13 | 11W / 0D / 2L |
| 15 | [#157 — [Idea] Separate cell-intrinsic cytotoxic activation from cell-composition shifts in CD276-ADC response](https://github.com/kayoderaheem/research-portfolio/issues/157) | **1602** | 11 | 10W / 0D / 1L |
| 16 | [#139 — [Idea] Genotype-by-environment limits of virtual-cell extrapolation during state transitions](https://github.com/kayoderaheem/research-portfolio/issues/139) | **1601** | 15 | 12W / 0D / 3L |
| 17 | [#28 — [Idea] Incremental decision value and cross-registry calibration of blood-based T2 biomarkers for asthma exacerbation risk](https://github.com/kayoderaheem/research-portfolio/issues/28) | **1599** | 21 | 15W / 0D / 6L |
| 18 | [#180 — [Idea] Define an exposure–response window that separates venetoclax underexposure from AML resistance](https://github.com/kayoderaheem/research-portfolio/issues/180) | **1598** | 15 | 12W / 0D / 3L |
| 19 | [#81 — [Idea] Incremental methylation decision value beyond IPSS-M for myelodysplastic neoplasm progression](https://github.com/kayoderaheem/research-portfolio/issues/81) | **1593** | 16 | 12W / 0D / 4L |
| 20 | [#172 — [Idea] Chromatin-state gates for DNMT3A-loss response prediction in macrophages](https://github.com/kayoderaheem/research-portfolio/issues/172) | **1592** | 12 | 10W / 0D / 2L |
| 21 | [#84 — [Idea] Decision value of vital-sign and medication signals beyond BIS for early deep-anesthesia warnings](https://github.com/kayoderaheem/research-portfolio/issues/84) | **1591** | 22 | 15W / 0D / 7L |
| 22 | [#135 — [Idea] External validation of morphology-laboratory risk stratification after ruptured hepatocellular carcinoma](https://github.com/kayoderaheem/research-portfolio/issues/135) | **1590** | 12 | 10W / 0D / 2L |
| 23 | [#176 — [Idea] Separate gene-specific mechanisms of carfilzomib resistance in multiple myeloma](https://github.com/kayoderaheem/research-portfolio/issues/176) | **1589** | 12 | 10W / 0D / 2L |
| 24 | [#69 — [Idea] Decision-value thresholds for RNA-proteomic HER2 treatment selection across tumor types](https://github.com/kayoderaheem/research-portfolio/issues/69) | **1589** | 18 | 13W / 0D / 5L |
| 25 | [#168 — [Idea] Urine tumor DNA for cystoscopy de-escalation in non-muscle-invasive bladder cancer](https://github.com/kayoderaheem/research-portfolio/issues/168) | **1580** | 13 | 10W / 0D / 3L |
| 26 | [#56 — [Idea] Exposure-normalized mechanisms of HER2 antibody-drug-conjugate sensitivity and resistance](https://github.com/kayoderaheem/research-portfolio/issues/56) | **1575** | 16 | 11W / 0D / 5L |
| 27 | [#42 — [Idea] Longitudinal MRD-state signatures that distinguish response from refractory escape in multiple myeloma](https://github.com/kayoderaheem/research-portfolio/issues/42) | **1571** | 18 | 12W / 0D / 6L |
| 28 | [#166 — [Idea] Validate pre-event multimodal prediction of anthracycline cardiac dysfunction](https://github.com/kayoderaheem/research-portfolio/issues/166) | **1570** | 12 | 9W / 0D / 3L |
| 29 | [#48 — [Idea] Cross-assay reproducibility of functional drug-sensitivity rankings from clinical tumor samples](https://github.com/kayoderaheem/research-portfolio/issues/48) | **1569** | 14 | 10W / 0D / 4L |
| 30 | [#173 — [Idea] Testing lipid-mediator counterfactuals in SCD-perturbed macrophages](https://github.com/kayoderaheem/research-portfolio/issues/173) | **1568** | 16 | 11W / 0D / 5L |
| 31 | [#123 — [Idea] Decision-value decomposition of radiomics and EBV DNA for adaptive nasopharyngeal radiotherapy](https://github.com/kayoderaheem/research-portfolio/issues/123) | **1567** | 12 | 9W / 0D / 3L |
| 32 | [#177 — [Idea] Test the FTO–mTOR stress switch in 5-FU/LV-resistant colorectal cancer](https://github.com/kayoderaheem/research-portfolio/issues/177) | **1567** | 12 | 9W / 0D / 3L |
| 33 | [#120 — [Idea] State-conditioned coherence as a transportable measure of single-cell treatment response](https://github.com/kayoderaheem/research-portfolio/issues/120) | **1567** | 12 | 9W / 0D / 3L |
| 34 | [#102 — [Idea] External validation of ratiometric combination-response signals in pediatric leukemia](https://github.com/kayoderaheem/research-portfolio/issues/102) | **1566** | 12 | 9W / 0D / 3L |
| 35 | [#43 — [Idea] Transportability limits of multimodal drug-response prediction under unseen-drug and unseen-tumor shifts](https://github.com/kayoderaheem/research-portfolio/issues/43) | **1565** | 26 | 16W / 0D / 10L |
| 36 | [#25 — [Idea] Treatment-specific multimodal validation of lupus nephritis response programs](https://github.com/kayoderaheem/research-portfolio/issues/25) | **1565** | 26 | 15W / 1D / 10L |
| 37 | [#178 — [Idea] Test whether early organoid drug response predicts durable tumor control](https://github.com/kayoderaheem/research-portfolio/issues/178) | **1554** | 15 | 10W / 0D / 5L |
| 38 | [#17 — [Idea] Patient-level tissue-context gain over composition for multimodal lymphoma treatment-response prediction](https://github.com/kayoderaheem/research-portfolio/issues/17) | **1551** | 29 | 17W / 0D / 12L |
| 39 | [#170 — [Idea] Find when local perturbation measurements improve transfer to new donors](https://github.com/kayoderaheem/research-portfolio/issues/170) | **1549** | 12 | 8W / 0D / 4L |
| 40 | [#121 — [Idea] Spatially anchored endocrine-response states in ER-positive breast cancer](https://github.com/kayoderaheem/research-portfolio/issues/121) | **1549** | 16 | 10W / 0D / 6L |
| 41 | [#90 — [Idea] Prospective limits of virtual-cell extrapolation across regenerative history](https://github.com/kayoderaheem/research-portfolio/issues/90) | **1549** | 19 | 11W / 1D / 7L |
| 42 | [#31 — [Idea] Site-transportable multimodal validation of corneal nerve imaging for small-fiber neuropathy](https://github.com/kayoderaheem/research-portfolio/issues/31) | **1549** | 35 | 20W / 0D / 15L |
| 43 | [#61 — [Idea] Spatially resolved IGF2BP3–MHC-I competence as an incremental checkpoint-response predictor in triple-negative breast cancer](https://github.com/kayoderaheem/research-portfolio/issues/61) | **1547** | 26 | 15W / 0D / 11L |
| 44 | [#63 — [Idea] UCHL1-defined dendritic-cell–Treg neighborhoods as a resistance mechanism to Atezo/Bev in hepatocellular carcinoma](https://github.com/kayoderaheem/research-portfolio/issues/63) | **1547** | 22 | 13W / 0D / 9L |
| 45 | [#153 — [Idea] Test whether early PDX growth trajectories improve drug-response prediction beyond terminal tumor inhibition](https://github.com/kayoderaheem/research-portfolio/issues/153) | **1546** | 14 | 9W / 0D / 5L |
| 46 | [#108 — [Idea] Causal testing of CD44v9 persistence as a reversible driver of pancreatic cancer drug resistance](https://github.com/kayoderaheem/research-portfolio/issues/108) | **1546** | 14 | 9W / 0D / 5L |
| 47 | [#91 — [Idea] Kinetic identifiability of acute transcriptional perturbations in virtual cells](https://github.com/kayoderaheem/research-portfolio/issues/91) | **1546** | 34 | 18W / 1D / 15L |
| 48 | [#145 — [Idea] Falsifying hypoxia-aware ARG2 counterfactuals in engineered T cells](https://github.com/kayoderaheem/research-portfolio/issues/145) | **1546** | 18 | 11W / 0D / 7L |
| 49 | [#183 — [Idea] Reproducibility of plaque-localized interferon response to TREM2-targeted antibody](https://github.com/kayoderaheem/research-portfolio/issues/183) | **1545** | 6 | 5W / 0D / 1L |
| 50 | [#27 — [Idea] Decision-value and site-transportable calibration of temporal multimodal deterioration risk in ICU care](https://github.com/kayoderaheem/research-portfolio/issues/27) | **1542** | 33 | 18W / 0D / 15L |
| 51 | [#45 — [Idea] Incremental treatment-decision value of functional drug screening beyond genomic matching in pediatric brain tumors](https://github.com/kayoderaheem/research-portfolio/issues/45) | **1542** | 19 | 11W / 0D / 8L |
| 52 | [#83 — [Idea] Decision value of lymphocyte trajectories for early anti-drug-antibody testing during natalizumab therapy](https://github.com/kayoderaheem/research-portfolio/issues/83) | **1542** | 16 | 10W / 0D / 6L |
| 53 | [#71 — [Idea] Dynamic clinical-imaging-molecular calibration for treatment-aware risk in anti-MDA5 dermatomyositis-associated ILD](https://github.com/kayoderaheem/research-portfolio/issues/71) | **1542** | 14 | 9W / 0D / 5L |
| 54 | [#138 — [Idea] Abstention-calibrated virtual cells for unseen combinations and doses](https://github.com/kayoderaheem/research-portfolio/issues/138) | **1541** | 12 | 8W / 0D / 4L |
| 55 | [#141 — [Idea] Counterfactual identifiability of airway interferon cell-type effects](https://github.com/kayoderaheem/research-portfolio/issues/141) | **1527** | 15 | 8W / 1D / 6L |
| 56 | [#174 — [Idea] Testing HIVEP2-dependent cytokine responses in human islets](https://github.com/kayoderaheem/research-portfolio/issues/174) | **1527** | 20 | 11W / 0D / 9L |
| 57 | [#73 — [Idea] Incremental decision value of hormonal and lifestyle signals for PCOS diagnostic triage](https://github.com/kayoderaheem/research-portfolio/issues/73) | **1526** | 28 | 15W / 0D / 13L |
| 58 | [#167 — [Idea] External decision validation of CT radiomics for high-grade stage IA lung adenocarcinoma](https://github.com/kayoderaheem/research-portfolio/issues/167) | **1526** | 14 | 8W / 0D / 6L |
| 59 | [#60 — [Idea] Spatial cGAS–STING–fibrosis boundaries that determine combined TACE–checkpoint response](https://github.com/kayoderaheem/research-portfolio/issues/60) | **1525** | 20 | 11W / 0D / 9L |
| 60 | [#152 — [Idea] Test whether AURKA–condensate response predicts benefit from dual inhibition in FGFR3–TACC3 tumors](https://github.com/kayoderaheem/research-portfolio/issues/152) | **1525** | 14 | 8W / 0D / 6L |
| 61 | [#175 — [Idea] Validate loss-of-function genotypes as sensitizers to existing cancer drugs](https://github.com/kayoderaheem/research-portfolio/issues/175) | **1524** | 14 | 8W / 0D / 6L |
| 62 | [#112 — [Idea] Incremental predictive value of spatial immune fronts during electrochemotherapy](https://github.com/kayoderaheem/research-portfolio/issues/112) | **1524** | 16 | 9W / 0D / 7L |
| 63 | [#169 — [Idea] Incremental PET-CT value for progression-risk triage in multiple myeloma](https://github.com/kayoderaheem/research-portfolio/issues/169) | **1523** | 16 | 9W / 0D / 7L |
| 64 | [#164 — [Idea] Test whether blood immune profiling improves desmoid surveillance decisions](https://github.com/kayoderaheem/research-portfolio/issues/164) | **1523** | 14 | 8W / 0D / 6L |
| 65 | [#51 — [Idea] Transportable kinase-activity states for predicting drug response across tumor cohorts](https://github.com/kayoderaheem/research-portfolio/issues/51) | **1523** | 19 | 10W / 1D / 8L |
| 66 | [#78 — [Idea] Incremental decision value of ultrasound-enhanced airway risk stratification across clinical populations](https://github.com/kayoderaheem/research-portfolio/issues/78) | **1523** | 26 | 14W / 0D / 12L |
| 67 | [#147 — [Idea] Reliability-gated extrapolation for combinatorial perturbations](https://github.com/kayoderaheem/research-portfolio/issues/147) | **1521** | 16 | 9W / 0D / 7L |
| 68 | [#104 — [Idea] Sex-stratified transportability of immune-response signals under checkpoint therapy](https://github.com/kayoderaheem/research-portfolio/issues/104) | **1521** | 17 | 9W / 1D / 7L |
| 69 | [#2 — [Idea] Transportable response signatures for molecularly matched therapy in advanced pancreatic cancer](https://github.com/kayoderaheem/research-portfolio/issues/2) | **1521** | 36 | 19W / 0D / 17L |
| 70 | [#75 — [Idea] External clinical-use validation of MRI-proteomic response prediction in rectal cancer](https://github.com/kayoderaheem/research-portfolio/issues/75) | **1521** | 18 | 10W / 0D / 8L |
| 71 | [#131 — [Idea] External clinical-use validation of multimodal tarsal tunnel diagnosis](https://github.com/kayoderaheem/research-portfolio/issues/131) | **1521** | 16 | 9W / 0D / 7L |
| 72 | [#136 — [Idea] Incremental decision value of retinal imaging beyond clinical cardiovascular risk assessment](https://github.com/kayoderaheem/research-portfolio/issues/136) | **1521** | 12 | 7W / 0D / 5L |
| 73 | [#132 — [Idea] Incremental multimodal arrhythmic-risk value for genotype-informed ICD decisions in dilated cardiomyopathy](https://github.com/kayoderaheem/research-portfolio/issues/132) | **1520** | 16 | 9W / 0D / 7L |
| 74 | [#133 — [Idea] Decision-value decomposition of photon-counting CT and MRI for molecularly informed colorectal liver metastasis management](https://github.com/kayoderaheem/research-portfolio/issues/133) | **1519** | 21 | 11W / 1D / 9L |
| 75 | [#156 — [Idea] Test whether ex vivo ischemia distorts tumor drug-sensitivity rankings](https://github.com/kayoderaheem/research-portfolio/issues/156) | **1518** | 17 | 9W / 0D / 8L |
| 76 | [#39 — [Idea] Composition-aware counterfactuals for unseen perturbations across tissue neighborhoods](https://github.com/kayoderaheem/research-portfolio/issues/39) | **1517** | 38 | 20W / 0D / 18L |
| 77 | [#181 — [Idea] Test whether paclitaxel response signatures predict taxane-specific benefit](https://github.com/kayoderaheem/research-portfolio/issues/181) | **1515** | 18 | 9W / 1D / 8L |
| 78 | [#148 — [Idea] Falsifiable context transfer for NGLY1 microglial perturbations](https://github.com/kayoderaheem/research-portfolio/issues/148) | **1512** | 23 | 12W / 0D / 11L |
| 79 | [#98 — [Idea] Virtual-cell identifiability of cooperative histone-code perturbations](https://github.com/kayoderaheem/research-portfolio/issues/98) | **1505** | 24 | 12W / 0D / 12L |
| 80 | [#140 — [Idea] Identifying cytosolic-access effects in perturbation-response models](https://github.com/kayoderaheem/research-portfolio/issues/140) | **1498** | 34 | 17W / 0D / 17L |
| 81 | [#130 — [Idea] Congestion-aware multimodal prediction of cardiovascular drug exposure and response](https://github.com/kayoderaheem/research-portfolio/issues/130) | **1481** | 18 | 8W / 0D / 10L |
| 82 | [#137 — [Idea] Decision value of autonomic recovery monitoring after cardiac surgery](https://github.com/kayoderaheem/research-portfolio/issues/137) | **1480** | 16 | 7W / 0D / 9L |
| 83 | [#165 — [Idea] Test MRI’s incremental value for mixed amyloid–vascular trial stratification](https://github.com/kayoderaheem/research-portfolio/issues/165) | **1479** | 14 | 6W / 0D / 8L |
| 84 | [#182 — [Idea] Spatial CXCR2-positive myeloid niches in colorectal cancer checkpoint response](https://github.com/kayoderaheem/research-portfolio/issues/182) | **1478** | 10 | 4W / 0D / 6L |
| 85 | [#117 — [Idea] Reproducible treatment-induced state transitions after epigenetic therapy in gastric cancer](https://github.com/kayoderaheem/research-portfolio/issues/117) | **1478** | 24 | 11W / 0D / 13L |
| 86 | [#118 — [Idea] Endothelial maturation niches as a tissue-context predictor of breast cancer treatment response](https://github.com/kayoderaheem/research-portfolio/issues/118) | **1478** | 22 | 10W / 0D / 12L |
| 87 | [#160 — [Idea] Test whether spatial context modifies CYC1-associated ferroptosis response in hepatocellular carcinoma](https://github.com/kayoderaheem/research-portfolio/issues/160) | **1477** | 18 | 8W / 0D / 10L |
| 88 | [#185 — [Idea] Spatial DC–Treg feedback as a predictor of checkpoint-combination response in pancreatic cancer](https://github.com/kayoderaheem/research-portfolio/issues/185) | **1477** | 6 | 2W / 0D / 4L |
| 89 | [#87 — [Idea] Spatially identifiable virtual-cell responses to unseen intracellular perturbations](https://github.com/kayoderaheem/research-portfolio/issues/87) | **1476** | 28 | 13W / 0D / 15L |
| 90 | [#134 — [Idea] External decision validation of gut-brain multimodal biomarkers for post-stroke cognitive impairment](https://github.com/kayoderaheem/research-portfolio/issues/134) | **1476** | 16 | 7W / 0D / 9L |
| 91 | [#103 — [Idea] Pharmacogenomic phenoconversion as a reversible source of apparent targeted-therapy resistance](https://github.com/kayoderaheem/research-portfolio/issues/103) | **1476** | 16 | 7W / 0D / 9L |
| 92 | [#149 — [Idea] Prospective falsification of melanoma IFN-gamma virtual-cell dynamics](https://github.com/kayoderaheem/research-portfolio/issues/149) | **1476** | 22 | 10W / 0D / 12L |
| 93 | [#146 — [Idea] Prospectively falsifiable SPDEF genotype-by-stress virtual cells](https://github.com/kayoderaheem/research-portfolio/issues/146) | **1476** | 14 | 6W / 0D / 8L |
| 94 | [#50 — [Idea] Population-calibrated pharmacogenomic prediction of tamoxifen benefit and endocrine resistance](https://github.com/kayoderaheem/research-portfolio/issues/50) | **1476** | 20 | 9W / 0D / 11L |
| 95 | [#55 — [Idea] Mutation-specific target engagement as a separator of intrinsic sensitivity and resistance](https://github.com/kayoderaheem/research-portfolio/issues/55) | **1476** | 32 | 15W / 0D / 17L |
| 96 | [#105 — [Idea] Bone-niche dependence of functional drug response in multiple myeloma](https://github.com/kayoderaheem/research-portfolio/issues/105) | **1475** | 20 | 9W / 0D / 11L |
| 97 | [#111 — [Idea] Cell-resolved pharmacodynamic niches predict antisense oligonucleotide treatment response](https://github.com/kayoderaheem/research-portfolio/issues/111) | **1475** | 12 | 5W / 0D / 7L |
| 98 | [#159 — [Idea] Test whether baseline blood–brain barrier states localize benefit from sonodynamic drug delivery in glioblastoma](https://github.com/kayoderaheem/research-portfolio/issues/159) | **1475** | 16 | 7W / 0D / 9L |
| 99 | [#49 — [Idea] Exposure-adjusted phosphoproteomic signatures of pharmacologic failure versus biological resistance](https://github.com/kayoderaheem/research-portfolio/issues/49) | **1475** | 20 | 9W / 0D / 11L |
| 100 | [#13 — [Idea] Spatial CAF–immune buffering of EGFR-targeted therapy in lung adenocarcinoma](https://github.com/kayoderaheem/research-portfolio/issues/13) | **1474** | 41 | 19W / 0D / 22L |
| 101 | [#89 — [Idea] Context-transfer limits of virtual cells for stress-history perturbations](https://github.com/kayoderaheem/research-portfolio/issues/89) | **1474** | 18 | 8W / 0D / 10L |
| 102 | [#67 — [Idea] Schwann-cell niche gating of reproducible chemotherapy-escape transitions in neuroblastoma](https://github.com/kayoderaheem/research-portfolio/issues/67) | **1473** | 22 | 10W / 0D / 12L |
| 103 | [#158 — [Idea] Test whether baseline lesional skin states improve dupilumab-response prediction in atopic dermatitis](https://github.com/kayoderaheem/research-portfolio/issues/158) | **1473** | 16 | 7W / 0D / 9L |
| 104 | [#93 — [Idea] Mechanism-identifiable virtual cells for bioenergetic perturbations](https://github.com/kayoderaheem/research-portfolio/issues/93) | **1472** | 31 | 14W / 0D / 17L |
| 105 | [#116 — [Idea] Pre-treatment immune niches that forecast glucocorticoid response in granulomatous lobular mastitis](https://github.com/kayoderaheem/research-portfolio/issues/116) | **1472** | 14 | 6W / 0D / 8L |
| 106 | [#7 — [Idea] Reproducible adaptive cell-state transitions after KRAS pathway blockade](https://github.com/kayoderaheem/research-portfolio/issues/7) | **1471** | 45 | 21W / 0D / 24L |
| 107 | [#127 — [Idea] Incremental decision value of atlas-anchored urine compartments for early diabetic kidney disease staging](https://github.com/kayoderaheem/research-portfolio/issues/127) | **1471** | 16 | 7W / 0D / 9L |
| 108 | [#65 — [Idea] Spatial fibroblast-state transitions as predictors of bazedoxifene response in cutaneous fibrosis](https://github.com/kayoderaheem/research-portfolio/issues/65) | **1471** | 29 | 13W / 0D / 16L |
| 109 | [#37 — [Idea] Prospective falsification of multimodal virtual-cell predictions for regulatory-state perturbations](https://github.com/kayoderaheem/research-portfolio/issues/37) | **1471** | 35 | 16W / 0D / 19L |
| 110 | [#92 — [Idea] Assay-transportable virtual-cell predictions from fresh to fixed tissue](https://github.com/kayoderaheem/research-portfolio/issues/92) | **1471** | 20 | 9W / 0D / 11L |
| 111 | [#77 — [Idea] Multimodal discrimination of active disease from persistent MRI lesions in intracranial tuberculoma](https://github.com/kayoderaheem/research-portfolio/issues/77) | **1470** | 17 | 7W / 0D / 10L |
| 112 | [#15 — [Idea] BMP-restraint failure and BCL2-high niches as predictors of diffuse gastric cancer treatment response](https://github.com/kayoderaheem/research-portfolio/issues/15) | **1470** | 40 | 18W / 1D / 21L |
| 113 | [#184 — [Idea] Chromatin priming of adaptive immunity during breast-cancer combination therapy](https://github.com/kayoderaheem/research-portfolio/issues/184) | **1468** | 11 | 4W / 0D / 7L |
| 114 | [#155 — [Idea] Test whether colorectal organoid drug-response scores transport across population contexts](https://github.com/kayoderaheem/research-portfolio/issues/155) | **1465** | 15 | 6W / 0D / 9L |
| 115 | [#154 — [Idea] Separate platinum radiosensitization from treatment delivery in cervical cancer](https://github.com/kayoderaheem/research-portfolio/issues/154) | **1465** | 13 | 5W / 0D / 8L |
| 116 | [#119 — [Idea] Spatial immune organization as a predictor of oncolytic virotherapy response in glioma](https://github.com/kayoderaheem/research-portfolio/issues/119) | **1465** | 13 | 5W / 0D / 8L |
| 117 | [#96 — [Idea] Counterfactual virtual cells for FGF-driven oligodendrocyte state transitions](https://github.com/kayoderaheem/research-portfolio/issues/96) | **1464** | 17 | 7W / 0D / 10L |
| 118 | [#54 — [Idea] Persistence and specificity of treatment-induced T-cell clones as a response discriminator in checkpoint therapy](https://github.com/kayoderaheem/research-portfolio/issues/54) | **1463** | 17 | 7W / 0D / 10L |
| 119 | [#1 — [Idea] Time-to-decision functional profiling for resistance-aware combination therapy](https://github.com/kayoderaheem/research-portfolio/issues/1) | **1462** | 46 | 21W / 0D / 25L |
| 120 | [#3 — [Idea] Early detection of DNA-damage-tolerance escape during genotoxic therapy](https://github.com/kayoderaheem/research-portfolio/issues/3) | **1462** | 27 | 12W / 0D / 15L |
| 121 | [#162 — [Idea] Test whether epithelial-state and immune-context features predict esophageal immunotherapy resistance](https://github.com/kayoderaheem/research-portfolio/issues/162) | **1462** | 15 | 6W / 0D / 9L |
| 122 | [#11 — [Idea] Spatially constrained T-cell fitness states predicting blinatumomab response in B-cell leukemia](https://github.com/kayoderaheem/research-portfolio/issues/11) | **1461** | 29 | 12W / 1D / 16L |
| 123 | [#57 — [Idea] Pre-existing stromal architecture as an incremental predictor of bispecific-antibody response](https://github.com/kayoderaheem/research-portfolio/issues/57) | **1461** | 36 | 16W / 0D / 20L |
| 124 | [#5 — [Idea] Spatially resolved immune-priming trajectories during cervical chemoradiotherapy](https://github.com/kayoderaheem/research-portfolio/issues/5) | **1460** | 22 | 8W / 3D / 11L |
| 125 | [#142 — [Idea] Identifiable resistance-state transfer across differentiation and drug shifts](https://github.com/kayoderaheem/research-portfolio/issues/142) | **1458** | 12 | 4W / 0D / 8L |
| 126 | [#35 — [Idea] Causal transfer of chromatin-to-expression perturbation models across ATRX-deficient sarcoma states](https://github.com/kayoderaheem/research-portfolio/issues/35) | **1458** | 20 | 8W / 0D / 12L |
| 127 | [#113 — [Idea] Patient-reproducible lineage transitions at minimal residual disease after EGFR inhibition](https://github.com/kayoderaheem/research-portfolio/issues/113) | **1458** | 20 | 8W / 0D / 12L |
| 128 | [#76 — [Idea] Population- and site-calibrated multimodal fibrosis triage in pediatric MASLD](https://github.com/kayoderaheem/research-portfolio/issues/76) | **1458** | 24 | 10W / 0D / 14L |
| 129 | [#85 — [Idea] Particle-fraction-specific blood RNA value for clinically defined Alzheimer’s disease triage](https://github.com/kayoderaheem/research-portfolio/issues/85) | **1457** | 25 | 11W / 0D / 14L |
| 130 | [#40 — [Idea] Context-aware virtual screening of apoptosis combinations in germ cell tumors](https://github.com/kayoderaheem/research-portfolio/issues/40) | **1457** | 41 | 18W / 1D / 22L |
| 131 | [#122 — [Idea] Perivascular immune-state transitions during chemotherapy response](https://github.com/kayoderaheem/research-portfolio/issues/122) | **1456** | 20 | 8W / 0D / 12L |
| 132 | [#97 — [Idea] Virtual-cell prediction of mechanical recovery and alveolar niche memory](https://github.com/kayoderaheem/research-portfolio/issues/97) | **1456** | 14 | 5W / 0D / 9L |
| 133 | [#10 — [Idea] Metabolite-defined resident-memory niches that determine checkpoint response in hepatocellular carcinoma](https://github.com/kayoderaheem/research-portfolio/issues/10) | **1456** | 34 | 15W / 0D / 19L |
| 134 | [#18 — [Idea] Spatially resolved metabolic-inflammatory routes to gemcitabine resistance in cholangiocarcinoma](https://github.com/kayoderaheem/research-portfolio/issues/18) | **1455** | 41 | 18W / 1D / 22L |
| 135 | [#106 — [Idea] Replicate-aware prediction of actionable resistance trajectories under targeted therapy](https://github.com/kayoderaheem/research-portfolio/issues/106) | **1455** | 20 | 8W / 0D / 12L |
| 136 | [#128 — [Idea] External clinical-use validation of blood–urine metabolite panels for autism diagnostic triage](https://github.com/kayoderaheem/research-portfolio/issues/128) | **1455** | 14 | 5W / 0D / 9L |
| 137 | [#114 — [Idea] DOK3-CARD9 macrophage-state transitions as reproducible determinants of PD-1 blockade response](https://github.com/kayoderaheem/research-portfolio/issues/114) | **1455** | 26 | 11W / 0D / 15L |
| 138 | [#115 — [Idea] Invasive-front hybrid states and tissue context as predictors of MYC-inhibitor response in pancreatic cancer](https://github.com/kayoderaheem/research-portfolio/issues/115) | **1455** | 12 | 4W / 0D / 8L |
| 139 | [#66 — [Idea] Architecture-aware prediction of treatment response in glioblastoma beyond cellular composition](https://github.com/kayoderaheem/research-portfolio/issues/66) | **1454** | 32 | 14W / 0D / 18L |
| 140 | [#9 — [Idea] Spatially resolved IL-17 and retinoid states predicting tunnel-directed therapy response in hidradenitis suppurativa](https://github.com/kayoderaheem/research-portfolio/issues/9) | **1454** | 45 | 20W / 1D / 24L |
| 141 | [#53 — [Idea] Early treatment-decision value of heterogeneity trajectories in HER2-targeted bladder cancer](https://github.com/kayoderaheem/research-portfolio/issues/53) | **1454** | 22 | 9W / 0D / 13L |
| 142 | [#161 — [Idea] Test whether nutrient-stressed pancreatic tumor niches predict chemotherapy tolerance](https://github.com/kayoderaheem/research-portfolio/issues/161) | **1454** | 12 | 4W / 0D / 8L |
| 143 | [#64 — [Idea] Myeloid-primed necrosis trajectories predict STING-agonist response in osteosarcoma](https://github.com/kayoderaheem/research-portfolio/issues/64) | **1454** | 20 | 8W / 0D / 12L |
| 144 | [#62 — [Idea] Reproducible tumor–lung interface ERK adaptation after MCL1 inhibition](https://github.com/kayoderaheem/research-portfolio/issues/62) | **1453** | 30 | 13W / 0D / 17L |
| 145 | [#52 — [Idea] Isoform-switching mechanisms that separate intrinsic from acquired drug resistance](https://github.com/kayoderaheem/research-portfolio/issues/52) | **1453** | 16 | 6W / 0D / 10L |
| 146 | [#99 — [Idea] Abstention-calibrated molecular treatment recommendations for precision oncology](https://github.com/kayoderaheem/research-portfolio/issues/99) | **1452** | 18 | 7W / 0D / 11L |
| 147 | [#8 — [Idea] Metastatic-site spatial niches that modify ALK-inhibitor response](https://github.com/kayoderaheem/research-portfolio/issues/8) | **1452** | 26 | 11W / 0D / 15L |
| 148 | [#68 — [Idea] Local IL-15 access states as predictors of innate-cell therapy response in brain metastases](https://github.com/kayoderaheem/research-portfolio/issues/68) | **1452** | 18 | 7W / 0D / 11L |
| 149 | [#101 — [Idea] Separating pre-existing from therapy-selected resistance in relapsed lymphoma](https://github.com/kayoderaheem/research-portfolio/issues/101) | **1452** | 20 | 8W / 0D / 12L |
| 150 | [#110 — [Idea] Endpoint concordance of histologic, imaging, and circulating response signals in osteosarcoma neoadjuvant therapy](https://github.com/kayoderaheem/research-portfolio/issues/110) | **1452** | 12 | 4W / 0D / 8L |
| 151 | [#19 — [Idea] Spatially gated ZNF423-stress transitions predicting therapy escape in NF1-associated MPNST](https://github.com/kayoderaheem/research-portfolio/issues/19) | **1450** | 22 | 9W / 0D / 13L |
| 152 | [#4 — [Idea] Reproducible myeloid-niche remodeling as a determinant of metastatic immunotherapy response](https://github.com/kayoderaheem/research-portfolio/issues/4) | **1450** | 27 | 11W / 1D / 15L |
| 153 | [#34 — [Idea] Prospective falsification of a dynamic proteomic virtual cell across unseen therapies and organoid contexts](https://github.com/kayoderaheem/research-portfolio/issues/34) | **1450** | 18 | 7W / 0D / 11L |
| 154 | [#26 — [Idea] Site-robust multimodal risk stratification for fetal growth restriction management](https://github.com/kayoderaheem/research-portfolio/issues/26) | **1450** | 24 | 10W / 0D / 14L |
| 155 | [#143 — [Idea] Falsifiable virtual-cell test of enhancer-memory counterfactuals](https://github.com/kayoderaheem/research-portfolio/issues/143) | **1447** | 13 | 4W / 0D / 9L |
| 156 | [#46 — [Idea] TET2-mutant clonal-hematopoiesis macrophages as a reversible cause of BRAF/MEK resistance in anaplastic thyroid cancer](https://github.com/kayoderaheem/research-portfolio/issues/46) | **1447** | 12 | 3W / 1D / 8L |
| 157 | [#29 — [Idea] Defining a clinical-use pathway for urine microRNA as an incremental toxicity biomarker in prostate SBRT](https://github.com/kayoderaheem/research-portfolio/issues/29) | **1446** | 23 | 9W / 0D / 14L |
| 158 | [#38 — [Idea] Cross-species identifiability of conserved versus context-specific perturbation responses](https://github.com/kayoderaheem/research-portfolio/issues/38) | **1446** | 17 | 6W / 0D / 11L |
| 159 | [#41 — [Idea] Falsifying resettable virtual-cell models of quiescent chromatin](https://github.com/kayoderaheem/research-portfolio/issues/41) | **1445** | 31 | 13W / 0D / 18L |
| 160 | [#109 — [Idea] Genome-derived structural resistance markers from FFPE tumors beyond exome sequencing](https://github.com/kayoderaheem/research-portfolio/issues/109) | **1445** | 21 | 8W / 0D / 13L |
| 161 | [#88 — [Idea] Prospective falsification of chromatin-to-expression counterfactuals](https://github.com/kayoderaheem/research-portfolio/issues/88) | **1444** | 17 | 6W / 0D / 11L |
| 162 | [#23 — [Idea] Incremental value of dynamic inflammation for recovery-guided rehabilitation after knee arthroplasty](https://github.com/kayoderaheem/research-portfolio/issues/23) | **1444** | 33 | 14W / 0D / 19L |
| 163 | [#94 — [Idea] Paracrine-aware virtual cells for engineered astrocyte perturbations](https://github.com/kayoderaheem/research-portfolio/issues/94) | **1444** | 17 | 6W / 0D / 11L |
| 164 | [#124 — [Idea] Population- and site-calibrated multimodal prediction of anti-tuberculosis drug-induced liver injury](https://github.com/kayoderaheem/research-portfolio/issues/124) | **1443** | 13 | 4W / 0D / 9L |
| 165 | [#82 — [Idea] Clinical-use validation of multimodal GFAP trajectory monitoring in pediatric Alexander disease](https://github.com/kayoderaheem/research-portfolio/issues/82) | **1441** | 17 | 6W / 0D / 11L |
| 166 | [#22 — [Idea] Transportable validation of a therapy-responsive pathogenic immune state in multiple sclerosis](https://github.com/kayoderaheem/research-portfolio/issues/22) | **1438** | 21 | 8W / 0D / 13L |
| 167 | [#32 — [Idea] Clinical-use validation of multimodal myocarditis triage for immunotherapy and intensive monitoring](https://github.com/kayoderaheem/research-portfolio/issues/32) | **1434** | 28 | 11W / 0D / 17L |
| 168 | [#74 — [Idea] Site-calibrated maternal-placental-fetal multimodal risk stratification for neonatal immune-metabolic follow-up](https://github.com/kayoderaheem/research-portfolio/issues/74) | **1432** | 16 | 5W / 0D / 11L |
| 169 | [#59 — [Idea] Spatial access states that determine engineered T-cell treatment response](https://github.com/kayoderaheem/research-portfolio/issues/59) | **1429** | 18 | 6W / 0D / 12L |
| 170 | [#163 — [Idea] Test whether spatial lineage competence predicts response to IDH1 inhibition in cholangiocarcinoma](https://github.com/kayoderaheem/research-portfolio/issues/163) | **1428** | 14 | 4W / 0D / 10L |
| 171 | [#125 — [Idea] Mechanically calibrated multimodal phenotyping for personalized osteoarthritis load management](https://github.com/kayoderaheem/research-portfolio/issues/125) | **1410** | 12 | 2W / 0D / 10L |
| 172 | [#79 — [Idea] Pathogen-aware multimodal calibration for pulmonary sepsis treatment selection](https://github.com/kayoderaheem/research-portfolio/issues/79) | **1408** | 16 | 4W / 0D / 12L |
| 173 | [#58 — [Idea] Reproducible IFN-response trajectories that separate immune execution from adaptive escape](https://github.com/kayoderaheem/research-portfolio/issues/58) | **1407** | 16 | 4W / 0D / 12L |
| 174 | [#107 — [Idea] Flux-constrained metabolic response signatures across tumor sampling contexts](https://github.com/kayoderaheem/research-portfolio/issues/107) | **1407** | 12 | 2W / 0D / 10L |
| 175 | [#44 — [Idea] Early functional detection of hypoxia-mediated resistance before radiographic treatment failure](https://github.com/kayoderaheem/research-portfolio/issues/44) | **1407** | 24 | 8W / 0D / 16L |
| 176 | [#72 — [Idea] Clinical-use validation of YTHDC1 condensate state as a treatment-selection biomarker for METTL3 inhibition](https://github.com/kayoderaheem/research-portfolio/issues/72) | **1400** | 17 | 4W / 0D / 13L |
| 177 | [#47 — [Idea] Cross-cancer validation of lactate-transport states as predictors of drug-tolerant persistence](https://github.com/kayoderaheem/research-portfolio/issues/47) | **1395** | 15 | 3W / 0D / 12L |
| 178 | [#6 — [Idea] Mechanical-niche states that forecast glioblastoma radioresistance](https://github.com/kayoderaheem/research-portfolio/issues/6) | **1386** | 20 | 5W / 0D / 15L |
| 179 | [#179 — [Idea] Separate lineage change from metastatic-site effects in resistant BRAF-mutant thyroid cancer](https://github.com/kayoderaheem/research-portfolio/issues/179) | **1385** | 16 | 3W / 0D / 13L |
| 180 | [#21 — [Idea] Decision-value thresholds for multimodal treatment matching in opioid use disorder](https://github.com/kayoderaheem/research-portfolio/issues/21) | **1385** | 17 | 3W / 0D / 14L |
| 181 | [#12 — [Idea] Antigen-presentation escape neighborhoods predicting checkpoint response in melanoma with HIV](https://github.com/kayoderaheem/research-portfolio/issues/12) | **1367** | 16 | 2W / 0D / 14L |
| 182 | [#95 — [Idea] Evolution-aware virtual cells for unseen therapy resistance states](https://github.com/kayoderaheem/research-portfolio/issues/95) | **1365** | 12 | 0W / 0D / 12L |

_Last synchronized: 2027-01-02 16:22 UTC._
<!-- RESEARCH_ELO_END -->

## Add ideas manually

Automation and human judgment can coexist. Use either issue form:

- [Quick Research Idea](https://github.com/kayoderaheem/research-portfolio/issues/new?template=quick-research-idea.yml) for an early question.
- [Deep Evaluation](https://github.com/kayoderaheem/research-portfolio/issues/new?template=deep-evaluation.yml) for a project approaching commitment.

Keep the `[Idea]` prefix. Owner-authored issues and validated automated issues are eligible for comparison.

## The adapted problem-choice framework

The system makes six practices concrete:

1. **Generate in parallel.** Compare several important problems before committing.
2. **Name the optimization function.** Decide what impact means for the project.
3. **Fix one anchor.** Hold the scientific goal or unique capability fixed and let models, datasets, cohorts, assays, and modalities float.
4. **Map assumptions.** Separate scientific-reality assumptions from technical-capability assumptions and record time-to-readout.
5. **Test the weakest link early.** Run the cheapest experiment that can genuinely change the decision.
6. **Keep every branch useful.** Define what to do after positive, ambiguous, and negative results, and preserve residual learning if the favored hypothesis fails.

See [the full adaptation notes](docs/framework.md) and the [`drug-response/`](drug-response/) workspace for reusable paper and idea cards.

## Run the checks locally

No Python packages are required.

```bash
python -m unittest discover -s tests -v
python -m py_compile scripts/*.py
python -m json.tool config/research-focus.json >/dev/null
```

The automation itself runs in GitHub Actions and installs the official GitHub Copilot CLI during a run. The repository owner must have Copilot access that permits Copilot requests from Actions. No long-lived personal access token is stored. OpenAlex and Semantic Scholar work without repository secrets at lower public rate limits; optional `OPENALEX_API_KEY` and `SEMANTIC_SCHOLAR_API_KEY` repository secrets can improve reliability.

## Responsible use

- Treat every generated item as a candidate for expert challenge, not a recommendation to begin a study.
- Verify novelty with a documented literature review before making novelty claims.
- Never place patient identifiers, protected health information, unpublished sensitive data, credentials, or access tokens in public issues or configuration.
- Pre-register decisive endpoints, data exclusions, and validation rules when appropriate.
- Preserve negative results and reasons for stopping; they are part of the research record.
- Do not use the scores or rankings to evaluate people.

## Design references

- Fischbach MA. [Problem choice and decision trees in science and engineering](https://doi.org/10.1016/j.cell.2024.03.012). *Cell*. 2024;187(8):1828–1833.
- Stanford Engineering. [How to pick—and solve—the next great problem](https://engineering.stanford.edu/news/how-pick-and-solve-next-great-problem).
- GitHub. [Using GitHub Copilot CLI in GitHub Actions](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli-in-actions).
- GitHub Agentic Workflows. [Creating workflows](https://github.github.com/gh-aw/setup/creating-workflows/) and [safe outputs](https://github.github.com/gh-aw/reference/safe-outputs/).
- GitHub Next. [Weekly research workflow example](https://github.com/githubnext/agentics/blob/main/workflows/weekly-research.md).
- GitHub. [Daily arXiv researcher example](https://github.com/github/gh-aw/blob/main/.github/workflows/daily-arxiv-researcher.md).

## License

Repository code and original documentation are available under the [MIT License](LICENSE). Cited works remain the property of their respective rights holders.
