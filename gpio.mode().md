
## gpio.mode()
####Description
initialize pin to GPIO mode, set the pin in/out mode, internal pullup.

####Syntax
gpio.mode(pin, mode, pullup)

####Parameters
pin: 0~12, IO index<br />
mode: gpio.OUTPUT or gpio.INPUT, or gpio.INT(interrupt mode)
pullup: gpio.PULLUP or gpio.FLOAT, default: gpio.FLOAT.

####Returns
nil

####Example

```lua
    -- set gpio 0 as output.
    gpio.mode(0, gpio.OUTPUT)

```

####See also
**-**   [gpio.read()](#io_read)


