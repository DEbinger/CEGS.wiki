## When setting up a Droplet:
* Will get SSH access as root
* Create an admin user
* ALWAYS log in as an admin user and sudo things. DON’T access via root
* install SSH pub key into the box

## Actually setting up a Droplet:
* Create Droplet
* Choose Ubuntu 64bit
* Private networking - if we have machines talking to each other, private subnet
* ssh root@104.236.144.89
* useradd -m -g users -G sudo -s /bin/bash admin
* cp -a .ssh /home/admin
* chown -R admin:root /home/admin/.ssh
* passwd admin
* change over to admin user
* sudo apt-get updatecd 
* sudo apt-get install postgresql

Turn on/off postgres server
sudo service postgresql status
sudo service postgresql start
sudo service postgresql reload (reload config)

sudo su postgres -c psql

To Access the Running Server by becoming the Postgres user:
sudo su postgres -c psql
can do psql, regular psql commands

Create a db
Create a user and password

Change auth to allow a login using the password just created
sudo vim /etc/postgresql/9.5/main/pg_hba.conf
check config
use this:
psql -h localhost -U buoydbuser -W buoydb <---------------unique to project
should be able to log in
in db now

How to access db from local:
psql -h 162.243.106.203 -U buoydbuser -W buoydb <---------------unique to project
Password for user buoydbuser: <---------------unique to project
psql: could not connect to server: Connection refused
	Is the server running on host "162.243.106.203" and accepting
	TCP/IP connections on port 5432?
!!!Don't want anyone accessing the db with just a password in the way

Connect to the db using a secure tunnel (SSH)
- Use SSH settings to create a tunnel to access our db's securely

2 terminals:
open tunnel:
ssh -N -L 5439:localhost:5432 admin@162.243.106.203 <---------------unique to project

use connection string:
h is now localhost
psql -h localhost -p 5439 -U buoydbuser -W buoydb <---------------unique to project

open in Postico with localhost and port 5439

add everyone's SSH keys to cat .ssh/authorized_keys file


## Reading file permissions
d|rwx|r-x|r-w
directory|owner|group|everyone-else

* want just the owner to read: -rw-------
* d = directory
* - = file
* l = longlist
* a = all
* h = human readable


## Steps
* `#` = unsafe, root
* `$` = ok
* pwd = home
* whoami = user
* passwd = change root password
* useradd - -help
* useradd -m -g users -G sudo -s /bin/bash admin
   * lowercase g is one group, uppercase G is additional groups
* passwd admin
* install SSH pub key into the box (/home/admin/.ssh/authorized_keys)
  * pwd (print working directory)
  * mkdir .ssh
  * ls -a (make sure .ssh is there)
  * touch .ssh/authorized_keys
  * ls -a
* new terminal
  * cat ~/.ssh/id_rsa.pub
  * copy the whole thing (should start with ssh-rsa)
* back to other terminal - put it into the authorized_keys file
  * vi .ssh/authorized_keys
  * paste the key into this file
  * ls-lah
  * sudo chown admin:root .ssh/authorized_keys
    * change ownership
  * sudo chmod 500 .ssh
    * edits rights back to dr-x------
    * [chmod guide](http://linuxcommand.org/lts0070.php)
    
## NGINX Setup

* ssh into admin
* sudo apt-get install nginx
* admin@1005521f9d7e:/etc/nginx/sites-available$ cp default default.bak
	cp: cannot create regular file 'default.bak': Permission denied
* sudo !!
* sudo cp default default.bak
	admin@1005521f9d7e:/etc/nginx/sites-available$ ls
	default  default.bak
	sites-enabled should be empty
	* Sites available: Everything lives here, even if it's not final 
	* Site enabled: The enabled stuff. All of these will also be in Sites Available
* sudo rm default
* vi default
* update default contents to: https://github.com/devleague/Basic-VPS-Deployment-Resources/blob/master/static/static.conf
* create a backup of the old settings: admin@1005521f9d7e:/etc/nginx/sites-available$ cp default static-site.bak


Set up a SIM link:
* rather than typing in `nodejs` to go to node mode, type in `node` instead
* sudo ln -s /usr/bin/nodejs /usr/bin/node
* type in `node`
* check node version `node -v`
* install node: npm install -g n
* sudo n lts
* use LTS (long term support) version = 6.10.2 right now

* should be in node mode

Make a new folder in /srv named counter_app
* Give admin permissions to the counter_app folder: admin@1005521f9d7e:/srv$ sudo chown admin:www-data counter_app/

Push files from local into ssh'ed server
From Local: 
* scp package.json AndreaCore:/srv/counter_app/ <---------------unique to project
* scp index.js AndreaCore:/srv/counter_app/ <---------------unique to project

Install dependencies:
admin@1005521f9d7e:/srv/counter_app$ npm install <---------------unique to project

Install curl:
* sudo apt-get install curl

TEST NGINX BEFORE RESTARTING:
* admin@1005521f9d7e:/etc/nginx/sites-available$ sudo service nginx configtest

### Run Node even if we log out of our server
* sudo npm install pm2 -g
* pm2
* pm2 start index.js
* pm2 restart index.js

### Run multiple processes on multiple cores
1 core = 1 instance of Node
4 ports. Each port can have it's own running service
* https://github.com/devleague/Basic-VPS-Deployment-Resources/blob/master/node-app/round-robin.conf
* Stateless services so it can scale 
* Use Redis to save sessions across multiple servers

```
upstream node_app {
 server 127.0.0.1:3000;
 server 127.0.0.1:3001;
 server 127.0.0.1:3002;
 server 127.0.0.1:3003;
}
```

## Debug
* Check file permissions 
* Check that /var/www/appname/ is r+x



## Connect Postgres Server to Allow Connections from Only Another Droplet
- in DB droplet: 
`sudo vim /etc/postgresql/9.5/main/pg_hba.conf`

```
# IPv6 local connections:
host    all             all             ::1/128                 md5
host    all             all             10.128.6.93/32          md5
host    all             all             10.128.17.12/32          md5
```

`sudo service postgresql restart`


## Install Postgresql
`sudo apt-get install postgresql-client`

`psql -U buoydbuser -h 10.128.6.93 -W buoydb`

`sudo vim /etc/postgresql/9.5/main/postgresql.conf`
listen_addresses = '10.128.6.93, localhost'     # what IP address(es) to listen on;
`sudo service postgresql restart`
