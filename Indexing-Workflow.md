# Harvest First
Indexing begins with data harvested (https://github.com/VertNet/webapp/wiki/Harvesting-Workflow) to Google Cloud Storage at:

https://cloud.google.com/console/project/apps~vertnet-portal/storage/vertnet-harvesting/data/ 

The harvester automatically makes a folder named for the date the harvest was begun, such as:

https://cloud.google.com/console/project/apps~vertnet-portal/storage/vertnet-harvesting/data/2014-02-06/

Folders are made for each harvested resource using a concatenation of the resource short name from the IPT and a UUID generated during harvest, to create a folder of the form:

https://cloud.google.com/console/project/apps~vertnet-portal/storage/vertnet-harvesting/data/2014-02-06/uta_herps-ab66591b-c17a-47b7-86e7-a6843e602c9b/

Within the folder for the resource are one or more files that have been split into 10000 or less records and prepared for indexing from the original Darwin Core Archive. These files have the usual names from a split command (aa, ab, ac, etc.).

# Then Index
Indexing is in its own code repository at the following URL:

https://github.com/VertNet/dwc-indexer

Make sure the code you are deploying is up to date.

```bash
git checkout master
git pull
git checkout -b feature/newfeature
```

Remove the storage folder and all its contents. This is for local deployment and testing only and should not be deployed to App Engine.

From root, deploy the application to App Engine:
```bash
appcfg.py update .
```
This will deploy to the default version as defined in app.yaml (indexer in the following example):

```bash
application: vertnet-portal
version: indexer
runtime: python27
threadsafe: false
api_version: 1
```

The console should give a log of the deployment, something like this:
```bash
dev:dwc-indexer tuco$ appcfg.py update .
05:08 PM Application: vertnet-portal; version: indexer
05:08 PM Host: appengine.google.com
05:08 PM 
Starting update of app: vertnet-portal, version: indexer
05:08 PM Getting current resource limits.
Email: gtuco.btuco
Password for gtuco.btuco: 
05:08 PM Scanning files on local disk.
05:08 PM Cloning 383 application files.
05:08 PM Compilation starting.
05:09 PM Compilation completed.
05:09 PM Starting deployment.
05:09 PM Checking if deployment succeeded.
05:09 PM Deployment successful.
05:09 PM Checking if updated app version is serving.
05:09 PM Completed update of app: vertnet-portal, version: indexer
05:09 PM Uploading index definitions.
05:09 PM Uploading task queue entries.
```

## Index all resources in a harvest
To index everything in a given harvest directory, run:

http://indexer.vertnet-portal.appspot.com/index-gcs-path?gcs_path=vertnet-harvesting/data/2014-02-06/*&shard_count=32&namespace=[example:index-2014-02-06]&index_name=dwc

tells the application to create an index named dwc in the namespace given using all resources found in the Google Cloud Storage path vertnet-harvesting/data/2014-01-11. Notice the "*" at the end to recursively index all of the files within that path.

## Index one resource
A specific resource can be indexed by adding the path to the harvested folder for the resource, the number of shards to use, the namespace for the resulting index, and the index_name as follows:

http://indexer.vertnet-portal.appspot.com/index-gcs-path?gcs_path=vertnet-harvesting/data/2014-02-06/utep_verts-6b4327e6-42d0-436a-b0e0-e81fddc60c73/*&shard_count=6&namespace=[example:index-2014-02-06]&index_name=dwc

The indexing task can be optimized by setting the shard_count equal to the number of folders within the given resource folder. This will assign a shard per file. You may not get as many shards as you request. Not yet sure why that is. If you do have one shard per file (where all but the last file have 10000 records in them), the job will usually finish within about 20 minutes.

### Monitoring the index job
The following URL will show the status of the mapreduce tasks for the indexer application:

http://indexer.vertnet-portal.appspot.com/mapreduce/status

### Monitoring the logs of the indexing job
In App Engine, the indexing job can be monitored for errors by visiting the URL for the indexer version of the vertnet-portal application in the App Engine Dashboard at:

https://appengine.google.com/logs?app_id=s~vertnet-portal&version_id=indexer.373639464546112887&severity_level_override=0&severity_level=3&filter=&filter_type=regex&date_type=now

The mapreduce status page for the job includes the parameters sent to the job (shard_count, processing_rate, resource, index_name, and namespace). It also shows the number of records processed as "mapper_calls" and the status of individual shards and the job as a whole.

### Possible errors
There are several common errors. The following error appears if the application was deployed without a CartoDB key:
IOError: [Errno 2] No such file or directory: '/base/data/home/apps/s~vertnet-portal/tuco.373419971726177055/vertnet/service/cdbkey.txt

The file vertnet/service/cdbkey.txt is needed to authenticate communication with CartoDB for the vertnet user. Get a copy of the file from an authorized administrator.

The following error appears if the application was deployed without an App Engine authorization file:
IOError: [Errno 2] No such file or directory: '/Users/tuco/Projects/VertNet/webapp/auth.txt'
The file webapp/auth.txt is needed to authenticate communication with App Engine the admin user. Get a copy of the file from an authorized administrator.

The following error appears when App Engine has a glitch. Usually App Engine rcovers from this gracefully by retrying (assumption):
Put #0 failed for doc centennial-museum/utep-vertebrates/081330e7-7974-41cb-9dde-762f2a0b8183 (Transient error, please try again.)

### Searching the index
As and after indexing occurs, queries can be made on the index to see if records are being added. To do so, in the App Engine Console, select Text Search, then enter the namespace for the index and click on "Refresh indexes", then select the index_name from the resulting list. 

Index namespace page:
https://appengine.google.com/search/indexes?&app_id=s~vertnet-portal&version_id=index.373657023138207252

Specific index search page:
https://appengine.google.com/search/documents?app_id=s~vertnet-portal&version_id=indexer&indexname=dwc&namespace=index-2014-02-06

## Deleting a resource from an index
Deleting a resource does not delete an index, even if it is the last resource in the index, it just deletes all documents for the resource in the index. To delete, we pass a “resource” parameter, which is the prefix to all the resource document ids in the index. This id is constructed from the orgname and title columns of the resource table in CartoDB as (orgname slug/title slug). For example, for the orgname "Schmidt Museum of Natural History, Emporia State University" and title "Schmidt Museum of Natural History_Mammals" in the resource table, the resource would be:

schmidt-museum-of-natural-history-emporia-state-university/schmidt-museum-of-natural-history-mammals

The URL to delete the resource from the index runs a task queue:

http://indexer.vertnet-portal.appspot.com/index-delete-resource?resource=schmidt-museum-of-natural-history-emporia-state-university/schmidt-museum-of-natural-history-mammals&index_name=dwc&namespace=[example:index-2014-02-06]

## Using an index
To set an application to use a particular index, edit appengine_config.py (https://github.com/VertNet/webapp/blob/master/appengine_config.py#L40) with the desired index name:

```bash
            return 'index-2014-02-06'
```

# Testing in a Development Environment
To run tests in App Engine on a development environment, install the latest Google App Engine.

In the dwc-indexer directory, get the latest for the branch you are testing. For example,

```bash
cd dwc-indexer
git checkout feature/verbatimrecord
git pull origin feature/verbatimrecord
```

Remove the dwc-indexer/storage folder completely. Then run the dwc-indexer application locally:

```bash
dev_appserver.py --storage_path=./storage .
```

To process the snippets of 10 records or less of harvested data files in the dwc directory into the local data store, open browser to:

```bash
http://localhost:8080/bootstrap-gcs
```

The processed data populate the storage directory and the finished bootstrap process will open the browser to the local blobstore where they are saved at

http://localhost:8000/blobstore

To index the bootstrapped data, use the index_name 'dwc' and namespace 'dwcns' to match the default settings that allow the index to be used in the local portal. Index by opening the browser to:

```bash
http://localhost:8080/index-gcs-path?index_name=dwc&namespace=dwcns&gcs_path=vn-harvest/*
```

A specific subset of resources can be indexed by specifying the appropriate path, such as

```bash
http://localhost:8080/index-gcs-path?index_name=dwc&namespace=dwcns&gcs_path=vn-harvest/kstc*
```

to index all of the resources beginning with kstc at the harvesting storage location.

Check the status of the indexing job from 

```bash
http://localhost:8080/mapreduce/status 
```

and you can also monitor it in the dev_appserver terminal window. When the MR job finishes successfully, the dev_appserver terminal window will display an INFO message similar to this:

INFO     2014-02-12 14:31:43,094 module.py:617] default: "POST /mapreduce/finalizejob_callback/15787653733484AD05D5F HTTP/1.1" 200 -

look at the data in the search interface for the index namespace. For example,

```bash
http://localhost:8000/search/index?namespace=dwcns&index=dwc
```

You can delete a resource by invoking index-delete-resource with resource value equal to the resource_id slug as explained under deleting a resource, above. One can use the optional dryrun parameter, which logs the deletes that would occur, but does not delete them.

```bash
http://localhost:8080/index-delete-resource?resource=charles-r-conner-museum/crcm-vertebrate-collection&index_name=dwc&namespace=dwcns&dryrun=1
```

Stop the dwc-indexer app using CTRL-C in the dev_appserver terminal window.

To use the newly created index in a portal running locally, either clone the webapp repository or check out the latest:

```bash
cd webapp
git checkout master
git pull origin master
```

Run the portal locally:

```bash
dev_appserver.py --storage_path=../dwc-indexer/storage ./app-dev.yaml
```

Open browser to test the portal locally:
http://localhost:8080

# References:
Google App Engine Index Building - https://developers.google.com/appengine/articles/index_building