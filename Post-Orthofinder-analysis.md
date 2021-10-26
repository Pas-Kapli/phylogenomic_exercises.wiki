## Select orthogroups under specific criteria
In an ideal case, the single-copy orthologues are several and we can stop our quest for orthologs at the Orthofinder run. This can be the case when the taxa we are working on are closely related. 

However, the deeper the divergence among the samples the fewer the single-copy we expect to identify. To expand our gene collection, we can relax our ortholog selection criteria by allowing missing taxa and/or more copies per gene. 

Let's first download a set of scripts that we will need:
```
cd Orthology_prediction_exercise
wget -cO - https://github.com/Pas-Kapli/assets/blob/master/physalia_material/orthology/tutorial/scripts.tar.gz?raw=true > scripts.tar.gz
tar -xvzf scripts.tar.gz
```

we can use the ```OGFilter.py```, to select a broader range of orthogroups given a threshold on i) the maximum number of copies per orthogroup, and ii) the minimum percentage of species per orthogroup. The script parses the Orthogroups.GeneCount.tsv file in the "Orthogroups" folder and identifies the orthogroups that pass our selection criteria, e.g.:
```
python3 OGFilter.py -g Orthogroups/Orthogroups.GeneCount.tsv -s Orthogroup_Sequences/ -o output_0.9_2 -max_dupl 2 -min_species 0.9 
```
_The script is written by Mattia Giacomelli and Paschalis Natsidis and it is available also [here](https://github.com/pnatsi/OGFilter)_

In this case, the selected orthogroups will have up to two copies for 90% of the species in our dataset. After running the script a folder "output_0.9_2 folder" will contain the selected orthogroup sequences.

## Remove paralogs for selected orthogroups
If we have allowed multiple copies per gene (i.e., ```-max_dupl``` > 1)  we run the risk of including out-paralogs in our dataset. 

To identify and remove paralog sequences, we first need to infer gene-trees. Subsequently, using the ```Paraphylter.py``` script available [here](https://github.com/pnatsi/ParaFilter)and the gene trees we can identify and prune the paralogs. When Paraphylter encounters in paralogs it will keep one of the copies (the one that corresponds to the shortest branch length). In case it identifies out-paralogs it will remove them all from the particular orthogroup. 

<br/><br/>
<img src="https://github.com/Pas-Kapli/assets/blob/master/physalia_material/orthology/figures/paraphilter.png" class="centerImage" alt="drawing" width="500"/>
<br/>


### Alignment mafft for all alignments in output_0.9_2
```
for i in *fa; do mafft $i > ${i}.aln; done
``` 

### Gene tree with raxml-ng:
```
for i in *aln; do iqtree -s $i -m LG+G; done
```
This step takes too long so after verifying that it works, kill it with ```Ctl+C```. Withing the "output_0.9_2" folder download the data as follows:
```
wget -cO - https://github.com/Pas-Kapli/assets/blob/master/physalia_material/orthology/tutorial/long_gene_trees.tar.gz?raw=true > long_gene_trees.tar.gz
```
for the equivalent gene-trees for the short-branches dataset replace the HTTP link with this one: https://github.com/Pas-Kapli/assets/blob/master/physalia_material/orthology/tutorial/short_gene_trees.tar.gz?raw=true

### Filter out paralogous copies

Initially, we need to convert the fasta files such that each sequence is printed in a single line:
```
for i in *fa; do ~/Orthology_prediction_exercise/scripts/fasta_sl.py $i; done
```

Within the output folder we create a new directory and do the following:
```
mkdir parafilter
ls OG*sl > parafilter/fastas.txt
ls OG*file > parafilter/trees.txt
cp OG*sl parafilter/
cp OG*file parafilter/
```

Once these are ready we run the actual script that removes the paralog copies
```
python3 ~/Orthology_prediction_exercise/scripts/ParaFilter.py -f parafilter/fastas.txt -t parafilter/trees.txt -w parafilter/ -n 6
```
The filtered orthogroups will be in the parafilter folder with a suffix *.new

We can count the number of sequences prior and post-filtering to get an idea of how many sequences were removed:
```
cd parafilter
grep ">" *sl | wc -l
2060
grep ">" *new | wc -l
1458
```

At this point, we have identified orthogroups, we have selected a subset after specific criteria, and removed out-paralogs. Next, we  will see [how the results differ for the two sets of taxa representing the metazoa phylogeny](https://github.com/Pas-Kapli/phylogenomic_exercises/wiki/Results---Interpretation-across-runs)