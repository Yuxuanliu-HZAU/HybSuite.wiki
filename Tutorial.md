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
-tree 12345 \
-skip_checking TRUE
```
