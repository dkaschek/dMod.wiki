## PEtab

[PEtab](https://github.com/PEtab-dev/PEtab/) is a data format thought for the straight forward exchange of models between tools with regard to parameter estimation. It covers SBML models along with their data, observables, parameters and condition specifications. dMod supports the import of PEtab files and provides some basic functions for visualization and further testing. 

## Installation

Usage of the PEtab import requires libSBML. The libSBML R source package can be downloaded as tar.gz file provided by [SBML](https://sourceforge.net/projects/sbml/files/libsbml/5.18.0/stable/R%20interface/) and installed as R package. 

```r

install.packages("~/Downloads/libSBML_5.18.0.tar.gz", repos = NULL, type = "source")

```

## Loading a model

In order to use PEtab2dMod and import a model, data, observable, condition and parameter files have to meet the [requirements](https://github.com/PEtab-dev/PEtab/blob/master/doc/documentation_data_format.md) specified by PEtab.

As a first step, we have to load dMod, which includes all necessary PEtab2dMod functions as well as a collection of Benchmark models.  

```r

library(dMod)
library(PEtab2dmod) # hopefully not necessary anymore

```

Now import and plotting functions are available. As an example we will import and plot [Boehm_JProteomeRes2014](https://pubs.acs.org/doi/abs/10.1021/pr5006923), which is a STAT5 activation model in BaF3-EpoR cells.


```{r, eval=TRUE}

importPEtabSBML(modelname = "Boehm_JProteomeRes2014", path2model = "../BenchmarkModels/") 

```
```{r}

plotPEtabSBML(name%in%names(observables))

```

**Happy PEtab import!!**

