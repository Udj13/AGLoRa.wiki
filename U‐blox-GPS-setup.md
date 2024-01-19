If you want to use the u-blox GPS module (like NEO-6M on NEO-M8N) you should to setup GPS module before using.

# U-center
Download [u-center](https://www.u-blox.com/en/product/u-center) (only Windows), connect GPS to PC and set speed to 9600.
Also you can disable binary protocol, AGLoRa is needed only NMEA data at 9600.

Also you can change speed in sketch:
`#define GPS_SPEED 9600`

# Settings

Connect u-blox to the USB, click "Connect serial port" button, and then "Configuration View"

![u-blox-menu](https://github.com/Udj13/AGLoRa/assets/54446451/05d22fa9-1175-4b36-a3d7-ec8937b64fac)

Set "Protocol out" and "Baudrate" parameters in PRT(Ports).

![u-blox-protocol](https://github.com/Udj13/AGLoRa/assets/54446451/4c5ee567-6236-4fa1-a47a-888bb91e0d8f)

Then, click the "Send" button at the bottom of the window to send new settings to the module.
