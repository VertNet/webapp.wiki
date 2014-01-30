Indexing begins with data harvested (https://github.com/VertNet/webapp/wiki/Harvesting-Workflow) to Google Cloud Storage at https://cloud.google.com/console/project/apps~vertnet-portal/storage/vertnet-harvesting/data/.

To run tests in App Engine on a development environment, install the latest Google App Engine.
In the data folder, download and unzip a local datastore from https://www.dropbox.com/sh/hp4hfc4oe9e2z1y/xa9AdMA6Xn.

Clone or go into the VertNet/webapp project and get the latest:
```bash
cd webapp
git checkout master
git pull
```
Get the latest of any branch to test:
```bash
get checkout feature/index
vi app-dev.yaml
add rule
- url: /mr.*
  script: admin.handler
save file
restart ./dev.sh
```


To set an application to use a particular index, edit appengine_config.py (https://github.com/VertNet/webapp/blob/master/appengine_config.py#L40) with the desired index name:

```bash
            return 'index-2013-08-08'
```


The code for the index request handler can be found in admin.py

Running the index job:

http://index.vertnet-portal.appspot.com/mr/indexall?path=vertnet-harvesting/data/2014-01-11*

tells the application to create an index using all resources found in the Google Cloud Storage path vertnet-harvesting/data/2014-01-11.

A specific resource can be indexed by adding the path to the harvested folder as follows:

http://index.vertnet-portal.appspot.com/mr/indexall?path=vertnet-harvesting/data/2014-01-11/birdsnonpasserines-40772d5b-3659-4ac1-b7f1-05fa335154a8*

Monitoring the index job:
http://index.vertnet-portal.appspot.com/mapreduce/status

Monitoring the logs of the indexing job:
AppEngine
Application: vertnet-portal
Version: index
https://appengine.google.com/logs?&app_id=s~vertnet-portal&version_id=index.372963992289942453#offset-ClI1MmQwOGRmYzAwZmYwNWQ2M2E1ZDQ2YjM2ZTAwMDE3MzdlNzY2NTcyNzQ2ZTY1NzQyZDcwNmY3Mjc0NjE2YzAwMDE2OTZlNjQ2NTc4MDAwMTAw

Possible error:
IOError: [Errno 2] No such file or directory: '/base/data/home/apps/s~vertnet-portal/tuco.373419971726177055/vertnet/service/cdbkey.txt

The file vertnet/service/sdbket.txt the key file to authenticate communication with CartoDB.

Example finished index when mapreduce job says "Success":

https://appengine.google.com/search/documents?app_id=s~vertnet-portal&version_id=index.372963992289942453&indexname=dwc&namespace=index-2014-01-10

Changing the index in the running app:
https://github.com/VertNet/webapp/blob/master/appengine_config.py#L40

References:
Google App Engine Index Building - https://developers.google.com/appengine/articles/index_building
