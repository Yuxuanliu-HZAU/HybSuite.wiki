* [1. Integrating pre-assembled sequences](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Tips-for-running-HybSuite#1-integrating-pre-assembled-sequences)
---
## 1. Integrating pre-assembled sequences
### (1) Introduction
HybSuite offers a functionality for integrating pre-assembled sequences into your working dataset. These sequences are merged with the standard HybSuite data and then used for paralog handling and species tree inference, which can greatly increase convenience of taxon sampling.

### (2) Instructions

#### Step 1: Recording your sample names in the sample list file
To include additional samples with pre-assembled sequences, record the sample names in the first row and the character `B` in the second row (separated by a tab key `\t`) of the sample list file (**detailed instructions can be found [here](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Tutorial#type3-pre-assembled-sequences)**).
<br>

#### Step 2: Preparing your pre-assembled sequences

**a. Sources of pre-assembled sequences:**    
> [!TIP]
> Pre-assembled sequences can be obtained in (at least) two ways:     
> (1) running third-party software such as [CAPTUS](https://github.com/edgardomortiz/Captus), [HybPhyloMaker](https://github.com/tomas-fer/HybPhyloMaker) and [PHYLUCE](https://github.com/faircloth-lab/phyluce);    
> (2) downloading data from external databases directly, such as [PAFTOL](https://www.kew.org/science/our-science/projects/plant-and-fungal-trees-of-life) or [NCBI](https://www.ncbi.nlm.nih.gov/).
  
**b. File naming and location:**     
- If a sample is recorded in the sample list file as `<Taxon>`, the corresponding sequence file must:
  - be placed in the input sequence directory (specified by `-input_data` when running the main HybSuite pipeline, which is later passed to `integrate_seqs.py` as `-i/--input`), and
  - be named as `<Taxon>.fasta`, `<Taxon>.fa` or `<Taxon>.FNA`.
- The sample name used internally by `integrate_seqs.py` is the file name without extension (e.g. `Spiraea_canescens.fasta` → `Spiraea_canescens`). To be recognized, this name must match the one in the sample list file.

**c. Optional locus list:**  
- You may provide a plain-text locus list file to restrict which loci are integrated.  
- The file should contain one locus name per line. Empty lines are ignored.  
- When a locus list is supplied, only sequences whose locus names are present in this list will be integrated.

**d. Supported FASTA header formats (any one of the three below):**    

- **Format 1 (PAFTOL-style):**  
  FASTA files downloaded from PAFTOL can be directly used as pre-assembled sequence inputs for HybSuite! The annotation line for each sequence follows the pattern `><locus_name> ...`, where: 
  - `<locus_name>` is the locus name of the sequence.
  - `...` represents arbitrary characters (these can be empty). 
  - `<locus_name>` must appear at the beginning of the line, immediately after `>`, followed by a space and separated from the remaining content.  
  Internally, HybSuite treats the first word after `>` as the locus name.
> **Example:** The sequence file below, downloaded from [PAFTOL](https://www.kew.org/science/our-science/projects/plant-and-fungal-trees-of-life), includes 353 loci from one species in our dataset. In this file, the locus names (e.g., `4848`, `6119`, `5333`) appear immediately after `>`.
```
>4848 Gene_Name:ARC6_2 Species:Elaeagnus_pungens Repository:oneKP Sequence_ID:RBYC
GTTCCCCCTGAGCGCCACGTGTCCATGCCCCTGGATTTTTACCAAATTCTCGGCGCTGAGACACACTATCTTGG...
>6119 Gene_Name:wdhd1_0 Species:Elaeagnus_pungens Repository:oneKP Sequence_ID:RBYC
TCCAGTTGCCTTGCTTCTGGATCTGTTGACCACTCCGTCAAGCTCTACAAGTTTCCCAGTGGGGAGTTTGAGAC...
>5333 Gene_Name:ELP1 Species:Elaeagnus_pungens Repository:oneKP Sequence_ID:RBYC
...
```

- **Format 2 (NCBI-style):**  
  FASTA files downloaded from NCBI can be directly used as pre-assembled sequence inputs for HybSuite! The required format is: `>... [gene=<locus_name>] ...` (annotation line for each sequence follows the pattern), where:
  - `<locus_name>` is the locus name. 
  - `...` represents arbitrary characters.
  - `<locus_name>` must be enclosed within `[gene=` and `]`.
  Internally, HybSuite extracts the locus name from the `[gene=...]` field.
> **Example:** The sequence file below, downloaded from [NCBI](https://www.ncbi.nlm.nih.gov/), includes all loci in the chloroplast CDS region of one species from our test dataset. In this file, the locus names (e.g., `rps12`, `psbA`, `matK`) are enclosed within `[gene=` and `]`.
```
>lcl|NC_035548.1_cds_YP_009412500.1_1 [gene=rps12] [locus_tag=CKM06_pgp043] [db_xref=GeneID:33873710] [protein=ribosomal protein S12] [exception=trans-splicing] [protein_id=YP_009412500.1] [location=complement(join(98050..98075,98612..98843,69461..69574))] [gbkey=CDS]
ATGCCAACGATTAAACAACTTATTAGAAACACAAGACAGCCTATCAAAAATGTCACAAAATCCCCCGCTCTTGGGGGATGTCCTCAGAGGAGAGGAAC...
>lcl|NC_035548.1_cds_YP_009412501.1_2 [gene=psbA] [locus_tag=CKM06_pgp001] [db_xref=GeneID:33873712] [protein=photosystem II protein D1] [protein_id=YP_009412501.1] [location=complement(88..1149)] [gbkey=CDS]
ATGACTGCAATTTTAGAGAGACGCGAAAGCGAAAGCCTATGGGGTCGCTTCTGTAATTGGATAACCAGCACTGAAAACCGTCTTTACATTGGATGGTT...
>lcl|NC_035548.1_cds_YP_009412502.1_3 [gene=matK] [locus_tag=CKM06_pgp086] [db_xref=GeneID:33873721] [protein=maturase K] [protein_id=YP_009412502.1] [location=complement(1723..3240)] [gbkey=CDS]
...
```

- **Format 3 (Captus-style; "captus" format):**  
  FASTA files generated via `captus extract` can be directly used as pre-assembled sequence inputs for HybSuite! This format is technically produced by [CAPTUS](https://github.com/edgardomortiz/Captus). The first whitespace-separated field in each header line follows:
  - `>Species_name__locus_name__...` **or** `>Species_name__locus_name`
  HybSuite splits this first field by the double underscore `__` and takes the second element as the locus name. For example:
  - `>Spiraea_canescens__6016` → locus name `6016`
  - `>Spiraea_canescens__6026__00` → locus name `6026`

**e. How sequences are integrated and written out:**

- All FASTA files with extensions `.fasta`, `.fa` or `.FNA` in the input directory are scanned. Each file is treated as one sample, with the sample name equal to the file name without extension.
- For each sample, HybSuite groups sequences by locus name (according to the header format above). For a given sample and locus, there may be one or multiple sequences.
- For each locus, all sequences from all samples are written into a single output FASTA file in the output directory (specified by `-o/--output` in `integrate_seqs.py`). The output file name is of the form:
  - `<locus_name><suffix>.fasta`, `<locus_name><suffix>.fa`, or `<locus_name><suffix>.FNA` if such a file already exists; otherwise
  - `<locus_name><suffix>`, where `<suffix>` is the value of `-s/--suffix` (default: `.fasta`).

**f. Single-copy vs multi-copy mode:**

- Both single-copy and multi-copy integration are supported, which means you can use the FASTA file with only one sequence per locus or more than one sequence per locus as input.
  - **Single-copy mode (`--single_copy`):**  (this mode is executed when integrating sequences in `HRS` and `RLWP` pipelines in stage 3)
    - For each sample and locus, only the longest sequence is kept.
    - The output header format is:
      - `>SampleName single_hit`
  - **Multi-copy mode (default, when `--single_copy` is *not* provided):**  (this mode is executed when integrating paralog sequences in stage 2)
    - All sequences for a given sample and locus are kept.  
    - If a sample has only one sequence for a locus, the header is:
      - `>SampleName single_hit`
    - If a sample has multiple sequences for a locus, sequences are sorted by length (longest first) and named as:
      - Longest sequence:  
        - `>SampleName.main NODE_0_length_<length>`
      - Remaining sequences (second, third, ...):  
        - `>SampleName.<index> NODE_<node_number>_length_<length>`  
        where `<index>` starts from 0 for the second-longest sequence and `<node_number> = index + 1`.

## 2. Rerunning HybSuite

## 3. Retrieving the key results