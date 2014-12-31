
## ow.write_bytes()
####Description
Write multi bytes. If 'power' is 1 then the wire is held high at the end for parasitically powered devices. You are responsible for eventually depowering it by calling depower() or doing another read or write. <br />

####Syntax
ow.write_bytes(pin, buf, power)

####Parameters
pin:  1~12, IO index <br />
buf:  string to be written to salve device <br />
power:  1 for wire being held high for parasitically powered devices.

####Returns
nil

####See also
**-**   []()


