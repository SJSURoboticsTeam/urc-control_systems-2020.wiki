# Magnetic Encoder
* Managed to read from encoder using arduino. We read [the datasheet](https://www.mouser.com/datasheet/2/588/AS5601_DS000395_3-00-1512703.pdf) and found that the registers for raw angle for 0x0E and 0x0F. Upon reading the registers using getAngle() we get values of all 1s.
* We were not sure if there is a register we need to read to before reading data from it. We tried pairing the 3v and 5v input as read on datasheet.
* Need help reading from board.

