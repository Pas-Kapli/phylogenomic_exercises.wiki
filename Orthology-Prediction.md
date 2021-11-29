# Terminology

According to the definitions terms by [Fitch, (1970)](https://academic.oup.com/sysbio/article/19/2/99/1655771?login=true) Two genes are **homologous** if they are inherited from an ancestral gene (A). 

**Orthology** is a special type of homology in which genes in different species have diverged from each other due to speciation. As a result, orthologous genes recapitulate the relationships among the species they derive from (B). 

**Paralogy**, is another type of homology in which genes from two species are derived from gene duplications deeper in time than the common ancestor of the two species (C), and **xenology**, where a gene in one species derives from a distantly related species through horizontal gene transfer (HGT). 

<br/><br/>
<img src="https://github.com/Pas-Kapli/assets/blob/master/physalia_material/orthology/figures/terms_figure.png" class="centerImage" alt="drawing" width="1000"/>
<br/>

To explain more complex evolutionary scenarios, another term was introduced *Orthologous group* and we distinguish two types:

**Strict Orthologous groups** denotes sets of genes for which every two members are orthologous, these are also referred to as single-copy genes. 

**Hierarchical orthologous groups** is a term that refers to sets of genes that have descended from a common ancestral gene **in a given ancestral species**.

**Orthologous group is often referred to as Orthogroup*

<br/><br/>
<img src="https://github.com/Pas-Kapli/assets/blob/master/physalia_material/orthology/figures/terms_figure2.png" class="centerImage" alt="drawing" width="1000"/>
<br/>

In our effort to reconstruct species relationships we need those gene copies that were separated by a speciation event, therefore, it is essential to identify orthologous groups that don't include paralogous genes.

# Orthofinder
Orthofinder is a popular tool for de novo ortholog prediction using proteomes, predicted either from genome or transcriptome data.
An overview of the functions performed by orthogroup are summarised in the figure below:

<br/><br/>
<img src="https://github.com/davidemms/OrthoFinder/blob/master/assets/Workflow.png" class="centerImage" alt="drawing" width="600"/>
<br/><br/>

Essentially, Orthofinder identifies hierarchical orthogroups. Initially, it identifies the orthogroups for the root using a distance-based approach (a). Subsequently, it can infer rooted species-trees and gene-trees and identify orthogroups for all nodes of the species tree (b-f). Finally, it provides a set of summaries and statistics that can be used in comparative genomic questions (i,h). Importantly, it only provides pairwise orthologs (g) and single-copy genes present for all species.

For the purposes of phylogenetic inference, we only need to run the first part of Orthofinder (a), the details of which are shown in the figure below [Emms & Kelly, 2015](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-015-0721-2)

<br/><br/>
<img src="https://raw.githubusercontent.com/Pas-Kapli/assets/master/physalia_material/orthology/figures/orthograph_first.webp" class="centerImage" alt="drawing" width="500"/>
<br/>

The code of the software and installation instructions can be found [here](https://github.com/davidemms/OrthoFinder).

# Goal
We will use Orthofinder to identify orthologous groups at the animal kingdom level. Animal phyla have diverged more than 500 million years ago, and, therefore, inferring orthologous genes is not trivial. 
<br/><br/>
<img src="https://raw.githubusercontent.com/Pas-Kapli/assets/master/physalia_material/orthology/figures/metazoa.webp" class="centerImage" alt="drawing" width="400"/>
<br/><br/>
**Figure of the animal phylogeny by [Cannon et al., 2016](https://www.nature.com/articles/nature16520)*

# Datasets
We will perform the same analysis with two different datasets and try to interpret the differences. 
Each of them contains six samples representing the major clades of the animal phylogeny: 
1. Ecdysozoa (Protostomia)
2. Lophotrochozoa (Protostomia)
3. Chordata (Deuterostomia)
4. Ambulacraria (Deuterostomia)
5. Cnidaria (Non bilateria)
6. Ctenophora or Porifera (Non bilateria)

In one of the datasets (SHORT_BRANCHES) the representatives were selected such that they are all relatively slow evolving representatives of animals (1. Arthropoda 2. Annelids, 3. Vertebrate*, 4. Echinoderm, 5. Cnidaria* and 6. Porifera). In the other dataset the samples are selected such that there is a mixture of slow and fast evolving samples (1.Platyhelminths 2. Nematods 3. Vertebrate*, 4. Xenoturbella 5. Cnidaria* and 6. Ctenophora). The taxa with the (*) were common across datasets.

Within your home directory create a folder called "Orthology_prediction_exercise" and within it a separate folder for each dataset
```
mkdir Orthology_prediction_exercise
cd Orthology_prediction_exercise
mkdir LONG_BRANCHES
mkdir SHORT_BRANCHES
```
Download in each folder the equivalent dataset
```
cd SHORT_BRANCHES
wget -cO - https://github.com/Pas-Kapli/assets/blob/master/physalia_material/orthology/tutorial/short_samples.tar.gz?raw=true > short_samples.tar.gz
tar -xvzf short_samples.tar.gz
rm short_samples.tar.gz

cd ../LONG_BRANCHES
wget -cO - https://github.com/Pas-Kapli/assets/blob/master/physalia_material/orthology/tutorial/long_samples.tar.gz?raw=true > long_samples.tar.gz
tar -xvzf long_samples.tar.gz
rm long_samples.tar.gz

cd ../
```

For the remaining tutorial, we will do the analyses only for the "Long Branches" dataset, but the same steps apply for the other dataset.

# Running Orthofinder for phylogenetic inference
For the purposes of building a phylogenetic supermatrix we only need to perform the first step of Orthofinder. 

By using the ```-og``` option the program will stop after inferring the orthogroups and with ```-f``` the folder that contains the proteomes.
Finally, with ```-t``` we define the number of threads to be used for the diamond/blast searches, these tasks are highly parallelisable and therefore we would want to use as many threads as possible to speed up the analysis. For the shake of the exercise, we will use ``-t 1`` such that we don't waste computational resources. 

The command for running Orthofinder (while being you are in your home directory) is:
```
~/Share/OrthoFinder_source/orthofinder.py -t 1 -og -f LONG_BRANCHES
```
*A detailed description of all Orthofinder options can be found [here](https://github.com/davidemms/OrthoFinder#what-orthofinder-provides)*

**With a single thread, the analysis runs too slow (~2h), so after you execute it and verify it runs successfully you can stop it.** Within the "LONG_BRANCHES" folder orthofinder built a new folder called  "OrthoFinder" and within that another with the Results "Results_DATE" (DATE will be the same as the date you ran the analysis). We will go into the "OrthoFinder" folder and delete the Results folder we just made. We will then download a complete set of pre-calculated results for the same data. 

The commands for these are:
```
cd LONG_BRANCHES
cd OrthoFinder
rm -r Results_*
wget -cO - https://github.com/Pas-Kapli/assets/blob/master/physalia_material/orthology/tutorial/long_Results_Oct24.tar.gz?raw=true > long_Results_Oct24.tar.gz
tar -xvzf long_Results_Oct24.tar.gz
rm long_Results_Oct24.tar.gz
cd Results_Oct24
```
for the results of the short-branches dataset replace the HTTP link with this one: https://github.com/Pas-Kapli/assets/blob/master/physalia_material/orthology/tutorial/short_Results_Oct24.tar.gz?raw=true

# Orthofinder output
In a complete run, several things will have been printed on the screen but all of it is stored in output files in the "Results*" folder. 

If we list the contents of the "Results*" folder, with `ls`, we will see the following:

```
Citation.txt  Comparative_Genomics_Statistics  Log.txt  Orthogroups  Orthogroup_Sequences  Single_Copy_Orthologue_Sequences  WorkingDirectory
```
*! A nice feature of the program is that if you re-run the analysis it will not overwrite the results it will create a new folder "Results" folder within "Orthofinder"*

* The **Log.txt** file has information for the run (print in the screen with `cat Log.txt`)
```
2021-10-24 18:05:33 : Started OrthoFinder version 2.5.4
Command Line: TOOLS/OrthoFinder/orthofinder.py -t 20 -og -f LONG_BRANCHES/

WorkingDirectory_Base: /d/home3/kaplipa/Paschalis_AA/LONG_BRANCHES/OrthoFinder/Results_Oct24/WorkingDirectory/

Species used: 
0: CNID.STYPIS.aa.fasta
1: CTEN.EUPDUN.aa.fasta
2: NEMD.PLESAM.aa.fasta
3: PLAT.MACLIG.aa.fasta
4: VERT.HOMSAP.aa.fasta
5: XENA.XENBOC.aa.fasta

FN_Orthogroups: /d/home3/kaplipa/Paschalis_AA/LONG_BRANCHES/OrthoFinder/Results_Oct24/WorkingDirectory/clusters_OrthoFinder_I1.5.txt_id_pairs.txt
2021-10-24 18:39:40 : OrthoFinder run completed
```

* The **"WorkingDirectory"** is not important it contains files created during the run and you can in most cases ignore it.
* The **Comparative_Genomics_Statistics** folder there are three tab delimited files (tsv files): 
```
ls Comparative_Genomics_Statistics
Orthogroups_SpeciesOverlaps.tsv  Statistics_Overall.tsv  Statistics_PerSpecies.tsv
```
The *Statistics_Overall.tsv* file contains a great number of intuitively understood statistics. 
* An important piece of information that helps us evaluate the efficiency of the analysis is the "Percentage of genes in orthogroups" This informs us that > 90% of the sequences we provided were assigned to orthogroups, which is very good, particularly considering how divergent the involved species are. 
* Another interesting piece of information is in the last block that shows the frequency of orthogroup size per species number. If orthogroups of single species are two many we might want to consider improving our species sampling.  
```
Number of species	6
Number of genes	310853
Number of genes in orthogroups	283991
Number of unassigned genes	26862
Percentage of genes in orthogroups	91.4
Percentage of unassigned genes	8.6
Number of orthogroups	39233
Number of species-specific orthogroups	27933
Number of genes in species-specific orthogroups	141417
Percentage of genes in species-specific orthogroups	45.5
Mean orthogroup size	7.2
Median orthogroup size	4.0
G50 (assigned genes)	12   #COMMENT: Number of genes in orthogroup such that 50% of genes are in that size orthogroups or larger
G50 (all genes)	11
O50 (assigned genes)	6173 #COMMENT: The smallest number of orthogroups such that 50% of genes are in orthogroups of that size or larger
O50 (all genes)	7358
Number of orthogroups with all species present	2741
Number of single-copy orthogroups	14
Date	2021-10-24
Orthogroups file	Orthogroups.tsv
Unassigned genes file	Orthogroups_UnassignedGenes.tsv
Per-species statistics	Statistics_PerSpecies.tsv
Overall statistics	Statistics_Overall.tsv
Orthogroups shared between species	Orthogroups_SpeciesOverlaps.tsv

Average number of genes per-species in orthogroup	Number of orthogroups	Percentage of orthogroups	Number of genes	Percentage of genes
<1	24364	62.1	70717	24.9
'1	8290	21.1	66406	23.4
'2	3296	8.4	46373	16.3
'3	1472	3.8	29604	10.4
'4	685	1.7	17881	6.3
'5	392	1.0	12663	4.5
'6	220	0.6	8434	3.0
'7	158	0.4	7004	2.5
'8	99	0.3	4997	1.8
'9	57	0.1	3196	1.1
'10	46	0.1	2884	1.0
11-15	111	0.3	8440	3.0
16-20	30	0.1	3267	1.2
21-50	13	0.0	2125	0.7
51-100	0	0.0	0	0.0
101-150	0	0.0	0	0.0
151-200	0	0.0	0	0.0
201-500	0	0.0	0	0.0
501-1000	0	0.0	0	0.0
'1001+	0	0.0	0	0.0

Number of species in orthogroup	Number of orthogroups
1	27933
2	3563
3	1652
4	1393
5	1951
6	2741
```
[comment]: <> ( I had the same in a figure before https://github.com/Pas-Kapli/assets/blob/master/physalia_material/orthology/figures/screen_output2.png)

* The **Single_Copy_Orthologue_Sequences** folder contains the orthogroups that were found to be single copy *and* present in all the species included in the analysis. **_These genes are ideal for downstream phylogenetic analyses_**.

* The **Orthogroups** folder contains information per orthologous group (e.g., how many copies per species, which exact sequence codes for each species correspond to each group etc.). The most interesting file is the "Orthogroups.GeneCount.tsv" file that shows how many gene copies it found per species and orthogroup.

* The **Orthogroup_Sequences** is the main output of Orthofinder, that is the actual sequences of the orthogroups identified in the run. 

# Select orthogroups under specific criteria
In an ideal case, the single-copy orthologues (strict orthogroups) are several and we can stop our quest for orthologs at the Orthofinder run. This can be the case when the taxa we are working on are closely related. 

However, the deeper the divergence among the samples the fewer the single-copy we expect to identify. To expand our gene collection, we can relax our ortholog selection criteria by allowing missing taxa and/or more copies per gene. 

Let's first download a set of scripts that we will need:
```
cd ~/Orthology_prediction_exercise
wget -cO - https://github.com/Pas-Kapli/assets/blob/master/physalia_material/orthology/tutorial/scripts.tar.gz?raw=true > scripts.tar.gz
tar -xvzf scripts.tar.gz
rm scripts.tar.gz
```

we can use the ```OGFilter.py```, to select a broader range of orthogroups given a threshold on i) the maximum number of copies per orthogroup per species, and ii) the minimum percentage of species per orthogroup. The script parses the Orthogroups.GeneCount.tsv file in the "Orthogroups" folder and identifies the orthogroups that pass our selection criteria, e.g.:

```
cd LONG_BRANCHES/OrthoFinder/Results_Oct24
/usr/bin/python3 ../../../scripts/OGFilter.py -g Orthogroups/Orthogroups.GeneCount.tsv -s Orthogroup_Sequences/ -o output_0.9_2 -max_dupl 2 -min_species 0.9 
```
_The script is written by Mattia Giacomelli and Paschalis Natsidis and it is available also [here](https://github.com/pnatsi/OGFilter)_

In this case, the selected orthogroups will have up to two copies for 90% of the species in our dataset. After running the script a folder "output_0.9_2" within your Results* folder will contain the selected orthogroup sequences in fasta format. You can check them with `ls` and count how many they are:

```
ls output_0.9_2
OG0007799.fa  OG0008966.fa  OG0009199.fa ....
ls output_0.9_2 | wc -l
249
```

## Remove paralogs for selected orthogroups
If we have allowed multiple copies per gene (i.e., ```-max_dupl``` > 1)  we run the risk of including out-paralogs in our dataset. 

To identify and remove paralog sequences, we first need to infer gene-trees. Subsequently, using the ```Paraphylter.py``` (downloaded above but also available [here](https://github.com/pnatsi/ParaFilter)) we can identify and prune the paralogs on each of the gene trees. When Paraphylter encounters in-paralogs it will keep one of the copies (the one that corresponds to the shortest branch length). In case it identifies out-paralogs it will remove them all from the particular orthogroup. The two situations are shown in the figure below:

<br/><br/>
<img src="https://github.com/Pas-Kapli/assets/blob/master/physalia_material/orthology/figures/paraphilter.png" class="centerImage" alt="drawing" width="500"/>
<br/>


### Alignment mafft for all alignments in output_0.9_2
```
cd output_0.9_2
for i in *fa; do mafft $i > ${i}.aln; done
``` 
Now in your folder, you much have the pre-aligned (*fa) and the aligned fasta files (*aln)

### Gene tree with raxml-ng or iqtree:
```
for i in *aln; do iqtree -s $i -m LG+G; done
```
This step takes too long so after verifying that it works, kill it with ```Ctl+C```. Within the "output_0.9_2" folder download the data as follows:
```
wget -cO - https://github.com/Pas-Kapli/assets/blob/master/physalia_material/orthology/tutorial/long_gene_trees.tar.gz?raw=true > long_gene_trees.tar.gz
tar -xvzf long_gene_trees.tar.gz
```
After extracting the files you should now have in your folder another set of files ending in *treefile.

_for the equivalent gene-trees for the short-branches dataset replace the HTTP link with this one: https://github.com/Pas-Kapli/assets/blob/master/physalia_material/orthology/tutorial/short_gene_trees.tar.gz?raw=true_

### Filter out paralogous copies
To run the "Paraphylter.py" script we need for first convert the fasta files such that each sequence is printed in a single line:
```
for i in *fa; do ../../../../scripts/fasta_sl.py $i; done
```
After this, you should see with `ls` another set of files in your folder finishing in *sl

Within the output folder we create a new directory and do the following:
```
mkdir parafilter
ls OG*sl > parafilter/fastas.txt
ls OG*file > parafilter/trees.txt
cp OG*sl parafilter/
cp OG*file parafilter/
```

Once these steps are done we run the actual script that removes the paralog copies
```
/usr/bin/python3 ../../../../scripts/ParaFilter/ParaFilter.py -f parafilter/fastas.txt -t parafilter/trees.txt -w parafilter/ -n 6
```
The filtered orthogroups will be in the parafilter folder with a suffix *.new

We can count the number of sequences prior (*sl) and post-filtering (*new) to get an idea of how many sequences were removed:
```
cd parafilter
grep ">" *sl | wc -l
2060
grep ">" *new | wc -l
1458
```
602 sequences (2060-1458) were removed in total as paralogous sequences in the "Long" dataset.

**At this point, we have identified orthogroups, we have selected a subset after specific criteria, and removed out-paralogs.**

# Interpretation of Results

An overview of the results suggests that using the set of slower evolving taxa yields better results

### 1. Several statistics suggest that orthogroups identifies with "Longs" are more split compared to "Shorts"
```
                        Longs   Shorts
Number of orthogroups	39233    33197
Mean orthogroup size	7.2      8.2
Median orthogroup size	4.0      5.0
Orthogroups all species	2741     3793
Single-copy orthogroups	14       46
```

### 2. For the "Longs" the orthogroups with just 1 species are many more compared to the "Shorts", while the opposite is true for the orthogroups with 6 species (results from Statistics_Overall.tsv).

```
--- Longs ---
NSiO	NOs
1	27933
2	3563
3	1652
4	1393
5	1951
6	2741

--- Shorts ---
NSiO	NOs
1	20043
2	4407
3	1656
4	1378
5	1920
6	3793


NSiO = Number of species in orthogroup
NOs = Number of orthogroups
```

### 3. In Comparative_Genomics_Statistics/Orthogroups_SpeciesOverlaps.tsv one can see that the ortholog overlaps are higher for the "shorts" samples compared to the "longs" (with few exceptions)

```
---Overlap across species in the "Long" set of species---
	CNID	VERT	PLAT	NEMD	XENA	CTEN
CNID						
VERT	6139					
PLAT	5482	5729				
NEMD	5013	5463	5200			
XENA	6208	6539	5828	5344		
CTEN	4122	4291	4078	3696	4370	
						
						
						
---Overlap across species in the "Short" set of species---				
	CNID	VERT	ANNE	ARTH	ECHI	PORI
CNID						
VERT	6223*					
ANNE	7095*	8145*				
ARTH	5191*	5303	6050*			
ECHI	7063*	6992*	7568*	5549*		
PORI	5708*	5770*	6521*	4681*	5879*	

* =  larger value when comparing across tables
```


### 4. Under the same relaxing criteria in the post orthofinder analysis, we get more strict orthogroups for the "Shorts" (393) compared to the "Longs" (249)
