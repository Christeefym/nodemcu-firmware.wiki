
## tmr.alarm()
####Description
alarm time.

####Syntax
tmr.alarm(id, interval, repeat, function do())

####Parameters
id: 0~6, alarmer id.
Interval: alarm time, unit: millisecond<br />
repeat: 0 - one time alarm, 1 - repeat<br />
function do(): callback function for alarm timed out

####Returns
nil

####Example

```lua
    -- print "hello world" every 1000ms
    tmr.alarm(0, 1000, 1, function() print("hello world") end )
```

####See also
**-**   [tmr.now()](#tm_now)


