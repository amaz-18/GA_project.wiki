## Assembly Polishing with illumina short reads (BWA) - extra analysis
### Questions & *Results:

*The results can be seen in the main results and discussion page

1. What types of corrections were made?
* Single nucleotide polymorphisms (SNPs)
*  Insertions/Deletions

2. How many corrections of each type were made?

In the ```text/02_assembly/polishing/output``` this command is used to count the corrections of each type:

```text 
zcat variants.vcf.gz | grep -v "^#" | awk '{if(length($4)==length($5)) snp++; else indel++} END {print "SNPs:", snp, "Indels:", indel}'
```
And the results were:
* Single nucleotide polymorphisms (SNPs) - 225
*  Insertions/Deletions - 224

The total corrections applied were 449 variants

3. How did the quality of your genome change after polishing? (run QUAST to find out)

Quality metrics (QUAST):

| Metric                  | Unpolished Assembly | Polished Assembly |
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

The quality before and after, the results basically remained the same. 

4. Why do we typically use Illumina reads for polishing?
Illumina is considered very good for base calling accuracy, if we use them to polish what the pacbio reads have already built, these short reads can basically smooth out the roughness with very little error rate. Illumina is also quite cheap for the amount of high coverage that they give.  

```text
#rname        startpos  endpos   numreads  covbases  coverage  meandepth  meanbaseq  meanmapq
tig00000001   1         2775216  2644143   2775036   99.9935   85.5866    67.1       56
tig00000002   1         218577   239508    218575    99.9991   98.3161    67.4       45.3
tig00000003   1         28887    55868     28585     98.9545   173.433    67.3       55.3
tig00000004   1         14736    18881     13791     93.5871   115.12     67.4       43.5
tig00000005   1         40012    126132    39871     99.6476   278.832    67.3       44.3
tig00000006   1         15021    24564     14803     98.5487   146.97     67.3       27.3
tig00000007   1         16128    16301     16067     99.6218   90.8045    67.7       33.8
tig00000009   1         24852    50963     24852     100       183.998    67.7       55.2
tig00000010   1         15455    30471     15335     99.2236   173.606    67.5       16.5
tig00000011   1         7042     11685     6935      98.4805   145.093    67.3       0.0221
```

5. What does the polishing result tell you about the quality of your original assembly?

The original assembly was already relatively good and had no misassemblies etc. present. Only very few variants needed to be corrected. 

---

Extra analyses BUSCO and EggNOmapper were done but not included in the results and discussion  section. This is mentioned because their code and outputs can be found but their results are not interpreted.

I acknowledge that I interpreted for only the Grade 3 (Basic) analyses. 