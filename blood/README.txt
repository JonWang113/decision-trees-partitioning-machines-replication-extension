******************************************************************************************

# Blood Transfusion Service Center

Dataset creator: I-Cheng Yeh
Repository: UCI Machine Learning Repository (Dataset ID: 176)
Dataset DOI: https://doi.org/10.24432/C5GS39

This introduction was prepared for the DATASCI 347 project.
It summarizes the source documentation and checks of our downloaded data;
it is not the dataset creator's original README.

******************************************************************************************

1. Overview

    This dataset describes donation histories from a blood collection center in
    Hsin-Chu, Taiwan. The classification task is to predict whether a donor gave
    blood in March 2007, using four numerical measures of previous donations.

    Each row represents a donor record. The response is a binary label:
    1 indicates a donation in the target month; 0 indicates no donation then.
    A negative label does not mean the person has never donated blood.

2. Variables

    The four predictors follow the RFM-style description in the source:

    1. Recency: months since the most recent donation.
    2. Frequency: total number of donations.
    3. Monetary: cumulative blood volume donated, measured in c.c. (mL).
    4. Time: months since the first donation.

    "Monetary" is the source variable name; it measures blood volume, not money.
    The fifth column is the target label.

3. Summary and Data Checks

    The following counts were checked against our downloaded CSV:

    748 total records.
    4 numerical predictors.
    178 positive records (23.80%).
    570 negative records (76.20%).
    No missing values.

    There are 215 duplicate rows beyond their first occurrences, counting all
    predictors and the label together. These are repeated records; this count
    alone does not establish that the same individual was recorded repeatedly.

    Blood volume equals 250 times donation frequency in every row. Thus these
    two predictors contain perfectly redundant numerical information in this file.

4. File Format

    The downloaded source file is transfusion.data, a comma-separated file
    with a header. Each record has four predictors followed by its class label.

    Our processed blood_transfusion.csv preserves the source row order and uses:

    recency_months, frequency, monetary_cc, time_months, class

    The original labels are retained. No records or duplicate rows were removed.

5. Use in Our Pruning Project

    This dataset extends the original 19-dataset pruning replication. We compare
    Original, CART, M-CART, and the paper authors' proposed method, called Ours.

    We use 25 shared, shuffled, unstratified 75/25 train-test splits, with seeds
    1, 11, ..., 241. Each split contains 561 training and 187 test records.
    This is our project protocol, not the historical dataset study's split.

    Blood illustrates why accuracy should be assessed alongside class-level
    metrics. CART and Ours both retain one leaf and predict class 0 in every
    draw. Their mean accuracy is 75.14%, while positive recall is 0% and balanced
    accuracy is 50%. The majority-class baseline reproduces each draw's accuracy.

    These are our experimental findings, not properties claimed by the dataset
    creator. They do not establish that class imbalance alone caused the outcome
    or that the failure is unique to Ours. Overlapping splits and duplicate rows
    should also be considered when interpreting evaluation results.

6. Citation and License

    Dataset citation:
    Yeh, I. (2008). Blood Transfusion Service Center [Dataset].
    UCI Machine Learning Repository. https://doi.org/10.24432/C5GS39

    Related paper:
    Yeh, I.-C., Yang, K.-J., and Ting, T.-M. (2009).
    Knowledge discovery on RFM model using Bernoulli sequence.
    Expert Systems with Applications.
    https://doi.org/10.1016/j.eswa.2008.07.018

    UCI lists the dataset under the Creative Commons Attribution 4.0
    International license (CC BY 4.0). Retain attribution when sharing it.

7. Sources

    [1] UCI dataset page:
        https://archive.ics.uci.edu/dataset/176/blood+transfusion+service+center

    [2] Source documentation: transfusion.names, distributed with the dataset.

    [3] Project data: blood_transfusion.csv and its provenance record.
        Project results: blood_transfusion_results.csv,
        blood_transfusion_summary.csv, and blood_majority_diagnostic.csv.

******************************************************************************************
