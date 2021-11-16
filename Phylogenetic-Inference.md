## Phylogenetic inference exercise

The aim of the exercise is to infer the phylogenetic relationships among four taxa under different conditions sing simulated datasets.
 dataset that has been XX and assess the impact of model violations 

Tree that we will use for the simulations

Simulations conditions:


#### Create the  folder system:

```
mkdir phylogenetic_exercises
cd phylogenetic_exercises
mkdir JC JC+G Partitioned_Analysis
```

#### Enter the "JC" folder and dowloand the following files:
```
cd JC 
wget MCbase.dat
wget convert_phy_nex.sh
wget guide.tre
```

#### We will first simulate alignments of 100sites for four taxa under the JC model. The file with the instructions for the simulations look like this:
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

#### Run evolver: 
```
evolver 5 MCbase.dat
```

#### Split the output in 100 alignment files:
```
sed -i '/^$/d' mc.paml
split -n 100 mc.paml 100sites.
```

#### For each of the alignments run raxml-ng:
```
for i in 100sites.*; do raxml-ng --msa $i --model JC --threads 1; done
```

#### Summarise the Maximum Likelihood results:
```
cat 100sites.*.raxml.bestTree > 100sites_best_trees.txt
rm *.raxml.*
iqtree -rf guide.tre 100sites_best_trees.txt
grep " 0" 100sites_best_trees.txt.rfdist | wc -l
```

#### For each alignments run Maximum Parsimony with Paup:
```
for i in 100sites.*; do ./convert_phy_nex.sh 100 $i > $i.nexus; done
for i in 100sites.*; do paup4a166_ubuntu64 100sites.aa.nexus; done
```

#### Summarise the Maximum Parsimony results:
```
cat *PAUP.tre > 100sites.PAUP_trees.txt
iqtree -rf guide.tre 100sites.PAUP_trees.txt
rm 100sites.?? 100sites.??.PAUP.tre 100sites.??.nexus 100sites.??_log.txt
grep " 0" 100sites.PAUP_trees.txt.rfdist | wc -l
```

**Repeat the procedure for 1000 and 10000 sites**
**Simulate sequences with JC+G but this time infer the relationships only with raxml-ng under JC and JC+G**


## Partitioned Analysis

For this part of the exercise we will use a set of alignments that were simulated under a codon model. The true tree used in the simulations is shown below.

TREE 

We will analyse the data at the nucleotide level under different conditions regarding the clustering of sites into partitions. We want to identify which approach is the most accurate and interpret why is that. 

Go to the "Partitioned_Analysis" folder and download some files as shown below
```
cd Partitioned_Analysis
wget guide2.tree
wget part123_2000.txt
wget simulated alignments
tar -xvzf simulated_alignments
mv simulated_alignments/* .
```

Run raxml-ng for the entire alignment as a single partition and summarise results
``` 
for i in LN2000_M0_tree1_codon123.fas.???; do raxml-ng --msa $i --model GTR+G --threads 1; done
cat *bestTree > Best_trees_single_partition_GTRG.txt
rm *.raxml.*
iqtree -rf guide2.tree Best_trees_single_partition_GTRG.txt
grep " 0" Best_trees_single_partition_GTRG.txt.rfdist | wc -l
```
***17***

Run raxml-ng for the partitioned alignment per codon position with "linked" branch lengths across the three partitions
```
for i in LN2000_M0_tree1_codon123.fas.???; do raxml-ng --msa $i --model part123_2000.txt --threads 1 --brlen linked; done
cat *bestTree > Best_trees_3partitions_linked.txt
rm *.raxml.*
iqtree -rf guide2.tree Best_trees_3partitions_linked.txt
grep " 0" Best_trees_3partitions_linked.txt.rfdist | wc -l
```
***??***

Run raxml-ng for the partitioned alignment per codon position with "scaled" branch lengths across the three partitions
```
for i in LN2000_M0_tree1_codon123.fas.???; do raxml-ng --msa $i --model part123_2000.txt --threads 1 --brlen scaled; done
cat *bestTree > Best_trees_3partitions_scaled.txt
rm *.raxml.*
iqtree -rf guide2.tree Best_trees_3partitions_scaled.txt
grep " 0" Best_trees_3partitions_scaled.txt.rfdist | wc -l
```



Which of the three runs was more accurate? Any idea why?
In which situations would you expect the "unlinked" branch lengths to be a good option?
