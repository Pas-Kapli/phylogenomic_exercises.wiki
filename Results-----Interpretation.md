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


### 4. Under the same relaxing criteria, there are more orthologroups for the "Shorts" (393) compared to the "Longs" (249)

## What is the source of the difference?

In general, it is hard to pinpoint the source of the difference and particularly because it is not a single one. But we can make some hypotheses. 





