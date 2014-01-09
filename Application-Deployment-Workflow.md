Application deployment begins with having new web site content or capability that needs to be viewed or tested. Usually this is done by developing a well-scoped feature in a branch of the code, and deploying that feature to a test version of the application on AppEngine. Once a feature is tested, it can be merged with the main branch and deployed to the default production web application (prod) at vertnet-portal.appspot.com, where it is publicly accessible via portal.vertnet.org. A list of the versions for the vertnet-portal application can be accessed via the Versions list on the Google App Engine dashboard at:

https://appengine.google.com/dashboard?&app_id=s~vertnet-portal

To deploy, first run 'node' while in the webapp/tools directory to compile the javascript:
```bash
cd tools
node r.js -o build.js
```

Note: If nodejs is not already installed, download and install it and make sure it is accessible from the system path.

From the webapp directory, deploy to a test version 'myversion' of the application using the following command (do not use 'prod' as the version name for testing, as this is the default version reserved for the production application):
```bash
cd ..
appcfg.py update . -V myversion 
```

You will be asked to enter a gmail address and password that has administrative rights to the application. To see if you have these rights, open the project dashboard at the following URL:

https://appengine.google.com/dashboard?&app_id=s~vertnet-portal

If the deployment goes well, there should be no reported errors, and the output from appcfg.py should be something like this:
```bash
02:13 PM Cloning 94 static files.
02:13 PM Cloning 377 application files.
02:13 PM Uploading 3 files and blobs.
02:13 PM Uploaded 3 files and blobs
02:13 PM Compilation starting.
02:13 PM Compilation completed.
02:13 PM Starting deployment.
02:13 PM Checking if deployment succeeded.
02:13 PM Deployment successful.
02:13 PM Checking if updated app version is serving.
02:13 PM Completed update of app: vertnet-portal, version: gittest
02:13 PM Uploading index definitions.
02:13 PM Uploading task queue entries.
```

After deployment, the version should be accessible at a URL based on the version name given:

http://[version].vertnet-portal.appspot.com