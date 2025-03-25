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

#### **(1) Species name lists for two sources of raw reads**       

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
In order to obtain high-quality phylogenomics results, HybSuite offers around 100 parameters to self-define your bioinformatic process. So before running HybSuite, please make sure that you have chosen correct and needed options and specify correct arguments for your options.     

### a. Necessary parameters    
When running HybSuite, the following parameters must be specified:  (if no, HybSuite will exit in the process)  
```
-i <DIR>                             Absolute path to <input_directory>                                                                                                                                
-o <DIR>                             Absolute path to <output_directory> (Default: <input_dir>/HybSuite_results)                                                                                                              
-t <FILE>                            Absolute path to the target file for data assembly
-conda1 <ENV>                        Conda environment for main tools
```
 - The option `-i` must be provided and specified with the absolute path to the <input_directory>. (what is <input_directory>? see the contents discussed above [here](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Tutorial#the-input-folder-necessary))
 - The option `-o` must be provided and specified with the absolute path to the <output_directory>. All of the results and output files will be saved in this directory. More details about the output files and folders can be found [here](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Results-and-output-files).
 - The option `-t` must be provided and specified with the absolute path to the target file if you choose to run until at least stage 2 (using all subcommands except for `--run_to_stage1`).   
 - The option `-conda1` must be provided to specify with the `<conda1_environment_name>`. (if you choose to use ParaGone in the process, please offer the conda environment name `<conda1_environment_name>` with the option `-conda2`)

 - Example for runnning code:
```
bash HybSuite.sh --full_pipeline \
-i <input_directory> \
-o <output_directory> \
-t <target_file> \
-conda1 <conda1_environment_name>
```

### b. Key parameteres   

#### (1) Input data   

```
-my_raw_data <DIR>                   Directory containing user-provided raw data
```
- If you have your own raw data in your server, option `-my_raw_data` must be provided and specified to set the absolute path to the directory containing user-provided raw data in FASTQ or FASTQ.GZ format and meanwhile, record the corresponding sample names in `My_Spname.txt` in the `<input_directory>`. The filenames in the directory specified by `-my_raw_data` should be: (`<taxon>` is the samples names in `My_Spname.txt`)     
  - **Paired-end:** `<taxon>_1.fastq` + `<taxon>_2.fastq` or `<taxon>_1.fq.gz` + `<taxon>_2.fq.gz`    
  - **Single-end:** `<taxon>.fastq` or `<taxon>.fq.gz`

```
-other_seqs <DIR>                    Additional sequences directory (e.g. PAFTOL data)
```
- If you tend to add additional sequences to your dataset, option `-other_seqs` can be provided to set the absolute path to the directory containing prepared sequence files in FASTA format. Additional sequences can be ones downloaded from public platform such as [PAFTOL](https://www.kew.org/science/our-science/projects/plant-and-fungal-trees-of-life), [NCBI](https://www.ncbi.nlm.nih.gov/) and others, or assembled and retrieved via other tools such as [aTRAM](https://github.com/juliema/aTRAM) and [HybPhyloMaker](https://github.com/tomas-fer/HybPhyloMaker). The sequence files in the directory should be named as `<taxon>.fasta`. And the format of your sequence files should be one of the two in the following.
  - **Format 1:** The annotation line for each sequence should be `><locus_name> ...`. `<locus_name>` is the locus name of the sequence, `...` means arbitrary characters. `<locus_name>` should be in the beginning of the row, just after `>`, followed by a space bar, separated from the rest of the content.
  > For example, the sequence file showed below is downloaded from PAFTOL(https://www.kew.org/science/our-science/projects/plant-and-fungal-trees-of-life), including 353 loci of one species in our dataset. In this file, the locus names are `4848`, `6119`, `5333` ... , which located after `>`. 
```
>4848 Gene_Name:ARC6_2 Species:Elaeagnus_pungens Repository:oneKP Sequence_ID:RBYC
GTTCCCCCTGAGCGCCACGTGTCCATGCCCCTGGATTTTTACCAAATTCTCGGCGCTGAGACACACTATCTTGGAGATGGTATAAGGAGAACCTATGAAGCTAGGGTTTCTAAACCACCTCAGTATGGTTTTAGTCAAGACGCATTGTTTAGCCGGAGACAAATCCTTCAAGCTGCCTGCGAAACCCTAGCCAATGGAAGCTCGCGAGGAGAGTACAACCAAGGAATTGTTGAAGACGAAGAGGGAACTATTCTCACCCAAGTTCCTTGGGATAAGGTTCCTGGAGCTTTGTGTGTGTTGCAAGAAGCGGGAAAGGCACAGTTGGTGCTTGAAATTGGTGATAATTTGCTTAAAGAGAGGCTACCCAAGTCCTTCAAACAAGATGTTGTTTTGGCAATGTCTCTTGCTTATGTTGACATGTCCAGGGACGCAATGGCACTGTCCCCTCCTGATTTTATCCAGGGTTGCGAATTTCTGGAGAGGGCCTTGAAGCTCTTGCAGGAGGAAGGTGCTAGTAGTCTTGTGCCAGACTTACAAGCTCAAATTGATGAGACATTAGAGGAGATTACTCCTCGTTGTGTTTTGGAACTTTTGGCTCTGCCCCTGGTTAATGAGTATCGGTCAAAAAGGGAAGAGGGCCTACGTGGTGTCCACAACATTTTGTGGGCTGTTGGAGGAGGTGGAGCAGCTGCAATTGCTGGGGGATTCACCCGCGAAGATTTCATGAACGAAGCCTTTTTGCATATGACAGCATCAGAGCAGATTGATCTATTTGCAGCCACACCAAGCAATATCCCAGCTGAAAGTTTTGAAGTTTATGGAGTGGCACTTGCACTTGTGGCAAAAGCTTTTGTTGGTAAAAAACCTCATCTTATCCAAGATGCTGATAATTTATTCCAGCAACTACAGCAAACGAGGGTGACAATTCTTGGAAATGCTGGTAGTATTTATCCTCCCAGAGAAGACCGTGAGATAGACTTCGCTTTAGAAAGAGGATTATGCTCCCTGCTTGTAGGGGATGTGGATGGATGTCGCTTATGGTTGGGTTTAGACAATGATAATTCACCATACATAATTCCATCTGTTGTACAATTTGTATTGGAGAACTCAAAGGATGATGATGATGGCAATGATCTTCCTGGGCTTTGTAAGCTTTTGGAGACATGGTTGATGGAGGTAGTATTTCCTAGATTTAGAGACACGAAGGATAAACAGTTCAAACTTGGCGACTACTATGACGATCCTACTGTCCTCAGGTATCTGGAAAGATTGGATGGAGGGAATGGTGCACCATTAGCCGCTGCAGCTGCCATAGTTAGGATAGGGGCTGAGGCTACTGCAGTTCTAGATCATGTGAAGGCAAGCGCAATTGAGGCATTGCAGAAAGTCTTTCCTCTAGGTCACAAGAATAAGAATATAACACACCAGGAGGATGGTGTGATGAATGATTCTATTCTTCCTGCAGAATTTGAAAATCATGTTGAAAATCTCAACGAATATGATTCTGCTCATGTTGCTCAATTATCTGGAAGAGAGGGTTCTGATATTATAAACAAAGAAGTGTTGATTTCTGACAAAATTAAGGATGTATGTGTAAAAATCACGTGTGCTGGTGCAGTTATTGGGATAATGACCTTGTTTGGCATGAGATTTTTACCTGCTAGGAAGGTTCCATCCATTGATGGTGCAGTGATAGCATCTGATGTCATCATTTCTGGAGGTAAACAATATCTGGAGGAATTACTTAAAATGGATGCAAGAATTGCTGAAGATCTAGTTTATAAGTGGCAGTACATAAAATCTCAGGCTTTTGGGCCTGATCATTGTATAGAAAAACTGGCAGAGGTTTTGGATGGTGATATGTTGAAGATTTGGACAGACCGTGCCTCTGAGATCGCACAACTAGGTTGGTTCTATGAATACACTTTGATGAACCTGAATATTGATAGTGTGACCGTATCATTAGATGGACAGCGCGCTATGGTGGAAGCAACTCTAGAAGAGTCAGTGCGACTAACTGATTTGCTGAAGCCAGAGCACAATGACTCAAACACCAGGACATACACAACAAGGTATGAAATGTCT
>6119 Gene_Name:wdhd1_0 Species:Elaeagnus_pungens Repository:oneKP Sequence_ID:RBYC
TCCAGTTGCCTTGCTTCTGGATCTGTTGACCACTCCGTCAAGCTCTACAAGTTTCCCAGTGGGGAGTTTGAGACTAATATTACCAGGTTCACACTGCCAATACGTGTCCTAGCATTTAACAGATCAGGAACCATGTTGGCTGCTGCTGGTGATGATGAAGGCATTAAGCTTATAAATACAGTTGATGGTTCAATTGCAAGGGTTCTCAAAGGACATAAAGGACCTGTAACTGGCTTAGCTTTTGATCCGAAAAATGAATACTTGGCATCCCTTGATTCATTAGGGACCATCATATATTGGGAACTCCATTCTGGAAACGCATTACACACCCTTAAAGGGATAGCTCCTAATTCTGGTTTGGGGCTTTCTGTCATGAATGTACTTAGCTGGAGTCCTGATGGGGAAACTTTAGCTGTTCCAGGCTTAAGAAATGATTTAGTGATGTACGACAGAGATACTGCTGAAAAAGTATTTTCATTAAGAGGTGATCATATGGAATCTATTTGTTTCTTGTCTTGGTCACCTAACGGTAAATACATGGCCACTTCTGGTTTAGATAATCAGGTTCTCATATGGGATGTTGAACGGAGGCAAGACATTGATCGACATAAATTTGATGATACAATCTGTTGCTTGGCATGGAAGCCAATAGGCAATGCATTGGCTGTCATTGATGTTATGGGAAAGTATGGTATCTGGGAATCAGTTATTCCATCATCCATGAAGTCACCTACCGAAGGGATTCCAAGTGTACAATCAAAGAACAATAATGGGGTCCTTTTTTTCGAAGAAGAGGATCAGGAACTTAGTATGTCTACTAGTGCTAGTGATATTGGTGAGGATATTCATGGGGAATCTGAACCATCTAGCAGGAAAAGACTTCGTAAATCGATTGTAATTGATAATAGTTGTATTGAAGAGGACAGTGATGGGTTTATGTTGGCTCCTAAAGATGAATCTTACAAAAAATCATATAAAATACACAAAGGAAACACAAATTATGGGAATGATGGACCAAAAAGAAATTTGTTATCTACCAGAATGAAAATGCAGGAGGCATTTCAGCCTGGTGCTACTCCTTTTCAACCTGGAAAAAGGCGCTTTTTGTGCTACAACATGCTAGGAAGTATAACCTCAATCGAACATGATGGCTACTCTCACATAGAGATAGATTTCCATGATACTAGCAGAGGTCCACGAGTTCCTTCAATGAATGATCATTTTGGTTTCACAATGGCTTCATTGAATGAAAGAGGAAGTGTCTTTGCAAATCCTTGCAAGGGTGAGAAACATATGAGTACCCTCATGTATCGCCCCTTTAGTAGTTGGGCCAATAATAGTGAGTGGTCCATGCGATTTGAGGGGGAGGAAGTGAAAGTGGTTGCAGTTGGTGCATCGTGGGTGGCTGCAATTACCAGTCTTAATTTCCTCCGCATTTTCACTGAGGGTGGTTTGCAGAAAAATGTTCTCTCCCTTGATGGACCAGTGGTGACTGCATCAGGTTTCAAAGACGAACTTGCTGTTGTTACTGGTGTTCCTCAGTGTATTCCTTCGAATGATCAGAGGCTCGAATTCAAAGTATTTAACTTATCTAATGGCACTCAGCTCCTTCGAGGGCATCTACCACTAACTCCTGGTTCTCATTTAGTATGGTTTGGATTTAGTGAAGAAGGTAAATTGAGTTCATACGACTCCAAGGGGTTTTTGAGAGTTTTTACTACTCAATTTGGTGGAAGTTGGCTTCCACTCTTCAGTTCTAATAAAGAAAAGAAGTCCAGTGAAAACTATTGGGTGGTTGGGTTGAACGAAAGCAAATTGTTTTGTATTGCTTGTAAAAGTCCTGATTCCTACCCACAGGTTATGCCGAAACCAGTTCTCACTCCATTAAATCTTTCATTTCCTCTCGCGTCTTCGGATCTGGGAGCTGATGCCCT
>5333 Gene_Name:ELP1 Species:Elaeagnus_pungens Repository:oneKP Sequence_ID:RBYC
...
```
  - **Format 2:** The annotation line for each sequence should be `>... [gene=<locus_name>] ...`. `<locus_name>` is the locus name of the sequence, `...` means arbitrary characters.


#### (2) Threads control

```
-nt <INT|AUTO>                       Global threads setting (Default: AUTO)
``` 
 - Option `-nt` can be provided and specified to set the global thread number for running HybSuite. If this option is specified with `AUTO`, HybSuite will detect and use the most recommended thread number of your server for running HybSuite.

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
 - These options above can be provided and specified to set the thread number for running wrapped softwares in HybSuite.
 - Example for runnning code: (`[necessary_parameters]` include `-i`, `-o`, `-t`, `-conda1`, which have been discussed below)
```
bash HybSuite.sh --full_pipeline \
[necessary_parameters] \
-nt 8
```

#### (3) Number of samples to run in parallel
```
-process <INT|all>                   Number of samples to run in parallel (Default: 1)                                                                                                                                  
                                     "all" means running all samples concurrently (be cautious to set this option)                                                                                                                                 
```
 - Option `-process` can be provided and specified to set the number of samples to run in parallel (for example, downloading one or more raw data files from NCBI in one batch rather than downloading data one by one in a conventional loop), which can improve the running efficiency. 
 - If this option is specified with `all`, HybSuite will run all of the samples in parallel (this will lead to a strain on the server's computing resources, please be cautious about choosing it).
 - Example for runnning code: ([necessary parameters] include `-i`, `-o`, `-t`, `-conda1`, which have been discussed below)
```
bash HybSuite.sh --full_pipeline \
[necessary_parameters] \
-process 8
```

#### (4) Stages control
```
-skip_stage <STR>                    Skip specific stages (Format: "0123" or "012")
                                     0="HybSuite checking" 1="Stage 1", 2="Stage 2", 3="Stage 3", 4="Stage 4"
```
 - To skip the stages that have already been run, option `-skip_stage` can be specified.
 - Before running the stage 1-4, HybSuite will check dependencies, input files and your option settings, using `-skip_stage 0` can skip the checking stage.
 - You can also skip other stages by adding the corresponding numbers to the argument for this option.

```
-skip_genetree_for_coalescent <STR>  Whether to skip constructing single-gene trees for ASTRAL/wASTRAL when running stage 5
                                     TRUE="Skip", FALSE="NO skipping"
```
 - We also offer option `-skip_genetree_for_coalescent` to skip the process of constructing single gene trees if you have run HybSuite before and generated gene trees for coalescent-based trees inference, but want to get new results with new parameters.

#### (5) Orthology inference methods control
```
-OI <1-7|a|b|all>                    Orthology inference methods: (one or more of them can be chosen)
                                     1=HRS, 2=RAPP, 3=LS, 4=MI, 5=MO, 6=RT, 7=1to1
                                     a=PhyloPyPruner, b=ParaGone (Default: 1)
```
 - Option `-OI` is used to specify the orthology inference methods used in the pipeline. You can specify one or more methods by adding the corresponding numbers and specify `a` or `b` to apply [PhyloPyPruner](https://pypi.org/project/phylopypruner/) or [ParaGone](https://github.com/chrisjackson-pellicle/ParaGone) to execute orthology inference algorithums.

#### (6) Phylogenetic trees inference methods control
```
-tree <1-5|all>                      Tree-building methods:
                                     1=IQ-TREE, 2=RAxML, 3=RAxML-NG, 4=ASTRAL-III, 5=wASTRAL
```
 - Option `-tree` is used to specify the softwares used in the stage 5. You can specify one or more softwares to reconstruct phylogenetic trees. For example, you can use `-tree 134` to apply IQ-TREE and RAxML-NG to reconstruct concatenation-based trees, along with ASTRAL-III to reconstruct coalsecent-based trees.

#### (7) 
