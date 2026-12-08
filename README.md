CD8 T-Cell Exhaustion in the PDAC Tumor Microenvironment
Single-cell RNA-seq analysis of tumor and adjacent-normal pancreas samples (GSE155698)

Overview
This project analyzes publicly available single-cell RNA-seq data from GEO accession GSE155698 to investigate whether tumor-infiltrating CD8 T cells exhibit transcriptional signatures associated with exhaustion in pancreatic ductal adenocarcinoma (PDAC).

The workflow includes quality control, clustering, cell-type annotation, CD8 T-cell identification, exhaustion scoring, pathway enrichment analysis, pseudotime analysis, and ligand-receptor inference.

Dataset
GEO accession: GSE155698
Tumor sample: GSM4710689
Adjacent-normal sample: GSM4710706
Platform: 10x Genomics single-cell RNA-seq
Reference publication: Steele et al., Nature Cancer (2020).

Research Question
Do tumor-infiltrating CD8 T cells exhibit transcriptional features consistent with exhaustion relative to CD8 T cells recovered from adjacent-normal pancreas?

Methods
Scanpy
Leiden clustering
UMAP
CellTypist annotation
Wilcoxon differential expression
GSEApy pathway enrichment
Diffusion pseudotime
LIANA ligand-receptor analysis
Key Findings
Tumor-associated CD8 T cells exhibited higher exhaustion scores than CD8 T cells from adjacent-normal tissue.
Interferon-response pathways were enriched in tumor-associated CD8 T cells.
Cell-composition observations were strongly influenced by donor and sampling effects.
Findings should be considered descriptive and hypothesis-generating.
Important Limitation
The tumor and adjacent-normal samples originate from different donors and different sexes. Consequently, tumor status, donor identity, sex, and batch effects are completely confounded and cannot be separated in this dataset.

Repository Structure
├── README.md
├── environment.yml
├── pdac-single-cell-cd8-exhaustion.ipynb
└── pdac-single-cell-cd8-exhaustion.html
