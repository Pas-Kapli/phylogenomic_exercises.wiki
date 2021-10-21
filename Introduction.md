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

For the purposes of phylogenetic inference, we only need to run the first part of Orthofinder (a). 

The code of the software and installation instructions can be found [here](https://github.com/davidemms/OrthoFinder).

# Goal
We will use Orthofinder to identify orthologous groups at the animal kingdom level. Animal phyla have diverged more than 500 million years ago, and, therefore, inferring orthologous genes is not trivial. 
<br/><br/>
<img src="https://raw.githubusercontent.com/Pas-Kapli/assets/master/physalia_material/orthology/figures/metazoa.webp" class="centerImage" alt="drawing" width="600"/>
<br/><br/>
**Figure of the animal phylogeny by [Cannon et al., 2016](https://www.nature.com/articles/nature16520)*

# Datasets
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
