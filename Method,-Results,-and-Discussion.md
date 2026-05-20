# Methods:
---

All computational analyses below were executed on UPPMAX pelle and submitted as batch jobs (sbatch) via the Slurm. 

Differential expression visualisation were done though R

All scripts can be found in the ```/code``` directory. 

### Genome assembly
Whole-genome de novo assembly of _E. faecium_ E745  strain was performed using raw PacBio long read sequences and clean Illumina short read sequences. Before assembly a quality check was done on the reads using FastQC. Next, the raw long reads used in Canu as part of forming the assembly where internal correcting and trimming was done. Extra correcting was done in the form of hybrid polishing where the initial assembly was polished and aligned with the Illumina short reads to account for errors. This was executed using BWA and BCFtools was used for variant calling and to apply the correction variants. 

Following this, an assembly evaluation was done. Using QUAST the overall contiguity, completeness, and base-level quality metrics of both the unpolished and polished assemblies were calculated and compared. Next the structural and functional annotations of the final polished genome was done through Prokka which predicted and produced the number of genomic features (protein coding genes, tRNAs, and hypothetical/uncharacterized proteins). These annotations were later used for the visualisations of the differential expression analyses. 

Lastly, the polished E745 assembly was aligned against the complete, closely related _E. faecium_ reference genome (strain SRR24, RefSeq GCF_009734005.1) and visualized using MUMmer. This strain was used as it is a high quality, circular genome that shares high sequence identity to the assembly E745 strain and is good way to see if the synteny comparison is reliable in seeing structural variation.

### RNA sequencing and Differential expression 

# RESULTS
 
A. Assembly
---
## Reads quality control (FastQC):


## Genome assembly (Canu):

Structural properties of the raw long‑read assembly:
```text
[UNITIGGING/CONTIGS]
-- Found, in version 1, after unitig construction:
--   contigs:      9 sequences, total length 3146378 bp (including 1 repeats of total length 7042 bp).
--   bubbles:      1 sequences, total length 15023 bp.
--   unassembled:  27 sequences, total length 147705 bp.
--
-- Contig sizes based on genome size 3.2mbp:

Unpolished contig lengths:
--------------------------
tig00000001     2775136
tig00000002     218569
tig00000003     28879
tig00000004     14734
tig00000005     40013
tig00000006     15016
tig00000007     16122
tig00000009     24834
tig00000010     15455
tig00000011     7042
```
### Assembly summary:
* **tig00000001 (Chromosome):** ~2.77 Mb
* **tig00000002 (Mega-plasmid):** ~218 kb
* **tig00000003 - tig00000009 (Plasmids):** Remaining ~147 kb combined.

### PacBio Read Statistics
| Metric | Raw Data | After Canu Correction |
| :--- | :--- | :--- |
| **Total Reads** | 100,836 | 13,877 |
| **Total Bases** | 533.8 Mb | 128.0 Mb |
| **Estimated Coverage** | ~166x | ~40x |
| **Read N50** | 7,019 bp | 9,039 bp |
| **Mean Read Length** | 5,500 bp | 9,224 bp |

The Canu assembly produced 9 contigs with a total length of about 3.15 Mb, which is very close to the expected 3.2 Mb for this bacteria. Most of the genome is already captured in one large contig (~2.78 Mb), while the remaining contigs are much smaller and are likely plasmids. This shows that the PacBio long‑read data worked well and gave a mostly complete and fairly continuous assembly.

---

## Polishing (BWA):
Polishing corrects sequencing errors in long‑read assemblies, improving gene prediction accuracy and reducing false SNPs in downstream analyses.

Number of polished contigs:
**10**

Count variants applied/corrections:
**449**

Differences between unpolished vs. polished contig lengths:
| Contig       | Unpolished | Polished  | Difference |
|--------------|------------|-----------|------------|
| tig00000001  | 2,775,136  | 2,775,216 | +80 bp     |
| tig00000002  | 218,569    | 218,577   | +8 bp      |
| tig00000003  | 28,879     | 28,887    | +8 bp      |
| tig00000004  | 14,734     | 14,736    | +2 bp      |
| tig00000005  | 40,013     | 40,012    | –1 bp      |
| tig00000006  | 15,016     | 15,021    | +5 bp      |
| tig00000007  | 16,122     | 16,128    | +6 bp      |
| tig00000008  | 24,834     | 24,852    | +18 bp     |
| tig00000009  | 15,455     | 15,455    | 0          |
| tig00000010  | 7,042      | 7,042     | 0          |

Polishing produced 10 contigs and while main chromosomal contig increased by ~80 bp which is consistent with the correction of long‑read sequencing errors. Polishing did not alter contig structure of the assembly and number of contigs in the unpolished assembly remained the same, with only small length adjustments (1–80 bp) were observed. These changes make sense as there were 449 corrections that were applied during polishing (i.e. SNP fixes and small indel corrections). Overall, base accuracy was improved.

