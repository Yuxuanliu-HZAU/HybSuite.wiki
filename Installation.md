* [1. How to install HybSuite](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Installation#1.0-how-to-install-hybsuite)
* [2. How to install dependencies in `conda1` and `conda2` environment](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Installation#2.0-how-to-install-dependencies-in-conda1-and-conda2-environment)    
    * [Method 1: Install dependencies manually](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Installation#method-1-install-dependencies-manually)    
    * [Method 2: Run `./bin/Install_all_dependencies.sh`](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Installation#method-2-run-bininstall_all_dependenciessh-to-install-all-dependencies-in-one-go)    
* [3. Dependencies](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Installation#3.0-dependencies)

## 1. How to install HybSuite    
HybSite is a shell script, so it is only available for Linux/Unix/WSL users, installing HybSuite is easy, you can directly clone the [github repository](https://github.com/Yuxuanliu-HZAU/HybSuite.git):
```bash
git clone https://github.com/Yuxuanliu-HZAU/HybSuite.git
```
After installation, to make it easier to run `HybSuite` from any directory, you can add the `HybSuite-master/bin` directory to your system's `PATH` environment variable.
```bash
echo 'export PATH=$PATH:</path/to/HybSuite-master/bin>' >> ~/.bashrc
source ~/.bashrc
```
And then, you can try to check the help menu by running:
```bash
bash HybSuite.sh -h
```
---
## 2. How to install dependencies in `conda1` and `conda2` environment    
_Why does the user need to install dependencies in two conda environments? Click [here](https://github.com/Yuxuanliu-HZAU/HybSuite?tab=readme-ov-file#dependencies) to check._

### Method 1: Install dependencies manually    
#### (1) Recommended step-by-step commands to install dependencies in the `conda1` environment (specified by `<conda1_environment>`):     
```
conda create -n <conda1_environment>
conda activate <conda1_environment>
conda install conda-forge::mamba -y
mamba install bioconda::hybpiper -y
mamba install bioconda::phyx -y
mamba install bioconda::newick_utils -y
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

#### (2) Recommended step-by-step commands to install dependencies in the `conda2` environment (specified by `<conda2_environment>`):     
```
conda create -n <conda2_environment>
conda activate <conda2_environment>
conda install conda-forge::mamba -y
mamba install bioconda::paragone -y
``` 

### Method 2: Run `./bin/Install_all_dependencies.sh` to install all dependencies in one go        
If you feel the above installation steps are too complicated, you can directly run our script: `./bin/Install_all_dependencies.sh` to install all desired dependencies. You can define the names of these two conda environments while running this command by `<conda1_environment>` and `<conda1_environment>`.
```bash********
bash ./bin/Install_all_dependencies.sh <conda1_environment> <conda2_environment>
```
---
## 3. Dependencies

#### (1) Dependencies for `conda1` environment

* [HybPiper](https://github.com/mossmatters/HybPiper)
* [Phyx](https://github.com/FePhyFoFum/phyx)
* [Newick_Utilities](https://github.com/tjunier/newick_utils)
* [MAFFT](https://github.com/GSLBiotech/mafft)  
* [TrimAl](https://github.com/inab/trimal)
* [ModelTest-NG](https://github.com/ddarriba/modeltest)
* [IQ-TREE](http://trimal.cgenomics.org/)
* [RAxML](https://github.com/stamatak/standard-RAxML)  
* [RAxML-NG](https://github.com/amkozlov/raxml-ng)
* [R](https://www.r-project.org/about.html)≥3.2.0
    * [ape](https://cran.r-project.org/web/packages/ape/index.html)
    * [phytools](https://cran.r-project.org/web/packages/phytools/index.html)
* [Python](https://www.python.org/downloads/)
    * [ete3](http://etetoolkit.org/)
    * [PyQt5](https://pypi.org/project/PyQt5/)

#### (2) Dependencies for `conda2` environment
 
* [ParaGone](https://github.com/chrisjackson-pellicle/ParaGone).