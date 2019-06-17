**Mongodb command to restore data:**

>mongorestore --verbose C:\Users\dm6f9\MyRepositories\ModelHubBackend\VipraHubBackend-master\dump\viprahub --host Cluster0-shard-
0/cluster0-shard-00-00-6rknx.mongodb.net:27017,cluster0-shard-00-01-6rknx.mongodb.net:27017,cluster0-shard-00-02-6rknx.mongodb.net:27017 --ssl --username naveena --password <PASSWORD>--authentication
Database admin --db <DATABASENAME>

Before using restore use mongodump to dump the data into floder so that mongorestore will get data from that folder:
>mongodump --db viprahub --collection kerasfitmodels


**Reference:** https://stackoverflow.com/questions/56635962/how-to-clone-copy-data-from-local-mongodblocalhost27017-to-remote-mongodb/56636059#56636059
