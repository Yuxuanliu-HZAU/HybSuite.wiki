## How to install HybSuite

HybSite is a shell script, so it is only available for Linux/Unix/WSL users, installing HybSuite is easy, you can directly clone the [github repository](https://github.com/Yuxuanliu-HZAU/HybSuite.git):
```
git clone https://github.com/Yuxuanliu-HZAU/HybSuite.git
```
## How to install dependencies in `conda1` and `conda2` environment

1.Recommended codes for installing dependencies in `conda1` environment:  
```
conda create -n <conda1 environment>
conda activate <conda1 environment>
conda install conda-forge::mamba -y
mamba install bioconda::hybpiper -y
mamba install bioconda::phyx -y
mamba install bioconda::newick_utils
mamba install bioconda::mafft -y
mamba install bioconda::trimal -y
mamba install bioconda::iqtree -y
mamba install bioconda::raxml -y
mamba install bioconda::raxml-ng -y
mamba install r
```
If you are also desire for Coalescent-based trees and visualizing gene tree conflict via [PhypartsPieCharts](https://github.com/mossmatters/phyloscripts/tree/master/phypartspiecharts), you need to install python module 'ete3', R package 'ape' and 'phytools'.
```
pip install ete3
pip install PyQt5
```
```
R
install.packages("phytools")
install.packages("ape")
```

2.Recommended codes for installing dependencies in `conda2` environment:  

```
conda create -n <conda2 environment>
conda activate <conda2 environment>
conda install conda-forge::mamba -y
mamba install bioconda::paragone -y
```
`conda2` environment is for orthology inference algorithms MI/MO/RT/1to1 (Yang and Smith, 2014) and [ParaGone](https://github.com/chrisjackson-pellicle/ParaGone).   
 _In most cases, the discrepancies between ParaGone and other packages are hard to resolve._  

If you think installing these dependencies is too complicated, you can directly run our script: `./bin/Install_all_dependencies.sh` to install all desired dependencies in `conda1` environment and `conda2` environment. And you can define the name of these two conda environments.
```
bash ./bin/Install_all_dependencies.sh <conda1_environment> <conda2_environment>
```