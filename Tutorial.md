# Welcome to HybSuite Tutorial!
This page will tell you how to prepare input files, set parameters and run the HybSuite pipeline!
* [1. HybSuite pipeline input](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Tutorial#1-hybsuite-pipeline-input)
  * [(1) The sample list file](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Tutorial#1-the-sample-list-file-specified-by--input_list)
  * [(2) The directory containing sequence files](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Tutorial#2-the-directory-containing-sequence-files-specified-by--input_data)
  * [(3) The target sequence file](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Tutorial#3-the-target-sequence-file)
* [2. HybSuite command usages](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Tutorial#2-hybsuite-command-usages)
  * [(1) Command mode](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Tutorial#1-command-mode)
  * [(2) Subcommand usage](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Tutorial#2-subcommand-usage)
* [3. Configuring HybSuite parameters](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Tutorial#3-configuring-hybsuite-parameters)
  * [(1) Necessary parameters](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Tutorial#1-necessary-parameters)
  * [(2) Optional parameteres](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Tutorial#2-optional-parameters)
    * [a. Input bridge data parameters](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Tutorial#a-input-bridge-data-parameters)
    * [b. Stages and processes control](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Tutorial#b-stages-and-processes-control)
    * [c. Threads control](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Tutorial#c-threads-control)
    * [d. Parallel Sample Processing](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Tutorial#d-parallel-sample-processing)
    * [e. Filtering strategies control](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Tutorial#e-filtering-strategies-control)
    * [f. Orthology inference methods control](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Tutorial#f-orthology-inference-methods-control)
    * [g. Phylogenetic trees inference control](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Tutorial#g-phylogenetic-trees-inference-control)
    * [h. Other Recommended Options](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Tutorial#h-other-recommended-options)
---
## 1. HybSuite pipeline input
> [!TIP]
> The HybSuite pipeline requires **three main inputs**, including:    
> - (1) a sample list file   
> - (2) a directory containing sequence files   
> - (3) a target sequence file   
### **(1) The sample list file** (specified by **`-input_list`**)
This file should document sample names along with their corresponding sequence types (seperated by `\t`), as the pipeline supports three input sequence types:
    
#### **Type1: public raw reads from NCBI SRA**     

If you have some samples needed to download the NGS raw reads from NCBI and tend to use the downloaded data for downstream phylogenetic analysis, then record the sample names in the first row and the corresponding accession numbers with `SRR/ERR` prefixes in the second row of the sample list file:  
```
Taxon1	SRR...
Taxon2	SRR...
...
```
#### **Type2: user-provided raw reads**

If you already have some existing samples' NGS raw reads in your server, then record the sample names in the first row and the character `A` in the second row (seperated by a tab key `\t`) of the sample list file:
```
Taxon3	A
Taxon4	A
...
```
Meanwhile, you also need to provide the corresponding raw data files (both paired-end and single-end formats in `FASTQ` or `FASTQ.GZ` format are allowed) in the directory containing seuqence files (specified by `-input_list`, see [here]() to check how to correctly name these files)

#### **Type3: pre-assembled sequences**

If you have some samples' pre-assembled sequences (what is "pre-assembled sequences"? Click [here]() to see), then record the sample names in the first row and the character `B` in the second row (seperated by a tab key `\t`) of the sample list file:
```
Taxon5	B
Taxon6	B
...
```
Meanwhile, you also need to provide the corresponding pre-assembled sequence files in the directory containing seuqence files (specified by `-input_list`, see [here]() to check how to correctly name these files).

Finally, combine the above information together and put them into the final sample list file:
```
Taxon1	SRR...
Taxon2	SRR...
Taxon3	A
Taxon4	A
Taxon5	B
Taxon6	B
```

When executing the orthology inference (stage 4) and phylogenetic tree inference (stage 5), you must designate at least one outgroup taxon in the third row of the corresponding sample (also sepereated with the tab key `\t`).     
In this case, the outgroup is `Taxon5`, so the character `Outgroup` should be recorded in the third row of the third line:
```
Taxon1	SRR...
Taxon2	SRR...
Taxon3	A
Taxon4	A
Taxon5	B	Outgroup
Taxon6	B
```

> [!NOTE]
> - The order of recording the information of these three sequence types doesn't matter.    
> - The sample list file can be named with different suffix, such as `.txt`, `.tsv` ...    

> [!WARNING] 
> - At least one sequence type should be recorded in the sample list file.      
> - You must make sure all the sample names in the first row are not dupilicated.     
> - Any mistake in the second row's characters is not allowed.
---
### (2) The directory containing sequence files (specified by **`-input_data`**)
If samples with user-provided raw reads and/or pre-assembled sequences are included in the sample list file, then this directory containing sequence files should be provided and specified using the option `-input_data`.      
if `<Taxon>` is listed in the sample list file, its raw data file should be named as follows:    
- **Paired-end data:** `<Taxon>_1.<suffix>` and `<Taxon>_2.<suffix>`    
- **Single-end data:** `<Taxon>.<suffix>`
> [!TIP] 
> - **Both paired-end and single-end data are supported.**     
> - **Supported `<suffix>`:** `.fq.gz`, `.fq`, `.fastq.gz`, or `.fastq`.    

> [!NOTE]      
> - The filename of each raw data file must match the sample name following the above rules in the sample list file. Or else, some errors will happen.                
    
---
### (3) The target sequence file
- The required format for the target sequences file is nearly identical to that used in [HybPiper](https://github.com/mossmatters/HybPiper).
- The only difference is that in HybSuite, the gene name for a target sequence must be placed immediately after the final hyphen (`-`) in the header line (see example showed below).
- For example, see the `Reference.fasta` file in [the example dataset](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Test-dataset#1-files-in-input).
- For more details, refer to [HybPiper's documentation](https://github.com/mossmatters/HybPiper#target-sequences) to edit your target file.
      
```
>Elaeagnus-pungens-4471
AATGTCATCCAGGATAAATATCGGTTGGAAGCTGCAAATACTGACTGGATGAACAAGTAC
AAAGGCTCTAGTAAGCTTCTATTGCATCCAAGGAACACTGAGGAGGTTTCACAGATACTC
...
>Hippophae-rhamnoides-4527
GAAGAGAGGGTTGTAGTATTAGTGATTGGTGGAGGAGGAAGAGAACATGCTCTTTGCTAT
GCAATGAATCGATCACCATCCTGCGATGCAGTCTTTTGTGCTCCTGGCAATGCTGGGATT
...
>Hippophae-salicifolia-4691
CAGAGACTGCCTCCATTGTCAACTGATCCCAACAGATGCGAGCGTGCATTTGTTGGAAAC
ACGATAGGTCAAGCAAATGGTGTGTACGACAAGCCAATCGATCTCCGATTCTGTGATTAC
...
```
---

## 2. HybSuite command usages
### (1) Command mode

**For conda version:**
```
hybsuite <subcommand> [options] ...
```

**For local version:**
```
bash <path to the HybSuite.sh> <subcommand> [options] ...
```

### (2) Subcommand usage

The HybSuite pipeline consists of five sequential stages. To execute the pipeline up to a specific stage, use the corresponding subcommand as follows:   

#### a. Run the entire pipeline:
```  
hybsuite full_pipeline [options]...
```

#### b. Run the pipeline up to a specific stage, use the following subcommands:   
- Run until finishing stage 1:
```  
hybsuite run_to_stage1 [options]...
```

- Run until finishing stage 1-2
```
hybsuite run_to_stage2 [options]...
```

- Run until finishing stage 1-3
```
hybsuite run_to_stage3 [options]...
```

- Run until finishing stage 1-4
```
hybsuite run_to_stage4 [options]...
```
> [!TIP]
> After finishing running the whole HybSuite pipeline, you can retrieve all key output files by using the following subcommand, which is extremely convenient for results Interpretation.
> ```
> hybsuite retrieve_results -i <DIR> -o <DIR>
> ```
> ```
> Options:
>   -h, --help    Show this help message and exit
>   -i            Specify the directory containing the results generated by HybSuite.
>   -o            Specify the output directory, all retrieved files will be saved in this directory.
> ```
---
## 3. Configuring HybSuite parameters
To achieve high-quality phylogenomic results, HybSuite provides approximately 100 customizable parameters to tailor your bioinformatic workflow. Before running HybSuite, ensure that you have selected the appropriate options and specified the correct arguments for your analysis.     

### (1) Necessary parameters    
The following parameters must be specified when running HybSuite (failure to do so will cause HybSuite to exit during execution): 
```
-input_list <FILE>                   Path to the file listing                                                                                                                              
-input_data <DIR>                    Path to the input sequence directory
-output_dir <DIR>                    Path to the <output_directory>                                                                                                             
-t <FILE>                            Path to the target file for data assembly
```
 - `-input_list`: Necessary in all cases. 
 - `-input_data`: Necessary if users specify existing raw reads and/or pre-assembled sequences as input sequences, and unnessary if not.
 - `-output_dir`: Necessary in all cases. For more details on the output structure, refer to [Results and Output Files](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Results-and-output-files)
 - `-t`: Necessary if running at least stage 2 (all subcommands except `run_to_stage1`).

> [!TIP]
> **Example command:**
> **All three types of sequences are specified as input:**
> ```
> hybsuite full_pipeline \
> -input_list <sample_list_file> \
> -input_data <sequence_directory> \
> -output_dir <output_directory> \
> -t <target_file>
> ```
> **Only public raw reads are specified as input:**
> ```
> hybsuite full_pipeline \
> -input_list <sample_list_file> \
> -output_dir <output_directory> \
> -t <target_file>
> ```
<br>

### (2) Optional parameters   
> [!IMPORTANT]
> These **Optional (but recommended) parameters** can significantly enhance your analysis results.      
> Before running HybSuite, you'd better:
> - Review each parameter below carefully
> - Determine which ones are relevant for your specific analysis
> - Add them to your configuration as needed  

### a. Input bridge data parameters  

#### `-NGS_dir <DIR>`
```
-NGS_dir <DIR>                      Directory containing raw/clean reads (same format as HybSuite stage1 output)
```
- If you have run the `Hybsuite stage 1` before, a directory named `NGS_dataset` containing downloaded raw reads and clean reads, as well as your own clean reads are generated (click [here](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Results-and-output-files#ngs_dataset-specified-by--d) to check the format of `NGS_dataset`), you can specify the path to this directory when rerunning HybSuite with another newly-specified output directory (specified by -output_dir), in order to avoid spending extra time in downloading raw data and cleaning data again.
- By specifing this parameter with the path to the 'NGS_dataset` directory, HybSuite will check for all existing raw and clean sequence files in this directory to skip processing for samples in your provided sample list which have existing data files. This will significantly save time when you rerun HybSuite.

#### `-eas_dir <DIR>`
```
-eas_dir <DIR>                       Directory containing assembled contigs (same format as HybSuite stage2 output directory "01-Assembled_data")
```
- If you have run the `Hybsuite stage 2` before, a directory named `01-Assembled_data` containing assembled contigs for samples (one directory for one sample) are generated, you can specify the path to this directory when re-running HybSuite with another newly-specified output directory (specified by `-output_dir`), in order to avoid spending extra time in assembling the data of samples which have existing assembled contigs in your server.
- By specifing this parameter with the path to the `NGS_dataset` directory, HybSuite will check for pre-assembled samples in in this directory to skip processing for samples in your provided sample list which have existing assembled contig files. This will significantly save time when you rerun HybSuite.
- You can also specify a directory generated when you run `hybpiper assemble` in [HybPiper](https://github.com/mossmatters/HybPiper) before to skip some samples' data assembly process.
> [!TIP]
> **Example command:**
> ```
> hybsuite full_pipeline [necessary_parameters] -NGS_dir <DIR> ...                    
> ```
> ```
> hybsuite full_pipeline [necessary_parameters] -eas_dir <DIR> ...                    
> ```

### b. Stages and processes control
#### `-skip_stage <DIR>`
```
-skip_stage <STR>                    Skip specific stages (Format: "0123" or "012")
                                     0="HybSuite checking" 1="Stage 1", 2="Stage 2", 3="Stage 3", 4="Stage 4"
```
 - **Purpose:** Use `-skip_stage` to skip stages that have already been completed.
 - **Usage:** Specify the stages to skip by including their corresponding numbers (e.g., `023` skips stages 0, 2, and 3).
 - Before executing stages 1-4, HybSuite performs dependency checks, input file validation, and parameter verification. Include `0` in `-skip_stage` to bypass this step.

#### `-skip_genetree_for_coalescent <DIR>`
```
-skip_genetree_for_coalescent <STR>  Whether to skip constructing single-gene trees for ASTRAL/wASTRAL when running stage 5
                                     TRUE="Skip", FALSE="NO skipping"
```
 - We also offer option `-skip_genetree_for_coalescent` to avoid rebuilding single-gene trees if they were previously generated and you only need to update results with new parameters.
 - This option is useful when re-running HybSuite for coalescent-based tree inference without repeating the gene tree construction step.
> [!TIP]
> **Example command:**
> ```
> hybsuite full_pipeline [necessary_parameters] -skip_stage 012 ...                    
> ```
> ```
> hybsuite full_pipeline [necessary_parameters] -skip_genetree_for_coalescent TRUE ...                    
> ```


### c. Threads control

#### `-nt <INT|AUTO>`
```
-nt <INT|AUTO>                       Global threads setting (Default: AUTO)
``` 
 - **Purpose:** Use `-nt` to set the global thread number for running HybSuite.
 - **AUTO mode:** When set to `AUTO`, HybSuite will automatically detect and use the optimal thread number for your server.

```
-nt_fasterq_dump <INT>               fasterq-dump threads (Default: 1)
-nt_pigz <INT>                       pigz compression threads (Default: 1)
-nt_trimmomatic <INT>                Trimmomatic threads (Default: 1)
-nt_hybpiper <INT>                   HybPiper threads (Default: 1)
-nt_paragone <INT>                   ParaGone threads (Default: 1)
-nt_phylopypruner <INT>              PhyloPyPruner threads (Default: 1)
-nt_mafft <INT>                      MAFFT threads (Default: 1)
-nt_modeltest_ng <INT>               ModelTest-NG threads (Default: 1)
-nt_iqtree <INT>                     IQ-TREE threads (Default: 1)
-nt_raxml_ng <INT>                   RAxML-NG threads (Default: 1)
-nt_raxml <INT>                      RAxML threads (Default: 1)
-nt_astral <INT>                     ASTRAL-III threads (Default: 1)
-nt_wastral <INT>                    wASTRAL threads (Default: 1)
```
 - **Purpose:** These options allow you to specify the thread number for individual tools within HybSuite.
> [!TIP]
> **Example command:**
> ```
> hybsuite full_pipeline [necessary_parameters] -nt AUTO ...
> hybsuite full_pipeline [necessary_parameters] -nt 8 ...                     
> ```

### d. Parallel sample processing
#### `-process <INT|all>`
```
-process <INT|all>                   Number of samples to run in parallel (Default: 1)                                                                                                                                  
                                     "all" means running all samples concurrently (be cautious to set this option)                                                                                                                                 
```
 - **Purpose:** Use `-process` to control the number of samples processed simultaneously, improving efficiency.
 - **Example use case:** Download multiple raw data files from NCBI in a single batch instead of sequentially.
 - **Caution:** Setting `-process all` will process all samples in parallel, which may heavily strain server resources.
> [!TIP]
> **Example command:**
> ```
> hybsuite full_pipeline [necessary_parameters] -process 5 ...                    
> ```

### e. Filtering strategies control
```
-min_length <INT>                    Minimum sequence length for filtered paralogs and final alignments. (Default: 50)
                                     Sequences (all putative paralogs) shorter than this value will be filtered
-mean_length_ratio <0-1>             Minimum length ratio relative to the mean sequence per locus (Default: 0)
                                     Sequences (all putative paralogs) shorter than this percentage of the maximum length will be filtered
-max_length_ratio <0-1>              Minimum length ratio relative to the longest sequence per locus (Default: 0)
                                     Sequences (all putative paralogs) shorter than this percentage of the maximum length will be filtered
-min_sample_coverage <0-1>           Minimum sample coverage (Default: 0)
                                     For all putative paralogs in stage 2, HRS and RLWP sequences in stage 3:
                                     Loci lower than this sample coverage will be filtered
-min_locus_coverage <0-1>            Minimum locus coverage for filtered paralogs, and HRS and RLWP sequences (Default: 0)
                                     For all putative paralogs in stage 2, and orthogroups in stage 3:
                                     Taxa (samples) with lower than this locus coverage will be filtered
```
 - **Purpose:** HybSuite provides these filtering options to remove low-quality sequences from phylogenomic datasets based on various criteria, ensuring higher-quality results for downstream analyses.

> [!TIP]
> **Example command:**
> ```
> hybsuite full_pipeline [necessary_parameters] -min_length 100 ...
> hybsuite full_pipeline [necessary_parameters] -min_length 100 -min_sample_coverage 0.1 ...                     
> ```

### f. Orthology inference methods control
#### `-OI <1-7|a|b|all>`
```
-OI <1-7|a|b|all>                    Orthology inference methods: (one or more of them can be chosen)
                                     1=HRS, 2=RAPP, 3=LS, 4=MI, 5=MO, 6=RT, 7=1to1
                                     a=PhyloPyPruner, b=ParaGone (Default: 1)
```
 - **Purpose:** Use `-OI` to specify one or more orthology inference methods for the pipeline.
 - **Options:**
    - Methods 1-7: Built-in orthology inference algorithms.
    - `a`: Use [PhyloPyPruner](https://pypi.org/project/phylopypruner/) for orthology inference.
    - `b`: Use [ParaGone](https://github.com/chrisjackson-pellicle/ParaGone) for orthology inference.
 - **Example:** `-OI 134a` applies HRS, LS, MI, and PhyloPyPruner.   
> [!TIP]
> **Example command:**
> ```
> # run all orthology inference methods (among them, 3-7 are executed via PhyloPyPruner)
> hybsuite full_pipeline [necessary_parameters] -OI 1234567 ...
> # run all orthology inference methods (among them, 3-7 are executed via ParaGone)
> hybsuite full_pipeline [necessary_parameters] -OI 1234567b ...

### g. Phylogenetic trees inference control
#### `-tree <1-5|all>`
```
-tree <1-5|all>                      Tree-building methods:
                                     1=IQ-TREE, 2=RAxML, 3=RAxML-NG, 4=ASTRAL-III, 5=wASTRAL
```
 - **Purpose:** Use `-tree` to specify the software for phylogenetic tree reconstruction in stage 5.
 - **Example:** `-tree 134` applies IQ-TREE, RAxML-NG, and ASTRAL-III.

#### `-run_modeltest_ng <TRUE/FALSE>`
```
-run_modeltest_ng <TRUE/FALSE>       Whether to run ModelTest-NG (Default: TRUE)
```
 - **Purpose:** For concatenation-based approaches, HybSuite uses [ModelTest-NG](https://academic.oup.com/mbe/article/37/1/291/5552155) to select the best-fit model based on the corrected Akaike Information Criterion (AICc).
 - **Bypass ModelTest-NG:** Set `-run_modeltest_ng FALSE` to rely on:
    - IQ-TREE: Automatically selects the best-fit model using the `-M` option.
    - RAxML-NG: Automatically selects the best-fit model using the `--model` parameter.
    - RAxML: Requires specifying a model using the -raxml_m option (default: GTRGAMMA).

#### `-run_sortadate <TRUE/FALSE>`, `-sortadate_genes_num <INT>`
```
-run_sortadate <TRUE/FALSE>          Whether to run SortaDate (Default: TRUE)
-sortadate_genes_num <INT>           The number of best genes selected by Sortadate (Default: 25)
```
 - **Purpose:** By default, the alignments are selected via [SortaDate](https://github.com/FePhyFoFum/SortaDate?tab=readme-ov-file) and concatenated into a supermatrix for branch length recalculation (`-f e` in RAxML).
 - **SortaDate:** Set `-run_sortadate` as `TRUE` to select alignments with:
    - Highest taxon sampling.
    - Most consistent root-to-tip distances.
    - Least topological conflict with species trees.
 - **Refuse to run Sortadate:** Set `-run_sortadate` as `TRUE` to select all gene trees' corresponding alignments to concatenate into a supermatrix for branch length recalculation.
 - **Output:** The selected alignments are concatenated into a supermatrix for branch length recalculation.

> [!TIP]
> **Example command:**
> ```
> # run tree inference via IQ-TREE and ASTRAL
> hybsuite full_pipeline [necessary_parameters] -tree 14 ...                     
> ```

### h. Other recommended options
#### `-log_mode <str>`
```
-log_mode <str>                      Logging verbosity [simple|cmd|full] (Default: cmd)
```
 - **Purpose:** Use -log_mode to adjust the verbosity of logfile output.
 - **Options:**
    - `simple`: Logfiles contain only key information.
    - `cmd`: Logfiles contain key information, and a separate file records all commands used by HybSuite-wrapped tools.
    - `full`: Logfiles contain detailed information, and a separate file records all commands used by HybSuite-wrapped tools.
 - **Recommendation:** Use `cmd` (default) for a balance of key information, low memory usage, and command reproducibility.







