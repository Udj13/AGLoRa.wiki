If you want to use the u-blox GPS module (like NEO-6M on NEO-M8N) you should to setup GPS module before using.

Download [u-center](https://www.u-blox.com/en/product/u-center) (only Windows), connect GPS to PC and set speed to 9600.
Also you can disable binary protocol, AGLoRa is needed only NMEA data at 9600.

Also you can change speed in sketch:
`#define GPS_SPEED 9600`

