* [1. Integrating pre-assembled sequences](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Tips-for-running-HybSuite#1-integrating-pre-assembled-sequences)
---
## 1. Integrating pre-assembled sequences
### (1) Introduction
HybSuite offers a unique functionality of integrating pre-assembled sequences into your working dataset. These sequences are integrated into the working dataset for orthology inference and phylogenetic analyses. Hence, it helps to significantly enhance sample inclusion capacity.

### (2) Instruction

#### Step1: Recording your samples names in the sample list file
To include additional sequences in your dataset, record the sample names in the first row and the character `B` in the second row (seperated by a tab key `\t`) of the sample list file (**detailed instruction can be found [here](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Tutorial#type3-pre-assembled-sequences)**)
<br>

#### Step2: Preparing your pre-assembled sequences

**a. Sources of pre-assembled sequences:**    
> [!TIP]
> Two ways can be applied to obtain pre-assembled sequences:     
> (1) running third-party software like [CAPTUS](https://github.com/edgardomortiz/Captus), [HybPhyloMaker](https://github.com/tomas-fer/HybPhyloMaker) and [PHYLUCE](https://github.com/faircloth-lab/phyluce)    
> (2) downloading data from external databases such as like [PAFTOL](https://www.kew.org/science/our-science/projects/plant-and-fungal-trees-of-life) or [NCBI](https://www.ncbi.nlm.nih.gov/)    
  
**b. File naming:**     
If the sample name is recorded in the sample list file with `<Taxon>`, sequence files should be in the input seuqence directory (specified by `-input_data`) and named as `<Taxon>.fasta`. 

**c. Supported FASTA formats (one of the two in the following):**    
- **Format 1 (PAFTOL-style):** The annotation line for each sequence should follow the format `><locus_name> ...`where: 
  - `<locus_name>` is the locus name of the sequence.
  - `...` represents arbitrary characters. 
  - `<locus_name>` must appear at the beginning of the line, immediately after `>`, followed by a space, and separated from the remaining content.
> **Example:** The sequence file below, downloaded from [PAFTOL](https://www.kew.org/science/our-science/projects/plant-and-fungal-trees-of-life), includes 353 loci from one species in our dataset. In this file, the locus names(e.g., `4848`, `6119`, `5333`) appear immediately after `>`.
```
>4848 Gene_Name:ARC6_2 Species:Elaeagnus_pungens Repository:oneKP Sequence_ID:RBYC
GTTCCCCCTGAGCGCCACGTGTCCATGCCCCTGGATTTTTACCAAATTCTCGGCGCTGAGACACACTATCTTGG...
>6119 Gene_Name:wdhd1_0 Species:Elaeagnus_pungens Repository:oneKP Sequence_ID:RBYC
TCCAGTTGCCTTGCTTCTGGATCTGTTGACCACTCCGTCAAGCTCTACAAGTTTCCCAGTGGGGAGTTTGAGAC...
>5333 Gene_Name:ELP1 Species:Elaeagnus_pungens Repository:oneKP Sequence_ID:RBYC
...
```
- **Format 2 (NCBI-style):** The annotation line for each sequence should follow the format `>... [gene=<locus_name>] ...`, where:
  - `<locus_name>` is the locus name. 
  - `...` represents arbitrary characters.
  - `<locus_name>` must be enclosed within `[gene=` and `]`.
> **Example:** The sequence file below, downloaded from [NCBI](https://www.ncbi.nlm.nih.gov/), includes all loci in the chloroplast CDS region of one species from our test dataset. In this file, the locus names (e.g., `rps12`, `psbA`, `matK`) are enclosed within `[gene=` and `]`.
```
>lcl|NC_035548.1_cds_YP_009412500.1_1 [gene=rps12] [locus_tag=CKM06_pgp043] [db_xref=GeneID:33873710] [protein=ribosomal protein S12] [exception=trans-splicing] [protein_id=YP_009412500.1] [location=complement(join(98050..98075,98612..98843,69461..69574))] [gbkey=CDS]
ATGCCAACGATTAAACAACTTATTAGAAACACAAGACAGCCTATCAAAAATGTCACAAAATCCCCCGCTCTTGGGGGATGTCCTCAGAGGAGAGGAAC...
>lcl|NC_035548.1_cds_YP_009412501.1_2 [gene=psbA] [locus_tag=CKM06_pgp001] [db_xref=GeneID:33873712] [protein=photosystem II protein D1] [protein_id=YP_009412501.1] [location=complement(88..1149)] [gbkey=CDS]
ATGACTGCAATTTTAGAGAGACGCGAAAGCGAAAGCCTATGGGGTCGCTTCTGTAATTGGATAACCAGCACTGAAAACCGTCTTTACATTGGATGGTT...
>lcl|NC_035548.1_cds_YP_009412502.1_3 [gene=matK] [locus_tag=CKM06_pgp086] [db_xref=GeneID:33873721] [protein=maturase K] [protein_id=YP_009412502.1] [location=complement(1723..3240)] [gbkey=CDS]
...
```
> **Notes:** HybSuite v1.1.0 only supports users to integrate single copy sequences (one sequences per locus per sample) into phylogenomic dataset.    
> **Chloroplast CDS preprocessing:** Users need to pre-process the original sequences downloaded from NCBI to remove any duplicated sequences for specific genes within each sample file.



## 2. Rerunning HybSuite

## 3. Retrieving the key results