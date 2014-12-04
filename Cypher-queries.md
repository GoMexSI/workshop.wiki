This query returns the first ten studies of GoMexSI 
```
START study = node:studies('*:*')
Where study.source='http://gomexsi.tamucc.edu'
RETURN study limit 10
```