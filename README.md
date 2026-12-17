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

From there, they used their complexity results with an existing statistical learning bound to estimate an upper limit on the true classification error:

The true risk/classification error **$R_D(h) \leq \hat R_S(h) + \epsilon(m,k,d,\delta)$**.

$\hat R_S(h)$ is the empirical risk calculated from the training sample

$\epsilon$ is the regularization term that penalizes uncertainty & model complexity:

$$\epsilon(m,k,d,\delta) \overset{\mathrm{def}}{=} \frac{1}{m}\left(2k + 4\ln\left(\frac{4T_H(2m)}{\delta q_k p_d}\right)\right)$$
- m: Number of training samples
- k: Number of classification errors made by the decision tree on the training sample
- d: Index identifying the hypothesis class $H_d$ approximated with number of leaves 
- $\delta$: Confidence parameter; controls the probability that the generalization bound fails
- $\epsilon$: Upper bound on the true risk (expected prediction error) of the tree
- $T_H(2m)$: Growth function of the hypothesis class H, evaluated at 2m samples; it measures the aximum number of distinct predictions that the class can produce
- $q_k$: Probability assigned to the error-count index \(k\), according to a chosen probability distribution \(q\).
- $p_d$: Probability assigned to the hypothesis-class index \(d\), according to a chosen probability distribution \(p\).

This bound is then used to develop a pruning algorithm that iteratively evaluates potential pruning operations. 

At each iteration, the algorithm selects operation that minimizes the generalization bound and retains the resulting tree if the bound does not increase. This process continues until no further pruning operation improves the bound.

There are a few assumptions that has to be met, however, about the dataset for the theoretical bound to be effective:

All features must be numerical, as the generalization analysis relies on counting # of ways a tree can partition observations by comparing their numerical value. Categorical variables, on the other hand, need a different treatment because there are multiple ways to split them. The algorithm is also limited to classification problem, and the decision tree uses a binary, single-feature splits. These inform our subsequent experiments on applying the algorithm to the datasets not from the original study, namely the datasets must be all numerical variables and a binary class outcome.

There is one more essential assumption about the datasets that we did not meet in our experiments: the data must be **independent and identically distributed (IID)** for the theoretical bound to be effective. The generalization bound provides a guarantee about the performance on unseen data, but the guarantee depends on how the data was generated. 

The IID assumption connects a model's training error to its expected error on unseen data. The true risk $R_D(h)$ is conditioned on the distribution *D*. *Independence* gives an upper bound on how likely a random variable is to deviate from a central value, in this case the empirical risk from the true risk. Whereas *identical distribution* ensures training and future observations estimate the same underlying risk. 

Our datasets were not IID, and the algorithm's results will be addressed in their respective section. However, it should be noted that the algorithm can still operate without dataset being IID at the cost of losing the theoretical guarantee. And lack of IID does not necessarily mean the model will predict poorly. 

In fact, the paper found the bound to often be too loose and uninformative. Their error bound often exceeded 1, when the error (probabilistic) would never exceed 1 in the first place. Still, the algorithm will select the tree with a lower bound. 

### Result

Leboeuf et al. (2020) would compare four models over their test accuracy, tree size, and computational time of 19 classification datasets (75% training; 25% testing) with 25 random train/test splits per dataset.

They found that heir proposed algorithm generally performed well compared with the other approaches. 

*Original* | often perfect training accuracy but show signs of overfitting

*CART* | reduce tree complexity but sometimes prune too aggressively, negatively affecting test accuracy

*Modified CART* | improved mean test accuracy by 1.20% over CART

*Ours (proposed method)* | improved mean test accuracy by 2.02% over CART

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
We used the released source code by the original authors to replicate the experiments in Leboeuf et al. [1,2] on all 19 datasets to test the research's reproducibility. 

### Datasets
The original study evaluated the proposed pruning algorithm across 19 classification datasets obtained from the UCI Machine Learning Repository. 

