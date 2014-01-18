Harvesting begins with the content of the resource_staging table in CartoDB. This table is updated manually as new resources become harvestable.
CartoDB user: vertnet
https://vertnet.cartodb.com/tables/resource_staging/

Resources not in IPT have IPT=false in this table. NOTE: This should be deprecated. We will harvest only from IPTs. We have a private unregistered IPT for Darwin Core Archives that aren't served in an IPT otherwise. This IPT will be used only for the VertNet publishing workflow.

If not done previously, download and install EC2 API Tools from 
http://aws.amazon.com/developertools/351
http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/SettingUp_CommandLine.html

Set up the access keys in ~/.bashrc and paths in ~/.bash_profile.

Login to Amazon Elastic Compute Console at: 
https://console.aws.amazon.com/ec2/v2/home?region=us-east-1

Go to key pairs panel. For a new access point (new dev machine, for example), click on Create Key Pair. Give it a new name. Will download the private key to the file named [keyname].pem on the machine you're logged in from. Change the permissions of the .pem file specifically to read/write for the user only:
```bash
chmod 0600 ~/.ssh/vn2013-12-17.pem
```
For further reference see:
http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html

Use this new Key pair name (vn2013-12-17 in the following example) to launch an instance of the image ami-5cebac35 created specifically for harvesting:
```bash
ec2-run-instances ami-5cebac35 -n 1 -k vn2013-12-17 --instance-type m3.xlarge -O $AWS_ACCESS_KEY -W $AWS_SECRET_KEY
```

