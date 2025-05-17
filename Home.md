Welcome to the HybSuite wiki! These documents offer detailed installation guides and usage tutorials for HybSuite.

## Links to all HybSuite wiki pages:

[1. Installation](Installation)

[2. Tutorial](Tutorial)

[3. Full pipeline parameters](Full-pipeline-parameters)

[4. Results and output files](Results-and-output-files)

[5. Extension tools](Extension-tools)

[6. Tips for running HybSuite](Tips-for-running-HybSuite)

[7. Example dataset](Example-dataset)

---

## HybSuite workflow:
      
![](https://github.com/Yuxuanliu-HZAU/HybSuite/blob/master/images/HybSuite-workflow.png)

---

## Key Advantages of HybSuite

HybSuite provides significant improvements over existing Hyb-Seq analysis tools through these core features:

### 1. End-to-end pipeline from reads to trees

- Processes data from raw reads to phylogenetic trees with single-command workflows
- Supports both full pipeline execution and modular stage-specific operations
- Minimizes manual intervention while maintaining flexibility

### 2. Dataset integration

- Allows for integrating pre-assembled loci sequences into the working dataset. (see [here](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Tips-for-running-HybSuite#1-integrating-pre-assembled-sequences) to grasp the skills)

### 3. Customizable sequences filtering strategies

- Dual filtering strategies for both loci and samples
- Configurable thresholds for read depth, missing data, and sequence quality
- Enables dataset optimization for different study goals


### 4. Advanced paralog-handling methods

- Implements 7 distinct methods for paralog detection and processing
- Includes both similarity-based and topology-based approaches
- Improves orthology assessment accuracy

### 5. Multi-Method Phylogenetics

- Concatenation methods: IQ-TREE, RAxML, RAxML-NG
- Coalescent methods: ASTRAL-III, wASTRAL

### 6. Integrated Visualization

- Built-in tools for tree annotation and quality assessment
- Generates publication-ready figures
- Simplified interpretation of complex results

### 7. High-Performance Computing

- Parallel processing across samples and loci
- Efficient resource utilization for large datasets
