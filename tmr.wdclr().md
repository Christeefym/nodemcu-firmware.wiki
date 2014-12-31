
## tmr.wdclr()
####Description
clear system watchdog counter.<br />

####Syntax
tmr.wdclr()

####Parameters
nil.

####Returns
nil

####Example

```lua
    for i=1,10000 do 
      print(i)
      tmr.wdclr()   -- should call tmr.wdclr() in a long loop to avoid hardware reset caused by watchdog.
    end 
```

####See also
**-**   [tmr.delay()](#tm_delay)

#GPIO module
##CONSTANT
gpio.OUTPUT, gpio.INPUT, gpio.INT, gpio.HIGH, gpio.LOW


