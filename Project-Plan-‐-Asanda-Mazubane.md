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
| 2 | Coverage estimation | samtools, bcftools|
| 3 | Error inspection | samtools, bcftools |
| 5 | Synteny quality control | MUMmerplots |

**Input**
- Assembled genome (*fasta*)
- Illumina reads (*fastq*)
- Illumina reads after mapping (*bam*, *bam.bai*)

**Process**
- Quality assessment with **QUAST**
- (extra for grade 4/5) Gene percentage% with **BUSCO** 
- Coverage estimation using **bcftools and samtools**
- Error inspection using **bcftools and samtools**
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

*diagram created via draw.io*

<img src="https://github.com/user-attachments/assets/48ebc830-7cf7-4321-a45b-a572c53ac852" style="max-width:100%;">

</details>

---

<details>
  <summary><h2>Timeplan & Checkpoints</h2></summary>

Here you can find my most recent [estimated time plan](https://docs.google.com/spreadsheets/d/1ZFtapo8rcNxomUI5GpQaFqv1WynFw8HE1l1pyOInYoQ/edit?gid=2110581557#gid=2110581557)

| Work                                  | Process                                      | Day     | Data                                          | Tool/Software    | Dedicated working time (hrs) | Estimated time (mins/hrs)      |
|---------------------------------------|----------------------------------------------|---------|-----------------------------------------------|------------------|------------------------------|--------------------------------|
| Project Planning                      | Plan, mindmap, download necessary files/data | 10/4    |                                               |                  | 12                           | 12                             |
| A. Genome assembly                    | Reads quality control                        | 15/4    | 1x Pacbio long reads, 2x Illunima short-reads | FastQC           | 4                            | ~20mins + 20mins for errors    |
|                                       | Trimming/preprocessing                       | 15/4    | 2x Illunima fastq                             | Trimmomatic      | 4                            | ~50min x2 = 2hours incl.errors |
|                                       | Long read assembly                           | 16/4    | 1x Pacbio fastq                               | Canu             | 4                            | ~3hrs incl.errors              |
|                                       | Gap closing                                  | 16/4    | Trimmed Illumina+PacBio                       | Spades           | 4                            | ~2.5hrs incl.errors            |
|                                       | Hybrid polishing                             | 16/4    | Trimmed illumina+assembly                     | BWA, bcftool     | 4                            |                                |
|                                       | Update GitWiki                               |         |                                               |                  |                              | ~4hrs                          |
|                                       |                                              |         |                                               |                  |                              |                                |
| B. Assembly evaluation                | Assembly quality metrics                     | 21/4    | Assembled fasta                               | QUAST            | 4                            | ~15min                         |
|                                       | (extra) Gene percentage%                     | 21/4    | Assembled fasta                               | BUSCO            | 4                            | ~2hrs                          |
|                                       | Coverage estimation                          | 22/4    | BAM file (from BWA)                           | bcftools         | 4                            | ~45mins                        |
|                                       | Error inspection                             | 22/4    | BAM file (from BWA)                           | bcftools         | 4                            | ~45mins                        |
|                                       | Synteny QC plot                              | 22/4    | Fasta+ReferenceGenome                         | MUMmerplot       | 4                            | ~10mins                        |
|                                       | Update GitWiki                               |         |                                               |                  |                              | ~2-3hrs                        |
|                                       |                                              |         |                                               |                  |                              |                                |
| C. Structural & Functional Annotation | Predict genes, CDS, RNAs                     | 24/4    | Polished fasta                                | Prokka           | 3                            | ~5-10min                       |
|                                       | Functional Annotation                        | 24/4    | Polished fasta                                | Prokka           | 3                            | ~5-10min                       |
|                                       | Generate GFF files                           | 24/4    | Prokka output                                 | Prokka           | 3                            | ~5-10min                       |
|                                       | (extra) Annotation refinement                | 25/4    | Prokka faa                                    | eggNOGmapper     | 24                           | ~15hrs (overnight)             |
|                                       | Update GitWiki                               |         |                                               |                  |                              |                                |
|                                       |                                              |         |                                               |                  |                              |                                |
| D. Synteny Comparison                 | Identify closely related genome              | 24-26/4 | NCBI accession                                | Genbank          | 2                            | ~10mins                        |
|                                       | Pairwise alignment                           | 24-26/4 | 2x fasta files                                | Blastn           | 2                            | ~2hrs                          |
|                                       | Synteny visualisation                        | 24-26/4 | (fasta+GFF) and Comparison                    | ACT              | 2                            | ~5mins                         |
|                                       | Update GitWiki                               |         |                                               |                  |                              | ~2-3hrs                        |
|                                       |                                              |         |                                               |                  |                              |                                |
| E. RNA‑seq Analysis                   | Prep Illumina RNA‑seq paired-end reads       | 26/4    |                                               |                  |                              |                                |
|                                       | Reads quality control                        | 27/4    | 12x raw fastq                                 | FastQC           | 4                            | ~2-3hrs                        |
|                                       | Trimming/preprocessing                       | 28/4    | 12x raw fastq                                 | Trimmomatic      | 24                           | ~8hrs (overnight)              |
|                                       | Indexing                                     | 28/4    | Assembled fasta                               | BWA              | 4                            | ~15mins                        |
|                                       | Alignment                                    | 5/5     | 12x trimmed fastq                             | BWA              | 24                           | ~8hrs (overnight)              |
|                                       | Read counting                                | 5/5     | BAM+GFF(Prokka)                               | HTseq            | 24                           | ~8hrs (overnight)              |
|                                       | Differential expression                      | 8/5     | Count matrix                                  | DESeq2 (R)       | 4                            | ~2hrs                          |
|                                       | Visualisation                                | 8/5     | Expression results                            | R, ggplot2 etc.  | 4                            | ~2hrs                          |
|                                       | Interpretations                              | 9-10/5  | Results and article                           |                  | 4                            | ~4hrs                          |
|                                       | Update GitWiki                               | 11/5    |                                               |                  |                              | ~6                             |
|                                       |                                              |         |                                               |                  |                              |                                |
| Wiki & Presentation                   | Github wiki                                  | 12-16   |                                               |                  |                              | ~6hrs                          |
|                                       | Presentation prep                            |         |                                               |                  |                              | ~4hrs                          |
|                                       |                                              |         |                                               |                  |                              |                                |
|                                       |                                              |         |                                               |                  | TOTAL HRS:                   | 100                            |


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
├── logs/         
└── README.md        


