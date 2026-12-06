# decision-trees-partitioning-machines-replication-extension

## Overview:
This project replicates the methodology proposed by Jean-Samuel Leboeuf, Frédéric LeBlanc, and Mario Marchand in their original study (https://arxiv.org/abs/2010.07374), while extending the analysis to additional datasets.

### Research motivation
A fully grown decision tree typically overfits, which calls for pruning to remove subtree to improve the model's generalizability in exchange for a small decrease of training accuracy.

But there are many approaches to cutting the tree. The standard classification and regression tree (**CART**) algorithm uses cost-complexity pruning that selects the optimal number of leaf nodes that minimizes training error + $\alpha$ * leaves. 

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
