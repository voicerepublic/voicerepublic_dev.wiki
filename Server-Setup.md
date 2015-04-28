# Deployment


See DEPLOYMENT.md



## General changes after cdist


# RTMP Statistics

1. Configure SSH for forwarding ports

```
Host vrs
  HostName voicerepublic-staging.sky.ungleich.ch
  User app
  LocalForward 8080 localhost:8080
```

1. Visit RTMP Statistics in your browser

    http://localhost:8080/stat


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
