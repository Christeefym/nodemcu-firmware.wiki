
## net.createServer()
####Description
create a server.

####Syntax
net.createServer(type, timeout)

####Parameters
type: net.TCP or net.UDP<br />
timeout: for a TCP server, timeout is 1~28800 seconds, for a inactive client to disconnected.

####Returns
net.server sub module

####Example

```lua
    net.createServer(net.TCP, 30) -- 30s timeout
```

####See also
**-**   [net.createConnection()](#nt_createConnection)


