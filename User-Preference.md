The `aPhyloGeo` software can be encapsulated in other applications and applied to other data by providing a YAML file. This file will include a set of parameters for easy handling. 

There are 10 main options accessible to the user:
1️⃣ **Bootstrap threshold**: Number of replicates threshold to be generated for each sub-MSA (each position of the sliding window)
2️⃣ **Window length**: Size of the sliding window
3️⃣ **Step**: Sliding window advancement step
4️⃣ **Distance choice**: distance selection 
     - '1' for Least Square (LS) distance (version 1.0)
     - '2' for Robinson and Foulds (RF) distance
     - '3' for Euclidean distance
5️⃣ **Distance threshold**: LS distance threshold at which the results are most significant
6️⃣ : **Alignment method**: algorithm selection for sequence alignment 
     - '1' for pairwiseAligner
     - '2' for MUSCLE
     - '3' for CLUSTALW
     - '4' for MAFFT
7️⃣  **Fit method**: gap selection elongation
     - '1' for Wider Fit by elongating with Gap (starAlignment)
     - '2' for Narrow-fit prevent elongation with gap when possible
8️⃣ 

9️⃣ 

🔟 