
## net.createConnection()
####Description
create a client.

####Syntax
net.createConnection(type, secure)

####Parameters
type: net.TCP or net.UDP<br />
secure: 1 or 0, 1 for ssl link, 0 for normal link

####Returns
net.server sub module

####Example

```lua
    net.createConnection(net.UDP, 0)
```

####See also
**-**   [net.createServer()](#nt_createServer)


#net.server module
