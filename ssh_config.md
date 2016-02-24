```
Host vrs-old
     HostName 136.243.52.230
     User app
     LocalForward 2812 localhost:2812
     LocalForward 8081 localhost:8080
     LocalForward 55673 localhost:15672

Host vrs
     HostName 136.243.197.189
     User app
     LocalForward 2812 localhost:2812
     LocalForward 8081 localhost:8080
     LocalForward 55673 localhost:15672


Host vrl
     HostName 136.243.209.119
     User app
     LocalForward 2813 localhost:2812
     LocalForward 8082 localhost:8080
     LocalForward 55674 localhost:15672


Host vrl-old
     HostName 136.243.52.231
     User app
     LocalForward 2813 localhost:2812
     LocalForward 8082 localhost:8080
     LocalForward 55674 localhost:15672
```