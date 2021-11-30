We will calculate the log-likelihood for one site given the **rooted** topology ((1,2),(3,4)).

The **terminal branches** have lengths of t1=0.1 

The **inner** (non-terminal) branches have lengths of t2=0.2 

Therefore, the tree topology with branch lengths can be specified as:   `((1:0.1,2:0.1):0.2,(3:0.1,4:0.1):0.2);`

The site is in PHYLIP Format:
```
4 1
1 A
2 G
3 Y
4 G
```

We will use the **K80 model** with the parameter kappa=2.

The following [python script](https://raw.githubusercontent.com/Pas-Kapli/assets/master/physalia_material/phylogenies/lh-example.py) (also shown below) does this calculation and prints out the conditional probability vectors at each node, and the total log-L for the tree for this single site.

You can download it using:
```bash
wget https://raw.githubusercontent.com/Pas-Kapli/assets/master/physalia_material/phylogenies/lh-example.py
```

```python
#!/usr/bin/python3

import numpy as np
import scipy
import math
import sys
from scipy import linalg

# define the two types of branch lengths
t1 = 0.1
t2 = 0.2

# k parameter (alpha/beta) for the K80 model
# d is adjusted such that the rows of Q-matrix sum to 0
k = 2
d = k+2

# equilibrium base frequencies
pi = [0.25,0.25,0.25,0.25]

# Instantaneous rate matrix Q.
#               T   C   A   G
Q = np.array([[-d,  k,  1,  1],     # T
              [ k, -d,  1,  1],     # C
              [ 1,  1, -d,  k],     # A
              [ 1,  1,  k, -d]])    # G

# We divide all elements of the matrix by d (in this case 4).
# That is to scale the rate of change (sum of off-diagonal elements in each row, or d) to 1 to reflect 1 substitution / site.
Q = Q / d

# This following function calculates an inner node partial vector using the vectors
# of its two children, and with branch lengths t1 and t2 respectively to each child.
def partial(vec1, vec2, t1, t2):
  # calculate the transition probability matrices P(t1) and P(t2)
  Pt1 = scipy.linalg.expm(Q*t1)
  Pt2 = scipy.linalg.expm(Q*t2)

  # Pt1@vec1 means: dot product of P(t1) dot vec1
  # multiplication * means pairwise product
  return ((Pt1@vec1)*(Pt2@vec2))

if __name__ == "__main__":
  
  # set the tip vector probabilities
  v1 = np.array([0,0,1,0])
  v2 = np.array([0,0,0,1])
  v3 = np.array([1,1,0,0])
  v4 = np.array([0,0,0,1])

  # calculate vector for node 5
  print("Conditional likelihood vector for node 5:")
  v5 = partial(v3,v4,t1,t1)
  print(v5, end="\n\n")

  # calculate vector for node 6
  print("Conditional likelihood vector for node 6:")
  v6 = partial(v1,v2,t1,t1)
  print(v6, end="\n\n")

  # calculate vector for node 7
  print("Conditional likelihood vector for node 7:")
  v7 = partial(v5,v6,t2,t2)
  print(v7, end="\n\n")

  # calculate the likelihood
  L = sum(v7*pi)
  logL = math.log(L)
  print("log-Likelihood:")
  print(logL)
```

Run the python script, and inspect the calculated log-L value.

Now attempt to run raxml-ng using this command:
```bash
raxml-ng --evaluate --opt-model off --opt-branches off --tree tree.txt --msa site.txt --model K80{1/2} --redo
```

to obtain the same result with RAxML-NG.

**Note 1:** The specified options **disable** branch length optimization and substitution model parameters optimization. That way we should get the same log-Likelihood as in the python script.

**Note 2:** raxml-ng uses the parameterization of &alpha; and &beta; for the K80 model. The order of nucleotides in raxml is defined as A,C,G,T. The switch `--model K80{1/2}` tells raxml-ng to use the K80 with parameters 1 and 2, corresponding to the rates for A-C and A-G. Therefore, &alpha; = 2 (rate for transitions) and &beta; = 1 (rate for transversions).

For more information on specifying model parameters in raxml-ng see the [wiki page on evolutionary models](https://github.com/amkozlov/raxml-ng/wiki/Input-data#evolutionary-model)

The alignment (in this case site) we are using is in `site.txt`:

```
4 1
1 A
2 G
3 Y
4 G
```
The tree.txt file contains the newick tree with branch lengths:
`((1:0.1,2:0.1):0.2,(3:0.1,4:0.1):0.2);`

Now, try to turn on branch length optimization in RAxML-NG:
```bash
raxml-ng --evaluate --opt-model off --opt-branches off --tree tree.txt --msa site.txt --model K80{1/2} --redo
```

and re-run the analysis to obtain another tree with optimized branch lengths and better log-L. Try to change the python script to accommodate the new branch lengths. 