# ariadne
### A species-agnostic variant prioritisation framework for genome editing in de-extinction programmes

---

> *In Greek mythology, Ariadne provided the thread that made it possible to navigate the labyrinth. This tool provides the thread through the variant space.*

---

## Overview

De-extinction programmes face a fundamental unsolved problem: a reconstructed genome contains millions of variants relative to its closest living relative, but only a small fraction of those variants drive meaningful phenotypic divergence. Identifying that fraction — and determining in what order to introduce edits, and how to introduce them efficiently — is currently done by a combination of expert curation and educated guessing.

Ariadne is a computational pipeline that replaces that guesswork with a principled, multi-signal, interpretable prioritisation framework. Given two genomes — one extant, one reconstructed from ancient DNA — it produces a tiered, auditable, experimentally actionable ranked edit list suitable for direct use by a wet lab team.

The demonstration case is *Thylacinus cynocephalus* (thylacine) versus *Sarcophilus harrisii* (Tasmanian devil), using the Pask laboratory 2022 reference genome. The framework is species-agnostic and extensible to any pair of sufficiently related genomes.

---

## The Problem

The thylacine genome contains approximately 3.3 billion base pairs. Relative to the Tasmanian devil, millions of positions differ. The vast majority are neutral — the product of drift over 40–45 million years of divergence. A small subset encode the phenotypic differences that define the thylacine as a distinct species: its skull morphology, jaw mechanics, coat patterning, tail stiffness, sensory biology.

An editing programme that targets variants at random — or even by naive conservation scoring — will waste enormous resources on neutral sites while potentially missing the regulatory changes that drive the most significant morphological divergences. Current variant effect prediction tools (CADD, SIFT, PolyPhen) are calibrated on human pathogenic variants and do not address the question of cross-species phenotypic divergence.

No dedicated tooling exists for this problem. Ariadne is built to fill that gap.

---

## Architecture

Ariadne runs as a modular Snakemake pipeline. Each module produces scored output that feeds into a central prioritisation engine. Modules can be run independently or as a complete end-to-end workflow.

```
ariadne/
├── modules/
│   ├── 01_adna_quality/          # Ancient DNA damage assessment and confidence weighting
│   ├── 02_alignment/             # Whole-genome alignment and variant calling
│   ├── 03_selection/             # Lineage-specific selection and convergence detection
│   ├── 04_structural/            # AlphaFold2 delta-scoring and MD simulation
│   ├── 05_regulatory/            # Enformer-based regulatory variant effect prediction
│   └── 06_editability/           # CRISPR base/prime editor scoring and multiplexing
├── engine/
│   ├── prioritisation.py         # Multi-signal score aggregation and tiering
│   ├── confidence.py             # Uncertainty propagation across signal layers
│   └── output.py                 # Report generation and predictions register
├── validation/
│   ├── dog_wolf_benchmark/       # Retrospective validation on known functional variants
│   └── dftd_benchmark/           # DFTD resistance variant recovery benchmark
├── data/
│   ├── reference/                # Devil and thylacine reference genomes
│   └── auxiliary/                # Marsupial outgroup alignments, ATAC-seq, ChIP-seq
├── config/
│   └── config.yaml               # Pipeline configuration
├── envs/                         # Conda environment definitions per module
└── workflow/
    └── Snakefile                 # Master workflow definition
```

---

## Signal Layers

### 1. Ancient DNA Quality Weighting

Ancient DNA carries characteristic post-mortem damage: cytosine deamination producing C→T transitions (particularly at fragment ends), fragmentation, and variable coverage. Variant calls from damaged sites are unreliable and must not be treated equivalently to high-confidence calls.

Every variant entering the pipeline is assigned a **damage-adjusted confidence score** derived from:
- MapDamage2 damage frequency at the called position
- Read depth at the locus
- Allele frequency consistency across independent specimens (where multiple samples exist)
- Fragment length distribution at the site

Variants called from high-damage sites are penalised. Variants confirmed across multiple independent ancient specimens are elevated. This layer runs before all others and its confidence scores propagate through the entire pipeline.

**Tools**: MapDamage2, ATLAS, GATK (damage-aware mode)

---

### 2. Whole-Genome Alignment and Variant Calling

Pairwise alignment of the thylacine and devil reference genomes, followed by structured variant calling across four variant classes:

- **SNPs and small indels** — standard calling via GATK HaplotypeCaller
- **Copy number variants** — gene family expansions and contractions (olfactory receptors, MHC, developmental gene clusters) via CNVnator and LUMPY
- **Structural variants** — inversions, translocations, large insertions via PBSV
- **Transposable element insertions** — thylacine-specific TE insertions near developmental genes via REPEATMASKER and custom annotation

All variant classes enter the prioritisation engine. TE insertions near genes with relevant developmental GO annotations are flagged as candidate regulatory variants — a class largely absent from existing prioritisation tools.