Make note of the charges on the EC2 account in order to get the difference after harvesting (https://portal.aws.amazon.com/gp/aws/developer/account?ie=UTF8&action=activity-summary). Note charges are for instance time, mostly, at $0.45 per hour.
Confirm the instance is running at:

https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#Instances:

Click on the instance to see the details, including the DNS entry, which can also be determined from:
```bash
ec2-describe-instances -O $AWS_ACCESS_KEY -W $AWS_SECRET_KEY
```
It should be something of the form:
ec2-50-19-163-49.compute-1.amazonaws.com

ssh into that instance using the key pair name, user ubuntu, and DNS entry:
```bash
ssh -i ~/.ssh/vn2013-12-17.pem ubuntu@[ec2-50-19-163-49].compute-1.amazonaws.com
```
Once logged in, from the home directory, bootstrap the instance with software needed for harvest:
```bash
curl -O https://raw.github.com/VertNet/gulo/develop/dev/bootstrap.sh
chmod a+x bootstrap.sh
./bootstrap.sh
```
Question: There is also an ec2-bootstrap.sh on GitHub. What is that for?

At this point there should be a folder called gulo. Make sure that has the latest code:
```bash
cd gulo
git checkout develop
git pull origin
```
The default Amazon Machine Image (AMI) has two volumes, of 8GB and 40GB respectively. 40GB is not enough for a full harvest. As of 14 Nov 2013, with 108 resources and 9.5M records consisting of 21.14GB, 100GB of disk space was sufficient. If space is a problem during harvest, errors will occur such as the following:

"ERROR: Resource http://ipt.vertnet.org:8080/ipt/resource.do?r=kstc_schmidt_birds (Failed to create directory within 10000 attempts (tried 1384385786425-0 to 1384385786425-9999))"
IllegalStateException Failed to create directory within 10000 attempts (tried 1384385786425-0 to 1384385786425-9999)  com.google.common.io.Files.createTempDir (Files.java:443)

To avoid this, before harvesting, create a new volume with enough space in the EC2 console in the Volumes panel, create volume. It must use the same region as the instance. Standard configuration, no snapshot. Attach it. Determine the attachment location in /dev, something like /dev/sdf or /dev/xvdf.
Make the file system on the drive and mount it with owner ubuntu:
```bash
sudo mkfs -t ext3 /dev/xvdf
sudo mount /dev/xvdf /mnt/beast
sudo chown ubuntu:ubuntu /mnt/beast
```
There should now be a folder called /mnt/beast with owner ubuntu.

Following the guidelines at https://developers.google.com/storage/docs/gsutil_install#authenticate, run
```bash
gsutil config
```
use the authentication code for the project_id "vertnet-project".

If the harvest will be for a subset of resources, create a list of the access points for the resources in the file /home/ubuntu/resource_list.txt, where this file contains the list of URLs IPT resources. For example, 
```bash
http://ipt.vertnet.org:8080/ipt/resource.do?r=ccber_mammals. 
```

Ready to harvest:
```
cd gulo
git checkout develop
git pull origin
(screen -m)
lein repl
```
when the repl comes up with the prompt:
```bash
(use 'gulo.harvest)
```
There will be an error that does not matter:
```bash
SLF4J: Failed to load class "org.slf4j.impl.StaticLoggerBinder".
SLF4J: Defaulting to no-operation (NOP) logger implementation
SLF4J: See http://www.slf4j.org/codes.html#StaticLoggerBinder for further details.
nil
user=>
```
Enter
```bash
(in-ns 'gulo.harvest)
```
response will be:
```bash
#<Namespace gulo.harvest>
gulo.harvest=>
```

Note the time if you want to track progress and then harvest:

To harvest a list of resources from the resource_list.txt file:
```bash
(harvest-all "/mnt/beast" :path-file "/home/ubuntu/resource_list.txt")
```

To harvest all registered resources, sync the resource_staging table on CartoDB and populate the resource table at https://vertnet.cartodb.com/tables/resource. 
```bash
(sync-resource-table)
```
Check the table to be sure that the counts are all correct. Old IPTs were a problem getting metadata at one point. There was no count problem 14 Nov 2013. If there is a problem, set the counts in the resource table to be in accord with the counts in IPT source.

```bash
(harvest-all "/mnt/beast")
```
One can detach/reattach screen to monitor progress as well as ssh in and out.

One can monitor progress on Google Cloud Storage as well. Data will go to a folder with today's date in the form yyyy-mm-dd that can be accessed from the Google Cloud Storage Console:

https://cloud.google.com/console/project/apps~vertnet-portal/storage/vertnet-harvesting/data/

or with gsutil, using, for example: 
```bash
gsutil du -ch gs://vertnet-harvesting/data/2014-01-11
```

Harvest should finish up with something like this:
```bash
"Downloading records from http://ipt.vertnet.org:8080/ipt/resource.do?r=amnh_mammals"
"290333 records found"
"Writing to /mnt/beast/2013-12-17/amnh_mammals-80b02e05-a008-4a71-a424-cf0937558e71/amnh_mammals-80b02e05-a008-4a71-a424-cf0937558e71.csv"
"Done harvesting amnh_mammals"
"Copying /mnt/beast/2013-12-17/amnh_mammals-80b02e05-a008-4a71-a424-cf0937558e71 to gs://vn-harvesting/data/2013-12-17/"
"Harvest complete."
nil
```

Set the Access Control List to make the harvested files publicly readable:
```bash
dev:gulo tuco$ gsutil -m setacl -R -a public-read gs://vn-harvesting
You are using a deprecated alias, "setacl", for the "acl" command.
Please use "acl" with the appropriate sub-command in the future. See
"gsutil help acl" for details.
```
Full harvest of 9522748 records from 108 resources took 4h20m on 14 Nov 2013. Number of records can be determined in SQL panel in CartoDB resource table by 
```bash
SELECT sum(count) from resource
```

For 2014-01-11 harvesting run, resource table showed 124 resources with 10379768 records. Uncertain if this harvest completed successfully.

Remember to Terminate the EC2 instance (https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#Instances:) and delete and associated volumes (https://console.aws.amazon.com/ec2/home?region=us-east-1#s=Volumes) in order to avoid incurring ongoing costs when the instance is not being used.