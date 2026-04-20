# B. Assembly
---
## Genome assembly:
### Results:

```text
[UNITIGGING/CONTIGS]
-- Found, in version 1, after unitig construction:
--   contigs:      9 sequences, total length 3146378 bp (including 1 repeats of total length 7042 bp).
--   bubbles:      1 sequences, total length 15023 bp.
--   unassembled:  27 sequences, total length 147705 bp.
--
-- Contig sizes based on genome size 3.2mbp:
--
--            NG (bp)  LG (contigs)    sum (bp)
--         ----------  ------------  ----------
--     10     2780417             1     2780417
--     20     2780417             1     2780417
--     30     2780417             1     2780417
--     40     2780417             1     2780417
--     50     2780417             1     2780417
--     60     2780417             1     2780417
--     70     2780417             1     2780417
--     80     2780417             1     2780417
--     90      218804             2     2999221
```
The Canu assembly produced 9 contigs with a total length of about 3.15 Mb, which is very close to the expected 3.2 Mb for this bacteria. Most of the genome is already captured in one large contig (~2.78 Mb), while the remaining contigs are much smaller. This shows that the PacBio long‑read data worked well and gave a mostly complete and fairly continuous assembly.

Based on this, gap-closing (Spades) is not really needed so I continued with mapping + polishing.

---

## Mapping and polishing:
### Results: