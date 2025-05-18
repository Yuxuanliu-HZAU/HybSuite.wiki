# Welcome to HybSuite Tutorial!
* [1. HybSuite pipeline input](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Tutorial#1-hybsuite-pipeline-input)
  * [a. Input Folder (Necessary)](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Tutorial#a-The-input-folder-necessary)
    * [(1) Species name lists for two sources of raw reads](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Tutorial#1-species-name-lists-for-two-sources-of-raw-reads)
    * [(2) Outgroup names list (necessary)](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Tutorial#2-outgroup-names-list-necessary)
  * [b. Existing Raw Reads (Optional)](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Tutorial#b-existing-raw-reads-optional)
  * [c. Target sequences (Necessary)](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Tutorial#c-target-sequences-necessary)
* [2. HybSuite Command Usages](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Tutorial#2-hybsuite-command-usages)
  * [a. Full Pipeline Execution](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Tutorial#a-full-pipeline-execution)
  * [b. Partial Pipeline Execution](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Tutorial#b-partial-pipeline-execution)
* [3. Configuring HybSuite Parameters](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Tutorial#3-configuring-hybsuite-parameters)
  * [a. Required Parameters](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Tutorial#a-required-parameters)
  * [b. Key Parameteres](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Tutorial#b-key-parameteres)
    * [(1) Input Data Parameters](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Tutorial#1-input-data-parameters)
    * [(2) Stages and processes control](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Tutorial#2-stages-and-processes-control)
    * [(3) Threads control](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Tutorial#3-threads-control)
    * [(4) Parallel Sample Processing](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Tutorial#4-parallel-sample-processing)
    * [(5) Filtering strategies control](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Tutorial#5-filtering-strategies-control)
    * [(6) Orthology inference methods control](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Tutorial#6-orthology-inference-methods-control)
    * [(7) Phylogenetic trees inference control](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Tutorial#7-phylogenetic-trees-inference-control)
    * [(8) Other Recommended Options](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Tutorial#8-other-recommended-options)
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

If you have some samples needed to download the NGS raw reads from NCBI and tend to use the downloaded data for downstream phylogenetic analysis, then record the sample names in the first row and the corresponding accession numbers with `SRR/ERR` prefixes in the sample list file:  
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

### b. Key Parameteres   
The following parameters are optional but highly recommended for the pipeline. Specifying these parameters ensures robust phylogenetic results tailored to your specific dataset.    

#### (1) Input Data Parameters  

```
-my_raw_data <DIR>                   Directory containing user-provided raw data
```
- **If you have your own raw data,** the `-my_raw_data` option must be provided to specify the absolute path to the directory containing the raw data in FASTQ or FASTQ.GZ format.     
- **File naming requirements:**
  - **Paired-end data:** `<taxon>_1.fastq(.gz)` + `<taxon>_2.fastq(.gz)`
  - **Single-end data:** `<taxon>.fastq(.gz)`
- **Note:** Taxon names must match entries in `My_Spname.txt` within the input directory.

#### (2) Stages and processes control
```
-skip_stage <STR>                    Skip specific stages (Format: "0123" or "012")
                                     0="HybSuite checking" 1="Stage 1", 2="Stage 2", 3="Stage 3", 4="Stage 4"
```
 - **Purpose:** Use `-skip_stage` to skip stages that have already been completed.
 - **Usage:** Specify the stages to skip by including their corresponding numbers (e.g., "023" skips stages 0, 2, and 3).
 - Before executing stages 1-4, HybSuite performs dependency checks, input file validation, and parameter verification. Include `0` in `-skip_stage` to bypass this step.

```
-skip_genetree_for_coalescent <STR>  Whether to skip constructing single-gene trees for ASTRAL/wASTRAL when running stage 5
                                     TRUE="Skip", FALSE="NO skipping"
```
 - We also offer option `-skip_genetree_for_coalescent` to avoid rebuilding single-gene trees if they were previously generated and you only need to update results with new parameters.
 - This option is useful when re-running HybSuite for coalescent-based tree inference without repeating the gene tree construction step.

#### (3) Threads control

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
 - **Example command:** (`[necessary_parameters]` include `-i`, `-o`, `-t`, which have been discussed below)
```
bash HybSuite.sh full_pipeline \
[necessary_parameters] \
-nt 8
```

#### (4) Parallel Sample Processing
```
-process <INT|all>                   Number of samples to run in parallel (Default: 1)                                                                                                                                  
                                     "all" means running all samples concurrently (be cautious to set this option)                                                                                                                                 
```
 - **Purpose:** Use `-process` to control the number of samples processed simultaneously, improving efficiency.
 - **Example use case:** Download multiple raw data files from NCBI in a single batch instead of sequentially.
 - **Caution:** Setting `-process all` will process all samples in parallel, which may heavily strain server resources.
 - **Example command:**
```
bash HybSuite.sh full_pipeline \
[necessary_parameters] \
-process 8
```

#### (5) Filtering strategies control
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

#### (6) Orthology inference methods control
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

#### (7) Phylogenetic trees inference control
```
-tree <1-5|all>                      Tree-building methods:
                                     1=IQ-TREE, 2=RAxML, 3=RAxML-NG, 4=ASTRAL-III, 5=wASTRAL
```
 - **Purpose:** Use `-tree` to specify the software for phylogenetic tree reconstruction in stage 5.
 - **Example:** `-tree 134` applies IQ-TREE, RAxML-NG, and ASTRAL-III.

```
-run_modeltest_ng <TRUE/FALSE>       Whether to run ModelTest-NG (Default: TRUE)
```
 - **Purpose:** For concatenation-based approaches, HybSuite uses [ModelTest-NG](https://academic.oup.com/mbe/article/37/1/291/5552155) to select the best-fit model based on the corrected Akaike Information Criterion (AICc).
 - **Bypass ModelTest-NG:** Set `-run_modeltest_ng FALSE` to rely on:
    - IQ-TREE: Automatically selects the best-fit model using the `-M` option.
    - RAxML-NG: Automatically selects the best-fit model using the `--model` parameter.
    - RAxML: Requires specifying a model using the -raxml_m option (default: GTRGAMMA).

```
-run_sortadate <TRUE/FALSE>          Whether to run SortaDate (Default: TRUE)
-sortadate_genes_num <INT>           The number of best genes selected by Sortadate (Default: 25)
 ```
 - **Purpose:** By default, all gene tree alignments are concatenated into a supermatrix for branch length recalculation (`-f e` in RAxML).
 - **SortaDate:** Set `-run_sortadate TRUE` to select alignments with:
    - Highest taxon sampling.
    - Most consistent root-to-tip distances.
    - Least topological conflict with species trees.
 - **Output:** The selected alignments are concatenated into a supermatrix for branch length recalculation.

#### (8) Other Recommended Options
```
-log_mode <str>                      Logging verbosity [simple|cmd|full] (Default: cmd)
```
 - **Purpose:** Use -log_mode to adjust the verbosity of logfile output.
 - **Options:**
    - `simple`: Logfiles contain only key information.
    - `cmd`: Logfiles contain key information, and a separate file records all commands used by HybSuite-wrapped tools.
    - `full`: Logfiles contain detailed information, and a separate file records all commands used by HybSuite-wrapped tools.
 - **Recommendation:** Use `cmd` (default) for a balance of key information, low memory usage, and command reproducibility.







