
## uart.setup()
####Description
setup uart's baud, databits, parity, stopbits, echo.

####Syntax
uart.setup( id, baud, databits, parity, stopbits, echo )

####Parameters
id = 0, only 1 uart supported.<br />
baud = 9600, 19200, 38400, 57600, 74880, 115200, 230400, 460800, 921600. not tested more than 115200<br />
databits = 5, 6, 7, 8. <br />
parity = 0(none).<br />
stopbits = 1(1 stopbit), 2(2 stopbit).<br />
echo = 0(close echo back).

####Returns
baud.

####See also
**-**   []()

