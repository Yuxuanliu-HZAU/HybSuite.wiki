* [NGS_dataset](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Results-and-output-files/_edit#ngs_dataset)
    * [01-Downloaded_raw_data](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Results-and-output-files/_edit#01-hybpiper_results)
        * [01-Raw-reads_sra]()
        * [02-Raw-reads_fastq_gz]()
    * [02-Downloaded_clean_data]()
    * [03-My_clean_data]()
* [00-logs_and_reports](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Results-and-output-files/_edit#00-logs_and_reports)
* [01-HybPiper_results](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Results-and-output-files/_edit#01-hybpiper_results)
    * [01-assembled_data](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Results-and-output-files/_edit#01-hybpiper_results---01-assembled_data)
    * [02-stats](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Results-and-output-files/_edit#01-hybpiper_results---02-stats)
    * [03-recovery_heatmap](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Results-and-output-files/_edit#01-hybpiper_results---03-recovery_heatmap)
    * [04-retrieved_sequences](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Results-and-output-files/_edit#01-hybpiper_results---04-retrieved_sequences)
    * [05-filtered_sequences_by_length](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Results-and-output-files/_edit#01-hybpiper_results---05-filtered_sequences_by_length)
    * [06-paralogs_all_fasta](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Results-and-output-files/_edit#01-hybpiper_results---06-paralogs_all_fasta)
    * [07-paralogs_reports](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Results-and-output-files/_edit#01-hybpiper_results---07-paralogs_reports)
* [02-Alignments](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Results-and-output-files/_edit#02-alignments)
    * [Filtered_all_paralogs]()
    * [ParaGone-results]()
    * [HRS, RAPP, LS, MI, RT, and/or 1to1]()
* [03-Supermatrix](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Results-and-output-files/_edit#03-supermatrix)
    * [HRS, RAPP, LS, MI, RT, and/or 1to1](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Results-and-output-files/_edit#03-supermatrix---hrs-rapp-ls-mi-mo-rt-andor-1to1)
* [04-ModelTest-NG](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Results-and-output-files/_edit#04-modeltest-ng)
    * [HRS, RAPP, LS, MI, RT, and/or 1to1]()
* [05-Concatenated_trees](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Results-and-output-files/_edit#05-concatenated_trees)
    * [HRS, RAPP, LS, MI, RT, and/or 1to1]()
        * [IQTREE](), [RAxML](), and/or [RAxML-NG]()
* [06-Coalescent-based_trees](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Results-and-output-files/_edit#06-coalescent-based_trees)
    * [HRS, RAPP, LS, MI, RT, and/or 1to1]()
        * [01-gene_trees]()
        * [02-rerooted_gene_trees]()
        * [03-combined_gene_trees]()
        * [04-ASTRAL_final_trees](), and/or [04-wASTRAL_final_trees]()
        * [05-PhyParts_PieCharts]()
---

## `NGS_dataset`
The NGS dataset directory contains raw and cleaned sequencing data.

### NGS_dataset -> 01-Downloaded_raw_data
Stores raw sequencing data downloaded from public databases.
- `sample1.sra`. File with raw reads in SRA format.

### NGS_dataset -> 01-Downloaded_raw_data -> 01-Raw-reads_sra
Contains raw sequencing data in .sra format.
- `sample1.sra`. File with raw sequencing data in SRA format.

### NGS_dataset -> 01-Downloaded_raw_data -> 02-Raw-reads_fastq_gz
Contains raw sequencing data in .fastq.gz format.
- `sample1.fastq.gz`. File with compressed raw sequencing data in FASTQ format.

### NGS_dataset -> 02-Downloaded_clean_data
Stores cleaned sequencing data downloaded from public databases.
- `cleaned_sample1.fastq.gz`. File with compressed cleaned sequencing data in FASTQ format.

### NGS_dataset -> 03-My_clean_data
Stores user-provided cleaned sequencing data.
- `my_cleaned_sample1.fastq.gz`. File with user-provided compressed cleaned sequencing data in FASTQ format.
    

## `00-logs_and_reports`
Contains all logs and report files generated during the run.
- `run_log.txt`. File with log details of the execution process.

## `01-HybPiper_results`
Directory for HybPiper analysis results.

### 01-HybPiper_results -> 01-assembled_data
Contains assembled sequence data.
- `assembled_sample1.fasta`. File with assembled sequence data in FASTA format.

### 01-HybPiper_results -> 02-stats
Contains statistical results of the HybPiper analysis.
- `stats_summary.txt`. File with summary of statistical results.

### 01-HybPiper_results -> 03-recovery_heatmap
Contains gene recovery rate heatmaps.
- `recovery_heatmap.png`. File with image showing gene recovery rates.

### 01-HybPiper_results -> 04-retrieved_sequences
Contains retrieved target sequences.
- `retrieved_sequences.fasta`. File with retrieved sequences in FASTA format.

### 01-HybPiper_results -> 05-filtered_sequences_by_length
Contains sequences filtered by length.
- `filtered_sequences.fasta`. File with sequences filtered by length in FASTA format.

### 01-HybPiper_results -> 06-paralogs_all_fasta
Contains all detected paralog sequences.
- `paralogs_sample1.fasta`. File with all detected paralog sequences in FASTA format.

### 01-HybPiper_results -> 07-paralogs_reports
Contains reports on paralog analysis.
- `paralogs_report.txt`. File with report on paralog analysis.

## `02-Alignments`
Directory for sequence alignment results.

### 02-Alignments -> Filtered_all_paralogs
Contains alignment results of filtered paralog sequences.
- `aligned_paralogs.fasta`. File with aligned paralog sequences in FASTA format.

### 02-Alignments -> ParaGone-results
Directory for ParaGone analysis results.
- `paragone_results.txt`. File with results from ParaGone analysis.

### 02-Alignments -> HRS, RAPP, LS, MI, MO, RT, and/or 1to1
These subdirectories will only be created based on which paralog resolution methods are selected in the -OI option number combination:
- HRS (Homologous Region Selection) directory - created when -OI includes number 1
- RAPP (Reciprocal Alignment Paralog Pruning) directory - created when -OI includes number 2
- LS (Longest Sequence) directory - created when -OI includes number 3  
- MI (Most Informative) directory - created when -OI includes number 4
- MO (Most Overlapping) directory - created when -OI includes number 5
- RT (Random Take) directory - created when -OI includes number 6
- 1to1 directory - created when -OI includes number 7

For example:
- Using "-OI 12" will create HRS and RAPP directories
- Using "-OI 1234" will create HRS, RAPP, LS and MI directories

Example files in each directory:
- `alignment_HRS.fasta` - Contains aligned sequences after applying HRS paralog resolution method
- `alignment_RAPP.fasta` - Contains aligned sequences after applying RAPP paralog resolution method
- `alignment_LS.fasta` - Contains aligned sequences after applying LS paralog resolution method
- `alignment_MI.fasta` - Contains aligned sequences after applying MI paralog resolution method
- `alignment_MO.fasta` - Contains aligned sequences after applying MO paralog resolution method
- `alignment_RT.fasta` - Contains aligned sequences after applying RT paralog resolution method
- `alignment_1to1.fasta` - Contains aligned sequences after applying 1to1 paralog resolution method

## `03-Supermatrix`
Directory for supermatrix construction results.

### 03-Supermatrix -> HRS, RAPP, LS, MI, MO, RT, and/or 1to1
Contains supermatrix files for different strategies.
- `supermatrix_1to1.nex`. File with supermatrix for 1to1 strategy in NEXUS format.

## `04-ModelTest-NG`
Directory for model testing results.

### 04-ModelTest-NG -> HRS, RAPP, LS, MI, MO, RT, and/or 1to1
Contains model test results for different datasets.
- `modeltest_1to1.txt`. File with model test results for 1to1 dataset.

## `05-Concatenated_trees`
Directory for concatenated tree construction results.

### 05-Concatenated_trees -> HRS, RAPP, LS, MI, MO, RT, and/or 1to1
Contains concatenated tree results for different datasets.
- `concatenated_tree_1to1.tre`. File with concatenated tree results for 1to1 dataset.

### 05-Concatenated_trees -> HRS, RAPP, LS, MI, MO, RT, and/or 1to1 -> IQTREE, RAxML, and/or RAxML-NG
Contains phylogenetic trees constructed using different software.
- `RAxML_tree_1to1.tre`. File with phylogenetic tree constructed using RAxML for 1to1 dataset.

## `06-Coalescent-based_trees`   
Directory for species tree inference results.

### 06-Coalescent-based_trees -> HRS, RAPP, LS, MI, MO, RT, and/or 1to1    
Contains species tree analysis results for different datasets.
- `species_tree_1to1.tre`. File with species tree for 1to1 dataset.

### 06-Coalescent-based_trees -> HRS, RAPP, LS, MI, MO, RT, and/or 1to1 -> 01-gene_trees    
Contains gene tree construction results.
- `gene_tree_1to1.tre`. File with gene tree for 1to1 dataset.

### 06-Coalescent-based_trees -> HRS, RAPP, LS, MI, MO, RT, and/or 1to1 -> 02-rerooted_gene_trees    
Contains rerooted gene trees.
- `rerooted_gene_tree_1to1.tre`. File with rerooted gene tree for 1to1 dataset.

### 06-Coalescent-based_trees -> HRS, RAPP, LS, MI, MO, RT, and/or 1to1 -> 03-combined_gene_trees    
Contains combined gene tree files.
- `combined_gene_trees_1to1.tre`. File with combined gene trees for 1to1 dataset.

### 06-Coalescent-based_trees -> HRS, RAPP, LS, MI, MO, RT, and/or 1to1 -> 04-ASTRAL_final_trees    
Contains final species trees constructed using ASTRAL.
- `ASTRAL_tree_1to1.tre`. File with final species tree constructed using ASTRAL for 1to1 dataset.

### 06-Coalescent-based_trees -> HRS, RAPP, LS, MI, MO, RT, and/or 1to1 -> 04-wASTRAL_final_trees    
Contains final species trees constructed using wASTRAL.
- `wASTRAL_tree_1to1.tre`. File with final species tree constructed using wASTRAL for 1to1 dataset.

### 06-Coalescent-based_trees -> HRS, RAPP, LS, MI, MO, RT, and/or 1to1 -> 05-PhyParts_PieCharts
Contains pie chart visualizations generated by PhyParts.
- `PhyParts_piechart_1to1.png`. File with pie chart visualization for 1to1 dataset.