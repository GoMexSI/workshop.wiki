This page contains example of R scripts for educational purposes.

### install rglobi

```R
install.packages('devtools')
devtools::install_github('ropensci/rglobi')

# retrieve all prey of humans
prey <- rglobi::get_prey_of('Homo sapiens')

# show first bunch of prey items
head(prey)

```

### create a heat map (advanced)
This recreates a version of figures 4 from [Poelen et al. 2014](http://dx.doi.org/10.1016/j.ecoinf.2014.08.005).

```R
# download R script and execute it
source('https://gist.githubusercontent.com/jhpoelen/cbcce87fbd785cc8a1a/raw/ad757ce57d0391ccb7a7c18cfb3d9cede2dc144a/createDistributionMap.R')
```

