* [1. How to install HybSuite](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Installation#1.0-how-to-install-hybsuite)
* [2. How to install dependencies in `conda1` and `conda2` environment](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Installation#2.0-how-to-install-dependencies-in-conda1-and-conda2-environment)    
    * [Method 1: Run `./bin/Install_all_dependencies.sh` (more recommended)](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Installation#method-1-run-install_all_dependenciessh-to-install-all-dependencies-in-one-go-more-recommended)
    * [Method 2: Install dependencies manually](https://github.com/Yuxuanliu-HZAU/HybSuite/wiki/Installation#method-1-install-dependencies-manually) 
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

### Method 1: Run `Install_all_dependencies.sh` to install all dependencies in one go (more recommended)     
The most convenient way to install all dependencies for HybSuite is directly running our script: `HybSuite-master/Install_all_dependencies.sh` to install all desired dependencies.   
Before running this script, activate the your target conda environment.
```bash********
conda activate <conda_environment_name>
bash HybSuite-master/Install_all_dependencies.sh
```
### Method 2: Install dependencies manually
If you fail to install some dependencies when running `Install_all_dependencies.sh`, then it is more advisable to install dependencies manually. Just follow the following steps:       
```
conda create -n <conda_environment_name>
conda activate <conda_environment_name>
conda install conda-forge::mamba -y
mamba install python=3.9.15 -y
mamba install bioconda::hybpiper -y
mamba install bioconda::paragone -y
mamba install bioconda::amas -y
mamba install bioconda::sra-tools -y
mamba install conda-forge::pigz -y
mamba install bioconda::newick_utils -y
mamba install bioconda::mafft -y
mamba install bioconda::trimal -y
mamba install bioconda::iqtree -y
mamba install bioconda::raxml -y
mamba install bioconda::raxml-ng -y
mamba install r
pip install ete3
pip install PyQt5
pip install phylopypruner
pip install phykit
```
```
R
install.packages("phytools")
install.packages("ape")
```
---
## 3. Dependencies

* [sra-tools](https://github.com/ncbi/sra-tools)
* [pigz](https://github.com/madler/pigz)
* [HybPiper](https://github.com/mossmatters/HybPiper)>=2.2.0
* [ParaGone](https://github.com/chrisjackson-pellicle/ParaGone)=1.1.1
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
* [Python](https://www.python.org/downloads/)=3.9.15
    * [ete3](http://etetoolkit.org/)
    * [PyQt5](https://pypi.org/project/PyQt5/)
    * [PhyloPyPruner](https://pypi.org/project/phylopypruner/)
    * [PhyKit](https://github.com/JLSteenwyk/PhyKIT)