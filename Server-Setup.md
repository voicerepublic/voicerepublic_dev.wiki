# Deployment

## General changes after cdist

### Nginx RTMP binary

Our nginx rtmp binary is compiled on Debian 6, since we are running Debian 7, we need a couple backported libaries:

 * libssl0.9.8_0.9.8o-4squeeze14_amd64.deb  
 * libssl-dev_0.9.8o-4squeeze14_amd64.deb

On current production I installed them here:

/root/custom_packages
     old version of libssl (because of dynamically compiled nginx)

"Backup of Nginx RTMP binary + configuration":https://www.dropbox.com/sh/7nah48cd1b6pf1j/kExWW-1eY6

### Recording directories

    mkdir /home/rails/recordings
    cd /home/rails/app/current/public
    ln -s /home/rails/app/shared/system system

Recordings are made into /home/rails/recordings in FLV format. They are then post-processed, converted into m4a. The m4a files are copied into the public/system/recordings path of the rails app. The original files are moved into an archive folder. Intermediate formats (wave) are deleted.

### Firewall

#### Faye
    iptables -A INPUT -p tcp --dport 9292 -j ACCEPT

#### RTMP
    iptables -t filter -A OUTPUT -p tcp --dport 1935 -j ACCEPT
    iptables -t filter -A OUTPUT -p udp --dport 1935 -j ACCEPT

## Database

    root@kluuu ~ # su - postgres
    postgres@kluuu:~$ psql
    psql (9.1.9)
    Type "help" for help.

    postgres=# CREATE DATABASE rails_production OWNER rails;
    CREATE DATABASE
    postgres=# ALTER ROLE rails password 'duiaevv330zz';
    ALTER ROLE
    postgres=#

If the server restarted, redeploy.

## nginx startup

    ~/nginx-rtmp/nginx-1.5.3/objs/nginx -p ~/nginx-rtmp/nginx-run/ -c ~/nginx-rtmp/nginx-run/conf/nginx.conf

## Faye

In a screen session:

    RAILS_ENV=production bundle exec rackup -d private_pub.ru -s thin -E production -P tmp/pids/faye.pid -D

# Faye

Faye needs to be restarted for two reasons:

1. When you want to get rid of the history (of the chat)
1. When you changed the private_pub.ru file

**Important**

Keep in mind that the ~/app/current directory changes on redeploy. So change to the current directory when you want to restart.

# Sphinx

An additional postgres role is created for use with sphinx, because sphinx requires a user with password (!)
See http://robsanheim.com/2009/09/29/postgresql-and-sphinx-and-fe_sendauth-no-password-supplied/

Privileges are **not** maintained in cdist, but done manually in the database.

The rails user has now also manually setup a password, the sphinx role is probably not needed anymore.

# RTMP Statistics

    http://kluuu.com:8080/stat

# Backup of old Production (Klu2) server

See rails@kluuu-production.panter.ch:~/dump/README

# Monitoring of issues

[[Developer Driven Monit|Flexible-Rails-Hosting#developer-driven-monit]]

Access the monit statistics by:

    ssh rails@kluuu.com -L 2812:localhost:2812

Visit http://localhost:2812/private_pub

## Database dumps

    kluuu2_production.db
    kluuu_production.db

## Archives of 'system' folders with user assests

    kluuu2_production.system.tar.gz
    kluuu_production.system.tar.gz

## Dump of main partition

    ubuntu-md2.fsa
    fsarchiver: http://www.fsarchiver.org/QuickStart

## Information about server:

<pre>
martin@a:~$ df -h
Filesystem Size Used Avail Use% Mounted on
/dev/md2 1016G 15G 951G 2% /
udev 7.9G 16K 7.9G 1% /dev
tmpfs 3.2G 304K 3.2G 1% /run
none 5.0M 0 5.0M 0% /run/lock
none 7.9G 0 7.9G 0% /run/shm
/dev/md3 1.7T 12G 1.6T 1% /home
/dev/md1 496M 66M 405M 14% /boot

martin@a:/var/www$ lsb_release -a
No LSB modules are available.
Distributor ID: Ubuntu
Description: Ubuntu 11.10
Release: 11.10
Codename: oneiric

filesystem: ext4
</pre>