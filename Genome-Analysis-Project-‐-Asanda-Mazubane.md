# Project Plan  
_Re-analyse real sequencing data from:_
**“RNA‑seq and Tn‑seq reveal fitness determinants of vancomycin‑resistant Enterococcus faecium during growth in human serum” — Zhang et al., 2017**

The project plan summarises the outlines of the project (aim, data and sample type(s), analyses and softwares, timeline, and data management plan.

---

### Overall aims of this project are to:
- gain experience using common bioinformatics tools and methods for sequence analysis
- develop own workflow and learn to build and manage a clear and updated Github repository
- learn to answer important biological question through the interpretation of our analyses
- learn to troubleshoot errors and 

### My specific research questions:
- Which genes are differentially expressed when *E.faecium E745* is grown in human serum vs BHI (rich medium)?
- Does serum exposure induce genes associated with host adaptation or immune evasion?
- Which annotated pathways are activated in serum, and how do they relate to known virulence or stress‑response mechanisms?

---

## Data and Sample Types Required
*(generated with the help of AI)*

| Analysis Component | Data Type(s) Needed | Sample Type(s) | Description / Purpose |
|-------------------|---------------------|----------------|------------------------|
| **Genome Assembly** | PacBio long‑read FASTQ files | *E. faecium* E745 genomic DNA | Required to build the de novo long‑read assembly. |
|                   | Illumina short‑read FASTQ files | *E. faecium* E745 genomic DNA | Used for polishing and correcting assembly errors. |
| **Assembly Evaluation** | Assembled genome (FASTA) | — | Input for QUAST, coverage estimation, and error inspection. |
| **Genome Annotation** | Assembled genome (FASTA) | — | Prokka uses this to predict CDS, RNAs, and functional elements. |
|                   | Annotation files (GFF, GBK) | — | Output used for RNA‑seq and synteny analyses. |
| **Synteny Comparison** | Reference genome(s) of related *E. faecium* strains (FASTA + GFF) | Related *E. faecium* strains | Used to compare genome structure and conserved regions. |
| **RNA‑seq Analysis** | Paired‑end RNA‑seq FASTQ files | *E. faecium* E745 grown in rich medium (BHI) | Condition 1 for differential expression. |
|                   | Paired‑end RNA‑seq FASTQ files | *E. faecium* E745 grown in heat‑inactivated human serum | Condition 2 for differential expression. |
|                   | BAM alignment files | — | Generated after mapping reads to the assembled genome. |
|                   | Gene‑level count matrices | — | Input for DESeq2. |
|                   | DESeq2 results tables | — | Output for interpretation and comparison with the study. |

---
## Input/Output Workflow table

## Input → Process → Output Workflow

| Analysis Component | Input Data / Samples | Process / Tools | Output Data / Files |
|--------------------|----------------------|------------------|----------------------|
| **Genome Assembly (PacBio)** | PacBio long‑read FASTQ; Illumina short‑read FASTQ | Long‑read assembly (Canu/Flye); hybrid gap closing (SPAdes); polishing (BWA, samtools, bcftools) | Final assembled genome (FASTA: chromosome + plasmids) |
| **Assembly Evaluation** | Assembled genome (FASTA); Illumina reads (FASTQ) | QUAST metrics; coverage estimation (samtools); error inspection (bcftools) | Quality report (HTML/TSV); coverage stats (TXT/BAM); variant calls (VCF) |
| **Structural & Functional Annotation** | Polished genome assembly (FASTA) | Prokka annotation | Annotated genome (GFF, GBK, FAA, FNA); gene lists & functional summaries |
| **Synteny Comparison** | Annotated genome (FASTA + GFF); reference genome(s) (FASTA + GFF) | Whole‑genome alignment (BLASTN or MUMmer); synteny visualisation (ACT) | Synteny alignment files; ACT visualisation plots (PNG/SVG) |
| **Reads Preprocessing (QC + Trimming)** | Raw RNA‑seq FASTQ (BHI + serum conditions) | FastQC quality check; Trimmomatic trimming | Cleaned RNA‑seq FASTQ |
| **RNA‑seq Alignment** | Cleaned RNA‑seq FASTQ; annotated genome (FASTA/GFF) | Alignment with HISAT2 or BWA; sorting/indexing with samtools | BAM alignment files; alignment statistics |
| **Differential Expression (Serum vs BHI)** | Count matrix (CSV/TSV); sample metadata | DESeq2 normalisation + statistical testing; visualisation (R/ggplot2) | DE tables; volcano plots; heatmaps; pathway enrichment results |

---

