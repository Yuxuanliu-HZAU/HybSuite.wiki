# Welcome to the Extension Tools in HybSuite!
Apart from the main program `HybSuite.sh`, we also offer some extention tools for results visualization and statistic analysis. This page will tell you how to use them.
* [1. plot_paralog_heatmap.py]()
* [2. plot_recovery_heatmap.py]()
* [3. RLWP.py]()
* [4. filter_seqs_by_length.py]()
* [5. filter_seqs_by_sample_and_locus_coverage.py]()
* [6. modified_phypartspiecharts.py]()
* [7. Fasta_formatter.py]()
* [8. HybSuite_renaming_hybpiper_assembled_data.sh]()
---
## 1. plot_paralog_heatmap.py






## 2. plot_recovery_heatmap.py


## 3. RLWP.py


## 4. filter_seqs_by_length.py


## 5. filter_seqs_by_sample_and_locus_coverage.py



## 6. modified_phypartspiecharts.py

### Overview
- `modified_phypartspiecharts.py` is an enhanced version of the original [`phypartspiecharts.py`](https://github.com/mossmatters/MJPythonNotebooks/blob/master/phypartspiecharts.py) script, specifically designed to visualize gene tree conflict patterns. Based on the method published by Smith et al. in 2015, this script generates pie charts to display gene tree concordance and conflict at phylogenetic tree nodes.

### Usage

#### Basic Usage
- The basic usage of `modified_phypartspiecharts.py` is nearly as the same as that of [`phypartspiecharts.py`](https://github.com/mossmatters/MJPythonNotebooks/blob/master/phypartspiecharts.py). The only difference is that users have to use `--output` to specify the path and filename of the output visiualization results when running `modified_phypartspiecharts.py`, rather than `--svg_name` in [`phypartspiecharts.py`](https://github.com/mossmatters/MJPythonNotebooks/blob/master/phypartspiecharts.py).

```
python modified_phypartspiecharts.py \
species_tree phyparts_prefix num_genes ...
```
- **Required Parameters in basic usage**
  - `species_tree`: Path to species tree file (Newick format)
  - `phyparts_root`: Prefix of PhyParts output files
  - `num_genes`: Total number of gene trees


### Extended Functionality
- Compared to the original version, `modified_phypartspiecharts.py` offers the following major enhancements:

- **Running Efficiency Enhancements**
  - **Multithreading Support:** Use `-nt/--threads <NUM>` for multithreaded processing, significantly improving speed for large datasets

- **Flexible output mode**
  - **Support for SVG and PDF format outputs:** Use `--output <output_file>` and specify your outputfile with the extension `.pdf` or `.svg`.

- **Visualization Enhancements**
  - **Support for circular, cladogram, and phylogram display types:** use `--tree_type <circular|cladogram|phylo>` 
  - **Statistical Output:** use `--stat` parameter to export detailed node statistics to TSV files
- **Customizable Display:**
  - **Support for controlling tree branch width display:** Use `--line_width <NUM>`
  - **Support for controlling whether taxonomic names use italic font:** Use `--no_italic`
  - **Support for controlling leaf node label size:** `--tip_size`
  
### Parameters
- **Required Parameters**
`species_tree`: Path to species tree file (Newick format)
`phyparts_root`: Prefix of PhyParts output files
`num_genes`: Total number of gene trees
- **Optional Parameters**
```
options:
  -h, --help            show this help message and exit
  --taxon_subst TAXON_SUBST
                        Comma-delimited file to translate tip names.
  --output OUTPUT       Output filename with extension (.svg or .pdf)
  --show_nodes          Show tree with labeled nodes
  --no_ladderize        Don't ladderize tree
  --to_csv              Export data to CSV
  --tree_type {circle,cladogram,phylo}
                        Tree visualization type (default: cladogram)
  --line_width VT_LINE_WIDTH
                        Width of tree branches (default: 0)
  --no_italic           Display species names in normal font style (default: italic)
  --tip_size TIP_SIZE_FACTOR
                        Scale factor for tip label font size (default: 1.0)
  --number_size NUMBER_SIZE_FACTOR
                        Scale factor for gene tree count font size (default: 1.0)
  --show_num_mode SHOW_NUM_MODE
                        Control what numbers to show on branches (specify 0-2 digits):
                        0: Hide all numbers
                        1: Number of genes supporting species tree (blue)
                        2: Number of genes conflicting with species tree (red+green)
                        3: Number of genes with no signal (gray)
                        4: Proportion of supporting genes (blue/total)
                        5: Proportion of conflicting genes ((red+green)/total)
                        6: Proportion of no signal genes (gray/total)
                        7: Ratio of supporting to conflicting genes (blue/(red+green))
                        8: Original node support values from the input tree
                        Example: --show_num_mode 0  (hide all numbers)
                                --show_num_mode 1  (show only support number)
                                --show_num_mode 12 (default, show support and conflict numbers)
                                --show_num_mode 47 (show support number and support/conflict ratio)
                                --show_num_mode 8  (show original node support values)
  --pie_size PIE_SIZE_FACTOR
                        Scale factor for pie chart size (default: 1.0)
  --stat STAT_OUTPUT    Output file path for node statistics (TSV format)
  -nt THREADS, --threads THREADS
                        Number of threads to use (default: 1)
```

### Statistics Output Details

- Using the `--stat` parameter generates a detailed node statistics table with the following columns:
  - Node: Node ID
  - Support(blue): Number of genes supporting the species tree
  - TopConflict(green): Number of genes with main conflict
  - OtherConflict(red): Number of genes with other conflict
  - NoSignal(gray): Number of genes with no signal
  - Support/Conflict_Ratio: Ratio of supporting to conflicting genes
  - The file also includes the average support/conflict ratio across all internal nodes at the end.

## 7. Fasta_formatter.py


## 8. HybSuite_renaming_hybpiper_assembled_data.sh


