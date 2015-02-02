Seriously, at VR we take Monitoring seriously!

## Local I: Monit

    TODO phil: add some details here

## Local II: Icinga

    TODO munen: add some details here

## Remote I: Uptime Robot

    TODO munen: add some details here

## Remote II: Monit on s126.de (phil)

Monit config file:

```
check host voicerepublic.com with address voicerepublic.com
  alert phil@voicerepublic.com
  if failed icmp type echo then alert
  if failed port 80 proto http then alert
  if failed port 443 then alert
  if failed port 1935 then alert
  if failed port 9292 then alert

check host staging.voicerepublic.com with address staging.voicerepublic.com
  alert phil@voicerepublic.com
  if failed icmp type echo then alert
  if failed port 80 proto http then alert
  if failed port 443 then alert
  if failed port 1935 then alert
  if failed port 9292 then alert
```
