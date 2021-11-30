## Phylogenetic inference exercise

In this tutorial, we will use simulated data to observe the impact of model specification in phylogenetic inference. 
For the simulations, we will use a four-taxon phylogeny that is vulnerable to long-branch attraction artefacts. For the phylogenetic inference, we will use the maximum parsimony (MP) that does not account for rate heterogeneity across taxa and maximum likelihood (ML) that does. For ML we will try both the correct and some misspecified substitution models and try to interpret the results. We will also use different data sizes to identify in which cases the model and method choice results in systematic errors.

Tree that we will use for the simulations:

<br/><br/>
<img src="https://github.com/Pas-Kapli/assets/blob/master/physalia_material/phylogenies/LBA_tree3.png" class="centerImage" alt="drawing" width="500"/>
<br/>

Ultimately we want to fill in the following table:

<br/><br/>
<img src="https://github.com/Pas-Kapli/assets/blob/master/physalia_material/phylogenies/table1.png" class="centerImage" alt="drawing" width="600"/>
<br/>

For data simulated under the JC model, how many were correct when inferred with Maximum Likelihood (ML) under the correct model (JC) and when inferred with Maximum Parsimony (MP). 
For data simulated under the JC+G model, how many were correct when inferred with Maximum Likelihood (ML) under the correct model (JC+G) and when inferred with wrong model (JC). 


#### Create the  folder system:

```
mkdir phylogenetic_exercises
cd phylogenetic_exercises
mkdir JC JC+G Partitioned_Analysis
```

#### Enter the "JC" folder and download the following files:
```
cd JC 
wget https://raw.githubusercontent.com/Pas-Kapli/assets/master/physalia_material/phylogenies/MCbase.dat
wget https://raw.githubusercontent.com/Pas-Kapli/assets/master/physalia_material/phylogenies/convert_phy_nex.sh
wget https://raw.githubusercontent.com/Pas-Kapli/assets/master/physalia_material/phylogenies/guide.tre
chmod +x convert_phy_nex.sh
```

#### Simulations under the JC
We will first simulate alignments of 100 sites for four taxa under the simplest possible model, Jukes-Cantor (JC). The JC model assumes the same frequencies for all nucleotides and the same exchangeability rates across all nucleotides. 

