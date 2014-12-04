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

