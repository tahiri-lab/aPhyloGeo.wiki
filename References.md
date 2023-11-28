## Multiple Sequence Alignment (MSA) Methods

### 1: PairwiseAligner

- **Description:** Aligns two sequences at a time, measuring the similarity between them.
- **References:**
  - [Dynamic Programming](https://en.wikipedia.org/wiki/Needleman%E2%80%93Wunsch_algorithm)
  - [Heuristic Methods (e.g., FASTA and BLAST)](https://www.ncbi.nlm.nih.gov/pubmed/18842198)

### 2: MUSCLE (Multiple Sequence Comparison by Log-Expectation)

- **Description:** Progressive and iterative alignment method.
- **References:**
  - [Edgar, R. C. (2004). MUSCLE: multiple sequence alignment with high accuracy and high throughput. Nucleic acids research, 32(5), 1792-1797.](https://academic.oup.com/nar/article/32/5/1792/3112323)

### 3: CLUSTALW

- **Description:** Progressive alignment method that builds a guide tree to align sequences progressively.
- **References:**
  - [Larkin, M. A., Blackshields, G., Brown, N. P., Chenna, R., McGettigan, P. A., McWilliam, H., ... & Higgins, D. G. (2007). Clustal W and Clustal X version 2.0. Bioinformatics, 23(21), 2947-2948.](https://academic.oup.com/bioinformatics/article/23/21/2947/358480)

### 4: MAFFT (Multiple Alignment using Fast Fourier Transform)

- **Description:** Progressive and iterative alignment method.
- **References:**
  - [Katoh, K., & Standley, D. M. (2013). MAFFT multiple sequence alignment software version 7: improvements in performance and usability. Molecular biology and evolution, 30(4), 772-780.](https://academic.oup.com/mbe/article/30/4/772/1073398)

## Calculation of Distance Between Phylogenetic Trees

### 1: Least-Square Distance

- **References:**
  - [Cavalli-Sforza, L. L., & Edwards, A. W. (1967). Phylogenetic analysis. Models and estimation procedures. American journal of human genetics, 19(3 Pt 1), 233.](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC1706274/)
  - [Felsenstein, J. (1997). An alternating least squares approach to inferring phylogenies from pairwise distances. Systematic biology, 46(1), 101-111.](https://pubmed.ncbi.nlm.nih.gov/11975348/)
  - [Makarenkov, V., & Lapointe, F. J. (2004). A weighted least-squares approach for inferring phylogenies from incomplete distance matrices. Bioinformatics, 20(13), 2113-2121.](https://pubmed.ncbi.nlm.nih.gov/15059836/)

### 2: Robinson-Foulds Distance

- **References:**
  - [Robinson, D.F. and Foulds, L.R., 1981. Comparison of phylogenetic trees. Mathematical biosciences, 53(1-2), pp.131-147.](https://www.sciencedirect.com/science/article/abs/pii/0025556481900432?via%3Dihub)

### 3: Euclidean Distance (DendroPY)

- **References:**
  - [DendroPY Documentation](https://dendropy.org/)

## Additional Options

### Fit Method: '1' (Wider Fit by elongating with Gap)

- **Options:**
  - 1: Wider Fit by elongating with Gap (starAlignment)

### Tree Inference Method: '1' (BioPython Consensus Tree)

- **Options:**
  - 1: BioPython consensus tree

### Method Similarity: '1' (Hamming Distance)

- **Options:**
  - 1: Hamming distance
