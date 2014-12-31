
## node.led()
####Description
setup the on/off time for led, which connected to GPIO16, multiplexing with node.key()

####Syntax
node.led(low, high)

####Parameters
Low: LED off time, LED keeps on when low=0. Unit: milliseconds, time resolution: 80~100ms<br />
High: LED on time. Unit: milliseconds, time resolution: 80~100ms

####Returns
nil

####Example

```lua
    -- turn led on forever.
    node.led(0);
```

####See also
**-**   []()

