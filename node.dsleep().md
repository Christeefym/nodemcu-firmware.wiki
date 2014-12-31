
## node.dsleep()
####Description

Enter deep sleep mode, wake up when timed out<br />

####Syntax

node.dsleep(us)<br />
**-Note:** This function can only be used in the condition that esp8266 PIN32(RST) and PIN8(XPD_DCDC) are connected together.

####Parameters
us: sleep time in micro second

####Returns
nil

####Example

```lua
    node.dsleep(us);
```

####See also
**-**   []()

