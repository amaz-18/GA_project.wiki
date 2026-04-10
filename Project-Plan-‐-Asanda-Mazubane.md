 _Re-analyse real sequencing data from:_
**“RNA‑seq and Tn‑seq reveal fitness determinants of vancomycin‑resistant Enterococcus faecium during growth in human serum” -Zhang et al., 2017**

The project plan summarises the outlines of the project (aim, data and sample type(s), analyses and softwares, timeline, and data management plan.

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
| 2 | Reads trimming/pre-processing | Trimmomatics |  |
| 3 | Long‑read assembly | Canu | Paper used Celera |
| 4 | Hybrid gap closing | SPAdes | Paper used SPAdes |
| 5 | Assembly polishing | BWA, bcftools | Align with trimmed Illumina reads to correct errors |
| 6 | Generate final assembly |  | Produces chromosome + plasmids |

**Input**
- PacBio long‑read (*fastq* - *E. faecium* E745 genomic DNA)
- Illumina short‑read (*fastq* - for polishing)

**Process**
- Reads quality control using **FastQC**
- Preproccessing/trimming using *Trimmomatics**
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
| 2 | Coverage estimation | bcftools|
| 3 | Error inspection | bcftools |
| 5 | Synteny quality control | MUMmerplots |

**Input**
- Assembled genome (*fasta*)
- Illumina reads (*fastq*)

**Process**
- Quality assessment with **QUAST**
- (extra for grade 4/5) Gene percentage% with **BUSCO** 
- Coverage estimation using **bcftools**
- Error inspection using **bcftools**
- Synteny quality control via MUMmerplot

**Output**
- Quality metrics report (*html*)
- (extra for grade 4/5) Gene percentage%/Report (*txt*)
- Coverage depth statistics (*bam*)
- Variant calls (*vcf*)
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
| 2 | Quality control | FastQC |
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

<img src="https://github.com/user-attachments/assets/48ebc830-7cf7-4321-a45b-a572c53ac852" style="max-width:100%;">

</details>

---

<details>
  <summary><h2>Timeplan & Checkpoints</h2></summary>

Here you can find my most recent [estimated time plan](https://docs.google.com/spreadsheets/d/1ZFtapo8rcNxomUI5GpQaFqv1WynFw8HE1l1pyOInYoQ/edit?gid=2110581557#gid=2110581557)

| Phase / Work Process | Date | Data Input | Tool/Software | Working Time (hrs) | Est. Run Time |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **Project Planning** | 10/4 | Plan, mindmap, downloads | Draw.io, ENA | 12 | 12h |
| **A. Genome Assembly** | | | | | |
| Reads Quality Control | 15/4 | PacBio + Illumina | FastQC | 4 | ~40 mins |
| Trimming / Preprocessing | 15/4 | 2x Illumina FASTQ | Trimmomatic | 4 | ~2 hrs |
| Long Read Assembly | 16/4 | 1x PacBio FASTQ | Canu | 4 | ~3 hrs |
| Gap Closing | 16/4 | Trimmed Illumina + PacBio | SPAdes | 4 | ~2.5 hrs |
| Hybrid Polishing | 16/4 | Trimmed Illumina + Assembly | BWA, BCFtools | 4 | ~1 hr |
| Update GitWiki | 16/4 | - | - | 4 | - |
| **B. Assembly Evaluation** | | | | | |
| Quality Metrics | 21/4 | Assembled FASTA | QUAST | 4 | ~15 mins |
| Gene Percentage (Extra) | 21/4 | Assembled FASTA | BUSCO | 4 | ~2 hrs |
| Coverage & Error Inspection | 22/4 | BAM file | BCFtools | 8 | ~1.5 hrs |
| Synteny QC Plot | 22/4 | FASTA + Reference | MUMmerplot | 4 | ~10 mins |
| Update GitWiki | 22/4 | - | - | 3 | - |
| **C. Structural/Functional Annotation** | | | | | |
| Gene / CDS / RNA Prediction | 24/4 | Polished FASTA | Prokka | 3 | ~10 mins |
| Functional Annotation | 24/4 | Polished FASTA | Prokka | 3 | ~10 mins |
| Generate GFF files | 24/4 | Prokka output | Prokka | 3 | ~10 mins |
| Annotation Refinement (Extra) | 25/4 | Prokka .faa | eggNOG-mapper | 4 | ~15h (O/N) |
| Update GitWiki | 25/4 | - | - | 2 | - |
| **D. Synteny Comparison** | | | | | |
| Identify Related Genome | 24-26/4 | NCBI Accession | GenBank | 2 | ~10 mins |
| Pairwise Alignment | 24-26/4 | 2x FASTA files | BLASTn | 2 | ~2 hrs |
| Synteny Visualisation | 24-26/4 | (FASTA + GFF) + Comparison | ACT | 2 | ~5 mins |
| Update GitWiki | 26/4 | - | - | 3 | - |
| **E. RNA-seq Analysis** | | | | | |
| Reads Quality Control | 27/4 | 12x Raw FASTQ | FastQC | 4 | ~3 hrs |
| Trimming / Preprocessing | 28/4 | 12x Raw FASTQ | Trimmomatic | 4 | ~8h (O/N) |
| Indexing | 28/4 | Assembled FASTA | BWA | 4 | ~15 mins |
| Alignment | 5/5 | 12x Trimmed FASTQ | BWA | 4 | ~8h (O/N) |
| Read Counting | 5/5 | BAM + GFF | HTseq | 4 | ~8h (O/N) |
| Differential Expression | 8/5 | Count Matrix | DESeq2 (R) | 4 | ~2 hrs |
| Visualisation | 8/5 | Expression results | R, ggplot2 | 4 | ~2 hrs |
| Interpretation / Comparison | 9-10/5 | Results and Article | Literature | 4 | ~4 hrs |
| **Final Preparation** | | | | | |
| Update GitWiki | 11/5 | All results | GitHub Wiki | 6 | - |
| Presentation Prep | 12-16/5 | All results | - | 4 | - |
| **TOTAL DEDICATED HOURS** | | | | **110 hrs*** | |

</details>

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
└── README.md        


