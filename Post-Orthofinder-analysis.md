## Select orthogroups under specific criteria
In the ideal case that the single-copy orthologues are many, we can stop our analysis in the previous step and proceed with the phylogenomic pipeline. This can be the case when the taxa we are working on are closely related. 

However, the deeper the divergence among the samples the fewer the single-copy we expect to identify. To expand our gene collection, we can relax our ortholog selection criteria by allowing missing taxa and/or more copies per gene. 

For this task, we can use the ```OGFilter.py``` script available [here]
The script parses the Orthogroups.GeneCount.tsv file in the Orthogroups and identifies the orthogroups that pass our selection criteria, e.g.:
```
python3 OGFilter.py -g Orthogroups/Orthogroups.GeneCount.tsv -s Orthogroup_Sequences/ -o output_0.9_2 -max_dupl 2 -min_species 0.9 
```
The selected orthogroups are within the output_0.9_2 folder

## Remove paralogs for selected orthogroups
If we have allowed multiple copies per gene (i.e., ```-max_dupl``` > 1)  we need to perform one extra step, to avoid the following situations:

To do achieve this we need to infer gene-trees and prune the paralogs with ```Paraphylter.py``` script available [here](https://github.com/pnatsi/ParaFilter) - or anything similar.

### Alignment mafft for all alignments in output_0.7_4
```
for i in *fa; do mafft $i > ${i}.aln; done
``` 

### Gene tree with raxml-ng:
XXXX 
---> this step is too long I need to have the files pre-estimated
ET: 

### Filter out paralogous copies

Make single line
```
for i in *fa; do ~/Paschalis_AA/TOOLS/fasta_sl.py $i; done
```

Withing the output folder we create a new directory and do the following:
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