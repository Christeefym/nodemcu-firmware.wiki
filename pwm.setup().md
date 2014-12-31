
## pwm.setup()
####Description
set pin to PWM mode. Only 3 pins can be set to PWM mode at the most.

####Syntax
pwm.setup(pin, clock, duty)

####Parameters
pin: 1~12, IO index<br />
clock: 1~1000, pwm frequency<br />
duty: 0~1023, pwm duty cycle, max 1023(10bit)

####Returns
nil

####Example

```lua
    -- set pin index 1 as pwm output, frequency is 100Hz, duty cycle is half.
    pwm.setup(1, 100, 512)
```

####See also
**-**   [pwm.start()](#pw_start)


