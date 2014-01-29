Full harvest of 9522748 records from 108 resources took 4h20m on 14 Nov 2013. Number of records in the original Darwin Core archives can be determined after harvest in the SQL panel in the CartoDB resource table by:

```bash
SELECT sum(count) from resource
```

2014-01-11 124 resources 10379768 records. 8518105 mapper-calls
FAILED
This harvest did not complete successfully because of the following error:
Index Log:
http://index.vertnet-portal.appspot.com/mapreduce/detail?mapreduce_id=157904409240358332B7B

"Error harvesting" "http://danbif.au.dk/ipt/resource.do?r=aves_tanza" "The archive given is a folder with more or less than 1 data files having a txt or csv suffix"
"ERROR: Resource http://danbif.au.dk/ipt/resource.do?r=aves_tanza (The archive given is a folder with more or less than 1 data files having a txt or csv suffix)"

2014-01-19 123 resources ? records. 9265308 mapper-calls ().
SUCCESSFUL (omits http://danbif.au.dk/ipt/resource.do?r=aves_tanza)
Index Log:
http://index.vertnet-portal.appspot.com/mapreduce/detail?mapreduce_id=157897405661548EC449C


