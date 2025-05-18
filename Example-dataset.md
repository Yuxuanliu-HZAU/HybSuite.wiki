Welcome to the HybSuite wiki!
_Documentation current for HybSuite version 1.1.0_
# Welcome to Example dataset!

## 1. Downloading the example dataset    
Since the example dataset contains the NGS raw data for one species, the size of the dataset might be large if you directly download the dataset by [clicking the link](). We sincerely advise you to download the dataset by using "wget".    
```
wget 
```
After downloading the example dataset in your working directory, you can extract the file by running the command via a terminal:   
```
tar -zxvf HybSuite_test_dataset.tar.gz
```

## 2. Folders and files in the example dataset
The extracted directory test_dataset contains the following folder and files:     
```
Input/
├── SRR_Spname.txt
├── My_Spname.txt
├── Outgroup.txt
├── Reference.fasta
├── Existing_NGS_raw_data/
    ├── Shepherdia_canadensis_1.fq.gz
    └── Shepherdia_canadensis_2.fq.gz
└── Other_seqs/
    ├── Barbeya_oleoides.fasta   
    └── Shepherdia_argentea.fasta
Output/
```
### **1. `./Input`** 
**`./Input`** is the `<input directory>`, which encompasses necessary input `.txt` files. The files and folders in this directory are shown as follows.    
#### (1) Files in `./input`
* **`SRR_Spname.txt`**: A list of 8 SRA accession numbers (typically starting with SRR or ERR) and their corresponding species names which belong to Elaeagnaceae family. The first column contains the SRA accession number, and the second column contains the corresponding species name (tab-separated).    
```
SRR9213887	Hippophae_tibetana
SRR28286044	Hippophae_rhamnoides
SRR31560246	Hippophae_salicifolia
SRR17549378	Elaeagnus_pungens
SRR23618743	Elaeagnus_macrophylla
SRR30566771	Elaeagnus_mollis
SRR12578558	Elaeagnus_angustifolia
SRR24475791	Elaeagnus_oldhamii
```    
- **`My_Spname.txt`**: A list of 1 species name with existing raw data in the folder `Existing_NGS_raw_data`.    
```
Shepherdia_canadensis
```

- **`Outgroup.txt`**: The outgroup species name in this analysis.    
```
Barbeya_oleoides
```

- **`Reference.fasta`**: The target sequences file.     
The gene name for a sequence should be placed immediately after the final hyphen (`-`) in the line, as shown in the `Reference.fasta` for the test data:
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

#### (2) Folders in `./Input`
- **`Existing_NGS_raw_data`**: A folder which contains the raw data of the species specified in **`My_Spname.txt`**.        
Every raw data's filename (without suffix) should correspond with the `<species_name>` in **`My_Spname.txt`**.      
**Paired-end and single-end data are both allowed**. The required format should be as follows: 
  - **paired-end data:** `<species_name>_1.<suffix>` and `<species_name>_2.<suffix>`
  - **single-end data:** `<species_name>.<suffix>`
  - The suffix can be **`fq.gz`** or **`.fq`** or **`.fastq.gz`** or **`.fastq`**              
For example, as for this example dataset, the raw data of the species _"Shepherdia canadensis"_ is paired-end. So the filenames of the data are:      
  `Shepherdia_canadensis_1.fq.gz` and `Shepherdia_canadensis_2.fq.gz`: 

- **`Other_seqs`**: A folder which contains single copy orthology FASTA sequences of other additional species, such as the sequences downloaded from [PAFTOL project](https://treeoflife.kew.org/tree-of-life/).     
There is no need for the user to offer the species name list of these additional sequences. Hybsuite will identify them. But the user needs to make sure the names of these files should have right format, which is required to be: `<species_name>_1.fasta`    
For example, as for this example dataset, the sequence of the species _"Barbeya_oleoides"_ and _"Shepherdia_argentea"_ was named as:    
  `Barbeya_oleoides.fasta` and `Shepherdia_argentea.fasta`

### **2. `./Output`**    
All results produced via HybSuite will be outputted here.

## 3. Running the example dataset    
First of all, change your working directory to the downloaded example dataset file:
```
cd <the path to the directory of "HybSuite_test_dataset">
``` 
After setting the right working directory, you can run the recommended commands as follow.
```
bash <the absolute path to HybSuite-master/bin/HybSuite.sh> --run_to_trees \
-i ./Input \
-o ./Output \
-nt AUTO \
-other_seqs ./Input/Other_seqs \
-my_raw_data ./Input/Existing_NGS_raw_data \
-t ./Input/Reference.fasta \
-conda1 HybSuite \
-conda2 paragone \
-OI 1234567 \
-tree 12345
```