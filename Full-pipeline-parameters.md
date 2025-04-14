- [1. General Options](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Full-pipeline-parameters#1-general-options) 
- [2. Thread Options](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Full-pipeline-parameters#2-thread-options)   
- [3. Options for running stage 1 to 4](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Full-pipeline-parameters#3-options-for-running-stage-1-to-4) 
  - [3.1 Stage 1 Options](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Full-pipeline-parameters#31-stage-1-options)
    - [3.1.1 General Options](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Full-pipeline-parameters#general-options)
    - [3.1.2 Trimmomatic Options](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Full-pipeline-parameters#trimmomatic-options)
  - [3.2 Stage 2 Options](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Full-pipeline-parameters#32-stage-2-options)
    - [3.2.1 General Options](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Full-pipeline-parameters#general-options)
    - [3.2.2 HybPiper Options](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Full-pipeline-parameters#hybpiper-options)
  - [3.3 Stage 3 Options](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Full-pipeline-parameters#33-stage-3-options)
    - [3.3.1 General Options](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Full-pipeline-parameters#general-options)
    - [3.3.2 ParaGone Options](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Full-pipeline-parameters#paragone-options)
    - [3.3.3 MAFFT Options](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Full-pipeline-parameters#mafft-options)
  - [3.4 Stage 4 Options](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Full-pipeline-parameters#34-stage-4-options)
    - [3.4.1 IQ-TREE Options](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Full-pipeline-parameters#iq-tree-options)
    - [3.4.2 RAxML Options](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Full-pipeline-parameters#raxml-options)
    - [3.4.3 RAxML-NG Options](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Full-pipeline-parameters#raxml-ng-options)
    - [3.4.4 ASTRAL-Ⅲ Options](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Full-pipeline-parameters#astral-%E2%85%B2-options)
    - [3.4.5 wASTRAL Options](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Full-pipeline-parameters#wastral-options)
---

This page provides the full options and parameters for each subcommand, along with additional explanations and links where necessary. The available subcommands can be viewed using the command:    
```
bash <the path to HybSuite.sh> -h/--help
```

## 1. Core Options
- #### Data Input/Output Control
| Option | Description | Default |
|--------|-------------|---------|
| `-i <DIR>` | Set input directory (must include one of two lists)(Absolute Path) | - |
| `-o <DIR>` | Set output directory | `<input directory>/HybSuite_results` |
| `-d <DIR>` | Set database directory | `<output directory>/NGS_dataset` |
| `-t <DIR>` | Set absolute path of HybPiper target file | - |
| `-prefix <STRING>` | Prefix for output files | HybSuite |
| `-my_raw_data <DIR>` | Directory containing user-provided raw data | - |
| `-other_seqs <DIR>` | Additional sequences directory (e.g. PAFTOL data) | - |
| `-heatmap_color <str>` | Heatmap (paralog_heatmap, recovery_heatmap for HRS and RLWP sequences) color scheme  
 | black |
| `-eas_dir <DIR>` | Pre-assembled data (by HybPiper) directory | `<output_dir>/01-Assembled_data` |
| `-log_mode <str>` | Logging verbosity [simple|cmd|full] | cmd |

- #### Conda Environments Control 
| Option | Description | Default |
|--------|-------------|---------|
| `-conda1 <STRING>` | Conda environment for HybPiper, MAFFT, TrimAl, IQ-TREE, r, python, etc. | base |
| `-conda2 <STRING>` | Conda environment for ParaGone | base |

- #### Stages and steps control
| Option | Description | Default |
|--------|-------------|---------|
| `-skip_stage <STR>` | Skip specific stages (Format: "0123" or "012"):<br>0="HybSuite checking";<br>1="Stage 1";<br>2="Stage 2";<br>3="Stage 3";<br>4="Stage 4" | - |
| `-skip_genetree_for_coalescent <STR>` | Whether to skip constructing single-gene trees for ASTRAL/wASTRAL when running stage 5;<br>TRUE="Skip", FALSE="NO skipping" | base |
| `-run_phyparts` | Whether to run Phyparts and [`modified_phypartspiecharts`](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Extension-Tools#6-modified_phypartspiechartspy) for ASTRAL/wASTRAL trees | FALSE |
| `-h, --help` | Display help information | - |
| `-v, --version` | Display version number | - |
<br>

## 2. Thread Options

| Option | Description | Default |
|--------|-------------|---------|
| `-nt` | Thread configuration modes for running the HybSuite Pipeline.<br>`AUTO`: HybSuite will automatically determine the optimal number of threads for running each software and stage to ensure efficient and secure execution of the entire process.<br> `<Num>`: Once the user specify this option as a number, HybSuite will run all specified softwares and stages with the same specified number of threads. | 10 |
| `-nt_fasterq_dump <NUM>` | Threads for fasterq-dump | 10 |
| `-nt_pigz <NUM>` | Threads for pigz | 10 |
| `-nt_trimmomatic <NUM>` | Threads for Trimmomatic-0.39 | 10 |
| `-nt_hybpiper <NUM>` | Threads for HybPiper | 10 |
| `-nt_paragone <NUM>` | Threads for ParaGone | 10 |
| `-nt_mafft <NUM>` | Threads for MAFFT | 10 |
| `-nt_modeltest_ng <NUM>` | Threads for ModelTest-NG | 10 |
| `-nt_raxml <NUM>` | Threads for RAxML | 10 |
| `-nt_iqtree <NUM>` | Threads for IQ-TREE | 10 |
| `-nt_raxmlng <NUM>` | Threads for RAxML-NG | 10 |
| `-nt_astral <NUM>` | Threads for ASTRAL-Ⅲ | 10 |
| `-nt_wastral <NUM>` | Threads for wASTRAL | 10 |
<br>

## 3. Options for running stage 1 to 4

### 3.1 Stage 1 Options

- #### General Options

| Option | Description | Default |
|--------|-------------|---------|
| `-download_format <fastq/fastq_gz>` | Specify NGS data download format | - |
| `-rm_sra <TRUE/FALSE>` | Remove SRA format data after conversion | FALSE |
| `-my_raw_data <DIR>` | Directory for your own NGS raw data (Absolute Path) | - |

- #### Trimmomatic Options

| Option | Description | Default |
|--------|-------------|---------|
| `-trimmomatic_leading_quality <NUM>` | Starting base quality threshold | 3 |
| `-trimmomatic_trailing_quality <NUM>` | End base quality threshold | 3 |
| `-trimmomatic_min_length <NUM>` | Minimum read length threshold | 36 |
| `-trimmomatic_sliding_window_s <NUM>` | Sliding window size | 4 |
| `-trimmomatic_sliding_window_q <NUM>` | Sliding window average quality requirement | 20 |

### 3.2 Stage 2 Options

- #### General Options

| Option | Description | Default |
|--------|-------------|---------|
| `-eas_dir <DIR>` | hybpiper assemble results directory | `<output directory>/01-HybPiper_results/01-assemble` |

- #### HybPiper Options

| Option | Description | Default |
|--------|-------------|---------|
| `-hybpiper_m <blast/diamonds>` | Alignment method | - |
| `-hybpiper_tr <dna/aa>` | Retrieved sequence type | dna |
| `-hybpiper_rs <gene/supercontig>` | Statistics sequence type | gene |

### 3.3 Stage 3 Options

- #### General Options

| Option | Description | Default |
|--------|-------------|---------|
| `-OI <NUM>` | Ortholog inference algorithm (1:HRS; 2:RAPP etc.) | - |
| `-tree <NUM>` | Phylogenetic tree construction software (1:IQ-TREE etc.) | - |
| `-other_seqs <DIR>` | Directory for other single-copy sequences | - |

- #### ParaGone Options

| Option | Description | Default |
|--------|-------------|---------|
| `-paragone_pool <NUM>` | Number of parallel alignments | 1 |
| `-paragone_tree <iqtree/fasttree>` | Gene tree construction method | fasttree |
| `-paragone_treeshrink_q_value <NUM>` | TreeShrink q value | 0.05 |
| `-paragone_cutoff_value <NUM>` | Internal branch length threshold | 0.3 |

- #### MAFFT Options

| Option | Description | Default |
|--------|-------------|---------|
| `-mafft <STRING>` | MAFFT running parameters | - |
| `-run_mafft_again <TRUE/FALSE>` | Run MAFFT again | FALSE |
| `-replace_n <TRUE/FALSE>` | Replace 'n' with '-' | FALSE |
| `-run_trimal_again <TRUE/FALSE>` | Run trimAL again | TRUE |

### 3.4 Stage 4 Options

- #### IQ-TREE Options

| Option | Description | Default |
|--------|-------------|---------|
| `-iqtree_bb <NUM>` | Bootstrap replicates | 1000 |
| `iqtree_partition <TRUE/FALSE>` | Whether to specify the partition file for running IQ-TREE | TRUE |

- #### RAxML Options
| Option | Description | Default |
|--------|-------------|---------|
| `-raxml_bb <NUM>` | Bootstrap replicates | 1000 |
| `-raxml_m` | Specify the evolution model to run RAxML | GTRGAMMA |
| `-raxml_constraint_tree <DIR>` | Constraint tree directory | - |

- #### RAxML-NG Options

| Option | Description | Default |
|--------|-------------|---------|
| `-rng_bs_trees <NUM>` | Bootstrap replicates | 1000 |
| `-rng_force <TRUE/FALSE>` | Ignore thread warnings | FALSE |
| `-rng_constraint_tree <DIR>` | Constraint tree directory | - |

- #### ASTRAL-Ⅲ Options

| Option | Description | Default |
|--------|-------------|---------|
| `-run_astral_step1 <TRUE/FALSE>` | Whether to skip RAxML single gene tree construction | TRUE |
| `-run_astral_step2 <TRUE/FALSE>` | whether to skip rerooting single gene trees | TRUE |

- #### wASTRAL Options   

| Option | Description | Default |
|--------|-------------|---------|
| `-wastral_dir <DIR>` | The pathway to the `ASTER-master/bin/wastral`.<br> `ASTER-master`is the directory of the installed software wASTRAL.<br> (Install wASTRAL following this [page](https://github.com/chaoszhang/ASTER/blob/master/tutorial/wastral.md)) | 4 |
| `-wastral_mode <1/2/3/4>` | Running mode of wASTRAL<br>`1`: hybrid weighting<br>`2`: support only<br>`3`: length only<br>`4`: unweighted | 1 |
| `-wastral_R <NUM>` | Number of initial rounds of placements | 4 |
| `-wastral_S <NUM>` | Number of rounds of subsampling per exploration step | 4 |