**Tools**: minimap2, GATK, CNVnator, LUMPY, PBSV, RepeatMasker

---

### 3. Lineage-Specific Selection and Cross-Clade Convergence

Not all variants that differ between thylacine and devil are equally informative. Variants driven by positive selection on the thylacine lineage are more likely to be phenotypically consequential than variants attributable to neutral drift.

**Lineage-specific selection**: multi-species marsupial alignment (devil, koala, wombat, eastern quoll, numbat, wallaby, opossum) with branch-site models (PAML codeml / HyPhy aBSREL) identifying genes under positive selection specifically on the thylacine branch.

**Cross-clade convergence detection**: the thylacine's convergent morphology with placental carnivores (particularly the wolf) is one of the most striking examples of convergent evolution in mammals. Sites under parallel positive selection in both the thylacine lineage *and* one or more placental carnivore lineages are flagged as **convergence candidates** — the strongest signal available for variants encoding carnivore-specific phenotype. This detector is a novel component of Ariadne and is not implemented in any existing variant prioritisation framework.

**Tools**: PAML, HyPhy, custom convergence detection module

---

### 4. Structural and Dynamic Impact

For coding variants, two-stage structural assessment:

**Stage 1 — AlphaFold2 delta-scoring**: AlphaFold2 predictions for devil and thylacine protein versions at divergent sites. A delta-score captures the change in predicted local confidence (pLDDT) and predicted aligned error (PAE) between versions. Variants producing substantial structural perturbation at functional sites (active sites, binding interfaces, known conserved motifs) are elevated.

**Stage 2 — Molecular dynamics simulation**: the top candidates from all other signal layers — approximately 20–50 variants — proceed to short MD simulation (100–500 ns, OpenMM with CHARMM36m forcefield). Per-residue flexibility (RMSF), overall stability (RMSD), and principal component analysis of dominant motion modes characterise dynamic differences between devil and thylacine homologues. For motor proteins such as myosin heavy chain, active site geometry across the trajectory is quantified.

MD is a precision instrument applied to a curated shortlist, not a brute-force screen across all variants.

**Tools**: AlphaFold2 (ColabFold), OpenMM, CHARMM-GUI, MDAnalysis

---

### 5. Regulatory Variant Effect Prediction

Morphological divergence between thylacine and devil is substantially driven by cis-regulatory changes — differences in when, where, and at what level developmental genes are expressed. Coding-only analyses miss this layer entirely.

Ariadne uses **Enformer** (Avsec et al., 2021), a sequence-to-epigenome deep learning model, to predict whether thylacine sequence at candidate regulatory loci drives different chromatin state or expression output than devil sequence. Devil ATAC-seq (chromatin accessibility) and H3K27ac ChIP-seq data from published Pask laboratory cell lines define the candidate regulatory element set. Thylacine-specific variants falling within predicted active enhancers or promoters near developmentally relevant genes are scored by predicted expression divergence.

This represents a novel application of Enformer to a de-extinction regulatory variant problem and is, to our knowledge, the first use of sequence-based epigenomic modelling in an extinct species editing context.

**Tools**: Enformer, custom ATAC-seq/ChIP-seq integration module

---

### 6. Editability Scoring

Biological priority is necessary but not sufficient. A variant that is functionally critical but technically inaccessible to current editing tools should be ranked below an equally important variant that is straightforwardly editable. Ariadne scores editability across four dimensions:

- **Base editability**: CBE/ABE window availability, PAM site presence and quality
- **Prime editability**: pegRNA designability via PrimeDesign (Hsu laboratory)
- **Off-target risk**: near-match frequency in the devil genome scored by mismatch position and type via Cas-OFFinder
- **Chromatin accessibility**: overlap with ATAC-seq peaks in devil iPSC lines

**Multiplexing compatibility** is scored as a fifth dimension: which high-priority variants can be co-delivered in a single editing round without guide RNA sequence conflicts or predicted off-target overlap? Efficient multiplexing is a key operational constraint for any programme attempting to introduce large numbers of edits, and no existing tool addresses it as a prioritisation dimension.

**Tools**: PrimeDesign, Cas-OFFinder, custom multiplexing compatibility module

---

## Output

### Tiered Ranked Variant List

Variants are assigned to three tiers based on combined signal scores and confidence:

| Tier | Criteria | Recommended action |
|------|----------|--------------------|
| **1 — Priority** | High confidence, high multi-signal impact, high editability | First targets for editing programme |
| **2 — Strategic** | High functional impact, editability challenges | Develop technical solutions, then prioritise |
| **3 — Monitor** | Elevated signal in one or two layers, uncertain impact | Retain for review as programme develops |

### Per-Variant Evidence Cards

Each variant in the output is accompanied by a structured evidence card detailing every signal layer score, confidence interval, ancient DNA quality metrics, and the specific biological rationale for its tier assignment. The ranking is fully auditable.

