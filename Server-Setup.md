# Deployment


See DEPLOYMENT.md



## General changes after cdist

# RTMP Statistics

    http://kluuu.com:8080/statt


# Monitoring of issues

[[Developer Driven Monit|Flexible-Rails-Hosting#developer-driven-monit]]

Access the monit by:

    ssh rails@voicerepublic.com -L 2812:localhost:2812

Visit http://localhost:2812/

## Database dumps

    kluuu2_production.db
    kluuu_production.db

## Archives of 'system' folders with user assets

    kluuu2_production.system.tar.gz
    kluuu_production.system.tar.gz

## Dump of main partition

    ubuntu-md2.fsa
    fsarchiver: http://www.fsarchiver.org/QuickStart