This page contains example of R scripts for educational purposes.

### install rglobi

most recent version (not yet released to CRAN)
```R
install.packages('devtools')
devtools::install_github('ropensci/rglobi')
```

stable version (might not include most recent features)
```R
install.packages('rglobi')
```

### food of king mackerel (_Scomberomorus cavalla_)
This is an example on how to retrieve king mackerel food items reported by gomexsi:

```R
# retrieve all prey of king mackerel (Scomberomorus cavalla)
# note that the accordingto parameter is support by rglobi versions 0.2.7 and up.
king_mackerel_food <- rglobi::get_interactions_by_taxa('Scomberomorus cavalla', interactiontype = 'eats', accordingto = 'gomexsi')
king_mackerel_prey_names <- unique(king_mackerel_food$target_taxon_name)

# show first bunch of prey items
head(king_mackerel_prey_names)
```

This should result in something like:
```
[1] "Anguilliformes" "Actinopterygii" "Teuthida"       "Synodontidae"  
[5] "Labridae"       "Eucinostomus"
```

### get unique predator taxon count reported by studies shared by gomexsi

```R
rglobi::query('START study = node:studies("*:*") WHERE study.source =~ ".*gomexsi.*" WITH study MATCH study-[:COLLECTED]-predator-[:ATE|PREYS_ON]->prey, predator-[:CLASSIFIED_AS]->predatorTaxon RETURN count(distinct(predatorTaxon.name))')
```
See [related rglobi issue](https://github.com/ropensci/rglobi/issues/16).

### create a heat map (advanced)
This recreates a version of figures 4 from [Poelen et al. 2014](http://dx.doi.org/10.1016/j.ecoinf.2014.08.005) using a the R script [createDistributionMaps.R](https://gist.github.com/jhpoelen/cbcce87fbd785cc8a1ae).

```R
# ensure to install 
install.packages('devtools')
# trick to download and source the referenced gist at: https://gist.github.com/jhpoelen/cbcce87fbd785cc8a1ae 
devtools::source_gist('cbcce87fbd785cc8a1ae')
```

takes a while to run the script (~minutes) and the output should look something like:
```
retrieving [http://api.globalbioticinteractions.org/spatialInfo?type=csv&bbox=12.5,-82.5,22.5,-72.5]... done.
retrieving [http://api.globalbioticinteractions.org/spatialInfo?type=csv&bbox=162.5,-82.5,172.5,-72.5]... done.
retrieving [http://api.globalbioticinteractions.org/spatialInfo?type=csv&bbox=-2.5,-92.5,7.5,-82.5]... done.
wrote distribution graph to ../figures/distribution_number_of_interactions.png 
wrote distribution graph to ../figures/distribution_number_of_interactions_with_timestamp.png 
wrote distribution graph to ../figures/distribution_number_of_distinct_interactions.png 
wrote distribution graph to ../figures/distribution_number_of_distinct_studies.png 
wrote distribution graph to ../figures/distribution_number_of_distinct_study_sources.png 
wrote distribution graph to ../figures/distribution_number_of_distinct_locations.png 
```
The graphs are written to the file system.

