## From source

The suggested installation method for MOSCA is compiling it from source code. To install MOSCA from source code, run
```
wget https://github.com/iquasere/MOSCA/archive/refs/tags/X.X.X.zip
unzip X.X.X.zip
bash MOSCA-X.X.X/workflow/envs/install.bash
```
where ```X.X.X``` should be substituted by the version of MOSCA you intend to run (latest is ```1.4.0```, check them [here](https://github.com/iquasere/MOSCA/releases)). These commands require ```git``` and ```conda``` available in the system. **Do note that the installation script will install mamba on your current environment, which shouldn't be a problem, as it is a superior installation software to conda.** To check if the installation was successful, run
```
mosca.py --version
```
If that command is over without error, you have successfully installed MOSCA!

## Using docker 

To use MOSCA's biocontainer, Docker must first be installed.
```
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io
```
After having docker installed in the system, pull MOSCA's image from DockerHub.
```
docker pull iquasere/mosca
```

## Bioconda

The primary installation distribution for MOSCA used to be the Bioconda package. The most recent version of MOSCA in Bioconda does not provide the functionalities added to the tool since it last could be updated there. To use MOSCA through Bioconda, an environment must be created containing all its dependencies, with 
```
conda create -n mosca -c conda-forge -c bioconda -c anaconda mosca
```
Activate the environment with 
```
conda activate mosca
```

### Installation with Mamba

Because the conda solver may often not be capable of solving conflicts, installation with ```mamba``` may be necessary. Install MOSCA from Bioconda with mamba as following
```
conda install -c conda-forge mamba
mamba install mosca -c conda-forge -c bioconda -c anaconda
```

### MOSCA's biocontainer

As per Bioconda's distribution, a Biocontainer is also available. Pull it with:
```
docker pull quay.io/biocontainers/mosca
```