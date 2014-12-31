
## ow.crc16()
####Description
Compute a Dallas Semiconductor 16 bit CRC.  This is required to check the integrity of data received from many 1-Wire devices.  Note that the CRC computed here is **not** what you'll get from the 1-Wire network, for two reasons:<br />
    1) The CRC is transmitted bitwise inverted.<br />
    2) Depending on the endian-ness of your processor, the binary representation of the two-byte return value may have a different byte order than the two bytes you get from 1-Wire. <br />

####Syntax
ow.crc16(buf, crc)

####Parameters
buf:  string value, data to be calculated check sum in string. <br />
crc:  crc starting value (optional)

####Returns
return The CRC16, as defined by Dallas Semiconductor.

####See also
**-**   []()


#bit module
##CONSTANT
none

