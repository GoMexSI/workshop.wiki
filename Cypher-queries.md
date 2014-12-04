This pages contains example of cypher queries that are commonly used by the GoMexSI team to explore GoMexSI data using GloBI.

### returns the first ten studies of GoMexSI 
```
START study = node:studies('*:*')
Where study.source='http://gomexsi.tamucc.edu'
RETURN study limit 10
```
or click [here](http://46.4.36.142:7474/webadmin/#/data/search/START%20study%20%3D%20node%3Astudies%28%27*%3A*%27%29%0AWhere%20study.source%3D%27http%3A%2F%2Fgomexsi.tamucc.edu%27%0ARETURN%20study%20limit%2010/)

### find all studies without game id
```
START study = node:studies('*:*')
WHERE has(study.externalId) 
AND study.source =~ '.*gomexsi.*' AND not(study.externalId =~ '.*myfwc.*')
RETURN study.title, study.externalId?
```