For the replication, we retained the original datasets to allow for direct comparison with the results reported by Leboeuf et al. (2020).

Additional datasets are introduced separately as part of the extension to the original research.

### Experimental Setup
Following the experimental design of the original study, each dataset was divided into training and testing subsets, with 75% of observations allocated to training and the remaining 25% reserved for testing.

To account for variability associated with the data partitioning process, the experiments were repeated across 25 random train/test splits for each dataset. The resulting performance metrics were aggregated across these repetitions to evaluate the consistency of each decision-tree approach.

The initial decision trees were grown using the Gini impurity criterion, with a maximum tree size of 40 leaves. The pruning procedures were then applied to the resulting trees according to the respective algorithms.

For CART and M-CART, the pruning parameter was selected using 10-fold cross-validation on the training data. The proposed algorithm instead utilized the generalization bound developed by Leboeuf et al. to guide the pruning process, eliminating the need for cross-validation to select a pruning parameter.

### Models Evaluated
Four decision-tree approaches were evaluated throughout the experiments:

1. Original (Unpruned Decision Tree)

The initial decision tree without any pruning applied. This serves as a baseline for evaluating the effects of the different pruning techniques.

2. CART (Classification and Regression Trees)

The traditional cost-complexity pruning approach, which balances classification error against tree complexity using a complexity parameter selected through cross-validation.

3. M-CART (Modified CART)

A modification of traditional CART that incorporates a VC-dimension-inspired measure of decision-tree complexity into the cost-complexity pruning procedure.

4. Proposed (Generalization-Bound-Based Pruning)

The pruning algorithm introduced by Leboeuf et al. (2020). Rather than relying on cross-validation, this approach uses a theoretically derived generalization bound to evaluate potential pruning operations and select the resulting tree with the lowest bound.

### Evaluation Metrics
To assess the performance of the four decision-tree approaches, we used the same three evaluation metrics as the original study.

Test Accuracy: Measures the proportion of correctly classified observations in the testing dataset. This metric evaluates the predictive performance of each model on previously unseen data.

$$Accuracy = \frac{\text{Correct Predictions}}{\text{Total Predictions}}$$

Number of Leaves: Measures the number of terminal nodes in the resulting decision tree as an indication of tree complexity, with fewer leaves generally representing a simpler model.

Computational Time: Measures the time required to execute the respective decision-tree training and pruning procedures. This metric allows for a comparison of the computational efficiency of the four approaches.

For each dataset, the evaluation metrics were collected across the 25 experimental repetitions and summarized to compare the performance, complexity, and computational efficiency of the different approaches.

### Algorithm Procedure
1. Install the packages in requirements.txt. On NumPy 2 or later, add np.infty = 
np.inf first.

2. 19 datasets: run python experiments/main.py, then experiments/scripts/
process_all_results.py for the paper's Table 1.

### Replication and Implementation Considerations

Although the original authors' publicly released implementation was used as the foundation for the replication, certain experimental parameters differed from those reported in the original paper.

In particular, the parameter (r) used in the proposed pruning implementation was set to (2^{-13.1}), compared with (2^{-13.7}) in the original study.

This difference is documented to maintain transparency regarding the experimental setup and to account for potential discrepancies when comparing the replicated results with the original findings.

The additional datasets and corresponding experiments are discussed separately as extensions to the original research.


## Extension:
We want to test if the performance of proposed method from Leboeuf et al. (2020) holds with datasets not from the original study. 

We applied the same source code, procedure, and outcome metric as in the replication study to four additional datasets as a separate case study:

**UCI Blood Transfusion Service Center Dataset [3]**
- **Observations:** 748
- **Features (4):** Months since last donation, number of donations, total blood volume donated, and months since first donation.
- **Target:** Whether an individual donated blood in March 2007.
  - Class 1: 178 observations (23.80%)
  - Class 0: 570 observations (76.20%)
- **Missing Values:** None.
- **Data Handling:** Original duplicate observations and feature relationships were retained.

