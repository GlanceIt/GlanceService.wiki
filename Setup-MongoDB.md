### Install MongoDB
* `sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 7F0CEB10`
* `echo "deb http://repo.mongodb.org/apt/ubuntu trusty/mongodb-org/3.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.0.list`
* `sudo apt-get update`
* `sudo apt-get install -y mongodb-org`
* run mongod in a separate tab to start the mongo daemon 
* Follow [this tutorial](http://cwbuecheler.com/web/tutorials/2013/node-express-mongo) to create a DB and add data

### Connect to mongo DB CLI 
on the command line run:
`mongo localhost:27017/spotDB`

### Insert sample data using CLI
Refer to [how to insert sample data page](https://github.com/ltmk/GlanceService/wiki/Insert-Sample-Data) to see how to add sample data using CLI. 

### Connect to mongo db using remote MongoHub
1. On the db server (with mongo daemon running) in /etc/mongod.conf comment out `bind_ip = 127.0.0.1`
2. Give port 27017 access to the IP address running MongoHub
3. Set a new connection with mongo db server name and port 27017 and the right db name ('spotDB' here) in MongoHub

### Auto start MongoDB daemon on startup for custom DB location
1. create a /data folder in the folder of your choice. Then to make DB files in the DB folder (dppath) accessible by mongodb, run the following commands ([found here](http://stackoverflow.com/a/22623543)): 
 1. "sudo chown -R mongodb %dbpath%"
 2. "sudo chgrp -R mongodb %dbpath%"

2. Edit /etc/mongod.conf and change the dbpath to the path of the data folder in your app (would be 'somepath/data')
3. run `sudo service mongod start`

### Use a remote mongo server (on the main server)
1. On your remote server (with mongo daemon running) in /etc/mongod.conf comment out `bind_ip = 127.0.0.1`
2. Make sure mongo DB port (27017) on the remote server is accessible from this server (security group settings)
3. Try connecting to remote mongod by running `mongo <remote-server>:27017/testDB` in cmd: 
example: `mongo ec2-54-148-250-227.us-west-2.compute.amazonaws.com:27017/testDB`

4. Query for the DB data by running `db.spotcollection.find().pretty()` in mongo CLI
5. Open app.js
6. Change `var db = monk('localhost:27017/testDB');` to `var db = monk('<remote-server>:27017/testDB');`
