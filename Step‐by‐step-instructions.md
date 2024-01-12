# Required parts

1. **Arduino Nano** or **Arduino UNO**. Arduino must have a chip AVR ATMEGA328P, not ATmega168.
<img width="217" alt="Screenshot 2024-01-12 at 16 36 20" src="https://github.com/Udj13/AGLoRa/assets/54446451/4a3b2111-e1ed-4e9e-8cd1-3a75abe0a198">


2. **LoRa Module** (EBYTE E220-900T22D (868 MHz), E433T30D (433 MHz)). SPI modules like RA-02 are not supported yet.
<img width="242" alt="Screenshot 2024-01-12 at 16 33 57" src="https://github.com/Udj13/AGLoRa/assets/54446451/d9f4e759-82db-44a5-bfd1-99a2f6036f52">


3. **GPS Module** (Generic), with UART serial, for example [u-blox](https://www.u-blox.com/en/positioning-chips-and-modules)
<img width="210" alt="Screenshot 2024-01-12 at 16 35 23" src="https://github.com/Udj13/AGLoRa/assets/54446451/8d6d35e6-90bd-4316-b57e-f2d8fefd02a3">

### How to setup u-blox
You can connect most generic GPS UART modules without additional configuration. Just set the module speed in the sketch settings (read section "Setup and uploading Sketch").

4. AT-09 (HM-10) Bluetooth Low Energy Module. Сheck that it supports BLE as this is the most common problem. This module is optional, only if you need to connect the tracker to your phone.
<img width="204" alt="Screenshot 2024-01-12 at 16 36 57" src="https://github.com/Udj13/AGLoRa/assets/54446451/9a23feb4-4d4d-468f-b3af-b16e5bb976b9">


# Device assembly

### Сonnecting the LoRa module
```
Arduino Pins	 	  LoRa Pins
Pin 2		——>		RX
Pin 3		——>		TX
Pin 4		——>		M0   
Pin 5		——>		M1  
Pin 6		——>		AX    
5V		——>		VCC
GND		——>		GND
``` 

### Connecting the GPS module

```
Arduino Pins	 	  GPS Pins
Pin 7		——>		TX
Pin 8		——>		RX
5V		——>		VCC
GND		——>		GND
```
 
### Connecting the BLE module (optional)
```
Arduino Pins		  Bluetooth Pins
RX (Pin 0)	——>		TX
TX (Pin 1)	——>		RX
5V		——>		VCC
GND		——>		GND
```


# Power

The most common and easiest way is by using its onboard USB connector.
[Powering Alternatives for Arduino Boards](https://docs.arduino.cc/learn/electronics/power-pins)


# Setup and uploading Sketch