---

# B. Assembly evaluation
---
## Quality metrics (QUAST):

| Metric                  | Assembly | Polished Assembly |
|-------------------------|---------------------|-------------------|
| # contigs               | 10                  | 10                |
| Total length (bp)       | 3,155,800           | 3,155,926         |
| Largest contig (bp)     | 2,775,136           | 2,775,216         |
| N50 (bp)                | 2,775,136           | 2,775,216         |
| N90 (bp)                | 218,569             | 218,577           |
| GC (%)                  | 37.79               | 37.79             |
| L50                     | 1                   | 1                 |
| L90                     | 2                   | 2                 |
| Ns per 100 kbp          | 0.00                | 6.02              |

The quast report confirms; 10 contigs with a total length of 3.15 Mb. Contiguity was high, with an N50 of 2.78 Mb and an L50 of 1, indicating that most of the genome is captured in a single large contig. The GC content (37.79%) is seen to be good but after polishing, the assembly contained a small number of ambiguous bases (6.02 Ns per 100 kbp), which reflects positions where short‑read evidence was insufficient for confident base calling. Despite this minor increase in Ns, polishing improved overall base‑level accuracy, resulting in a cleaner and more reliable final assembly.

---

# C. Annotation
---

## Structural + Functional Annotation (Prokka):
### Summary:

| Feature Type                     | Count | Notes |
|----------------------------------|-------|-------|
| Total genome size                | 3,155,926 bp | 10 contigs |
| Total annotated features         | 3164  | CDS + RNA features with locus tags |
| Protein‑coding genes (CDS)       | 3078  |  |
| Functionally annotated CDS       | ~1779 |  |
| Hypothetical proteins            | 1299  | uncharacterized proteins |
| tRNA genes                       | 86    |  |
| Duplicate gene names fixed       | 192   |  |

For the functional annotation results roughly 3164 genomic features were identified of which 3078 were protein-coding genes (CDS), although over 50% of those were functionally annotated there is still a large portion of those genes that were uncharacterized (i.e. hypothetical proteins). But that doesn't mean that any of these hypothetical proteins are biologically insignificant, only that it would make it difficult to perform enrichment analyses as they cannot be assigned gene ontology terms or pathways and some important information can be hidden in some of these hypothetical proteins.

---
# D. Synteny (MUMmer)
---

<img width="400" height="400" alt="synteny" src="https://github.com/user-attachments/assets/2091add0-44a1-415b-b795-87f21159a19e" />

Figure 1. 

Synteny was assessed by aligning the polished E745 assembly against a closely related complete E. faecium reference genome (strain SRR24, RefSeq [GCF_009734005.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_009734005.1/)).

In this plot, our E745 assembled genomes is structurally consistent with the reference genome as it can be seen that most of the contigs align diagonally in the form of dots (i.e. alignment blocks) where the purple colour represent the forward alignment and the blue is the reverse. The long diagonal streaks suggest strong structural conservation which is likely an inversion in the chromosome in relation to the reference genome. Overall, the synteny comparison confirms that our assembly strain is accurate and closely related to the the reference strain. 

---
# E. RNA-seq Analysis
---
## Reads Quality control (FastQC)

One representative replicate per sample (serum vs. control) was picked to show the the quality scores before and after trimming.

### Before Trimming:
<table>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/17b36219-86c7-45af-8084-a0193b9c9c18" width="350" />
      <br>Serum replicate
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/1d82b058-f257-4338-ad9f-0269bfc3453b" width="350" />
      <br>Control replicate
    </td>
  </tr>
</table>
Figure 2a-b. Per-base quality results of raw rna reads before triming using random serum and control replicates.

### After Trimming:
<table>
  <tr>
    <td align="center"><img src="https://github.com/user-attachments/assets/10177578-c92f-4eb8-bd7a-33449e6c82af" width="350"/><br>Serum replicate</td>
    <td align="center"><img src="https://github.com/user-attachments/assets/e778c152-ab0a-477e-8da1-f0b834296ad9" width="350"/><br>Control replicate</td>
  </tr>
</table>
Figure 2c-d. Per-base quality results of raw rna reads after trimming using random serum and control replicates.

---
These FastQC results show that reads quality was already a pass before trimming but after trimming some adapters and other contamination, the quality improved. 

---
## Read mapping & counting:
### Summary

| Sample | Total reads | Mapped (%) | Properly paired (%) |
|--------|-------------|------------|----------------------|
| SERUM_ERR1797969 | 48,946,767 | 97.72% | 96.70% |
| SERUM_ERR1797970 | 50,936,203 | 97.84% | 96.80% |
| SERUM_ERR1797971 | 51,948,666 | 97.10% | 96.34% |
| CTRL_ERR1797972 | 50,936,203 | 97.84% | 96.80% |
| CTRL_ERR1797973 | 45,167,542 | 98.14% | 97.02% |
| CTRL_ERR1797974 | 43,607,882 | 97.59% | 96.49% |

