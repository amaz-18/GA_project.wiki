# Grade 4
---
### Questions

Reads quality control 
1.     How is the quality of your data?
2.     What can generate the “fails” in FastQC that you observe in your data? Can these cause any problems during subsequent analyses?

Reads preprocessing 

3.     How many reads have been discarded after trimming? 
4.     How can this affect your future analyses and results? 
5.     How is the quality of your data after trimming? 
6.     What quality threshold did you choose for the leading/trailing/slidingwindow parameters, and why?
 
Genome and Metagenome Assembly 

7.     What information can you get from the plots and reports given by the assembler (if you get any)? 
8.     What intermediate steps generate informative output about the assembly?
9.     How many contigs do you expect? How many do you obtain? 
10.     Do you expect the same result between different assemblers, for the same data? If you tried different assemblers, what differences do you see in the result and why do you think that is?
11.      What are the k-mers? What are the problems and benefits of choosing a small or a large k-mer? 
12.      Some assemblers can include a read-correction step before doing the assembly. What is this step doing? 
 
Assembly evaluation 

13.     How does your assembly compare with the reference assembly? What could have caused the differences?
14.     Do you think your assembly is better/worse than the public one? 
 
Annotation

15.     What types of features are detected by the software? Would you trust the prediction of some features over others and why? 
16.     How can you evaluate the quality of the obtained functional annotation? 
17.     How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?
18.     How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem? 
 
Mapping 

19.     What percentage of your reads map back to your contigs? Why do you think that is? 
20.     What do you interpret from your read coverage differences across the genome? 
21.     Do you see big differences between replicates?
 
Read counting

22.     What is the distribution of the counts per gene (plot a histogram of read counts per gene)? Are most genes expressed? How many counts would indicate that a gene is expressed?
 
Expression analyses  

23.     If your expression results differ from those in the published article, why could it be? 
24.     How do the different samples and replicates cluster together? 
25.     How did you sort your differential expression results? Why?
26.     Do you need a normalization step? What would you normalize against? Does DESeq do it?
27.     What would you do to increase the statistical power of your expression analysis?
---

## Assembly Evaluation (BUSCO and Mummerplot) - extra analysis
---
### Questions & Results:
```text
	C:98.4%[S:96.8%,D:1.6%],F:1.6%,M:0.0%,n:124	   
	122	Complete BUSCOs (C)			   
	120	Complete and single-copy BUSCOs (S)	   
	2	Complete and duplicated BUSCOs (D)	   
	2	Fragmented BUSCOs (F)			   
	0	Missing BUSCOs (M)			   
	124	Total BUSCO groups searched
```
1.     Which BUSCO dataset did you use in your analysis and why?

I used the bacteria_odb10 BUSCO dataset because it contains universal single‑copy orthologs specific to bacteria and is the recommended lineage dataset for assessing completeness of bacterial genome assemblies.

2.     Identify one BUSCO gene marked as “Fragmented”. Why do you think it was marked as fragmented?

BUSCO marks a gene as Fragmented when only part of the expected gene sequence is found in the assembly

BUSCO fragmented gene: 1346419at2 Fragmented	tig00000001	1270371	1269820	-	175.0	154	https://v10-1.orthodb.org/?query=1346419at2	Flavoprotein

3.     Identify one BUSCO gene marked as “Multi-copy.” How many copies are present, and what is the function of this gene?

One duplicated BUSCO gene is 1419877at2, annotated as glycerol 3 phosphate dehydrogenase. It appears twice in the assembly, indicating two copies. This enzyme participates in glycerol and central carbon metabolism by converting glycerol 3 phosphate into dihydroxyacetone phosphate

BUSCO multi-copy/duplicate gene: 1419877at2	Duplicated	tig00000001	1777038	1778063	+	277.4	260	https://v10-1.orthodb.org/?query=1419877at2	glycerol-3-phosphate dehydrogenase

---

## Synteny QC (Mummerplot):
Synteny was assessed by aligning the polished E745 assembly against a closely related complete E. faecium reference genome (strain SRR24, RefSeq [GCF_009734005.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_009734005.1/))

### Results:
<img width="400" height="400" alt="synteny" src="https://github.com/user-attachments/assets/2091add0-44a1-415b-b795-87f21159a19e" />

4.     How did you filter the alignments for your synteny plot?

5.     What type of rearrangements can you see in your synteny plot?

---

# Grade 5
## Annotation refinement (eggNOmapper) - extra analysis
---
### Questions & Results:

6. Pick one protein annotated by EggNOG and further investigate its predicted function. Use the available information such as the orthologous group (OG) assignment, associated KEGG pathways and KEGG reactions to better understand its possible biological role. Pick a few of the IDs, explain what they represent and if they contribute in some way to the functional classification of the protein.

7. The strain of E. faecium that is studied in this paper is predicted to be resistant to vancomycin. How many of the genes that belong to the operon that confers resistance to vancomycin can be found in the annotation provided by eggnog? If you could not find all of them, which other resources could you use to do it?

8. Use KEGG Mapper to evaluate the completeness of relevant metabolic pathways, focus on one that seems to be partially incomplete (missing one or a few genes) and see if the gene/genes missing can be found by other methods (blast…). Do you think the pathway could still be functional? Has this absence been reported in closely related strains or species?


