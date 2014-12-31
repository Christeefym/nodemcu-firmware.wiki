
## pwm.setduty()
####Description
set duty clycle for pin.

####Syntax
pwm.setduty(pin, duty)

####Parameters
pin: 1~12, IO index<br />
duty: 0~1023, pwm duty cycle, max 1023(10bit).

####Returns
nil

####Example

```lua
    pwm.setduty(1, 512)
```

####See also
**-**   [pwm.getduty()](#pw_getduty)


