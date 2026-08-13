# Discovering Search-Performance Archetypes for Content Optimization

A clustering-based decision framework for identifying search-performance archetypes and prioritizing content optimization using the **FlyRank ML Internship dataset**.

## Research Question

**Can content pages be grouped into stable, interpretable search-performance archetypes that support differentiated content optimization decisions?**

## Overview

Content teams often manage large collections of pages with limited information about which pages should be improved, reviewed, or protected.

This project investigates whether content pages can be grouped according to their observed search-performance characteristics and whether those groups can be translated into practical content-prioritization recommendations.

The project uses **K-Means clustering** to identify search-performance archetypes and a transparent, rule-based recommendation layer to produce a ranked optimization queue.

This is a **decision-support framework**, not a causal model or a prediction of Google's ranking algorithm.

## Key Results

The analysis uses **30,000 anonymized content records** from the FlyRank ML Internship dataset.

Three feature representations were compared:

| Representation | Features | k | Silhouette Score |
|---|---:|---:|---:|
| Visibility-only | 2 | 3 | **0.4791** |
| Reduced | 7 | 3 | 0.2615 |
| Full | 12 | 3 | 0.1993 |

The final model uses **K-Means with k = 3** and the visibility-based representation.

The final clustering solution was highly stable across tested random seeds, with **Adjusted Rand Index values ranging from 0.9979 to 1.0000**.

The results indicate that the simpler visibility-based representation produced stronger cluster separation than the richer feature representations tested.

## Search-Performance Archetypes

The final clustering produced three operational archetypes:

### 1. Low-Visibility / Weak-Ranking

Pages with limited observed visibility and weaker search positions.

These pages may warrant improvement or further investigation, but the clustering itself does not establish why their performance is low.

### 2. Stable / Protect-Monitor

The largest group, representing pages in a middle-performance region where aggressive intervention is not automatically justified.

The recommended treatment is **PROTECT / MONITOR**.

### 3. Higher-Visibility / Stronger-Performance

Pages with substantially greater observed visibility and stronger traffic-related signals.

The recommended treatment is primarily **PROTECT / MONITOR**.

## Recommendation Framework

Clustering alone does not determine what action should be taken. A separate recommendation layer was developed to convert observed search-performance signals into a ranked optimization queue.

The framework considers signals including:

- Impressions
- Average search position
- Trend
- CTR
- Content age
- Update recency
- Archetype membership

Each recommendation contains:

- Optimization score
- Recommended action
- Priority tier
- Human-readable reason codes

Example reason codes include:

- Weak ranking
- Low exposure
- Declining trend
- Positive trend
- Older content
- Below-median CTR

The highest optimization score in the final recommendation queue was **75.71**.

## Recommendation Output

The final recommendation system produced four action categories:

| Action | Pages |
|---|---:|
| REVIEW | 9,712 |
| LOW-EXPOSURE REVIEW | 7,485 |
| IMPROVE | 7,138 |
| PROTECT / MONITOR | 5,665 |

The resulting queue provides a differentiated framework for deciding which pages should receive analyst attention first.

## Research Paper

The complete research paper presents the research question, data, methodology, clustering experiments, validation, archetype interpretation, recommendation framework, limitations, and reproducibility information.

**[Read the deployed research paper](./paper/index.html)**

## Capstone Notebook

The capstone notebook contains the analysis used to produce the reported results.

It includes:

- Data-quality checks
- Feature preparation
- Missing-value handling
- Feature transformation and scaling
- Feature representation comparison
- K-Means clustering
- Silhouette evaluation
- Cluster stability testing
- Archetype profiling
- Recommendation scoring
- Ranked recommendation generation

**[Open the capstone notebook](./notebook/FlyRank_Content_Archetype_Clustering_Capstone.ipynb)**

## Repository Structure

```text
.
├── README.md
├── paper/
│   └── index.html
├── notebook/
│   └── FlyRank_Content_Archetype_Clustering_Capstone.ipynb
├── outputs/
│   ├── top_20_recommendations.csv
│   └── figures/
└── submission/
    └── paper_url.txt
```

## Data

This project uses the **anonymized FlyRank ML Internship dataset**.

The public project does not expose:

- Client names
- Domains
- Private queries
- URLs
- Credentials
- Raw private exports

Content identifiers appearing in analysis outputs are anonymized identifiers from the dataset.

The dataset is not redistributed through this repository and remains subject to the applicable FlyRank data-use restrictions.

## Methodology

K-Means clustering was selected because it provides interpretable cluster assignments, scalable computation for the 30,000-record dataset, straightforward cluster profiling, and repeatable results under fixed preprocessing and random seeds.

Candidate values of **k = 2 through 8** were evaluated using silhouette score, inertia, cluster-size balance, and interpretability.

Three feature representations were compared:

1. **Visibility-only representation** — impressions and average position
2. **Reduced representation** — seven selected features
3. **Full representation** — twelve candidate features

The final model was selected based on cluster separation, interpretability, stability, and usefulness for the content decision problem.

## Validation

Cluster stability was evaluated by rerunning the final K-Means configuration using multiple random seeds.

The resulting Adjusted Rand Index values ranged from:

**0.9979 to 1.0000**

This indicates that the three-cluster structure was highly stable across the tested initializations.

The stability result supports reproducibility under the tested configuration but does not establish that the same archetypes would necessarily appear in other datasets or time periods.

## Honest Framing

This analysis uses observational search and content-performance data.

The findings therefore describe **observed associations and operational patterns** rather than causal relationships.

This project does not claim:

- That refreshing content causes ranking improvements
- That a recommendation will increase traffic, clicks, or engagement
- That the clusters reveal Google's ranking algorithm
- That the optimization score predicts future performance
- That the findings generalize to all websites, industries, search markets, or time periods

The recommendation framework is intended to help analysts decide **where to look first**, rather than automatically determine what will happen after an intervention.

## Reproducibility

The analysis was implemented in Python using:

- pandas
- NumPy
- scikit-learn
- matplotlib

The accompanying notebook documents the data preparation, feature construction, preprocessing, clustering, validation, archetype interpretation, and recommendation-generation steps.

Reproduction requires authorized access to the FlyRank dataset.

## Data Credit

Built on the **FlyRank ML Internship dataset**.

**FlyRank:** https://flyrank.ai/

This project was developed as part of the FlyRank ML Internship and uses the anonymized internship dataset for educational and research purposes, subject to applicable access and data-use restrictions.

## Author

**Shyam Sundar**

BTech Data Science

## License

The analysis code and original research materials in this repository are provided for educational and research purposes.

FlyRank dataset access, use, and redistribution remain subject to the applicable dataset terms and restrictions.
