- [1.0 Core options](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Full-pipeline-parameters#1-core-options) 
  - [Data input/output control](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Full-pipeline-parameters#data-inputoutput-control)
  - [Conda environments control](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Full-pipeline-parameters#conda-environments-control)
  - [Stages and steps control](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Full-pipeline-parameters#stages-and-steps-control)
  - [Threads control](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Full-pipeline-parameters#threads-control) 
  - [Parallel running control](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Full-pipeline-parameters#parallel-running-control)
  - [Raw data downloading control in stage 1](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Full-pipeline-parameters#raw-data-downloading-control-in-stage-1)
  - [Sequences filtering in stage 2](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Full-pipeline-parameters#sequences-filtering-in-stage-2)
  - [Orthology inference methods control in stage 3](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Full-pipeline-parameters#orthology-inference-methods-control-in-stage-3)
  - [Trees inference methods control in stage 5](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Full-pipeline-parameters#Trees-inference-methods-control-in-stage-5)
- [2.0 options for running stage 1 to 5](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Full-pipeline-parameters#2-options-for-running-stage-1-to-5)
  - [2.1 Stage 1 options](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Full-pipeline-parameters#21-stage-1-options)
    - [Trimmomatic options](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Full-pipeline-parameters#trimmomatic-options)
  - [2.2 Stage 2 options](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Full-pipeline-parameters#22-stage-2-options)
    - [HybPiper options](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Full-pipeline-parameters#hybpiper-options)
  - [2.3 Stage 3 options ](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Full-pipeline-parameters#23-stage-3-options)
    - [PhyloPyPruner options](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Full-pipeline-parameters#phylopypruner-options)
    - [ParaGone options](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Full-pipeline-parameters#paragone-options)
    - [MAFFT options](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Full-pipeline-parameters#mafft-options)
    - [TrimAl options](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Full-pipeline-parameters#trimal-options)
  - [2.4 Stage 5 options](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Full-pipeline-parameters#24-stage-5-options)
    - [IQ-TREE options](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Full-pipeline-parameters#iq-tree-options)
    - [RAxML options](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Full-pipeline-parameters#raxml-options)
    - [RAxML-NG options](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Full-pipeline-parameters#raxml-ng-options)
    - [wASTRAL options](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Full-pipeline-parameters#wastral-options)
    - [**`modified_phypartspiecharts.py`** options](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Full-pipeline-parameters#modified_phypartspiechartspy-options)

---

This page provides the full options and parameters for each subcommand, along with additional explanations and links where necessary. The available subcommands can be viewed using the command:    
```
bash <the path to HybSuite.sh> -h/--help
```

## 1.0 Core options
- #### Data input/output control
| option | Description | Default |
|--------|-------------|---------|
| `-i <DIR>` | Set input directory (must include one of two lists)(Absolute Path) | - |
| `-o <DIR>` | Set output directory | `<input directory>/HybSuite_results` |
| `-d <DIR>` | Set database directory | `<output directory>/NGS_dataset` |
| `-t <DIR>` | Set absolute path of HybPiper target file | - |
| `-prefix <STRING>` | Prefix for output files | HybSuite |
| `-my_raw_data <DIR>` | Directory containing user-provided raw data | - |
| `-other_seqs <DIR>` | Additional sequences directory (e.g. PAFTOL data) | - |
| `-heatmap_color <str>` | Heatmap (paralog_heatmap, recovery_heatmap for HRS and RLWP sequences) color scheme | black |
| `-eas_dir <DIR>` | Pre-assembled data (by HybPiper) directory | `<output_dir>/01-Assembled_data` |
| `-log_mode <str>` | Logging verbosity [simple|cmd|full] | cmd |

- #### Conda environments control 
| option | Description | Default |
|--------|-------------|---------|
| `-conda1 <STRING>` | Conda environment for HybPiper, MAFFT, TrimAl, IQ-TREE, r, python, etc. | base |
| `-conda2 <STRING>` | Conda environment for ParaGone | base |

- #### Stages and steps control
| option | Description | Default |
|--------|-------------|---------|
| `-skip_stage <STR>` | Skip specific stages (Format: "0123" or "012"):<br>0="HybSuite checking";<br>1="Stage 1";<br>2="Stage 2";<br>3="Stage 3";<br>4="Stage 4" | - |
| `-skip_genetree_for_coalescent <STR>` | Whether to skip constructing single-gene trees for ASTRAL/wASTRAL when running stage 5;<br>TRUE="Skip", FALSE="NO skipping" | base |
| `-run_phyparts` | Whether to run Phyparts and [`modified_phypartspiecharts`](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Extension-Tools#6-modified_phypartspiechartspy) for ASTRAL/wASTRAL trees;<br>TRUE="Run", FALSE="Skip" | FALSE |
| `-h, --help` | Display help information | - |
| `-v, --version` | Display version number | - |

- #### Threads control     
| option | Description | Default |
|--------|-------------|---------|
| `-nt <NUM/AUTO>` | Thread configuration modes for running the HybSuite Pipeline.<br>**`AUTO`**: HybSuite will automatically determine the optimal number of threads for running each software and stage to ensure efficient and secure execution of the entire process.<br>**`<Num>`**: Once the user specify this option as a number, HybSuite will run all specified softwares and stages with the same specified number of threads. | 1 |
| `-nt_fasterq_dump <NUM>` | Threads for fasterq-dump | 1 |
| `-nt_pigz <NUM>` | Threads for pigz | 1 |
| `-nt_trimmomatic <NUM>` | Threads for Trimmomatic-0.39 | 1 |
| `-nt_hybpiper <NUM>` | Threads for HybPiper | 1 |
| `-nt_paragone <NUM>` | Threads for ParaGone | 1 |
| `-nt_mafft <NUM>` | Threads for MAFFT | 1 |
| `-nt_modeltest_ng <NUM>` | Threads for ModelTest-NG | 1 |
| `-nt_raxml <NUM>` | Threads for RAxML | 1 |
| `-nt_iqtree <NUM>` | Threads for IQ-TREE | 1 |
| `-nt_raxmlng <NUM>` | Threads for RAxML-NG | 1 |
| `-nt_astral <NUM>` | Threads for ASTRAL-Ⅲ | 1 |
| `-nt_wastral <NUM>` | Threads for wASTRAL | 1 |

- #### Parallel running control
| option | Description | Default |
|--------|-------------|---------|
| `-process <INT/all>` | Number of alignments to run concurrently<br>**`all`** means running all samples concurrently (be cautious to set this option) | 1 |

- #### Raw data downloading control in stage 1
| option | Description | Default |
|--------|-------------|---------|
| `-rm_sra <TRUE/FALSE>` | Whether to remove SRA files after conversion | TRUE |
| `-download_format <str>` | Downloaded data format `[fastq/fastq_gz]` | `fastq_gz` |

- #### Sequences filtering in stage 2
| option | Description | Default |
|--------|-------------|---------|
| `-min_length <INT>` | Minimum sequence length for filtered paralogs and final alignments<br>Sequences (all putative paralogs) shorter than this value will be filtered | 50 |
| `-mean_length_ratio <0-1>`| Minimum length ratio relative to the mean sequence per locus<br>Sequences (all putative paralogs) shorter than this percentage of the maximum length will be filtered | 0 |
| `-max_length_ratio <0-1>` | Minimum length ratio relative to the longest sequence per locus<br>Sequences (all putative paralogs) shorter than this percentage of the maximum length will be filtered | 0 |
| `-min_sample_coverage <0-1>` | Minimum sample coverage<br>For all putative paralogs in stage 2, HRS and RLWP sequences in stage 3<br>Loci lower than this sample coverage will be filtered | 0 |
| `-min_locus_coverage <0-1>` | Minimum locus coverage for filtered paralogs, and HRS and RLWP sequences<br>For all putative paralogs in stage 2, and orthogroups in stage 3<br>Taxa (samples) with lower than this locus coverage will be filtered | 0 |

- #### Orthology inference methods control in stage 3
| option | Description | Default |
|--------|-------------|---------|
| `-OI <1-7/a/b/all>` | Ortholog inference methods: (one or more of them can be chosen)<br>1=HRS,<br>2=RAPP,<br>3=LS,<br>4=MI,<br>5=MO,<br>6=RT,<br> 7=1to1<br>a=PhyloPyPruner, b=ParaGone | 1 |

- #### Trees inference methods control in stage 5
| option | Description | Default |
|--------|-------------|---------|
| `-tree <1-5/all>` | Tree inference methods:<br>1=IQ-TREE, 2=RAxML, 3=RAxML-NG, 4=ASTRAL-III, 5=wASTRAL | 1 |

---

## 2.0 options for running stage 1 to 5

### 2.1 Stage 1 options

- #### Trimmomatic options

| option | Description | Default |
|--------|-------------|---------|
| `-trimmomatic_leading_quality <NUM>` | Starting base quality threshold | 3 |
| `-trimmomatic_trailing_quality <NUM>` | End base quality threshold | 3 |
| `-trimmomatic_min_length <NUM>` | Minimum read length threshold | 36 |
| `-trimmomatic_sliding_window_s <NUM>` | Sliding window size | 4 |
| `-trimmomatic_sliding_window_q <NUM>` | Sliding window average quality requirement | 20 |

<br>

### 2.2 Stage 2 options

- #### HybPiper options

| option | Description | Default |
|--------|-------------|---------|
| `-hybpiper_m <blast/diamonds>` | Reads mapping methods (for protein reference sequences) | blast |

<br>

### 2.3 Stage 3 options

- #### PhyloPyPruner options
| option | Description | Default |
|--------|-------------|---------|
| `-pp_prune <str>` | Number of parallel alignments | LS |
| `-pp_min_taxa <NUM>` | The minimum number of taxa to keep the output alignments | 4 |
| `-pp_min_support <percentage>` | Collapse nodes with less support than `<percentage>` into polytomies | 0 |
| `-pp_trim_lb` <percentage> | Remove branches longer than `<factor>` standard deviations of all branches | 0 |

- #### ParaGone options

| option | Description | Default |
|--------|-------------|---------|
| `-paragone_pool <NUM>` | Number of parallel alignments | 1 |
| `-paragone_tree <iqtree/fasttree>` | Gene tree construction method | fasttree |
| `-paragone_treeshrink_q_value <NUM>` | TreeShrink q value | 0.05 |
| `-paragone_cutoff_value <NUM>` | Internal branch length threshold | 0.3 |

- #### MAFFT options

| option | Description | Default |
|--------|-------------|---------|
| `-mafft_algorithm <str>` | MAFFT algorithm `[auto/linsi]` | auto |
| `-mafft_adjustdirection <TRUE/FALSE>` | Whether to adjust sequence directions | TRUE |

- #### TrimAl options

| option | Description | Default |
|--------|-------------|---------|
| `-trimal_mode <str>` | trimAl mode `[automated1/strict]` | automated1 |
| `-trimal_gapthreshold <0-1>` | Gap threshold | auto |
| `-trimal_simthreshold <0-1>` | Similarity threshold | auto |
| `-trimal_cons <0-100>` | Consensus threshold | auto |

<br>

### 2.4 Stage 5 options

- #### IQ-TREE options

| option | Description | Default |
|--------|-------------|---------|
| `-iqtree_bb <NUM>` | Bootstrap replicates | 1000 |
| `-iqtree_alrt <INT>` | SH-aLRT replicates | 1000 |
| `-iqtree_run_option <standard/undo>` | IQ-TREE run mode [standard/undo] | undo |
| `iqtree_partition <TRUE/FALSE>` | Whether to specify the partition file for running IQ-TREE | TRUE |
| `-iqtree_constraint_tree <tree_file>` | The pathway to the constraint tree for running IQ-TREE | - | 

- #### RAxML options
| option | Description | Default |
|--------|-------------|---------|
| `-raxml_bb <NUM>` | Bootstrap replicates | 1000 |
| `-raxml_m` | Specify the evolution model to run RAxML | GTRGAMMA |
| `-raxml_constraint_tree <DIR>` | The pathway to constraint tree file | - |

- #### RAxML-NG options

| option | Description | Default |
|--------|-------------|---------|
| `-rng_bs_trees <NUM>` | Bootstrap replicates | 1000 |
| `-rng_force <TRUE/FALSE>` | Ignore thread warnings | FALSE |
| `-rng_constraint_tree <DIR>` | The pathway to constraint tree file | - |

- #### wASTRAL options   

| option | Description | Default |
|--------|-------------|---------|
| `-wastral_dir <DIR>` | The pathway to the `ASTER-master/bin/wastral`.<br> `ASTER-master`is the directory of the installed software wASTRAL.<br> (Install wASTRAL following this [page](https://github.com/chaoszhang/ASTER/blob/master/tutorial/wastral.md)) | 4 |
| `-wastral_mode <1/2/3/4>` | Running mode of wASTRAL<br>`1`: hybrid weighting<br>`2`: support only<br>`3`: length only<br>`4`: unweighted | 1 |
| `-wastral_R <NUM>` | Number of initial rounds of placements | 4 |
| `-wastral_S <NUM>` | Number of rounds of subsampling per exploration step | 4 |

- #### `modified_phypartspiecharts.py` options

| option | Description | Default |
|--------|-------------|---------|
| `phypartspiecharts_tree_type <cladogram/circle>` | The tree type of displaying when running `modified_phypartspiecharts.py` | cladogram |
| `phypartspiecharts_num_mode <num>` | Control what numbers to show on branches (specify 0-2 digits)<br>0: Hide all numbers<br>1: Number of genes supporting species tree (blue)<br>2: Number of genes conflicting with species tree (red+green)<br>3: Number of genes with no signal (gray)<br>4: Proportion of supporting genes (blue/total)<br>5: Proportion of conflicting genes ((red+green)/total)<br>6: Proportion of no signal genes (gray/total)<br>7: Ratio of supporting to all signal genes (blue/(blue+red+green))<br>8: Ratio of conflicting to all signal genes ((red+green)/(blue+red+green))<br>9: Original node support values from the input tree | 12 |


