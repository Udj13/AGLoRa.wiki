# Required parts

#### 1. Arduino 

**Arduino Nano** or **Arduino UNO**. Arduino must have a chip AVR ATMEGA328P, not ATmega168.

<img width="217" alt="Screenshot 2024-01-12 at 16 36 20" src="https://github.com/Udj13/AGLoRa/assets/54446451/4a3b2111-e1ed-4e9e-8cd1-3a75abe0a198">


#### 2. LoRa 

**LoRa Module** (EBYTE E220-900T22D (868 MHz), E433T30D (433 MHz)). SPI modules like RA-02 are not supported yet.

<img width="242" alt="Screenshot 2024-01-12 at 16 33 57" src="https://github.com/Udj13/AGLoRa/assets/54446451/d9f4e759-82db-44a5-bfd1-99a2f6036f52">


#### 3. GPS

**GPS Module** (Generic), with UART serial, for example [u-blox](https://www.u-blox.com/en/positioning-chips-and-modules)

<img width="210" alt="Screenshot 2024-01-12 at 16 35 23" src="https://github.com/Udj13/AGLoRa/assets/54446451/8d6d35e6-90bd-4316-b57e-f2d8fefd02a3">

#### How to setup u-blox

You can connect most generic GPS UART modules without additional configuration. Just set the module speed in the sketch settings (read section "Setup and uploading Sketch").

If you would to use u-blox read: [setup u-blox](https://github.com/Udj13/AGLoRa/wiki/U%E2%80%90blox-GPS-setup)



#### 4. Bluetooth

AT-09 (HM-10) Bluetooth Low Energy (BLE) Module. Сheck that it supports BLE as this is the most common problem. This module is optional, only if you need to connect the tracker to your phone.

<img width="204" alt="Screenshot 2024-01-12 at 16 36 57" src="https://github.com/Udj13/AGLoRa/assets/54446451/9a23feb4-4d4d-468f-b3af-b16e5bb976b9">

# Device assembly

### Сonnecting the LoRa module
```
Arduino Pins	 	  LoRa Pins
Pin 2		——>		TX
Pin 3		——>		RX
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

Other ways: [Powering Alternatives for Arduino Boards](https://docs.arduino.cc/learn/electronics/power-pins)


# Setup and uploading Sketch


#### 1. Setup Arduino IDE

Download and run Arduino IDE: https://www.arduino.cc/en/software

#### 2. Sketch

Copy and past sketch [AGLoRa-tracker.ino](https://github.com/Udj13/AGLoRa/blob/main/AGLoRa-tracker.ino)

#### 3. Install libraries

Open "Library manager" in Arduino IDE. Find and install libraries:

> 1. TinyGPSPlus by Mikal Hart
> 2. EByte LoRaE220 Series by Renzo Mischianti

![image](https://github.com/Udj13/AGLoRa/assets/54446451/fcf2460c-1133-43c3-92a2-73cd46c02cd7)

#### 4. Board setup

Disconnect BLE module if it connected. Plugin your arduino board to PC, select "board" and "processor" in Arduino IDE

![image](https://github.com/Udj13/AGLoRa/assets/54446451/17b707de-e9b9-49d1-b47a-0950b43c2561)

Disconnecting BLE is very important, because BLE is connected to the RX and TX pins that are used for board programming.

*If you are familiar with PlatformIO I highly recommend using it and the full project https://github.com/Udj13/AGLoRa-full! 
This way you will have the latest version of the code!*

#### 5. Set tracker's name

Set tracker's name in section "NAME" before uploading sketch. 

`const char NAME[NAME_LENGTH] = "Rick";`

<img width="328" alt="Screenshot 2024-01-15 at 13 22 44" src="https://github.com/Udj13/AGLoRa/assets/54446451/bb32d9e3-2807-4a46-a828-a99e49b4e2d4">

Note that value “NAME LENGTH” must be same for all your devices.

#### 6. Upload sketch

Upload the sketch by clicking on the "Upload" button

<img width="440" alt="Screenshot 2024-01-15 at 13 23 48" src="https://github.com/Udj13/AGLoRa/assets/54446451/e8cbd7f0-4f2a-45da-afb1-a08219f7c691">

#### 7. Connect BLE

Disconnect board from PC and connect BLE module.

# Hardware tests

Instead of the main sketch, you can Upload test ones for check connection.

https://github.com/Udj13/AGLoRa/wiki/Hardware-tests


# App

#### 1. Install app

AGLoRa client is an open source app - https://github.com/Udj13/AGLoRa-client-flutter

Android: download and install last version from [releases](https://github.com/Udj13/AGLoRa-client-flutter/releases)

iOs: install from [AppStore](https://apps.apple.com/ru/app/aglora/id1600250635)


#### 2. Enable trackers 

Turn on at least two AGLoRa devices (the one you use must have a BLE module)


#### 3. Start mobile app

Start app than find and connect to your AGLoRa device

![image](https://github.com/Udj13/AGLoRa/assets/54446451/9dd22f64-61a3-4061-ae40-487ef0046887)


#### 4. Receiving data

When the first data from other trackers received you'll see it.

![image](https://github.com/Udj13/AGLoRa/assets/54446451/58bcce28-8c98-4cea-971a-a03b137a24da)


# Desktop tests

BLE to COM convertor for tests - https://github.com/magdel/ble2com

Aglora Emulator - https://github.com/magdel/agloraemulator