**Electrical Grid Stability Dataset [4]**
- **Observations:** 10,000 observations representing independently generated simulation configurations from uniform distributions (approximately IID)
- **Features (12):** Four reaction-time features $((\tau_1)–(\tau_4))$, four power-related features $((p_1)–(p_4))$, and four price-elasticity features $((g_1)–(g_4))$.
- **Target:** Grid stability (stable or unstable).
  - Class 1: Stable
  - Class 0: Unstable
- **Missing Values:** None, if confirmed in your dataset.
- **Data Handling:** The continuous `stab` column was removed, and the categorical `stabf` column was renamed to `class`. The target labels were encoded as unstable = 0 and stable = 1.

**UCI Banknote Authentication Dataset [5]**
- **Observations:** 1,372
- **Features (4):** Variance, skewness, and curtosis of wavelet-transformed images, and entropy of the original image.
- **Target:** Banknote authenticity (genuine or forged).
  - Class 0: 762 observations (55.54%)
  - Class 1: 610 observations (44.46%)
- **Missing Values:** None.
- **Data Handling:** The original four numerical features and binary target were retained.
 
  
- HTRU2 [6]


## Results:
Blood Transfusion: CART and Ours shrink to one leaf and predict "no donation" for 
everyone: 75.14% accuracy, 0% positive recall, 50% balanced accuracy. Ours prunes 
9.6× faster than CART, so accuracy, tree size and time all reward a model that finds no 
positives.

Banknote: All four models are within 0.22 points. Ours has the fewest leaves and 
prunes 38.5× faster than CART. Two paper findings hold (similar accuracy, faster), one 
ties (M-CART vs CART), and two do not (CART trees are not smaller; mean bound is 
0.89, not above 1). Pruning buys a smaller tree, not accuracy. 

Electrical Grid Stability: all four method achieved relatively similar test accuracy, ranging from approximately 66% to 68%. The original unpruned tree achieved 67.86% accuracy, while the proposed method achieved the highest accuracy at 68.09%. The proposed method also produced a substantially smaller tree, averaging 3.20 leaves, compared with 40 leaves for the original tree. CART and M-CART achieved slightly lower accuracy and produced similarly small trees, but required considerably more computational time.

## Conclusion: 
**Does efficiency transfer?**
Yes — faster mean pruning in all 4 extensions

**Does accuracy improve everywhere?**
Yes — Grid is higher; the others are close or equal

**Is the Blood failure unique to Ours?**
No — CART also predicts only the majority class

**Does imbalance explain the failure?**
Not established — tasks differ in several ways

### Limitation
Four binary tasks; overlapping splits; no significance tests; distinct timing environments. Banknote / Grid lack per-sample predictions, so class metrics cover Blood and HTRU2 only.

### Future direction
Vary one data property at a time; try class-sensitive objectives, without test-set tuning.

## References
[1] Jean-SamuelLeboeuf,FrédéricLeBlanc,andMarioMarchand.Decisiontreesaspartitioningmachinesto
characterizetheirgeneralizationproperties. InAdvancesinNeural InformationProcessingSystems,
volume33,2020.URLhttps://proceedings.neurips.cc/paper_files/paper/2020/hash/
d2a10b0bd670e442b1d3caa3fbf9e695-Abstract.html.

[2] Jean-SamuelLeboeuf,FrédéricLeBlanc,andMarioMarchand.Releasedcodefordecisiontreesaspartitioning
machines.GitHubrepository,n.d.URL
https://github.com/jsleb333/paper-decision-trees-as-partitioning-machines.Commit
0f354dac486a9845a9504419e31c84c7eb39507f.

**Datasets**:
[3] I-ChengYeh.Bloodtransfusionservicecenter,2008.URL
https://archive.ics.uci.edu/dataset/176/blood+transfusion+service+center.CCBY4.0.

[4] Arzamasov, V. (2018). Electrical Grid Stability Simulated Data  [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5PG66.

[5] Lohweg, V. (2012). Banknote Authentication [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C55P57.

[6]
