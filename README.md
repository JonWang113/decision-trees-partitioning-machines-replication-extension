# decision-trees-partitioning-machines-replication-extension

## Overview:
This project replicates the methodology proposed by Jean-Samuel Leboeuf, Frédéric LeBlanc, and Mario Marchand in their original study (https://arxiv.org/abs/2010.07374), while extending the analysis to additional datasets.

## Leboeuf et al. (2020) Background 
A fully grown decision tree likely overfits the data, which calls for pruning to remove subtree to improve the model's generalizability in exchange for a small decrease of training accuracy.

But there are many approaches to cutting the tree. The standard classification and regression tree (**CART**) algorithm uses cost-complexity pruning that selects the optimal model by balancing the tree's accuracy and complexity (number of leaves). It minimizes training error + $\alpha$ * leaves, where $\alpha$ is chosen by k-fold cross-validation (CV), typically k=5 or k=10, inside the training set: the tree is regrown and reprune on every fold. 

**However, CV is expensive and time-consuming, especially if the dataset has a high count of observations.**

Therefore, Leboeuf et al. (2020) investigates an alternative method rooted in mathematical theories that measures model complexity to guide pruning without.

### Method
They approached decision trees from perspective of **partitioning data**. Instead of counting how many different classifications a decision tree can reproduce, they examined:
- How many distinct partitions of the dataset can a particular *tree structure* create?
- How the number of partitions change as observations increase?
- How does the number of available features affect the possible partitions?

They connected this partition function to two established concept in statistical learning theory:
- *Growth function* measures the maximum number of distinct ways a hypothesis class can classify a finite dataset
- *VC dimension measures* the expressive capacity of a hypothesis class, specifically the largest number of observations it can be classified in every possible binary configuration

 Leboeuf et al. (2020) derived an upper bound on the VC dimension of binary decision tree given by:
 
 $$VCdim(T)\in O(N\log(N\ell))$$

From there, they used their complexity results with an existing statistical learning bound to estimate an upper limit on the true classification error. This bound is then used to develop a pruning algorithm that iteratively evaluates potential pruning operations.

At each iteration, the algorithm selects operation that minimizes the generalization bound and retains the resulting tree if the bound does not increase. This process continues until no further pruning operation improves the bound.

### Result

Leboeuf et al. (2020) would compare four models over their test accuracy, tree size, and computational time of 19 classification datasets (75% training; 25% testing) with 25 random train/test splits per dataset.

They found that heir proposed algorithm generally performed well compared with the other approaches. 

Original | often perfect training accuracy but show signs of overfitting
CART | reduce tree complexity but sometimes prune too aggressively, negatively affecting test accuracy
Modified CART | improved mean test accuracy by 1.20% over CART
Generalization-bounded (ours) | improved mean test accuracy by 2.02% over CART

The proposed algorithm was on average 19.5x faster than CART pruning due to not requiring cv. 

CART produced trees with approximately 3x fewer leaves than proposed algorithm, suggestive that CART was pruning more aggressively than necessary.

### Limitation
- Uninformative generalization bounds: The calculated bounds were greater than 1 most of the time, making them uninformative as direct estimates of classification error.
- Computational limitations: Calculating the growth function could become expensive for certain tree structures and datasets.
- Feature limitations: Their theoretical framework focused on real-valued features rather than categorical features.


## Research Objectives
The primary objective is to replicate the experimental findings of Leboeuf et al. (2020) and extend their analysis to additional datasets.

Specifically, this project aims to:

1. **Replicate the original experiments:** Implement and evaluate the four decision-tree approaches examined in the original study: the unpruned decision tree, CART, M-CART, and the authors' proposed generalization-bound-based pruning algorithm.

2. **Evaluate model performance:** Compare the approaches using the same three evaluation metrics as the original research: test accuracy, number of leaves, and computational time. This allows for an assessment of predictive performance, tree complexity, and computational efficiency.

3. **Extend the original research:** Apply the experimental methodology to additional datasets to investigate whether the performance characteristics and findings reported in the original study remain consistent across different classification problems.

Through this replication and extension, the project seeks to assess the reproducibility of the original findings and explore the broader applicability of theoretically motivated decision-tree pruning.

## Methodology:
We reproduced the released implementation of Leboeuf et al. [1,2] on all 19 datasets in the research.


## Extension:
added four addition datasets as a separate case study:
- Blood Transfusion
- Banknote
- Electrical Grid
- HTRU2

## Results:


## References
[1] Jean-SamuelLeboeuf,FrédéricLeBlanc,andMarioMarchand.Decisiontreesaspartitioningmachinesto
characterizetheirgeneralizationproperties. InAdvancesinNeural InformationProcessingSystems,
volume33,2020.URLhttps://proceedings.neurips.cc/paper_files/paper/2020/hash/
d2a10b0bd670e442b1d3caa3fbf9e695-Abstract.html.

[2] Jean-SamuelLeboeuf,FrédéricLeBlanc,andMarioMarchand.Releasedcodefordecisiontreesaspartitioning
machines.GitHubrepository,n.d.URL
https://github.com/jsleb333/paper-decision-trees-as-partitioning-machines.Commit
0f354dac486a9845a9504419e31c84c7eb39507f.

[3] I-ChengYeh.Bloodtransfusionservicecenter,2008.URL
https://archive.ics.uci.edu/dataset/176/blood+transfusion+service+center.CCBY4.0.
