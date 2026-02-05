This page describes the steps to set up a new server to allow deployments of the main ICU site.
Once the node has been created, all the following commands are executed by root.

## Choosing a linux distribution
To set up our Hetzner node, we selected Ubuntu 24.04. This came with ruby 3.2.3 already installed.

## Set up the necessary groups
We want a webmaster group that admins will belong to. This will have permissions for the location of the code in /var/apps/www.
```
groupadd webmaster
```

## Setting up users
```
adduser username # Creates a new user in /home directory with the name username.
usermod -aG sudo,webmaster username # Allows this user to do deploys and can invoke sudo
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

## Installing redis
Redis is used to get and add translation strings for the application. This should probably be removed from the code, as no one ever uses it. But, the system won't run properly without redis running.
```
apt update
apt install lsb-release curl gpg

curl -fsSL https://packages.redis.io/gpg | sudo gpg --dearmor -o /usr/share/keyrings/redis-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/redis-archive-keyring.gpg] https://packages.redis.io/deb $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/redis.list

sudo apt update
sudo apt install redis

sudo systemctl enable redis-server
sudo systemctl start redis-server

redis-cli ping
```




