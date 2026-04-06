# Project Plan  
_Re-analyse real sequencing data from:_
**“RNA‑seq and Tn‑seq reveal fitness determinants of vancomycin‑resistant Enterococcus faecium during growth in human serum” — Zhang et al., 2017**

The project plan summarises the outlines of the project (aim, data and sample type(s), analyses and softwares, timeline, and data management plan.

---

### Overall aims of this project are to:
- gain experience using common bioinformatics tools and methods for sequence analysis
- develop own workflow and learn to build and manage a clear and updated Github repository
- learn to answer important biological question through the interpretation of our analyses
- learn to troubleshoot errors

### My specific research questions:
- Which genes are differentially expressed when *E.faecium E745* is grown in human serum vs BHI (rich medium)?
- Does serum exposure induce genes associated with host adaptation or immune evasion?
(- Which annotated pathways are activated in serum, and how do they relate to known virulence or stress‑response mechanisms?)

---

<details>
  <summary><h2>Analyses (steps, software, input/output etc.)</h2></summary>

This project includes (mandatory):
- **Genome assembly with PacBio reads**  
- **Assembly evaluation**  
- **Structural and functional annotation**  
- **Synteny comparison with a closely related genome**  
- **Reads preprocessing (QC + trimming)**  
- **RNA‑seq alignment against the assembled genome**  
- **Differential expression analysis (serum vs rich medium)**

---

## **A. Genome Assembly Workflow**

| Step | Description | Software | Notes |
|------|-------------|----------|-------|
| 1 | Download PacBio reads (ENA PRJEB19025) | — | Required for assembly |
| 2 | Long‑read assembly | Canu | Paper used Celera |
| 3 | Hybrid gap closing | SPAdes | Paper used SPAdes |
| 4 | Assembly polishing | BWA, samtools, bcftools | Align Illumina reads to correct errors |
| 5 | Generate final assembly | — | Produces chromosome + plasmids |

**Input**
- PacBio long‑read (*fastq* - *E. faecium* E745 genomic DNA)
- Illumina short‑read (*fastq* - for polishing)

**Process**
- Long‑read assembly using **Canu**
- Hybrid gap closing with **SPAdes**
- Polishing with **BWA**, **samtools**, **bcftools**

**Output**
- Final assembled genome (*fasta*) containing chromosome and plasmids
---

## **B. Assembly Evaluation**

| Step | Description | Software |
|------|-------------|----------|
| 1 | Assembly quality metrics | QUAST |
| 2 | Coverage estimation | samtools |
| 3 | Error inspection | samtools, bcftools |

**Input**
- Assembled genome (*fasta*)
- Illumina reads (*fastq*)

**Process**
- Quality assessment with **QUAST**
- Coverage estimation using **samtools**
- Error inspection using **bcftools**

**Output**
- Quality metrics report (*html*, *tsv*)
- Coverage depth statistics (*txt*, *bam*)
- Variant calls (*vcf*)
---

## **C. Structural & Functional Annotation**

| Step | Description | Software |
|------|-------------|----------|
| 1 | Predict genes, CDS, RNAs | Prokka |
| 2 | Generate GFF files | Prokka | Used for RNA‑seq alignment and synteny |

**Input**
- Polished genome assembly (*fasta*)

**Process**
- Gene prediction and functional annotation using **Prokka**

**Output**
- Annotated genome files (*gff*)
- Functional gene lists and summary tables (*txt*, *tsv/csv*)
---

## **D. Synteny Comparison**

| Step | Description | Software |
|------|-------------|----------|
| 1 | Identify a closely related *E. faecium* genome | NCBI GenBank |
| 2 | Generate whole‑genome alignment (pairwise) | **BLASTN** |
| 3 | Synteny visualisation | **ACT (Artemis Comparison Tool)** |

**Input**
- Annotated genome (*fasta*, *gff*)
- Reference genome(s) of related *E. faecium* strains (*fasta*, *gff*)

**Process**
- Whole‑genome alignment using **BLASTN**
- Synteny visualisation using **ACT**

**Output**
- Synteny alignment files (*act project files*)
- Synteny plots (*png*)
---

## **E. RNA‑seq Differential Expression Workflow**

| Step | Description | Software |
|------|-------------|----------|
| 1 | Download Illumina RNA‑seq paired-end reads  | — |
| 2 | Quality control | FastQC |
| 3 | Reads preprocessing/Trimming | Trimmomatic |
| 4 | Alignment to *my assembled genome* | BWA |
| 5 | Read counting | HTSeq |
| 6 | Differential expression | DESeq2 (R) |
| 7 | Visualisation | R, ggplot2 etc. |
| 8 | Interpretation and comparison with paper | — |

### *Reads Preprocessing:*

**Input**
- Raw RNA‑seq reads (*fastq*) from BHI and serum conditions

**Process**
- Quality control with **FastQC**
- Adapter and quality trimming using **Trimmomatic**

**Output**
- Cleaned RNA‑seq reads (*fastq*)

### *RNA-seq alignment against assembled genome:*

**Input**
- Cleaned RNA‑seq reads (*fastq*)
- Annotated genome (*fasta*, *gff*)

**Process**
- Alignment using **BWA**
- Sorting and indexing with **samtools**

**Output**
- Aligned reads (*bam*)
- Alignment statistics (*txt*)

### *RNA‑seq Read Counting (HTSeq, paired‑end reads):*

**Input**
- Aligned RNA‑seq reads (*bam*)  
- Genome annotation (*gff*)

**Process**
- Gene‑level read counting using **HTSeq‑count**

**Output**
- Gene‑level count matrix (*tsv*)

### *Differential expression:*

**Input**
- Gene‑level count matrix (*tsv/csv*)
- Sample metadata (*csv*)

**Process**
- Normalisation and statistical testing using **DESeq2**
- Visualisation using **R**(*ggplot2*)

**Output**
- Differential expression tables (*csv*)
- Volcano plots and heatmaps (*png*)
- Pathway enrichment results (*tsv/csv*, *png*)

</details>

---

<details>
  <summary><h2>Workflow diagram</h2></summary>

*flowchart generated using draw.io*

<img src="https://github.com/user-attachments/assets/178166d2-81ee-465d-8ef4-9099740bd251" style="max-width:100%;">

</details>

---
<img width="3334" height="2828" alt="Genome analysis drawio (2)" src="https://github.com/user-attachments/assets/5cc2f196-d694-4ad9-a2d9-7e2e8733a67f" / style="max-width:100%;">



