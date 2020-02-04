This page offers a tutorial on how to construct a ```conda environment``` which hosts a comprehensive toolkit to perform scRNA analysis in python. _This environment is not to be confused with the singularity container used to process the `fastq` reads on lugh._

Firstly, if you have not installed anaconda on your local machine, do so via the following link: https://www.anaconda.com/distribution/

![](https://github.com/BarryDigby/scRNA-Seq/blob/master/images/Screenshot%20from%202020-01-22%2016-48-45.png)

You may choose whichever version of python you want, we will be creating a separate environment with its own version of python regardless. 

Open a terminal and locate the ```Anaconda3-2019.10-Linux-x86_64.sh``` script. It will most likely be in your downloads.. 

``` bash
cd /home/barry/Downloads

bash Anaconda3-2019.10-Linux-x86_64.sh
```

Agree to all of the prompts. ```Anaconda3``` will be installed at your home directory. 

Now we will create a ```conda environment``` to install all of the necessary tools without interfering with any of our local machines configurations. To do this, we will use the ```sc-tutorial.yml``` file provided in the **<> code** section of this repository. Download the file to your local machine and enter the following into your command line:
``` bash
conda env create -f sc-tutorial.yml
conda activate scRNA
```
You are now in the scRNA environment we created. We will need to install one R package manually whilst in the environment. First, invoke R within the container:
```bash
R
```
```R
> if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")

> BiocManager::install("scran")
```
You will be asked to choose your mirror for BiocManager, select Ireland. In my own experience, the installation took ~15 minutes and hung when solving the environment. The output in the terminal looked as follows, however `ctrl + c` returned to R. **Make sure it gets to this step i.e DONE (scran)** :
``` bash
** R
** inst
** byte-compile and prepare package for lazy loading
** help
*** installing help indices
** building package indices
** installing vignettes
** testing if installed package can be loaded from temporary location
** checking absolute paths in shared objects and dynamic libraries
** testing if installed package can be loaded from final location
** testing if installed package keeps a record of temporary installation path
* DONE (scran)

The downloaded source packages are in
	‘/tmp/Rtmptuviio/downloaded_packages’
Updating HTML index of packages in '.Library'
Making 'packages.html' ... done
Old packages: 'broom', 'callr', 'dplyr', 'hexbin', 'jsonlite', 'pkgmaker',
  'prettyunits', 'repr', 'rlang', 'rngtools', 'tidyr', 'tidyselect', 'vctrs',
  'yaml'
```

You can type `ctrl + c` at this step. Now load the library:
```R
> library(scran)
```

All good :) 

To exit the environment, type ```conda deactivate```. Remember to activate this environment before attempting to conduct the scRNA analysis!

#### Jupyter notebook
This page is a handy reminder of the most used keyboard shortcuts for ```jupyter notebook``` http://maxmelnick.com/2016/04/19/python-beginner-tips-and-tricks.html