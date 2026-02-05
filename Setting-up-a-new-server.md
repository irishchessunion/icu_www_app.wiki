This page describes the steps to set up a new server to allow deployments of the main ICU site.
Once the node has been created, all the following commands are executed by root.

## Choosing a linux distribution
To set up our Hetzner node, we selected Ubuntu 24.04. This came with ruby 3.2.3 already installed.

## Setting up users
```
adduser username # Creates a new user in /home directory with the name username.
```

### Add ssh keys to make it easy to ssh into the server

You will need the user's public ssh key. If they have a github account, then these are accessible from the link: `https://github.com/username.keys`

For ssh access without a password, do the following:
```
cd /home/username
mkdir .ssh
chmod 700 .ssh
chown username:username .ssh
cd .ssh
vi authorized_keys # Now paste the line from the github keys link. Don't add a blank line after.
chmod 600 authorized_keys
chown username:username authorized_keys
```

## Install mysql
The following commands come from [Ubuntu documentation](https://documentation.ubuntu.com/server/how-to/databases/install-mysql/).

```
apt install mysql-server
service mysql status
```

Edit /etc/mysql/mysql.conf.d/mysqld.cnf and set the bind-address to the IP address of the server. This will allow developers and admins to reach the DB from outside. You may not want to do this on the production machine. After editing that file, restart the mysql service:
```
systemctl restart mysql.service
```

By default, you can log in as root to mysql:
```
mysql -u root
```




