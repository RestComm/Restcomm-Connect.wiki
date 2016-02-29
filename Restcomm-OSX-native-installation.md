* Install _ipcalc_ (I'm using _brew_, but feel free to use any method)
```
$ brew install ipcalc
```

* Setup your networking at `RESTCOMM/bin/restcomm/restcomm.conf`. For me it is:
```
# Network configuration
NET_INTERFACE='en4'
PRIVATE_IP='192.168.2.2'
SUBNET_MASK='225.255.255.0'
NETWORK='192.168.2.0'
BROADCAST_ADDRESS='192.168.2.255'
```

- Add VOICERSS key in restcomm.conf
```
VOICERSS_KEY=<your key>
```

- Make sure you have Java 1.7 so that JBoss AS 7.2.0 can run (not 1.8). Check it with:
```
$ java -version
```

- Make sure JAVA_HOME env variable is there and points to the correct java home. For me it is:
```
$ export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.7.0_79.jdk/Contents/Home
```

- If you want to run it on localhost (for example to avoid the restriction of chrome that needs https for webrtc), just use this configuration in restcomm.conf

```
# Network configuration
NET_INTERFACE='en4'
PRIVATE_IP='127.0.0.1'
SUBNET_MASK='255.0.0.0'
NETWORK='127.0.0.0'
BROADCAST_ADDRESS='127.0.0.255'
# PUBLIC IP ADDRESS
STATIC_ADDRESS='127.0.0.1'
```