We will simulate with "evolver", a software available with the [PAML](http://abacus.gene.ucl.ac.uk/software/paml.html) suite. Evolver requires a control file for the simulations, that contains the guide tree and the model parameters for the simulations. The control file is called "MCbase.dat" (already downloaded above) and it includes the following commands:
```
0                * 0: paml format (mc.paml); 1:paup format (mc.nex)
-1               * random number seed (odd number)
4 100 100   * <# seqs> <# nucleotide sites> <# replicates>
-1               * <tree length, use -1 if tree has absolute branch lengths>
((A:0.1,B:0.5):0.0075,(C:0.1,D:0.5):0.0075);
0                * model: 0:JC69, 1:K80, 2:F81, 3:F84, 4:HKY85, 5:T92, 6:TN93, 7:REV
1                * kappa or rate parameters in model
0 0              * <alpha> <#categories for discrete gamma>
```

To perform the simulations we just execute the following command:
```
evolver 5 MCbase.dat
```
The option 5 tells revolver to "Simulate nucleotide data sets"

#### Split the output into 100 alignment files:
Evolver outputs a single file that contains all the simulated alignments, in this case 100 alignments. The output file is called "mc.paml". With the following two commands we first remove the blank lines from the file and then we split the file in 100 files, each containing one of the 100 alignments.

```
sed -i '/^$/d' mc.paml
split -n 100 mc.paml 100sites.
ls 
100sites.aa 100sites.ab 100sites.ac ...
```

print one of the alignments in the screen with `cat`:
```
cat 100sites.aa
```
The alignments are in phylip format, ie., in the first line we see the number of sequences (4) and the alignment length (100). Followed by a single line per species name and corresponding sequence. 

#### Run Maximum Likelihood (ML) phylogenetic inference

A basic command for inferring an ML tree with [raxml-ng](https://github.com/amkozlov/raxml-ng) looks like this:
**raxml-ng --msa alignment.phy --model GTR+G --threads 2**
With `--msa` we define the alignment for the analysis it can be in phylip or fasta format. With `--model` we determine the substitution model and with the `--threads` we define how many threads of our computer we want to allow the analysis to occupy. 

We will use a "for loop" to perform the same ML analysis with raxml-ng for each of the alignments we simulated. We will assume the correct model (i.e. matching the simulation model):
```
for i in 100sites.*; do raxml-ng --msa $i --model JC --threads 1; done
```

**Summarise the Maximum Likelihood results with the following commands:**

```
cat 100sites.*.raxml.bestTree > 100sites_best_trees.txt
iqtree -rf guide.tre 100sites_best_trees.txt
grep " 0" 100sites_best_trees.txt.rfdist | wc -l
```

The commands perform the following tasks:
1. collect all the Maximum likelihood trees (ending in *raxml.bestTree) in a single file ("100sites_best_trees.txt")
2. With [iqtree](http://www.iqtree.org/) we compare each of the ML trees to the true tree used in the simulations ("guide.tre"). The comparison will be done by means of the [Robinson-Foulds](https://en.wikipedia.org/wiki/Robinson%E2%80%93Foulds_metric) (RF) distance. The iqtree produces a file "100sites_best_trees.txt.rfdist" that contains the pairwise RF distance among the guide and the ML trees. 
3. With `grep` we find in the *rfdist file how often the ML tree was identical to the ML trees, i.e., the RF distance between them was 0 (in other words no bipartition differed between them).

if you got a result go ahead and delete the raxml files (we will produce many more files in the next steps and we want to keep the folder tidy) :
```
rm *.raxml.*
```




#### Maximum Parsimony:
For each of the alignments, we will also run a Maximum Parsimony analysis. First, we need to convert the phylip formatted alignments from before to nexus and add the "paup block" at the end of the alignment (i.e., the commands that instruct the program PAUP how to do the maximum parsimony analysis). For the conversion, we will use the "convert_phy_nex.sh" script that we downloaded at the beginning. 

```
for i in 100sites.??; do ./convert_phy_nex.sh 100 $i > $i.nexus; done
for i in 100sites.??.nexus; do paup4a166_ubuntu64 $i; done
```

Check one of the nexus formatted alignments with `less`:

```
less 100sites.aa.nexus
```

The PAUP block:
```
log start replace=yes file=log.txt;
set criterion=parsimony;
hsearch addseq=random nreps=1000 swap=tbr hold=1;
savetrees file=PAUP.tre format=newick brlens=no;
log stop;
```
PAUP commands explanations: 
1. Start logging the progress of the analysis in a file called "log.txt", if that exists overwrite it. 
2. We select the optimality criterion to be Maximum Parsimony.
3. We define how the heuristic search will be done.
4. Finally, we save the MP tree in a file called "PAUP.tre"

Similar to what we did before with the ML trees, we summarise the MP results and find how many runs yielded the correct tree
```
cat *PAUP.tre > 100sites.PAUP_trees.txt
iqtree -rf guide.tre 100sites.PAUP_trees.txt
grep " 0" 100sites.PAUP_trees.txt.rfdist | wc -l
```

if you got a result go ahead and delete the files:
```
rm 100*
```


### Next steps
**1. Repeat the procedure for 1000 and 10000 sites**

In the MCbase.dat file change `4 100 100` to `4 1000 100` and `4 10000 100` correspondingly (use a text editor or the following commands):
```
sed -i "s/4 100 100/4 1000 100/g" MCbase.dat
sed -i "s/4 1000 100/4 10000 100/g" MCbase.dat
```

**2. Simulate sequences in a similar way (100 1000 10000 sites) with `JC+G` but this time infer the relationships ONLY with raxml-ng under the JC and JC+G models**
```
cd ../JC+G
cp ../JC/convert_phy_nex.sh .
cp ../JC/MCbase.dat .
cp ../JC/guide.tre .
```

In the MCbase.dat file change the last "0 0" to "2 4" to assume a gamma of shape 2 and four discrete rates in the simulations. To use the "JC+G" model in raxml use model=JC+G
```
sed -i "s/^0 0/2 4/g" MCbase.dat
```

**3. Perform a bootstrap analysis for one of the 1000 long alignments simulated under the JC+G. Perform the bootstrap under the `JC` and the `JC+G` models**

```
raxml-ng --all --msa 10000sites.aa --model JC --prefix bootstrap_JC --seed 123 --threads 2 --bs-trees 100
raxml-ng --all --msa 10000sites.aa --model JC+G --prefix bootstrap_JC+G --seed 666 --threads 2 --bs-trees 100
```


**4. Keep track of the results for each analysis to discuss them in the end.**

## Partitioned Analysis

For this part of the exercise, we will use a set of alignments that were simulated under a codon model. The true tree used in the simulations is shown below (the branch lengths are given in number of substitutions per codon!).

<br/><br/>
<img src="https://github.com/Pas-Kapli/assets/blob/master/physalia_material/phylogenies/LBA_tree2.png" class="centerImage" alt="drawing" width="300"/>
<br/>

We will analyse the data at the nucleotide level under different conditions regarding the clustering of sites into partitions. We want to identify which approach is the most accurate and interpret why is that. 

Go to the "Partitioned_Analysis" folder and download some files as shown below
```
cd Partitioned_Analysis
wget https://raw.githubusercontent.com/Pas-Kapli/assets/master/physalia_material/phylogenies/guide2.tre
wget https://raw.githubusercontent.com/Pas-Kapli/assets/master/physalia_material/phylogenies/part123_2000.txt
wget https://github.com/Pas-Kapli/assets/blob/master/physalia_material/phylogenies/codon_sims.tar.gz?raw=true
mv codon_sims.tar.gz\?raw\=true codon_sims.tar.gz
tar -xvzf codon_sims.tar.gz
```

Run raxml-ng for the entire alignment as a single partition and summarise results
``` 
for i in LN2000_M0_tree1_codon123.fas.???; do raxml-ng --msa $i --model GTR+G --threads 1; done
cat *bestTree > Best_trees_single_partition_GTRG.txt
iqtree -rf guide2.tre Best_trees_single_partition_GTRG.txt
grep " 0" Best_trees_single_partition_GTRG.txt.rfdist | wc -l
rm *.raxml.* #Comment: make sure you got the result before deleting the files
```

Run raxml-ng for the partitioned alignment per codon position with "linked" branch lengths across the three partitions
```
for i in LN2000_M0_tree1_codon123.fas.???; do raxml-ng --msa $i --model part123_2000.txt --threads 1 --brlen linked; done
cat *bestTree > Best_trees_3partitions_linked.txt
iqtree -rf guide2.tre Best_trees_3partitions_linked.txt
grep " 0" Best_trees_3partitions_linked.txt.rfdist | wc -l
rm *.raxml.* #Comment: make sure you got the result before deleting the files
```

Run raxml-ng for the partitioned alignment per codon position with "scaled" branch lengths across the three partitions
```
for i in LN2000_M0_tree1_codon123.fas.???; do raxml-ng --msa $i --model part123_2000.txt --threads 1 --brlen scaled; done
cat *bestTree > Best_trees_3partitions_scaled.txt
iqtree -rf guide2.tre Best_trees_3partitions_scaled.txt
grep " 0" Best_trees_3partitions_scaled.txt.rfdist | wc -l
rm *.raxml.* #Comment: make sure you got the result before deleting the files
```

Which of the three runs was more accurate? Any idea why?
In which situations would you expect the "unlinked" branch lengths to be a good option?
