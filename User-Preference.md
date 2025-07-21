# Editing User Preferences in aPhyloGeo

The `aPhyloGeo` software allows users to customize their preferences through a YAML configuration file. This file includes a set of parameters for easy handling. Below is an example configuration file with explanations for each parameter:

## Configuration File Example

```yaml
file_name: './datasets/example/geo.csv'
specimen: 'id'
bootstrap_threshold: 100
dist_threshold: 60
window_size: 200
step_size: 100
reference_gene_dir: './datasets/example'
reference_gene_file: 'sequences.fasta'
makeDebugFiles: True
alignment_method: '1' # Options: 1: pairwiseAligner, 2: MUSCLE, 3: CLUSTALW, 4: MAFFT
distance_method: '1' # Options: 1: Least-Square distance, 2: Robinson-Foulds distance, 3: Euclidean distance (DendroPY)
fit_method: '1' # Options: 1: Wider Fit by elongating with Gap (starAlignment), 2: Narrow-fit prevent elongation with gap when possible
tree_type: '1' # Options: 1: BioPython consensus tree, 2: FastTree application
rate_similarity: 90
method_similarity: '1' # Options: 1: Hamming distance, 2: Levenshtein distance, 3: Damerau-Levenshtein distance, 4: Jaro similarity, 5: Jaro-Winkler similarity, 6: Smith–Waterman similarity, 7: Jaccard similarity, 8: Sørensen-Dice similarity
preprocessing_genetic: 1                # Enable genetic preprocessing (1 = yes, 0 = no)
preprocessing_climatic: 1               # Enable climatic preprocessing (1 = yes, 0 = no)
preprocessing_threshold_genetic: 0.2    # Proportion of gaps allowed per column in genetic alignments
preprocessing_threshold_climatic: 0.7   # Variance threshold for filtering climatic features
permutations_mantel_test: 999 # Number of permutations for significance testing 
permutations_protest: 999 #permutations for PROTEST analysis
mantel_test_method: "pearson" # Correlation method ('pearson', 'spearman', 'kendalltau')
statistical_test: '0' # Please select one ~ 0: Both test, 1: Mantel test, 2: Procrustes analysis
```

## User Preferences Options:

1. **File Name**: Path to the input data file (`./datasets/example/geo.csv` in the example).
2. **Specimen**: Identifier for the specimens in the dataset (`id` in the example).
3. **Bootstrap Threshold**: Number of replicates threshold to be generated for each sub-MSA.
4. **Distance Threshold**: Distance threshold between genetic tree and climatic tree for each sub-MSA.
5. **Window Size**: Size of the sliding window.
6. **Step Size**: Sliding window advancement step.
7. **Data Names**: List of newick file names for each dataset.
8. **Reference Gene Directory**: Directory containing reference gene data (`./datasets/example` in the example).
9. **Reference Gene File**: File containing reference gene sequences (`sequences.fasta` in the example).
10. **Make Debug Files**: Option to generate debug files (True or False).
11. **Alignment Method**: Algorithm selection for sequence alignment (Options: `1: pairwiseAligner, 2: MUSCLE, 3: CLUSTALW, 4: MAFFT` in the example).
12. **Distance Method**: Distance selection (Options: `1: Least-Square distance, 2: Robinson-Foulds distance, 3: Euclidean distance (DendroPY)` in the example).
13. **Fit Method**: Gap selection elongation (Options: `1: Wider Fit by elongating with Gap (starAlignment), 2: Narrow-fit prevent elongation with gap when possible` in the example).
14. **Tree Inference Method**: The choice of inference methods (Options: `1: BioPython consensus tree, 2: FastTree application` in the example).
15. **Rate Similarity**: The rate similarity between sequences to reduce and remove the sub-MSA with a high value of similarity.
16. **Method Similarity**: The choice of similarity methods (Options: `1: Hamming distance, 2: Levenshtein distance, 3: Damerau-Levenshtein distance, 4: Jaro similarity, 5: Jaro-Winkler similarity, 6: Smith–Waterman similarity, 7: Jaccard similarity, 8: Sørensen-Dice similarity` in the example).
17. **Genetic Preprocessing**: Enable or disable filtering of alignment columns with gaps (**`preprocessing_genetic: 1`** to enable, **`0`** to disable).
18. **Climatic Preprocessing**: Enable or disable variance-based filtering of climatic features (**`preprocessing_climatic: 1`** to enable, **`0`** to disable).
19. **Genetic Preprocessing Threshold**: Maximum allowed proportion of gaps per column in the alignment (**`preprocessing_threshold_genetic: 0.2`** in the example).
20. **Climatic Preprocessing Threshold**: Minimum variance threshold to retain a climatic feature (**`preprocessing_threshold_climatic: 0.7`** in the example).
21. **Mantel Test Permutations**: Number of permutations for the Mantel test (**`permutations_mantel_test: 999`** in the example).
21. **PROTEST Permutations**: Number of random permutations for the PROTEST (Procrustes randomization test) to assess statistical significance (**`permutations_protest: 999`** in the example).
23. **Mantel Test Method**: Correlation method for the Mantel test (**`mantel_test_method: "pearson"`** in the example).
24. **Statistical Test**: Select which statistical test(s) to perform for global correlation between climatic and genetic matrices.  
  Options:  
  **`0`**: Run both Mantel and Procrustes/PROTEST  
  **`1`**: Run only the Mantel test  
  **`2`**: Run only Procrustes + PROTEST  
  (**`statistical_test: '0'`** in the example)

