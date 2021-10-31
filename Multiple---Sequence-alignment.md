## Background

Identifying homologous residues across genes entails aligning the genes, through the addition of gaps within the sequences48 so that, in the final multiple sequence alignment, the residues in each column of the alignment should have descended from the same ancestral residue. 

Alignment methods can be classified into three main categories i) progressive methods, ii) consistency methods, and iii) evolution-based methods. 

The most commonly used methods adopt the *progressive approach*, including Muscle, Clustal and MAFFT. These methods first make a rough estimate of how similar each pair of sequences is and use this information to produce an approximate guide tree of relationships between sequences. They then build up the alignment by first aligning the most similar pair of sequences and progressively adding more distantly related sequences, according to the guide tree, to this fixed alignment.

The *consistency-based* methods include T-Coffee, ProbCons and some versions of MAFFT. Initially, these methods estimate all pairwise alignments and, for each sequence pair, keep a record of alternative high-scoring solutions. Subsequently, they attempt to identify the overall alignment that maximizes the consistency among all pairs. Consistency-based methods are slower but more accurate overall than progressive methods.

Finally, the most computationally expensive are the statistical or evolution-based methods such as Bali-Phy and StatAlign. These assume an explicit evolutionary model of insertions and deletions and jointly infer, in a Bayesian framework, both the alignment and the tree relating the sequences. The statistical approach is the most methodologically sound; however, with large datasets, it may become computationally demanding. In such cases, using well-performing heuristics, such as PRANK and MAFFT, is a suitable compromise. For deeper divergences, in particular, versions of MAFFT (‘MAFFT E-INS-i’ and ‘MAFFT L-INS-i’), which accommodate the possibility of long internal or terminal gaps, respectively, may be practical alternatives.


## MAFFT is a program that implements a wide variety of alignment strategies

To edit: "One of the unique things to note about MAFFT is that it will automatically choose the best algorithm for alignment, based on the number of input sequences unless a method is specified. The methods cover most of the situations typically encountered in multiple alignments."


