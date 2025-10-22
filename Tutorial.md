# Welcome to HybSuite Tutorial!

This guide will help you prepare input files, configure parameters, and run the HybSuite pipeline.

* [1. Prepare your input files](#1-prepare-your-input-files)
  * [(1) The sample list file](#1-the-sample-list-file-specified-by--input_list-or--i)
  * [(2) The directory containing sequence files](#2-the-directory-containing-sequence-files-specified-by--input_data)
  * [(3) The target sequence file](#3-the-target-sequence-file)
* [2. Construct your command](#2-construct-your-command)
  * [(1) Command mode](#1-command-mode)
  * [(2) Available subcommands](#2-available-subcommands)
* [3. Configure parameters and run the pipeline](#3-configure-your-parameters)
  * [HybSuite checking](#hybsuite-checking)
  * [Run `hybsuite stage1`](#run-hybsuite-stage1)
  * [Run `hybsuite stage2`](#run-hybsuite-stage2)
  * [Run `hybsuite stage3`](#run-hybsuite-stage3)
  * [Run `hybsuite stage4`](#run-hybsuite-stage4)
  * [Run `hybsuite full_pipeline`](#hybsuite-full_pipeline)
  * [Additional tips](#additional-tips)
---
## 1. Prepare your input files
> [!TIP]
> The HybSuite pipeline requires **three main inputs**, including:    
> - (1) a sample list file   
> - (2) a directory containing sequence files (raw NGS data and pre-assembled sequences)  
> - (3) a target sequence file   
### **(1) The sample list file** (specified by **`-input_list` or `-i`**)
This file should document sample names along with their corresponding sequence types identifiers (seperated by `\t`). HybSuite pipeline supports three input sequence types:
    
#### **Type1: public raw reads from NCBI SRA**     

To download NGS raw reads from NCBI for phylogenetic analysis, you should:

Format the sample list file as:

- Row 1: Sample names
- Row 2: Corresponding accession numbers

(Tab-delimited, one sample per column)

```
Taxon1	SRR...
Taxon2	SRR...
...
```
<br>

#### **Type2: user-provided raw reads**

To prepare existing samples' NGS raw reads as input, you should:

**1. Format the sample list file as:**

- Row 1: Sample names
- Row 2: Character `A`

(Tab-delimited, one sample per column)

```
Taxon3	A
Taxon4	A
...
```

**2. Place the raw data files (paired-end/single-end, `FASTQ` or `FASTQ.GZ` format) with corresponding names in the `-input_data` directory** (see naming rules [here](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Tutorial#2-the-directory-containing-sequence-files-specified-by--input_data) ).

<br>

#### **Type3: pre-assembled sequences**

To prepare pre-assembled sequences as input, you should:

**1. Format the sample list file as:**

- Row 1: Sample names
- Row 2: Character `B`

(Tab-delimited, one sample per column)
```
Taxon5	B
Taxon6	B
...
```
**2. Place the corresponding pre-assembled sequence files in the `-input_data` directory** (see naming rules [here](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Tutorial#2-the-directory-containing-sequence-files-specified-by--input_data).

---

### Combine sequence types together

To include multiple sequence types showed above as pipeline inputs, just combine all entries into the sample list file:
```
Taxon1	SRR...
Taxon2	SRR...
Taxon3	A
Taxon4	A
Taxon5	B
Taxon6	B
```

### Outgroup Specification
Required for stages 3-4 (orthology inference & trees inference):

Add row 3 to your sample list: Mark outgroups with chracters `Outgroup` (tab-separated).
Example (Outgroup = Taxon5):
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
Required if:

Your sample list includes existing raw reads or pre-assembled sequences.     

#### 1. Naming rules for existing raw reads files in `-input_data` directory:

If `<Taxon>` is listed in the sample list file, its raw data file should be named as follows:    
- **Paired-end data:** `<Taxon>_1.<suffix>` + `<Taxon>_2.<suffix>`   
- **Single-end data:** `<Taxon>.<suffix>`
> [!TIP] 
> - **Both paired-end and single-end data are supported.**     
> - **Supported `<suffix>`:** `.fq.gz`, `.fq`, `.fastq.gz`, or `.fastq`.    

> [!NOTE]      
> Filenames must exactly match the sample names in your list. Mismatches will cause errors.                

#### 2. Naming rules for pre-assembled sequences in `-input_data` directory:
If `<Taxon>` is listed in the sample list file, its pre-assembled sequence file should be named as follows:
- `<Taxon>.fasta`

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

## 2. Construct your command
### (1) Command mode

**For conda version:**
```bash
hybsuite <subcommand> [options] ...
```

**For local version:**
```bash
bash <path to HybSuite.sh> <subcommand> [options] ...
```

### (2) Available subcommands

HybSuite provides modular subcommands for flexible workflow execution:

#### **Run individual stages:**
```bash
hybsuite stage1 [options]...    # run Stage 1: NGS dataset construction
hybsuite stage2 [options]...    # run Stage 2: Data assembly and filtering
hybsuite stage3 [options]...    # run Stage 3: Paralog handling
hybsuite stage4 [options]...    # run Stage 4: Species tree inference
```

#### **Run the complete pipeline:**
```bash
hybsuite full_pipeline [options]...    # Execute stages 1-4 in one go
```

#### **Retrieve results:**
After completing the pipeline, retrieve key output files:
```bash
hybsuite retrieve_results -i <output_dir> -o <results_dir>
```
This subcommand collects all final trees and summary statistics from the HybSuite comprehensive output directory.

> [!TIP]
> Use `hybsuite <subcommand> --help` or refer to the [Full pipeline parameters](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Full-pipeline-parameters) to view detailed parameters for each subcommand.
---
## 3. Configure your parameters

This section guides you through running each stage sequentially and how to configure related parameters.

Suppose you have prepared all the required input files including [**the sample list file**](#1-the-sample-list-file-specified-by--input_list-or--i), [**the directory containing user-provided sequence files**](#2-the-directory-containing-sequence-files-specified-by--input_data), and [**the target sequence file**](#3-the-target-sequence-file) in the correct formats described above, then you can keep forward and run each stage sequentially or the full pipeline in one go.

---

### HybSuite checking

Before running each stage or the entire pipeline, HybSuite automatically checks all dependencies, configured parameters, and sample information.
If any invalid parameters or incorrectly formatted input files are detected, the program notifies you and exits.

After the checks, the program prompts you to confirm whether to proceed with running HybSuite (`y`) or not (`n`).

To skip checking, specify `-check` as `FALSE` when running the pipeline.

---

### Run `hybsuite stage1`

**Purpose:** running `HybSuite Stage 1: "NGS dataset construction"`: download public raw reads, integrate user-provided data, and perform adapter trimming.

#### **Step 1: Configure mandatory parameters**

The following parameters must be specified when running `hybsuite stage1` (failing to do so will cause HybSuite to exit during execution):

**(1) Configure input file parameters:**
- **`-input_list <FILE>`**     
Specify the sample list file (as described in the section [(1) The sample list file](#1-the-sample-list-file-specified-by--input_list-or--i))     
- **`-input_data <DIR>`**     
Specify the directory including all user-provided raw reads and pre-assembled sequences (no need to specify this option if the sample names of user-provided raw reads and pre-assembled sequences are not included in the sample list file).     

**(2) Configure output file parameters:**
- **`-output_dir <DIR>`**     
Specify the directory for storing HybSuite’s comprehensive output files. It is recommended to set this option to the same directory for convenience in later stages, though different directories can also be used.

#### **Step 2: Configure essential parameters**

The following parameters are essential for running this stage, you'd better check whether to configure depending on your dataset.

- **`-nt <NUM|AUTO>`**      
Specify the number of threads used in running Stage 1 (Default: `1`, `AUTO` can be specified to automatically determine the currently recommended threads number for your system).     
- **`process <NUM|AUTO>`**     
Specify the number of parallel sample processing (Default: `1`). This involves the steps **"raw read downloading" and "adapter trimming"** in Stage 1.     
- **`-sra_maxsize <?GB>`**     
Specify the maximum SRA file size to download (Default: `20GB`). If the size of targeted raw read files to download from NCBI is larger than this value, downloading process will be stopped and skipped. 
- **`-NGS_dir <DIR>`**     
Specify the output directory containing raw and cleaned reads files (Default: `<output_dir>/NGS_dataset` (`<output_dir>` is specified by `-output_dir`))

#### **Step 3: Configure other parameters** 

See the [Parameters for `running hybsuite stage1`](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Full-pipeline-parameters#parameters-for-running-hybsuite-stage1) for more customizable settings.

**Example command:**
```bash
# common running mode:
hybsuite stage1 -input_list <FILE> -input_data <DIR> -output_dir <DIR> -nt <NUM>or<AUTO> -process <NUM>

# command for our example datset (Angiosperms353) (8 threads; 5 in parallel)
cd <Path_to_"HybSuite-master/example_datasets/Angiosperms353/">
hybsuite stage1 -input_list Input_list.txt ./-input_data ./Input_data -output_dir ./Output -nt 8 -process 5
```

---

### Run `hybsuite stage2`

#### **Purpose**
Run `HybSuite Stage 2: "Data assembly and paralog retrieval"`: assemble reads using HybPiper, retrieve paralog sequences, and filter paralog sequences by length, sample and locus coverage.

#### **Step 1: Configure mandatory parameters**    
**(1) Configure input file parameters**    
- **`-input_list <FILE>`**      
Sample list file (same as stage 1) [here](#1-the-sample-list-file-specified-by--input_list-or--i)) to check.     
- **`-NGS_dir <DIR>`**       
NGS dataset outputted in stage 1. (default: `<output_dir>/NGS_dataset`)      
- **`-input_data <DIR>`**     
The same parameter as specified in Stage 1.    
This option is required only when pre-assembled sequences are provided as input.      
- **`-t <FILE>`**     
Target sequence file in HybPiper format.     

> [!TIP]    
> If you have existing cleaned read files, you can place them in the directory specified by `-NGS_dir`:      
> For example, if you have `<taxon1>`'s clean data (pair-ended) and `<taxon2>`'s clean data (single-ended), you can place them with corresponding file names:     
> HybSuite will skip processing the samples with existing data in the directory `<NGS_dir>/03-My_clean_data`.    
```
<NGS_dir>/
├──01-Downloaded_raw_data
├──02-Downloaded_clean_data
└──03-My_clean_data
    ├──<taxon1>_1_clean.paired.fq.gz
    ├──<taxon1>_2_clean.paired.fq.gz
    └──<taxon2>_clean.paired.fq.gz
```

**(2) Configure output file parameters**
- **`-output_dir <DIR>`**     
Specify the directory for storing HybSuite’s comprehensive output files. It is recommended to set this option to the same directory for convenience in later stages, though different directories can also be used.     
- **`-eas_dir <DIR>`**       
Specify the directory containing existing assembled sequences (one sample per subdirectory) generated via `hybpiper assemble`. (default: `<output_dir>/NGS_dataset`)
Specify the output directory for storing assembled results (one sample per subdirectory) generated by `hybpiper assemble` (see [HybPiper manual](https://github.com/mossmatters/HybPiper/wiki/Results-and-output-files#10-hybpiper-assemble)). (default: `<output_dir>/NGS_dataset`)
> [!TIP]    
> If you already have assembled results generated by hybpiper assemble (one sample per subdirectory), you can place them in a directory and specify it with `-eas_dir`. HybSuite will automatically skip these samples during the data assembly stage.    
> For example, if you have assembled sequences for `<taxon1>` and `<taxon2>`, create a directory containing two subdirectories named `<taxon1>` and `<taxon2>`, and set this directory as the `-eas_dir`. Then, include `<taxon1>` and `<taxon2>` in your `<input_list>` (specified by `-input_list`).

#### **Step 2: Configure essential parameters**

The following parameters are essential for running this stage, you'd better check whether to configure depending on your dataset.     

**(1) Configure thread and parallel parameters:**
- **`-nt <NUM|AUTO>`**     
Specify the number of threads used in running Stage 1 (Default: `1`, `AUTO` can be specified to automatically determine the currently recommended threads number for your system).     
- **`process <NUM>`**     
Specify the number of parallel sample processing (Default: `1`). This involves the steps **"data assembly"** in Stage 1.     
- **`-eas_dir <DIR>`**     
Specify existing assembled data to skip redundant assembly.     

**(2) Configure paralog sequence filtering parameters:**
- **`-seqs_min_sample_coverage <NUM:0-1>`**     
Specify the minimum sample coverage of recovered loci. Loci with sample coverage below this threshold are removed. (default: 0)     
- **`-seqs_min_locus_coverage <NUM:0-1>`**    
Specify the minimum locus coverage of samples. Samples with locus coverage below this threshold are removed. (default: 0)     
- **`-seqs_min_length <NUM>`**       
Specify the minimum sequence length for filtering paralog sequences. Sequences shorter than this threshold are removed. (default: 0)     
- **`-seqs_mean_length_ratio <NUM:0-1>`**        
Specify the minimum length ratio relative to the mean length of target sequences. Sequences with a length ratio below this threshold are removed. (default: 0)     
- **`-seqs_max_length_ratio <NUM:0-1>`**     
Specify the minimum length ratio relative to the maximum length of target sequences. Sequences with a length ratio below this threshold are removed. (default: 0)     
- **`-seqs_min_length_ratio <NUM:0-1>`**       
Specify the minimum length ratio relative to the minimum length of target sequences. Sequences with a length ratio below this threshold are removed. (default: 0)     

**(3) Configure parameters related to `hybpiper assemble`**     
- **`-hybpiper_mapping_tool <blast|diamond>`**         
Specify the read mapping tool used in data assembly via `hybpiper assemble`. (default: blast)    
- **`-hybpiper_mapping_tool` `<TRUE|FALSE>`**     
Specify whether to check chimeric contigs (default: TRUE)    

#### **Example command**
```bash
# Recommended command mode
hybsuite stage2 \
  -input_list <FILE> \
  -NGS_dir <DIR> \
  -t <FILE> \
  -output_dir <DIR> \
  -seqs_min_length <NUM> \
  -seqs_min_sample_coverage <NUM> \
  -nt <NUM> -process <NUM>

# Command for the example dataset (Angiosperms353)
hybsuite stage2 \
  -input_list ./Input_list.txt \
  -NGS_dir ./NGS_dataset \
  -t ./Target_file_Angiosperm353.fasta \
  -output_dir ./Output \
  -seqs_min_length 100 \
  -seqs_min_sample_coverage 0.1 \
  -nt 8 -process 5
```

---

### Run `hybsuite stage3`

**Purpose**
Run `HybSuite Stage 3: "Paralog handling"`: optionally apply seven paralog-handling methods to infer orthology groups and generate final alignments for species tree inference.

#### **Step 1: Configure mandatory parameters:**

**(1) Configure input file parameters**
- **`-input_list <FILE>`**      
Sample list file (same as stage 1) [here](#1-the-sample-list-file-specified-by--input_list-or--i)) to check.     
- **`-eas_dir <DIR>`**       
Directory containing assembled sequences (one sample per subdirectory) generated by `hybpiper assemble` (see [HybPiper manual](https://github.com/mossmatters/HybPiper/wiki/Results-and-output-files#10-hybpiper-assemble)) in Stage 2 or provided by users. (default: `<output_dir>/NGS_dataset`)   
- **`-paralogs_dir <DIR>`**     
Directory containing all paralog sequences generated in Stage 2 or provided by users.
If Stage 2 has been executed, set this parameter to `<output_dir>/02-All_paralogs/03-Filtered_paralogs`,
where `<output_dir>` refers to the comprehensive output directory specified by `-output_dir`.
(default: None)
- **`-input_data <DIR>`**     
The same parameter as specified in Stage 1.    
This option is required only when pre-assembled sequences are provided as input and the "HRS" or "RLWP" methods are selected.      
- **`-t <FILE>`**     
Target sequence file in HybPiper format.

**(2) Configure output file parameters**
- **`-output_dir <DIR>`**     
Specify the directory for storing HybSuite’s comprehensive output files. It is recommended to set this option to the same directory for convenience in later stages, though different directories can also be used.

#### **Step 2: Configure essential parameters:**

```bash
-PH <1-7|a|b|all>       # Paralog handling methods (Default: 1a)
                        # 1=HRS, 2=RLWP, 3=LS, 4=MI, 5=MO, 6=RT, 7=1to1
                        # a=PhyloPyPruner, b=ParaGone
-nt <INT|AUTO>          # Thread setting
-process <INT|all>      # Parallel processing
```

**Filtering parameters:**
```bash
-seqs_min_length <INT>  # Minimum HRS/RLWP sequence length (Default: 0)
-aln_min_length <INT>   # Minimum alignment length (Default: 4)
-aln_min_sample <INT>   # Minimum sample number per alignment (Default: 0)
```

**Gene tree and alignment parameters:**
```bash
-gene_tree <1/2>        # Gene tree builder: 1=IQ-TREE, 2=FastTree (Default: 1)
-gene_tree_bb <INT>     # Bootstrap value (Default: 1000)
-trim_tool <1/2>        # Trimming tool: 1=trimAl, 2=HMMCleaner (Default: 1)
```

**Optional parameters:**
- `-prefix <STRING>`: Output file prefix (Default: HybSuite)
- `-replace_n <TRUE/FALSE>`: Replace ambiguous characters with gaps (Default: FALSE)
- Tool-specific parameters for PhyloPyPruner, ParaGone, MAFFT, trimAl, etc.

**Example command:**
```bash
# Recommended command
hybsuite stage3 \
  -input_list <FILE> \
  -eas_dir ./01-Assembled_data \
  -paralogs_dir ./02-All_paralogs/03-Filtered_paralogs \
  -t <FILE> \
  -output_dir <DIR> \
  -PH 1234567a \  # this option can be determined by your data size, time schedule, but still suggested to try all methods, including "4567b" with ParaGone
  -nt 8 -process 5

# Command for the example dataset (Angiosperms353)
hybsuite stage3 \
  -input_list ./Input_list.txt \
  -eas_dir ./01-Assembled_data \
  -paralogs_dir ./02-All_paralogs/03-Filtered_paralogs \
  -t Target_file_Angiosperm353.fasta \
  -output_dir ./Output \
  -PH 1234567a \
  -mafft_algorithm linsi \
  -nt 8 -process 5
```

---

### Run `hybsuite stage4`

**Purpose**
Run `HybSuite Stage4: "Species tree inference"`: infer species trees using concatenation-based and/or coalescent-based approaches.

#### **Step 1: Configure mandatory parameters:**


```bash
-input_list <FILE>      # Sample list file (with outgroup specified)
-aln_dir <DIR>          # Final alignments from stage 3
-output_dir <DIR>       # Output directory
```

**Essential parameters:**
```bash
-PH <1-7|a|b|all>       # Select alignments from specific paralog-handling methods
-sp_tree <1-6|all>      # Species tree methods (Default: 1)
                        # 1=IQ-TREE, 2=RAxML, 3=RAxML-NG
                        # 4=ASTRAL-IV, 5=wASTRAL, 6=ASTRAL-Pro
-nt <INT|AUTO>          # Thread setting
```

**Gene tree parameters (for coalescent methods):**
```bash
-gene_tree <1/2>        # Gene tree builder (Default: 1)
-gene_tree_bb <INT>     # Bootstrap value (Default: 1000)
-collapse_threshold <VALUE>  # Collapse weakly supported branches (Default: 0)
```

**Concatenation parameters:**
```bash
-run_modeltest_ng <TRUE/FALSE>  # Run ModelTest-NG (Default: TRUE)
-iqtree_bb <INT>                # IQ-TREE bootstrap replicates (Default: 1000)
-iqtree_partition <TRUE/FALSE>  # Use partition models (Default: TRUE)
```

**Coalescent parameters:**
```bash
-astral_r <INT>         # ASTRAL-IV search rounds (Default: 4)
-wastral_mode <1-4>     # wASTRAL weighting mode (Default: 1)
-run_phyparts <TRUE/FALSE>  # Run PhyParts analysis (Default: TRUE)
```

**Example command:**
```bash
# Concatenation approach (IQ-TREE)
hybsuite stage4 \
  -input_list <FILE> \
  -aln_dir <output_dir>/06-Final_alignments \
  -output_dir <DIR> \
  -PH 1234567a \
  -sp_tree 1 \
  -nt 8

# Coalescent approach (ASTRAL-IV)
hybsuite stage4 \
  -input_list sample_list.txt \
  -aln_dir <output_dir>/06-Final_alignments\
  -output_dir <DIR> \
  -PH 1a \
  -sp_tree 4 \
  -run_phyparts TRUE \
  -nt 8 -process 5
```

---

## 4. Run the full pipeline in a single command

### `hybsuite full_pipeline`

**Purpose:** running stages 1-4 sequentially in a single command.

> [!NOTE]
> Running the full pipeline with a single command is convenient, but it can also be risky if intermediate outputs aren’t carefully checked.
> Therefore, We recommend running each stage separately first to review the results and understand the workflow before using this "one-to-end" execution.

**Mandatory parameters:**
```bash
-input_list <FILE>      # Sample list file
-t <FILE>               # Target file
-output_dir <DIR>       # Output directory
```
> `-input_data` is required when including user-provided data.

**Essential parameters:**
```bash
-PH <1-7|a|b|all>       # Paralog handling methods (Default: 1a)
-sp_tree <1-6|all>      # Species tree inference methods (Default: 1)
-nt <INT|AUTO>          # Global thread setting (Default: 1)
-process <INT|all>      # Parallel processing (Default: 1)
```

**Workflow control parameters:**
```bash
-skip_stage <1|12|123>  # Skip completed stages (Default: none)
-run_to_stage <1|2|3>   # Stop at specific stage (Default: run all)
```

**Stage-specific parameters:**
- All filtering, threading, and tool-specific parameters from stages 1-4 are available
- Use `-NGS_dir` and `-eas_dir` to leverage existing data

**Example command:**
```bash
# Complete pipeline with all paralog-handling methods
hybsuite full_pipeline \
  -input_list sample_list.txt \
  -input_data Input_data \
  -t Angiosperms353.fasta \
  -output_dir ./ \
  -PH 1234567ab \
  -sp_tree 12345 \
  -seqs_min_length 100 \
  -aln_min_sample 4 \
  -nt AUTO -process 10

# Pipeline with existing NGS data, skip stage 1
hybsuite full_pipeline \
  -input_list sample_list.txt \
  -NGS_dir ./NGS_dataset \
  -t Angiosperms353.fasta \
  -output_dir ./ \
  -skip_stage 1 \
  -PH 1a \
  -sp_tree 14 \
  -nt 8 -process 5
```

---

### Additional tips

**Logging control:**
```bash
-log_mode <simple|cmd|full>  # Logging verbosity (Default: cmd)
```
- `simple`: Key information only
- `cmd`: Key information + command history
- `full`: Detailed logs + command history

**Recommended workflow:**
1. Start with default parameters and a subset of samples
2. Review output quality and adjust filtering thresholds
3. Scale up to full dataset with optimized parameters
4. Use `-NGS_dir` and `-eas_dir` to avoid redundant computations when re-running