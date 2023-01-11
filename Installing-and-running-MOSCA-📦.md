Installing and running MOSCA is easy! Follow these steps to get started:

## Prerequisites 📋

Before you can install and run MOSCA, you need to make sure you have [Mamba](https://anaconda.org/conda-forge/mamba) installed.

## Installing the Pipeline 💾

To install MOSCA, follow these steps:

### 1. Get MOSCA's code

Obtain the latest release (suggested) by checking the last version at the [releases page](https://github.com/iquasere/MOSCA/releases) and running
```
wget https://github.com/iquasere/MOSCA/archive/refs/tags/{VERSION}.zip
unzip {VERSION}.zip
``` 
or clone the repository to your local machine:
```
git clone https://github.com/iquasere/MOSCA.git
```
### 2. Run install script of MOSCA

If you downloaded the latest release:
```
bash MOSCA-{VERSION}/workflow/envs/install.bash
```
If you cloned the repo:
```
bash MOSCA/workflow/envs/install.bash
```
### 3. Activate MOSCA's environment

```
conda activate mosca
```

## Running the Pipeline 🏃‍♂️

To check if MOSCA was properly installed, run:
```
mosca.py -v
```
To run MOSCA, use the following command:
```
mosca.py -c config.json
```
That's it! You're now ready to use MOSCA to analyze your meta-omics data. 🔍