## Select orthogroups under specific criteria
In an ideal case, the single-copy orthologues are several and we can stop our quest for orthologs after the Orthofinder run and proceed with the phylogenomic pipeline. This can be the case when the taxa we are working on are closely related. 

However, the deeper the divergence among the samples the fewer the single-copy we expect to identify. To expand our gene collection, we can relax our ortholog selection criteria by allowing missing taxa and/or more copies per gene. 

First, we need to download a set of scripts
```
wget -cO - https://github.com/Pas-Kapli/assets/blob/master/physalia_material/orthology/tutorial/scripts.tar.gz?raw=true > scripts.tar.gz
tar -xvzf scripts.tar.gz
```

For this task, we can use the ```OGFilter.py``` script originally available [here]
The script parses the Orthogroups.GeneCount.tsv file in the "Orthogroups" folder and identifies the orthogroups that pass our selection criteria, e.g.:
```
python3 OGFilter.py -g Orthogroups/Orthogroups.GeneCount.tsv -s Orthogroup_Sequences/ -o output_0.9_2 -max_dupl 2 -min_species 0.9 
```
In this case, the selected orthogroups will have up to two copies for 90% of the species in our dataset. After running the script a folder "output_0.9_2 folder" will contain the selected orthogroup sequencies.

## Remove paralogs for selected orthogroups
If we have allowed multiple copies per gene (i.e., ```-max_dupl``` > 1)  we additionally need to identify and remove out-paralog sequences.

To achieve this we need to infer gene-trees and prune the paralogs with ```Paraphylter.py``` script available [here](https://github.com/pnatsi/ParaFilter) - or anything similar.

### Alignment mafft for all alignments in output_0.7_4
```
for i in *fa; do mafft $i > ${i}.aln; done
``` 

### Gene tree with raxml-ng:
```
for i in *aln; do iqtree -s $i -m WAG+G; done
```
This step takes too long so after verifying that it work, kill it with ```Ctl+C``` and download the data for dataset1:
```
wget XXX
```

### Filter out paralogous copies

Initially, we need to convert the fasta files such that the sequences are found in a single line:
```
for i in *fa; do ./fasta_sl.py $i; done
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
python3 /home/kaplipa/Paschalis_AA/ParaFilter/ParaFilter.py -f parafilter/fastas.txt -t parafilter/trees.txt -w parafilter/ -n 6
```