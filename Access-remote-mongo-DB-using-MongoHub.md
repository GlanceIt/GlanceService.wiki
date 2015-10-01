#### 0- Install MongoHub

- Run `ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)" < /dev/null 2> /dev/null ; brew install caskroom/cask/brew-cask 2> /dev/null`
- Run `brew cask install mongohub`

#### 1- Open port 27017 in EC2 security group settings 
In inbound rules for the security group of the EC2 instance add a TCP rule for port 27017 (and 28017 for http interface)

#### 2- Change /etc/mongod.conf

- Comment out bind_ip=127.0.0.1 in order to listen to external interfaces (e.g. remote connections)
- Uncomment httpinterface=true if you want to use the http interface

#### 3- Restart mongod 
run `sudo restart mongod`

#### 4- Configure DB in MongoHub
- Add EC2 name as Address and 27017 as port and the database name to MongoHub. 
- Double click on the new DB and enjoy! 

#### 5- Use the http interface: 
Hit the EC2 instance address with port 28017 to see the http interface



#### Ref
- http://ghosttx.com/2012/03/how-to-connect-to-a-remote-mongodb-server-with-mongohub-for-mac/
- http://stackoverflow.com/questions/14653938/remotely-connecting-to-mongodb-http-interface-on-ec2-server
- http://docs.mongodb.org/ecosystem/tools/administration-interfaces/