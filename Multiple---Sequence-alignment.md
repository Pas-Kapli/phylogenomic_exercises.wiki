## Background Multiple Sequence Alignment

Identifying homologous residues across genes entails aligning the genes, through the addition of gaps within the sequences so that, in the final multiple sequence alignment, the residues in each column of the alignment should have descended from the same ancestral residue. 

The most commonly used methods adopt the *progressive approach*, including Muscle, Clustal and MAFFT. These methods first make a rough estimate of how similar each pair of sequences is and use this information to produce an approximate guide tree of relationships between sequences. They then build up the alignment by first aligning the most similar pair of sequences and progressively adding more distantly related sequences, according to the guide tree, to this fixed alignment. The major drawback of this approach is that the alignment errors early on propagate throughout the alignment of all sequences. To address this problem most of these aligners include refinement steps, in which they improve the guide tree and subsequently the alignment. Software like Prank adopt a much more biologically sensible approach, as it tries to identify independent insertions based on phylogenetic relationships.

We will use a set of different multiple sequence alignment software ([muscle](https://drive5.com/muscle5/), [clustal](http://www.clustal.org/omega/), [mafft](https://mafft.cbrc.jp/alignment/software/) and [prank](https://www.ebi.ac.uk/research/goldman/software/prank)) to get an understanding of how different the alignment may be across popular software. 

## Dataset
The dataset we will use in this tutorial consists of 23 sequences of the envelope glycoprotein gp120 from different strains of human (HIV-1 and HIV-2) and simian (SIV) immunodeficiency virus. 

<br/><br/>
<img src="https://github.com/Pas-Kapli/assets/blob/master/physalia_material/alignment/F1.large.jpg" class="centerImage" alt="drawing" width="600"/>
<br/>

_Figure from [Sharp and Hahn, 2011](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3234451/)_

The protein consists of both conserved and variable regions. The variable regions of the protein are important to the virus' efficiency in interacting with the immune system of the host which ultimately affects its fitness. An increase in variability can result in significantly elevated levels of viral replication.

The differences in alignment obtained by different software for these variable regions have two implications 1) they change our understanding of the virus evolution and 2) affect the design of drugs and treatment (gp120 was among the first targets of HIV vaccine research).

The sequences were derived from the seed alignment of Pfam family [pf00516](http://pfam.xfam.org/family/pf00516), where you can find further information about the gp120 proteins. 

To download the dataset:
```
mkdir msa_exercises
cd msa_exercises
wget https://raw.githubusercontent.com/Pas-Kapli/assets/master/physalia_material/alignment/PF00516_sequences.fasta
ls
PF00516_sequences.fasta
```

## Alignment with different software

Muscle with the default number of refinements (default refinement 5):
```
muscle -in PF00516_sequences.fasta -out PF00516_sequences_muscle.fasta
```

Clustal with "auto" option:
```
clustalo -i PF00516_sequences.fasta -o PF00516_sequences_clustal.fasta
```

Mafft with "auto" option:
```
mafft --auto PF00516_sequences.fasta > PF00516_sequences_mafft.fasta
```

PRANK +F (default refinement 5):
```
prank +F -d=PF00516_sequences.fasta -o=PF00516_sequences_prank.fasta
```
*Prank is different compared other aligners in how it deals with ties. When alternative alignment decisions yield the same score, prank will resolve the tie randomly. In other words if you re-run Prank you might get a different alignment depending on whether the alignment includes ties or not. The other software seen here will always resolve the tie in a specific way. Therefore, every time muscle/mafft or clustal is ran under the same options it will return the exact same alignment. 

**Try re-running the alignments with the same or different settings (different number of refinements, gap penalties).**

## Visualise each of the alignments with aliview. From your terminal:
Create a folder in your own computer called "alignment_results" and transfer the alignments from the server to your computer using _filezilla_ if you are in windows or `scp` if you are in UNIX

```
mkdir alignment_results
cd alignments_results
scp -i lcwgs.pem ubuntu@XX.XX.XXX.XXX:~/msa_exercises/* .
aliview PF00516_sequences_muscle.fasta
etc.
```

**Q1: Are there broad differences among any sets of alignments?**

**Q2: Could they be interpreted differently in terms of molecular evolution?**

**Q3: How does the alignment length vary across aligners?**


## AlignStat
Use [AlignStat](http://alignstat.science.latrobe.edu.au/) in your browser to compare the different alignments.

Load two of the selected alignments and click on the "Stack category proportions" and the "Calculate column score" boxes (as shown below).

<br/><br/>
<img src="https://github.com/Pas-Kapli/assets/blob/master/physalia_material/alignment/alignstat_web.png" class="centerImage" alt="drawing" width="500"/>
<br/>

AlignStat prints an overall score which is the sum of the matched alignment sites across two alignments.

<br/><br/>
<img src="https://github.com/Pas-Kapli/assets/blob/master/physalia_material/alignment/match_summary.png" class="centerImage" alt="drawing" width="700"/>
<br/>

Which alignments seems the most similar?

## Alignment filtering:

In phylogenetics, we are interested in accurately reconstructing orthologous sequences and often aim to avoid misaligned areas that might assume false site homology that might affect phylogenetic inference. A common strategy is to filter ambiguously aligned regions. Filtering can be based on ad hoc criteria regarding alignment quality such as gappyness and sequence similarity or by retaining only the alignment positions that are robust to changes in alignment parameters. Reports on the impact of alignment trimming on the quality of downstream phylogenetic analysis vary, and hence trimming should be used cautiously.

A trimming approach that has proven to be the least consequential is the removal of sites that are represented by a small portion of the taxa involved in the alignment. This usually corresponds to the most gappy regions of the alignment and consequently the hardest to align.

filter out the sited with less than 20% occupancy
```
trimal -in PF00516_sequences_muscle.fasta -out PF00516_sequences_muscle.fasta.trimal -gt 0.2
etc.
```

**Q4: Which alignment reduced the most?**

**Q5: Taking a look at the different filtered alignments with one looks more sensible?**