### Edit Cluster Maps

Genomic visualisations of regions where multiple Tier 1 variants cluster within multiplexing range — prime candidates for efficient co-delivery.

### Testable Predictions Register

The top 50 variants formatted as explicit, falsifiable experimental predictions: the devil sequence, the proposed thylacine edit, the predicted molecular consequence, and the assay that would confirm or refute the prediction. This register is the primary interface between Ariadne's computational output and wet lab validation.

---

## Validation

Ariadne's prioritisation logic is validated retrospectively before application to the thylacine case.

### Benchmark 1: Dog/Wolf Divergence
The dog/wolf genome pair has thousands of experimentally characterised functional variants in the literature. The pipeline is applied to this pair and evaluated on whether known functional variants rank above known neutral variants. AUC on this benchmark is the primary performance metric.

### Benchmark 2: DFTD Resistance
Devil facial tumour disease resistance variants are characterised in naturally resistant devil populations. Applying Ariadne to resistant versus susceptible devil genome comparison and evaluating recovery of known resistance-associated variants provides a biologically proximal validation case.

---

## Novel Contributions

1. **Ancient DNA quality-weighted variant confidence** integrated into a multi-signal prioritisation framework
2. **Cross-clade convergence detection** as a prioritisation signal for phenotype-encoding variants
3. **Enformer-based regulatory variant effect prediction** applied to extinct species genome editing
4. **Multiplexing compatibility scoring** as a variant editability dimension
5. **A species-agnostic, extensible framework** applicable to any sufficiently related genome pair

---

## Installation

```bash
git clone https://github.com/felixwalker345/ariadne
cd ariadne
conda env create -f envs/ariadne_base.yaml
conda activate ariadne
```

Individual module environments are defined in `envs/` and activated automatically by Snakemake. See `docs/installation.md` for full dependency documentation including AlphaFold2 weights and Enformer model setup.

---

## Quick Start

```bash
# Configure input genomes and parameters
cp config/config.yaml.example config/config.yaml
# edit config.yaml to point to your reference genomes and specify species pair

# Run full pipeline
snakemake --use-conda --cores 8

# Run individual module
snakemake --use-conda --cores 8 results/03_selection/convergence_candidates.tsv

# Generate output report
python engine/output.py --config config/config.yaml --output results/report/
```

A worked example using publicly available thylacine and devil reference data is provided in `docs/tutorial.md`.

---

## Data Requirements

| Data | Source | Notes |
|------|--------|-------|
| Thylacine reference genome | NCBI (Pask lab 2022, GCA_004024745.2) | Publicly available |
| Tasmanian devil reference genome | NCBI (mSarHar1.11) | Publicly available |
| Marsupial outgroup assemblies | NCBI | Koala, wombat, wallaby, opossum, quoll |
| Devil ATAC-seq | Published Pask lab data | See `data/README.md` for accessions |
| Devil H3K27ac ChIP-seq | Published Pask lab data | See `data/README.md` for accessions |
| Devil iPSC line data | Published literature | See `data/README.md` for accessions |

---

## Extending to Other Species Pairs

Ariadne is designed for reuse. To apply the pipeline to a new species pair (e.g. woolly mammoth/Asian elephant):

1. Update `config/config.yaml` with new reference genome paths and species metadata
2. Provide or generate marsupial/mammalian outgroup alignments for the new clade
3. Source appropriate ATAC-seq and ChIP-seq data from the extant species for the regulatory module
4. Rerun the full pipeline

The convergence detection module requires specification of the relevant placental comparator lineages for the new case. See `docs/extending.md` for a full walkthrough.

---

## Context and Motivation

This project was developed as an iGEM submission by [Team Name], University of Glasgow, [Year]. It was conceived in direct response to the operational challenges facing applied de-extinction programmes, particularly the variant prioritisation bottleneck identified in publicly available documentation from the Colossal Biosciences thylacine programme and the Pask laboratory.

We engaged with researchers in the field during the design phase. Their input shaped the editability scoring module, the multiplexing compatibility dimension, and the structure of the testable predictions register.

---

## Citing Ariadne

If you use Ariadne in your research, please cite:

```
[Citation to be added following publication]
```

---

## Contributing

Contributions are welcome. Please open an issue before beginning significant work so we can discuss scope and avoid duplication. See `CONTRIBUTING.md` for development guidelines.

---

## Licence

MIT Licence. See `LICENSE` for details.

---

## Acknowledgements

- Andrew Pask and the Thylacine Integrated Genomic Restoration Research (TIGRR) Laboratory, University of Melbourne, for producing and publishing the thylacine reference genome
- The Hsu Laboratory for PrimeDesign
- DeepMind for AlphaFold2 and Enformer

---

*Ariadne is an open science project. All pipeline outputs for the thylacine/devil demonstration case, including the scored variant dataset and testable predictions register, are released as community resources.*
