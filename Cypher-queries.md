This pages contains example of cypher queries that are commonly used by the GoMexSI team to explore GoMexSI data using GloBI.

### find first ten GoMexSI studies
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

### find taxon names that did not match against external taxonomy
A handy way of finding possibly incorrect taxon names:
```
START study = node:studies('*:*')
WHERE study.source=~ '.*gomexsi.*'
WITH study
MATCH study-[:COLLECTED]->specimen-[:CLASSIFIED_AS]->taxon-[?:SAME_AS]->otherTaxon, specimen-[:ORIGINALLY_DESCRIBED_AS]->origTaxon
WHERE not(has(taxon.path)) AND not(has(otherTaxon.path)) 
RETURN distinct(origTaxon.name) as `unmatched taxon name`, origTaxon.externalId? as `unmatched taxon id`, study.title as `short reference`, study.source as `source`
```
Go to this [page](http://api.globalbioticinteractions.org:7474/webadmin/#/data/search/START%20study%20%3D%20node%3Astudies%28%27*%3A*%27%29%0AWHERE%20study.source%3D~%20%27.*gomexsi.*%27%0AWITH%20study%0AMATCH%20study-%5B%3ACOLLECTED%5D-%3Especimen-%5B%3ACLASSIFIED_AS%5D-%3Etaxon-%5B%3F%3ASAME_AS%5D-%3EotherTaxon%2C%20specimen-%5B%3AORIGINALLY_DESCRIBED_AS%5D-%3EorigTaxon%0AWHERE%20not%28has%28taxon.path%29%29%20AND%20not%28has%28otherTaxon.path%29%29%20%0ARETURN%20distinct%28origTaxon.name%29%20as%20%60unmatched%20taxon%20name%60%2C%20origTaxon.externalId%3F%20as%20%60unmatched%20taxon%20id%60%2C%20study.title%20as%20%60short%20reference%60%2C%20study.source%20as%20%60source%60%0A/) and click the ```execute``` button to run the query.

### find data import messages (issues) related to gomexsi
```
START study = node:studies('*:*')
MATCH study-[:HAS_LOG_MESSAGE]->msg
WHERE study.source =~ '.*gomexsi.*'
RETURN msg.level as `log level`, msg.msg as `log message`, study.title as `short reference`, study.source as `source`
```
Go to this [page](http://api.globalbioticinteractions.org:7474/webadmin/#/data/search/START%20study%20%3D%20node%3Astudies%28%27*%3A*%27%29%0AWHERE%20study.source%3D~%20%27.*gomexsi.*%27%0AWITH%20study%0AMATCH%20study-%5B%3ACOLLECTED%5D-%3Especimen-%5B%3ACLASSIFIED_AS%5D-%3Etaxon-%5B%3F%3ASAME_AS%5D-%3EotherTaxon%2C%20specimen-%5B%3AORIGINALLY_DESCRIBED_AS%5D-%3EorigTaxon%0AWHERE%20not%28has%28taxon.path%29%29%20AND%20not%28has%28otherTaxon.path%29%29%20%0ARETURN%20distinct%28origTaxon.name%29%20as%20%60unmatched%20taxon%20name%60%2C%20origTaxon.externalId%3F%20as%20%60unmatched%20taxon%20id%60%2C%20study.title%20as%20%60short%20reference%60%2C%20study.source%20as%20%60source%60%0A/) and click ```execute``` to run the query.

### more examples
Please go to [GloBI Cypher Wiki](https://github.com/jhpoelen/eol-globi-data/wiki/cypher), visit [Neo4j GloBI gist page](http://gist.neo4j.org/?192f1e8af5723d3d73c5) or simply google "neo4j cypher" to learn more.