All six RNA‑seq samples showed high alignment quality to the reference genome. Total read counts ranged from 44–52 million per sample and the mapping rates were fairly high with 96.34–97.02% of reads properly paired. These results show that the reads quality is good for getting accurate read counts which will be useful for differential expression.

On the other hand, each count file of the six samples had approximately 3000 expressed genes.

---
## Differential expression:
To identify which of the expressed genes were significantly up or downregulated differential expression analysis in the form of a volcano plot and a heatmap of the Top 20 most differentially expressed genes (DEGs) were visualized. 

---

<img width="675" height="713" alt="Rplot" src="https://github.com/user-attachments/assets/746dfe3a-78fb-4743-b9b2-3e557a356f57" />


Figure 3. Volcano plot of significantly up and downregulated genes (Serum vs. Control)(q < 0.001)

<img width="488" height="525" alt="top20_DE_heatmap" src="https://github.com/user-attachments/assets/661a7793-9ce4-49a2-a051-19175b97b051" />

Figure 4. Heatmap of Top 20 differentially expressed genes (Serum vs. Control) 

---

The paper got round 860 DGS (with thresholds q < 0.001, log2FC > 1, log2FC < -1). The same thresholds were applied to this analysis and this what was identified:

| Category        | Count |
|-----------------|-------|
| Total DE genes  | 706   |
| Upregulated     | 366   |
| Downregulated   | 340   |

Below is the list of the Top 20 significantly differentially expressed genes, ranked according to adjusted p-values, across all samples:
| Rank | Locus tag(ID)        | Gene Name | Product                                                         | log2FC     | padj          |
|------|-----------|-----------|------------------------------------------------------------------|------------|----------------|
| 1    | EFA_01505 | EFA_01505 | hypothetical protein                                             | 7.892914   | 0.000000e+00  |
| 2    | EFA_00204 | EFA_00204 | hypothetical protein                                             | 6.797831   | 9.318608e-282 |
| 3    | EFA_00202 | EFA_00202 | hypothetical protein                                             | 6.136600   | 3.135830e-257 |
| 4    | EFA_00775 | queT_2    | Queuosine precursor transporter QueT                             | 5.383538   | 2.288330e-222 |
| 5    | EFA_02534 | purH      | Bifunctional purine biosynthesis protein PurH                   | 7.328963   | 2.358305e-203 |
| 6    | EFA_01504 | dppE      | Dipeptide-binding protein DppE                                   | 5.040362   | 1.053648e-162 |
| 7    | EFA_00849 | adhE      | Aldehyde-alcohol dehydrogenase                                   | 4.947785   | 1.252100e-161 |
| 8    | EFA_01520 | msmX      | Oligosaccharides import ATP-binding protein MsmX                 | 6.313845   | 8.236606e-144 |
| 9    | EFA_02532 | ydhF      | Oxidoreductase YdhF                                              | 6.114553   | 2.855147e-134 |
| 10   | EFA_02538 | purL      | Phosphoribosylformylglycinamidine synthase subunit PurL         | 8.453627   | 2.675316e-130 |
| 11   | EFA_02536 | purM      | Phosphoribosylformylglycinamidine cyclo-ligase                  | 7.535847   | 1.198775e-129 |
| 12   | EFA_01372 | EFA_01372 | hypothetical protein                                             | 4.144513   | 1.523273e-120 |
| 13   | EFA_00057 | cfiB      | 2-oxoglutarate carboxylase small subunit                         | -4.779779  | 5.441013e-116 |
| 14   | EFA_00055 | accA      | Acetyl-coenzyme A carboxylase carboxyl transferase subunit alpha | -5.026434  | 8.346592e-112 |
| 15   | EFA_02543 | purB      | Adenylosuccinate lyase                                           | 3.731132   | 4.275107e-110 |
| 16   | EFA_02533 | purD      | Phosphoribosylamine--glycine ligase                              | 8.544014   | 8.925504e-98  |
| 17   | EFA_00064 | fabH      | 3-oxoacyl-[acyl-carrier-protein] synthase 3                      | -4.352481  | 1.352920e-97  |
| 18   | EFA_00774 | EFA_00774 | 3-beta-hydroxycholanate 3-dehydrogenase (NAD(+)) 2               | 3.959332   | 4.765893e-89  |
| 19   | EFA_01522 | folT_1    | Folate transporter FolT                                          | 3.595637   | 2.057071e-88  |
| 20   | EFA_03042 | EFA_03042 | hypothetical protein                                             | 2.414030   | 7.494527e-88  |

---
# Biological Interpretations




