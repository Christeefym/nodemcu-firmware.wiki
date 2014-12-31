
## pwm.setclock()
####Description

set pwm frequency for pin.<br />
**-Note:** setup pwm frequency will synchronously change others if there are any. Only one PWM frequency can be allowed for the system.

####Syntax
pwm.setclock(pin, clock)

####Parameters
pin: 1~12, IO index.<br />
clock: 1~1000, pwm frequency.

####Returns
nil

####Example

```lua
    pwm.setclock(1, 100)
```

####See also
**-**   [pwm.getclock()](#pw_getclock)


