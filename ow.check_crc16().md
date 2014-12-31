
## ow.check_crc16()
####Description
Compute the 1-Wire CRC16 and compare it against the received CRC. <br />

####Syntax
ow.check_crc16(buf, inverted_crc0, inverted_crc1, crc)

####Parameters
buf: string value, data to be calculated check sum in string. <br />
inverted_crc0:  LSB of received CRC. <br />
inverted_crc1:  MSB of received CRC. <br />
crc:  crc starting value (optional)

####Returns
bool: true, if the CRC matches; false for dismatches.

####See also
**-**   []()


