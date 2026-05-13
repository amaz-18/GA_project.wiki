 _Re-analyse real sequencing data from:_
**“RNA‑seq and Tn‑seq reveal fitness determinants of vancomycin‑resistant Enterococcus faecium during growth in human serum” -Zhang et al., 2017**

The project plan summarises the outlines of the project (aim, data and sample type(s), analyses and softwares, timeline, and data management plan.

**Disclaimer: The markdown layout and structure in this Wiki was done with some assistance from AI/LLM.* 

---

### Overall aims of this project:
- gain experience using common bioinformatics tools and methods for sequence analysis
- develop own workflow and learn to build and manage a clear and updated Github repository
- learn to answer important biological question through the interpretation of our analyses
- learn to troubleshoot errors

### My specific research questions:
- Which genes are differentially expressed when *E.faecium E745* is grown in human serum vs BHI (rich medium)?
- Does serum exposure induce genes associated with host adaptation or immune evasion?
- (Grade 4/5 extra: Assembly evaluation(BUSCO) & Annotation (eggNOGmapper))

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

## **A. Genome Assembly**

| Step | Description | Software | Notes |
|------|-------------|----------|-------|
| 1 | Download PacBio reads  |  | ENA PRJEB19025 |
| 2 | Reads quality control | FastQC |  |
| 2 | Reads trimming/pre-processing | Trimmomatics | Already trimmed |
| 3 | Long‑read assembly | Canu | Paper used Celera |
| 4 | Hybrid gap closing | SPAdes | Paper used SPAdes |
| 5 | Assembly polishing | BWA, bcftools | Align with trimmed Illumina reads to correct errors |
| 6 | Generate final assembly |  | Produces chromosome + plasmids |

**Input**
- PacBio long‑read (*fastq* - *E. faecium* E745 genomic DNA)
- Illumina short‑read (*fastq* - for polishing)

**Process**
- Reads quality control using **FastQC**
- Long‑read assembly using **Canu**
- Hybrid gap closing with **SPAdes**
- Polishing with **BWA**, **bcftools**

**Output**
- Final assembled genome (*fasta*) containing chromosome and plasmids
---

## **B. Assembly Evaluation**

| Step | Description | Software |
|------|-------------|----------|
| 1 | Assembly quality metrics | QUAST |
| 2 | (extra) Gene percentage%| BUSCO|
| 3 | (extra) Synteny quality control | MUMmerplots |

**Input**
- Assembled genome (*fasta*)
- Illumina reads (*fastq*)
- Illumina reads after mapping (*bam*, *bam.bai*)

**Process**
- Quality assessment with **QUAST**
- (extra for grade 4/5) Gene percentage% with **BUSCO** 
- (extra) Synteny quality control via MUMmerplot

**Output**
- Quality metrics report (*html*)
- (extra for grade 4/5) Gene percentage%/Report (*txt*)
- QC Plot (*png*)
---

## **C. Structural & Functional Annotation**

| Step | Description | Software |
|------|-------------|----------|
| 1 | Predict genes, CDS, RNAs | Prokka |
| 2 | Functional Annotation | Prokka |
| 3 | Generate GFF files | Prokka | Used for RNA‑seq, and synteny |
| 4 | (extra) Annotation refinement | EggNOGmapper | KEGG etc. |

**Input**
- Polished assembled genome(*fasta*)

**Process**
- Gene prediction and functional annotation using **Prokka**
- (extra for grade 4/5) Annotation refinement via **EggNOGmapper**

**Output**
- Annotated genome files (*gff*, **gtf*, *gbk*)
- (extra for grade 4/5) Protein sequence files (*faa*)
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
- Reference genome(s) of related *E. faecium* strains (*gbk*)

**Process**
- Whole‑genome alignment using **BLASTN**
- Synteny visualisation via **ACT**

**Output**
- Synteny alignment files (*act project files*)
- Synteny plots (*png*)
---

## **E. RNA‑seq Differential Expression**

| Step | Description | Software |
|------|-------------|----------|
| 1 | Download Illumina RNA‑seq paired-end reads  |  |
| 2 | Quality control | FastQC | befroe and after trimming |
| 3 | Reads preprocessing/Trimming | Trimmomatic |
| 4 | Alignment to *my assembled genome* | BWA |
| 5 | Read counting | HTSeq |
| 6 | Differential expression | DESeq2 (R) |
| 7 | Visualisation | R, ggplot2 etc. |
| 8 | Interpretation and comparison with paper |  |

### *Reads Preprocessing:*

**Input**
- Raw RNA‑seq reads (*fastq*) from BHI and serum conditions

**Process**
- Quality control with **FastQC**
- Preprocessing/trimming using **Trimmomatic**

**Output**
- Cleaned RNA‑seq reads (*fastq*)

### *RNA-seq alignment against assembled genome:*

**Input**
- Cleaned RNA‑seq reads (*fastq*)
- Annotated genome (*fasta*, *gff*)

**Process**
- Build index
- Alignment using **BWA**
- Convert to sorted bam  with **bcftools**

**Output**
- Aligned sorted reads (*bam*)
- Alignment statistics (*txt*)

### *RNA‑seq Read Counting (HTSeq, paired‑end reads):*

**Input**
- Sorted RNA‑seq reads (*bam*)  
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
- Visualisation using **R**(*ggplot2 etc.*)

**Output**
- Differential expression tables (*csv*)
- Cluster, heatmaps (*png*) (maybe volcano plots)
- (extra - pathway enrichment results (*tsv/csv*, *png*)

</details>

---

<details>
  <summary><h2>Workflow Diagram</h2></summary>

*diagram created via draw.io*

<img src="https://github.com/user-attachments/assets/48ebc830-7cf7-4321-a45b-a572c53ac852" style="max-width:100%;">

</details>

---

<details>
  <summary><h2>Timeplan & Checkpoints</h2></summary>

Here you can find my most recent [estimated time plan](https://docs.google.com/spreadsheets/d/1ZFtapo8rcNxomUI5GpQaFqv1WynFw8HE1l1pyOInYoQ/edit?gid=2110581557#gid=2110581557)

| Work Area | Process | Day | Data | Tool/Software | Dedicated Working Time (hrs) | Estimated Time (mins/hrs) | Status |
|-----------|---------|-----|------|----------------|-------------------------------|-----------------------------|--------|
| Project Planning | Plan, mindmap | 10/4 | | | 9 | 12 | done |
| Organize data | Soft link necessary files/data and organize directories | 15/4 | | | 3 | | done |
| **A. Genome assembly** | Reads quality control, DNA only | 16/4 | 2x Illumina short-reads, 6x PacBio long-reads | FastQC | 4 | ~20 mins + 20 mins for errors | |
| | Reads quality control, RNA (raw) | 20/4 | 12x raw (control + serum) | FastQC | | | |
| | Long read assembly | 20/4 | 6x PacBio fastq | Canu | 3 | ~3 hrs incl. errors | done |
| | (extra) Hybrid polishing | 20/4 | Trimmed Illumina + assembly | BWA, bcftools | 3 | ~3 hrs incl. errors | done |
| | Update Git | 20/4 | | | 4 | ~1 hr | |
| **B. Assembly evaluation** | Assembly quality metrics | 20/4 | Assembled fasta + polished assembly | QUAST | 2 | ~15 mins | done |
| | (extra) Gene percentage % | 21/4 | Assembled fasta + bacteria lineage dataset | BUSCO | 2 | ~2 hrs | done |
| | Synteny QC plot | 27/4 | Polished assembly + reference genome | MUMmerplot | 2 | ~10 mins | done |
| | Update GitWiki | | | | | ~2–3 hrs | |
| **C. Structural & Functional Annotation** | Predict genes, CDS, RNAs | 27/4 | Polished fasta | Prokka | 1 | ~5–10 mins | done |
| | Functional annotation | 27/5 | Polished fasta | Prokka | 1 | ~5–10 mins | done |
| | Generate GFF files | 27/6 | Prokka output | Prokka | 1 | ~5–10 mins | done |
| | (extra) Annotation refinement | 27/4 | Prokka FAA | eggNOGmapper | 24 | ~15 hrs (overnight) | done |
| | Update GitWiki | | | | | | |
| **D. Synteny Comparison (extra)** | Identify closely related genome | 5/5 | NCBI accession | GenBank | 2 | ~10 mins | |
| | Pairwise alignment | 5/6 | 2x fasta files | BLASTn | 2 | ~5 mins | |
| | Synteny visualisation | 5/7 | fasta + GFF | ACT | 2 | ~5 mins | |
| | Update GitWiki | 5/8 | | | | ~2–3 hrs | |
| **E. RNA‑seq Analysis** | Prep Illumina RNA‑seq paired-end reads | | | | | | done |
| | Reads quality control | 5/5 | 12x raw fastq | FastQC | 4 | ~2 hrs | done |
| | Trimming/preprocessing | 10/5 | 12x raw fastq | Trimmomatic | 4 | ~4 hrs | |
| | Reads quality control | 10/5 | 12x raw fastq | FastQC | 4 | ~2 hrs | |
| | Indexing | 11/5 | Assembled fasta | BWA | 4 | ~15 mins | |
| | Alignment | 11/5 | 12x trimmed fastq | BWA | 4 | ~3 hrs | |
| | Read counting | 11/5 | BAM + GFF (Prokka) | HTSeq | 4 | ~3 hrs | |
| | Differential expression | 12/5 | Count matrix | DESeq2 (R) | 4 | ~2 hrs | |
| | Visualisation | 13/5 | Expression results | R, ggplot2 | 4 | ~2 hrs | |
| | Interpretation | 14/5 | Results + article | | 4 | ~4 hrs | |
| | Update GitWiki | 14/5 | | | | ~6 hrs | |
| **Wiki & Presentation** | GitHub Wiki | 22/5 | | | | ~6 hrs | |
| | Presentation prep | 20/5 | | | | ~4 hrs | |


---

<details>
  <summary><h2>Data Management Plan</h2></summary>

```text
genome_analyses/
├──data/
│	├── raw_dna/
│  │	 ├── illumina_short_1.fastq.gz   
│  │	 ├── illumina_short_2.fastq.gz   
│  │	 └── pacbio_long.fastq.gz      
│	├── raw_rna/
│  │	 ├── ERR_control_1F.fastq.gz    
│  │	 ├── ERR_control_1R.fastq.gz
│  │	 ├── ERR_control_2F.fastq.gz    
│  │	 ├── ERR_control_2R.fastq.gz
│  │	 ├── ERR_control_3F.fastq.gz    
│  │	 ├── ERR_control_3R.fastq.gz
│  │	 ├── ERR_serum_1F.fastq.gz    
│  │	 ├── ERR_serum_1R.fastq.gz
│  │	 ├── ERR_serum_2F.fastq.gz    
│  │	 ├── ERR_serum_2R.fastq.gz
│  │	 ├── ERR_serum_3F.fastq.gz   
│  │	 └── ERR_serum_3R.fastq.gz
│	├── reference_NCBI/
│  │	 ├── reference_genome.fasta         
│  │	 ├── reference_coord.gff           
│  │	 └── reference_full.gbk            
│	└── metadata/
│   	 └── samples.csv                   
├── 01_preprocessing/
│   ├── dna_trimmed/
│   │   ├── trim_illumina_short_1.fastq.gz   
│   │   └── trim_illumina_short_2.fastq.gz
│   └── rna_trimmed/
│       ├── trim_ERR_control_1F.fastq.gz  
│       └── ... [rest of trimmed RNA samples]
├── 02_assembly/
│   ├── canu_output_contigs/                   
│   └── final_assembled_genome.fasta
├── 03_evaluation/
│   ├── quast/
│   │   └── report.html                
│   ├── extra_busco/
│   │   └── busco_summary.txt          
│   ├── mapping/
│   │   └── dna_to_assembly.bam             
│   └── synteny_qc/
│       └── qc_mummerplot.png        
├── 04_annotation/
│   ├── prokka/
│   │   ├── annotated_genome_coord.gff              
│   │   ├── annotated_genome.gbk               
│   │   ├── gene_summary.txt               
│   │   └── annotated_genome_seq.faa              
│   └── extra_eggnog/
│       └── annotated_genome.emapper.annotations 
├── 05_synteny/
│   ├── blast/
│   │   └── comparison.txt             
│   └── act_plots/
│       └── synteny_plot.png           
├── 06_rnaseq/
│   ├── mapping/
│   │   ├── control_1.bam
│   │   ├── control_2.bam
│   │   ├── control_3.bam              
│   │   ├── serum_1.bam
│   │   ├── serum_2.bam
│   │   └── serum_3.bam
│   ├── counts/
│   │   └── raw_counts_matrix.txt     
│   └── deseq2_results/
│       ├── volcano_plot.png           
│       ├── condition_heatmap.png               
│       └── DE_genes_list.csv         
├── code/
│   ├── 0_data_sample_sorting.sh
│   ├── 1_preprocessing.sh                 
│   ├── 2_genome_assembly.sh
│   ├── 3_assembly_evaluation.sh
│   ├── 4_annotatiom.sh
│   ├── 5_synteny_comparison.sh
│   ├── 6_rnaseq_analysis.sh
│   └── 7_deseq2_results.R 
├── logs/         
└── README.md        


