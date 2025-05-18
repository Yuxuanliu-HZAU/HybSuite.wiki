# Welcome to HybSuite wiki! 

These wiki pages offer detailed introduction of HybSuite. Thus, feel free to explore all pages here!    
* [Links to other HybSuite wiki pages](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki#links-to-other-hybsuite-wiki-pages)
* [HybSuite workflow](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki#hybsuite-workflow)
* [Key advantages of HybSuite](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki#key-advantages-of-hybsuite)
---


## Links to other HybSuite wiki pages:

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

## Key advantages of HybSuite:

HybSuite provides significant improvements over existing Hyb-Seq analysis tools through these core features:

### 1. End-to-end pipeline from reads to trees

- Processes data from raw reads to phylogenetic trees with single-command workflows
- Supports both full pipeline execution and modular stage-specific operations
- Minimizes manual intervention while maintaining flexibility

### 2. Unique functionality of integrating pre-assembled sequences

- Allows for integrating pre-assembled loci sequences into the working dataset. (click [here](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Tips-for-running-HybSuite#1-integrating-pre-assembled-sequences) to grasp skills)

### 3. Customizable sequences filtering strategies

- Dual filtering strategies for both loci and samples
- Configurable thresholds for read depth, missing data, and sequence quality
- Enables dataset optimization for different study goals

### 4. Advanced paralog-handling methods

- Implements 7 distinct methods for paralog detection and processing
- Includes both similarity-based and topology-based approaches
- Improves orthology assessment accuracy

### 5. Multi-method Phylogenetic tree inference

- Integrated softwares for concatenation-based methods: [IQ-TREE](https://github.com/iqtree/iqtree2), [RAxML](https://github.com/stamatak/standard-RAxML), and [RAxML-NG](https://github.com/amkozlov/raxml-ng)
- Integrated softwares for coalescent-based methods: [ASTRAL-III](https://github.com/smirarab/ASTRAL) or [wASTRAL](https://github.com/chaoszhang/ASTER/blob/master/tutorial/wastral.md)

### 6. Integrated visualization tools
- `plot_paralog_heatmap.py` (click [here]() to grasp skills);
- `plot_recovery_heatmap.py` (click [here](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Extension-tools#2-plot_recovery_heatmappy) to grasp skills)
- `modified_phypartspiecharts.py` (click [here](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Extension-tools#6-modified_phypartspiechartspy) to grasp skills)

### 7. High-Performance Computing

- Parallel processing across samples and loci (option `-process`), which can significantly improve computational efficiency.
