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
