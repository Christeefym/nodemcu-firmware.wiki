
## tmr.stop()
####Description

stop alarm.<br />

####Syntax
tmr.stop(id)

####Parameters
id: 0~6, alarmer id.

####Returns
nil

####Example

```lua
    -- print "hello world" every 1000ms
    tmr.alarm(1, 1000, 1, function() print("hello world") end )

    -- something else

    -- stop alarm
    tmr.stop(1)
```

####See also
**-**   [tmr.now()](#tm_now)


