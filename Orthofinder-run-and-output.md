# Running Orthofinder for phylogenetic inference
For the purposes of building a phylogenetic supermatrix we only need to perform the first step of Orthofinder. 

By using the ```-og``` option the program will stop after inferring the orthogroups and with ```-f``` the folder that contains the proteomes.
Finally, with ```-t``` we define the number of threads to be used for the diamond/blast searches, these tasks are highly parallelisable and therefore we would want to use as many threads as possible to speed up the analysis. For the shake of the exercise, we will use ``-t 1`` such that we don't waste computational resources. 

The command for running Orthofinder is:
```
OrthoFinder/orthofinder -t 1 -og -f dataset1
```
*A detailed description of all Orthofinder options can be found [here](https://github.com/davidemms/OrthoFinder#what-orthofinder-provides)*

With a single thread, the analysis runs too slow (~2h), so after you execute it and verify it is running you can stop it, delete the output folder and download the results. The commands for these are:

```
cd LONG_BRANCHES
rm -r Orthofinder
wget -cO - https://github.com/Pas-Kapli/assets/blob/master/physalia_material/orthology/tutorial/long_Results_Oct24.tar.gz?raw=true > long_Results_Oct24.tar.gz
tar -xvzf long_Results_Oct24.tar.gz
```
for the results of the short-branches dataset replace the HTTP link with this one: https://github.com/Pas-Kapli/assets/blob/master/physalia_material/orthology/tutorial/short_Results_Oct24.tar.gz?raw=true

# Orthofinder output
By the end of the run, several things will have been printed on the screen. 

<br/>
<img src="https://github.com/Pas-Kapli/assets/blob/master/physalia_material/orthology/figures/screen_output.png" class="centerImage" alt="drawing" width="1000"/>
<br/>

An important piece of information that helps us evaluate the efficiency of the analysis is shown with the red box. This informs us that > 80% or the sequences we provided were assigned in orthogroups, which is very good, particularly considering how divergent the involved species are. 

Within the "dataset1" folder there will be a new folder called "Orthofinder" and within that another with the Results "Results_DATE" (DATE will be the same as the date you ran the analysis). If we list the contents of the results folder, with `ls`, we will see the following:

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

<br/>
<img src="https://github.com/Pas-Kapli/assets/blob/master/physalia_material/orthology/figures/screen_output2.png" class="centerImage" alt="drawing" width="1000"/>
<br/>

* The **Single_Copy_Orthologue_Sequences** folder contains the orthogroups that were found to be single copy *and* present in all the species included in the analysis. *These genes are ideal for the downstream phylogenetic analyses*.

* The **Orthogroups** folder contains information per orthologous group (e.g., how many copies per species, which exact sequence codes for each species correspond to each group etc.). The **Orthogroup_Sequences** is the main output of Orthofinder, that is the actual sequences of the orthogroups identified in the run. 

Next we will discuss the ["Post Orthofinder analysis"](https://github.com/Pas-Kapli/phylogenomic_exercises/wiki/Post-Orthofinder-analysis)