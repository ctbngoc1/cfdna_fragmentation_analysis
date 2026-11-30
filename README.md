# cfDNA Fragmentomics Feature Extraction and Exploratory Analysis

## Overview

This project extracts cell-free DNA (cfDNA) fragmentation features from sequencing data and explores fragmentation patterns across 2 sample groups. Three types of fragmentomic features are extracted: fragment-length distribution, end-motif frequency, and nucleosome-distance distribution. The feature extraction and exploratory analysis were performed in Google Colab.

## Data

The project uses the example dataset from cfDNAanalyzer, consisting of 8 BAM files divided into 2 groups, with 4 samples per group. The dataset includes a reference genome and is publicly available at: <https://zenodo.org/records/15287611>

The genome build was identified as hg19 through coordinate compatibility checks. Based on this, an additional nucleosome reference map, also based on hg19, was downloaded separately for nucleosome-related feature extraction. The nucleosome map is available at: <https://zenodo.org/records/7402091>

The compatibility between the BAM files, reference genome, and nucleosome map was verified before feature extraction. Downloaded files were also validated using MD5 checksums.

## Methods 

Paired-end sequencing reads were filtered to retain properly paired, mapped fragments with a mapping quality (MAPQ) of at least 30, excluding secondary, supplementary, duplicate, and QC-failed alignments. Only read 1 was used to represent each fragment.

Three categories of fragmentation features were extracted:

- **Fragment-Length Distribution (FLEN):** Proportion of fragments at each length from 50 to 350 bp. The fragment length was calculated as end - start for each valid fragment.

- **End-Motif Frequency (EM):** Frequency of each of the 256 possible 4-mer end motifs across both fragment ends. The first 4 nucleotides at the left end and the reverse complement of the last 4 nucleotides at the right end of each fragment were extracted using the reference genome.

- **Nucleosome-Distance Distribution (NUCLEOSOME):** Proportion of fragment ends at each signed distance (−300 to +300 bp) from their nearest nucleosome centers. The 2 fragment-end positions (start and end-1) were each compared with their nearest nucleosome centers using the reference nucleosome map. Signed distances were calculated as the fragment end position minus the nearest nucleosome center.

Feature counts were converted into proportions and organized into 3 feature matrices (FLEN, EM, and NUCLEOSOME). The 3 matrices were then merged into a single dataset. Data validation checks were performed on the combined feature matrix before further analysis.

Exploratory analysis included fragment-length and nucleosome-distance distribution comparisons, end-motif frequency comparisons, and calculation of 5 summary features (*short-fragment proportion, most frequent fragment length, CCCA end-motif frequency, motif diversity score* and *nucleosome edge/core ratio*). The Mann-Whitney U test was used for group comparisons, while PCA was performed separately on each feature category to examine variation among samples.

## Results

The pipeline successfully processed all 8 samples, generating 3 feature matrices: FLEN (301 features), EM (256 features), and NUCLEOSOME (601 features). These matrices were subsequently merged into a single dataset containing 1158 features per sample.

All feature proportions summed to 1 for each sample, and the 3 feature matrices contained the same samples. Data validation found no missing values, infinite values, non-numeric values, negative values, duplicate feature names, or constant features.

![](images/flen_by_group.png "FLEN by group")

***Figure 1:** Mean fragment-length distribution by group*

The fragment-length distributions showed similar overall patterns between the 2 groups. Group 2 generally had a higher mean proportion of shorter fragments (\<130 bp), but a slightly lower peak around the most frequent fragment lengths (166-167 bp).

![](images/nucleosome_by_group.png "NUCLEOSOME by group")

***Figure 2:** Mean nucleosome-distance distribution by group*

Similarly, the nucleosome-distance distributions showed comparable overall patterns, with the highest peaks at −78 and +79 bp in Group 1 and −78 and +78 bp in Group 2. Group 2 had slightly lower peaks at these positions but a slightly higher proportion of fragment ends near the nucleosome centers (around 0 bp). Overall, the differences between the groups were relatively small.

![](images/top_end_motifs_by_group.png "EM by group")

***Figure 3:** Top 20 End motifs differing between groups*

Among the 20 end motifs with the largest differences in mean frequency between the 2 groups, Group 1 had higher frequencies for most motifs. AAAA was the most frequent motif in both groups.

Group 2 generally showed a higher proportion of short fragments (\<150 bp), and all four Group 2 samples had a most frequent fragment length of 167 bp. Group 2 also tended to have higher CCCA frequencies and motif diversity scores, while the nucleosome edge/core ratio tended to be lower. However, all 5 summary features showed some overlap between the groups, with no consistent separation.

Group comparisons of the 5 summary features found no statistically significant differences at the 0.05 significance level (all p-values \> 0.05). However, the small sample size (4 samples per group) limits the statistical power and generalizability of the findings.

![](images/pca_by_group.png "First 2 PCs of each feature category by group")

***Figure 4:** PCA of FLEN, EM, and NUCLEOSOME by group*

To look at how samples relate to each other, PCA was applied to each feature category separately. PCA summarizes many features into a few new variables called the *principal components* (PCs). The PCs are ordered by how much of the total variance between samples they capture, so the first two PCs explain the most total variance. According to the PCA plots, the first 2 PCs explained about 84.6% of the variance for FLEN, 70.5% for EM, and 77.4% for NUCLEOSOME.

The PCA plots showed different patterns across the 3 feature categories. FLEN and NUCLEOSOME displayed substantial overlap between the groups, while EM showed a more noticeable tendency for Group 1 samples to have positive PC1 scores and Group 2 samples to have negative PC1 scores. None of the feature groups showed complete separation, and the results should be interpreted cautiously given the small sample size.
