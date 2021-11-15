## Background

Identifying homologous residues across genes entails aligning the genes, through the addition of gaps within the sequences48 so that, in the final multiple sequence alignment, the residues in each column of the alignment should have descended from the same ancestral residue. 

Alignment methods can be classified into three main categories i) progressive methods, ii) consistency methods, and iii) evolution-based methods. 

The most commonly used methods adopt the *progressive approach*, including Muscle, Clustal and MAFFT. These methods first make a rough estimate of how similar each pair of sequences is and use this information to produce an approximate guide tree of relationships between sequences. They then build up the alignment by first aligning the most similar pair of sequences and progressively adding more distantly related sequences, according to the guide tree, to this fixed alignment.

The *consistency-based* methods include T-Coffee, ProbCons and some versions of MAFFT. Initially, these methods estimate all pairwise alignments and, for each sequence pair, keep a record of alternative high-scoring solutions. Subsequently, they attempt to identify the overall alignment that maximizes the consistency among all pairs. Consistency-based methods are slower but more accurate overall than progressive methods.

Finally, the most computationally expensive are the statistical or evolution-based methods such as Bali-Phy and StatAlign. These assume an explicit evolutionary model of insertions and deletions and jointly infer, in a Bayesian framework, both the alignment and the tree relating the sequences. The statistical approach is the most methodologically sound; however, with large datasets, it may become computationally demanding. In such cases, using well-performing heuristics, such as PRANK and MAFFT, is a suitable compromise. For deeper divergences, in particular, versions of MAFFT (‘MAFFT E-INS-i’ and ‘MAFFT L-INS-i’), which accommodate the possibility of long internal or terminal gaps, respectively, may be practical alternatives.


Alignment exercise

## Dataset
The dataset consists of the envelope glycoprotein gp120 sequences from different strains of human (HIV-1 and HIV-2) and simian (SIV} immunodeficiencyvirus. 

The variable regions of the protein are related to the virus' efficiency in interacting with the immune system of the host which ultimately affects its fitness. An increase in variability can result in significantly elevated levels of viral replication, indicating an increase in viral fitness in individuals infected by diverse HIV-1 variants.

The differences in alignment obtained by different software for these variable regions change our understanding of the virus evolution and has further implications in the design of drugs and treatment.


The sequences were derived from the seed alignment of Pfam family [pf00516](http://pfam.xfam.org/family/pf00516) and you can download them with:
```
wget LINKLINKLINKLINK
```

## Alignment with different software

We will use a set of different multiple sequence alignment software (muscle, clustal, mafft and prank) to get an understanding of how different the alignment may be across software. 

Muscle with default number of refinements (default refinement 5):
```
muscle -in PF00516_selected_unaligned.txt -out PF00516_selected_unaligned.txt.muscle
```

Clustal with "auto" option:
```
clustalo -i PF00516_selected_unaligned.txt -o PF00516_selected_clustal.txt
```

Mafft with "auto" option:
```
mafft --auto PF00516_selected_unaligned.txt > PF00516_selected_einsi.txt
```

PRANK +F (default refinement 5):
```
prank +F -d=PF00516_selected_unaligned.txt -o=PF00516_selected_PRANK.txt
```

Prank is different compared other aligners in how it deals with ties. When alternative alignment decisions yield the same score, prank will resolve the tie randomly. In other words if you re-run Prank you might get a different alignment depending on whether the alignment includes ties or not. The other software seen here will always resolve the tie in a specific way. Therefore, every time muscle/mafft or clustal is ran under the same options it will return the exact same alignment. 

Try with other settings for each aligner (different number of refinements).

## Visualise each of the alignments with aliview. From your terminal:
```
aliview PF00516_selected_unaligned.txt.muscle
```

**Q1: Are there obvious discrepancies among any of the alignments? **

**Q2: Could they be interpreted differently in terms of molecular evolution?**

**Q3: How does the alignment length vary across aligners?**


## AlignStat
Use (AlignStat)[http://alignstat.science.latrobe.edu.au/] to compare the different alignments.

Load two of the selected alignments and click on the "Stack category proportions" and the "Calculate column score" boxes.

figure here: /home/kaplipa/Physalia_Course/Day1/exercises/alignment/EXERCISE/HIV/alignstat_web.png

AlignStat prints an overall score which is the sum of the match characters across alignments (as a proportion of characters that are not conserved gaps)

Which alignments seems the most similar?

## Alignment filtering:

In phylogenetics, we are interested in accurately reconstructing orthologous sequences and often aim to evade misaligned areas that might assume false site homology. Because alignment errors may affect subsequent phylogenetic analyses, a common strategy is to filter ambiguously aligned regions. Filtering can be based on ad hoc criteria regarding alignment quality such as gappyness and sequence similarity or by retaining only the alignment positions that are robust to changes in alignment parameters74. Reports on the impact of alignment trimming on the quality of downstream phylogenetic analysis vary, and hence trimming should be used cautiously.


A trimming approach that has proven to be safe is the removal of sites that are represented by a small portion of the taxa involved in the alignment. This usually corresponds to the most gappy regions of the alignment.

convert to a single line:
```
for i in PF00516_selected_clustalo.txt PF00516_selected_muscle.txt PF00516_selected_linsi.txt PF00516_selected_PRANK.txt.best.fas; do ./fasta_sl.py $i; done
```
filter out the sited with less than 20% occupancy
```
./filter_alignment.py PF00516_selected_clustalo.txt 5
etc.
```

**Q4: Which alignment reduced the most?**

**Q5: Taking a look at the different filtered alignments with one looks more sensible?**



