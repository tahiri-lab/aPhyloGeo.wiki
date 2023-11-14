📊 Exploring the aPhyloGeo workflow is essential to harness the full potential of this bioinformatics pipeline. Follow these steps to perform phylogeographic analysis effectively:

## Figure 1: Algorithm Workflow

![Algorithm Workflow](https://github.com/tahiri-lab/aPhyloGeo/blob/main/img/workflow_en.png)

The diagram below illustrates the workflow of the algorithm, consisting of several key blocks, each highlighted with a distinct color.

- **First Block (Light Blue):** This block is responsible for creating trees based on climate data and performs input parameter validation (refer to the YAML file).

- **Second Block (Light Green):** This block focuses on creating trees based on genetic data and conducts input parameter validation (refer to the YAML file).

- **Third Block (Light Pink):** The third block facilitates the comparison between phylogenetic trees (genetic data) and climatic trees, denoted as the phylogeography step. It utilizes the Robison and Foulds distance or Least Square distance.

This third block is pivotal to the study, forming the basis from which users obtain output data with essential calculations. Our approach is optimal, adapting to various computing environments through elasticity and utilizing parallelism and available GPUs/CPUs based on resource usage per unit of computation. This flexibility enables efficient processing of a single genetic window, as outlined in the workflow below.

### Multiprocessing

The algorithm supports multiprocessing, allowing simultaneous analysis of multiple windows. This feature is particularly recommended for large datasets.

### Dependencies

This work relies on the following software packages:

- [Biopython](https://biopython.org/) version 1.79 (BSD 3-Clause License)
- [Bio](https://pandas.pydata.org/) version 1.5.2 (New BSD License)
- [numpy](https://numpy.org/) version 1.21.6 (BSD 3-Clause License)

Feel free to explore and contribute to our repository!
