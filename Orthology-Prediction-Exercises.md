
# Goal
We want to perform orthology prediction at the level of the animal kingdom 

FIGURE

# Running the analysis
## Datasets
We will perform the same analysis with three different datasets and try to interpret the differences. 
All of them contain the six samples, but they differ in their distribution across the tree and their rate of evolution.

1. Biased sampling dataset LINK
2. Long branches dataset LINK
3. Short branches dataset LINK

Within your home directory create a folder called "Orthology_prediction_exercise" and within it a separate folder for each dataset
```
mkdir Orthology_prediction_exercise
cd Orthology_prediction_exercise
mkdir dataset1
mkdir dataset2
mkdir dataset3
```
Download in each folder the equivalent dataset
```
cd dataset1
wget XXXXXX
cd ../dataset2
wget XXXXXX
cd ../dataset3
wget XXXXXX
```

For the remaining tutorial, we will do the analyses only for dataset1. The same steps can be followed for dataset2 and dataset3. 

## Orthofinder
In the figure below we see the entire pipeline performed by Orthofinder. However, for the purposed of building a phylogenetic supermatrix we only need to perform the ortholog prediction step that is shown in the square with the dashed line. 

<img src="https://github.com/davidemms/OrthoFinder/blob/master/assets/Workflow.png" class="centerImage" alt="drawing" width="600"/>

By using the ```-og``` option the program will stop after inferring the orthogroups and with ```-f``` the folder that contains the proteomes.
Finally, with ```-t``` we define the number of threads to be used for the diamond/blast searches, these tasks are highly parallelisable and therefore we would want to use as many threads as possible to speed up the analysis. For the shake of the exercise, we will use ``-t 1`` such that we don't waste computational resources. 

The command for running Orthofinder is:
```
OrthoFinder/orthofinder -t 1 -og -f dataset1
```
*An exhaustive description of the Orthofinder options can be found [here](https://github.com/davidemms/OrthoFinder#what-orthofinder-provides)*

With a single thread, the analysis runs too slow (~2h), so after you execute it and verify it is running you can stop it, delete the output folder and download the results. The commands for these are:
```
cd dataset1
rm -r Orthofinder
wget XXXX
```

## Orthofinder output
By the end of the orthofinder run, several things will have been printed on the screen. 
An important piece of information that helps us evaluate the efficiency of the analysis is the following:

```
OrthoFinder assigned 235681 genes (89.4% of total) to 36991 orthogroups. Fifty percent of all genes were in orthogroups with 
8 or more genes (G50 was 8) and were contained in the largest 8265 orthogroups (O50 was 8265). There were 3256 orthogroups with 
all species present and 95 of these consisted entirely of single-copy genes.
```
That’s pretty good, in general, it’s nice to see at least 80% of your genes assigned to orthogroups.

Within the FOLDER_THAT_CONTAINS_FASTA_FILES there will be a new folder called "Orthofinder" and within that another with the Results "Results_DATE". If we do `ls` within the results folder we will see the following:
```
Citation.txt  Comparative_Genomics_Statistics  Log.txt  Orthogroups  Orthogroup_Sequences  Single_Copy_Orthologue_Sequences  WorkingDirectory
```
*! A nice feature of the program is that if you rerun the analysis it will not overwrite the results it will create a new folder "Results" folder within "Orthofinder"*

* The **Log.txt** file has information for the run
```
2021-10-20 12:00:20 : Started OrthoFinder version 2.5.4
Command Line: OrthoFinder/orthofinder -t 20 -og -f LONG_BRANCHES/

WorkingDirectory_Base: /home/kaplipa/Paschalis_AA/LONG_BRANCHES/OrthoFinder/Results_Oct20/WorkingDirectory/

Species used:
0: CNID.STYPIS.aa.fasta
1: CTEN.MNELEI.aa.fasta
2: HEMI.SCHCAL.aa.fasta
3: NEMD.PLESAM.aa.fasta
4: PLAT.MACLIG.aa.fasta
5: XENA.XENBOC.aa.fasta

FN_Orthogroups: /home/kaplipa/Paschalis_AA/LONG_BRANCHES/OrthoFinder/Results_Oct20/WorkingDirectory/clusters_OrthoFinder_I1.5.txt_id_pairs.txt
2021-10-20 12:19:48 : OrthoFinder run completed
```
* The **"WorkingDirectory"** is not important it contains files created during the run
* The **Comparative_Genomics_Statistics** folder there are three tab delimited files (tsv files): "Orthogroups_SpeciesOverlaps.tsv", "Statistics_Overall.tsv" and "Statistics_PerSpecies.tsv"

Show a picture of one of the files. 

* The **Single_Copy_Orthologue_Sequences** folder contains the orthogroups that were found to be single copy and present in all the species included in the analysis. These genes are the most important for the downstream phylogenetic analyses.

* The **Orthogroups** folder XXX while the **Orthogroup_Sequences** is the main output of Orthofinder, that is the sequences of the orthogroups identified in the run. 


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
# Interpretation of results across the three datasets