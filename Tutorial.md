# Welcome to the HybSuite Tutorial!
* [1. HybSuite Pipeline Input](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Tutorial#1-hybsuite-pipeline-input)
* [2. HybSuite Command Usages](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Tutorial#2-hybsuite-command-usages)
* [3. Configuring HybSuite Parameters](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Tutorial#3-configuring-hybsuite-parameters)

## 1. HybSuite Pipeline Input
### The input folder (necessary)
Containing necessary input `.txt` files.     
Textfiles in the following should be optionally or necessarily provided in the input folder. The absolute path to the input folder (`<input_directory>`) needs to be specified by the parameter `-i` and the structure of the input folder should be:    
```
<input_directory>/
├── SRR_Spname.txt (optional)
├── My_Spname.txt (optional)
└── Outgroup.txt (necessary)
```  

#### **(1) Species names lists for two sources of raw reads**       

The user can optionally provide at least one of the **two following types of species name lists** for two sources of raw reads in the `<input directory>` specified by `-i`:     
    
  - **Type1: `SRR_Spname.txt`** (optional)     
  A list of SRA accession numbers (typically starting with SRR or ERR) and their corresponding species names.    
  > **Note:** If the user want to use raw data from NCBI, this txtfile should be provided, named `SRR_Spname.txt`, and placed in the `<input directory>`.
  > Do not change the name of this txtfile in the `<input directory>` when running HybSuite!     
  > **Format:** The first column contains the **SRA accession number**, and the second column contains **the corresponding species name** (**tab-separated**).    
```
SRA_taxon1_id	taxon1
SRA_taxon2_id	taxon2
SRA_taxon3_id	taxon3
```
  - **Type2: `My_Spname.txt`** (optional)     
  A list of species names with existing raw data in your local directory.
  > **Note:** If the user want to use existing raw data, this txtfile should be provided, named `My_Spname.txt`, and placed in the `<input directory>`.
  > Do not change the filename of `My_Spname.txt` in the `<input directory>` when running HybSuite!    
  > **Format:** One species name per line, matching a raw data file (in **fastq** or **fastq.gz** format) located in the directory specified by the `-my_raw_data` option. **Both paired-end and single-end data are allowed**. 
```
taxon1
taxon2
taxon3
```  

#### **(2) Outgroup names list** (necessary)   
The outgroup species names in this analysis.  
  - **File**: **`Outgroup.txt`** (the number of outgroups is not limited).     
  > **Note:** Outgroup names in `Outgroup.txt` should exist in the `SRR_Spname.txt` or `My_Spname.txt`.    
  > **Format:** One species name per line.     
```
taxon1
```
---
### Existing raw reads (optional)
If `My_Spname.txt` is provided in the `<input directory>`, the user should specify the local directory of the raw data in fastq/fastq.gz format with the option `-my_raw_data`     
> **Note:** Every raw data file's name (without suffix) should correspond with the species name in `My_Spname.txt`. **Paired-end and single-end data are both allowed**.    
> For example, if the species `Rosa_chinensis` exists in `My_Spname.txt`, the filename of its existing raw data should be:    
> - for **paired-end data**: `Rosa_chinensis_1.fq.gz` and `Rosa_chinensis_2.fq.gz`     
> - for **single-end data**: `Rosa_chinensis.fq.gz`
> - The suffix can be **`fq.gz` or `.fq` or `.fastq.gz` or `.fastq`.**    
---
### Target sequences (necessary)
- The required format of target sequences file is nearly as the same as the one for [HybPiper](https://github.com/mossmatters/HybPiper).      
- The only one different thing is that as for the target sequence file for Hybsuite, the gene name for a target sequence of should be placed immediately after the final hyphen (`-`) in the line, as shown in the `Reference.fasta` for [the test dataset](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Test-dataset#1-files-in-input):
- You can check more details [here](https://github.com/mossmatters/HybPiper#target-sequences) to edit your target file.
      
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

## 2. HybSuite Command Usages
The HybSuite pipeline consists of five sequential stages. To execute the pipeline up to a specific stage, use the corresponding subcommand as follows:   

### Full Pipeline Execution
To run the entire pipeline:
```  
bash HybSuite.sh --full_pipeline [options]...
```

### Partial Pipeline Execution
To run the pipeline up to a specific stage, use the following subcommands:   
#### (1) Run until finishing stage 1
```  
bash HybSuite.sh --run_to_stage1 [options]...
```

#### (2) Run until finishing stage 1-2
```
bash HybSuite.sh --run_to_stage2 [options]...
```

#### (3) Run until finishing stage 1-3
```
bash HybSuite.sh --run_to_stage3 [options]...
```

#### (4) Run until finishing stage 1-4
```
bash HybSuite.sh --run_to_stage4 [options]...
```
---
## 3. Configuring HybSuite Parameters
In order to obtain high-quality phylogenomics results, HybSuite offers around 100 parameters to self-define your bioinformatic process. So before running HybSuite, please make sure that you choose correct and needed options and specify correct arguments for your options.     

### a. Necessary parameteres    
When running HybSuite, the following parameters must be specified:  (if no, HybSuite will exit in the process)  
```
-i <DIR>                             Absolute path to <input_directory>                                                                                                                                
-o <DIR>                             Absolute path to <output_directory> (Default: <input_dir>/HybSuite_results)                                                                                                              
-t <FILE>                            Absolute path to the target file for data assembly
-conda1 <ENV>                        Conda environment for main tools
```
 - The option `-i` should be provided and specified with the absolute path to the <input_directory>. (what is <input_directory>? see the contents discussed above [here](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Tutorial#the-input-folder-necessary))
 - The option `-o` should be provided and specified with the absolute path to the <output_directory>. All of the results and output files will be saved in this directory. More details about the output files and folders can be found [here](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Results-and-output-files).
 - If you choose to run until at least stage 2 (using all subcommands except for `--run_to_stage1`), the option `-t` should be provided and specified with the absolute path to the target file.
 - Besides, `-conda1` option must be provided to specify with the `<conda1_environment_name>`. (if you choose to use ParaGone in the process, please offer the conda environment name `<conda1_environment_name>` with the option `-conda2`)

 - Example for runnning code:
```
bash HybSuite.sh --full_pipeline \
-i <input_directory> \
-o <output_directory> \
-t <target_file> \
-conda1 <conda1_environment_name>
```

### b. Key parameteres   

#### (1) Thread control

```
=== Global Thread Control ===
  -nt <INT|AUTO>                       Global thread setting (Default: AUTO)
``` 
 - Option `-nt` can be provided and specified to set the global thread number for running HybSuite. If this option is specified with `AUTO`, HybSuite will detect and use the most recommended thread number of your server for running HybSuite.

```
=== Wrapped Softwares Thread Control ===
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
 - These options above can be provided and specified to set the thread number for running wrapped softwares in HybSuite.
 - Example for runnning code: ([necessary parameters] include `-i`, `-o`, `-t`, `-conda1`, which have been discussed below)
```
bash HybSuite.sh --full_pipeline \
[necessary parameters] \
-nt 8
```

#### (2) Number of samples to run in parallel
```
=== Number of samples to run in parallel ===
  -process <INT|all>                   Number of samples to run in parallel (Default: 1)                                                                                                                                  
                                       "all" means running all samples concurrently (be cautious to set this option)                                                                                                                                 
```
 - Option `-process` can be provided and specified to set the number of samples to run in parallel (for example, downloading one or more raw data files from NCBI in one batch rather than downloading data one by one in a conventional loop), which can improve the running efficiency. 
 - If this option is specified with `all`, HybSuite will run all of the samples in parallel (this will lead to a strain on the server's computing resources, please be cautious about choosing it).
 - Example for runnning code: ([necessary parameters] include `-i`, `-o`, `-t`, `-conda1`, which have been discussed below)
```
bash HybSuite.sh --full_pipeline \
[necessary parameters] \
-process 8
```

#### (3) Stages control
```
=== Stages control ===
  -skip_stage <STR>                    Skip specific stages (Format: "0123" or "012")
                                       0="HybSuite checking" 1="Stage 1", 2="Stage 2", 3="Stage 3", 4="Stage 4"
```
 - To skip the stages that have already been run, option `-skip_stage` can be specified.
 - Before running the stage 1-4, HybSuite will check dependencies, input files and your option settings, using `-skip_stage 0` can skip the checking stage.
 - You can also skip other stages by adding the corresponding numbers to the argument for this option.

### (4) Orthology inference method control
```
=== Orthology Inference Method Control ===
  -OI <1-7|a|b|all>                    Ortholog inference methods: (one or more of them can be chosen)
                                       1=HRS, 2=RAPP, 3=LS, 4=MI, 5=MO, 6=RT, 7=1to1
                                       a=PhyloPyPruner, b=ParaGone (Default: 1)
```
 - 