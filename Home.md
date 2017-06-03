# Packaging hackmd

see 
- https://docs.sandstorm.io/en/latest/vagrant-spk/packaging-tutorial/
- https://github.com/hackmdio/hackmd

## Choosing a platform stack

Requirements:
- node.js >6.x
- SQL database with utf8 support - maybe keep it simple and use SQLite
- npm (and its dependencies, especially uWebSockets, node-gyp)

Decision:
- let's use the `diy` stack as we don't need anything apart from these

## Building

### pull files:

```bash
cd Programming/sandstorm
git clone https://github.com/zeigerpuppy/hackmd
cd hackmd
```

### get stack

```
vagrant-spk setupvm diy
```

there will now be a `.sandstorm/` directory

```
ls .sandstorm
```

### start vm

```
vagrant-spk vm up
```

this takes a few minutes

note the default forwarding ports that are set up:

```
default: 6080 (guest) => 6080 (host) (adapter 1)
default: 22 (guest) => 2222 (host) (adapter 1)
```   

### login 

go to: http://local.sandstorm.io:6080/

and sign in as `Alice (admin)`

### Set up package definition

```
vagrant-spk init
```

This will create a new file called `.sandstorm/sandstorm-pkdef.capnp`

```
nano .sandstorm/sandstorm-pkdef.capnp
```

```
...

appTitle = (defaultText = "HackMD"),

...

# Define your "new document" handlers here.
( nounPhrase = (defaultText = "note"),
```    

### Enter `dev` mode

```
vagrant-spk dev
```

now when we look at http://local.sandstorm.io:6080 , we can create new "notes"

### customise our setup

the main file we'll need to edit is `.sandstorm/setup.sh`

this file allows us to install our dependencies

```
#!/bin/bash

# When you change this file, you must take manual action. Read this doc:
# - https://docs.sandstorm.io/en/latest/vagrant-spk/customizing/#setupsh

set -euo pipefail
export DEBIAN_FRONTEND=noninteractive
# basic dependencies (we are on Debian Jessie)
apt-get update
apt-get install -y postgresql git

curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -
sudo apt-get install -y nodejs

# node packages
sudo npm install -g node-gyp
sudo npm install -g uws

exit 0
```

then reprovision
```
vagrant-spk vm provision
```

this will run the updates

then let's mess around with our `build.sh` file


> NB: also disabled `sqlite` in `package.json` as it was failing to build

```
#!/bin/bash
set -euo pipefail
####
cd /opt/app

# create postgres db (user, owner and db = hackdb)
#sudo adduser hackdb --disabled-password || true
sudo adduser hackmd --gecos "HackMD,local,0,0" --disabled-password || true
echo "hackmd:4145uu_hackmd" | sudo chpasswd
echo "passwd changed"

# add hackdb permission line only if it's not there:
echo "set postgresql permissions"
sudo grep -q -F 'hackdb' /etc/postgresql/*/main/pg_hba.conf || sudo bash -c 'echo "local hackdb hackdb password" >> /etc/postgresql/*/main/pg_hba.conf'
sudo tail /etc/postgresql/*/main/pg_hba.conf
sudo -u postgres psql -U postgres -c "create user hackdb with password 'hackdb';" || true
sudo -u postgres psql -U postgres -c "create database hackdb with owner hackdb encoding='utf8';" || true
echo "postgresql database created and permissions set"

# build npm dependencies
sudo npm install -g coffee-script
# make a symlink and ignore error if we have it already
sudo ln -s /opt/app/node_modules/coffee-script/bin/coffee node_modules/coffee-script || true

# run webpack
sudo npm install -g webpack
# webpack has a bug that we'll manually fix for the moment (or else we get out of mem) 
# sudo npm install -g git+https://github.com/webpack/webpack

# run setup
sudo bin/setup
sudo npm run build

exit 0
```

There is a problem in webpack using heaps of RAM, so I increased the memory in the `.sandstorm/Vagrantfile` to 1GB

This still doesn't fix it, webpack seems to take forever and eventually crashes the VM
- https://github.com/webpack/webpack/issues/1914

```
    assign_ram_mb = 1024
```   

<!-- this didn't work, probably because we'd need to rebuild the vm from scratch,
however, let's try to install the npm module from git

```
sudo npm install -g git+https://github.com/webpack/webpack
```
-->


```
vagrant-spk dev
```

### edit hackmd config

edit `.sequelizerc`

```
var path = require('path');

module.exports = {
    'config':          path.resolve('config.json'),
    'migrations-path': path.resolve('lib', 'migrations'),
    'models-path':     path.resolve('lib', 'models'),
    'url':             'postgres://hackmd:hackmd@localhost:5432/hackmd'
}

```

edit config.json

```
{
    "production": {
        "domain": "localhost",
        "db": {
            "username": "hackmd",
            "password": "hackmd",
            "database": "hackmd",
            "host": "localhost",
            "port": "5432",
            "dialect": "postgres"
        },
    }
}
```



### create package file

