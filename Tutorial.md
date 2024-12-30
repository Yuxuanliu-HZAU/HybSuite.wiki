Welcome to the HybSuite wiki!
_Documentation current for HybSuite version 1.1.0_
# Welcome to the HybSuite tutorial!

## Test dataset    
Since the test dataset contains the NGS raw data for one species, the size of the dataset might be large if you directly download the dataset by [clicking the link](). We sincerely advise you to download the dataset by using "wget".    
```
wget 
```

```
bash HybSuite.sh --run_to_trees \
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
After downloading the test dataset in your working directory, you can extract the file by running the command via a terminal:    
```
tar -zxvf test_dataset.tar.gz
```
The extracted directory test_dataset contains the following folder and files:
### **1. `./Input`** 
**`./Input`** is the `<input directory>`, which encompasses necessary input `.txt` files. The files and folders in this directory are shown as follows.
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

- **`Existing_NGS_raw_data`**: A folder which contains the raw data of the species specified in **`My_Spname.txt`**.     
Every raw data file's name (without suffix) should correspond with the `<species_name>` in My_Spname.txt. **Paired-end and single-end data are both allowed**. The required format should be as follows: 
  - **paired-end data:** `<species_name>_1.<suffix>` and `<species_name>_2.<suffix>`
  - **single-end data:** `<species_name>.<suffix>`
  - The suffix can be **`fq.gz`** or **`.fq`** or **`.fastq.gz`** or **`.fastq`**     
For example, as for this test dataset, the raw data of the species _"Shepherdia canadensis"_ is paired-end. So the filename of the data is: 
```
Shepherdia_canadensis_1.fq.gz
Shepherdia_canadensis_2.fq.gz
```

- **`Other_seqs`**: