You can enable DEBUG MODE if you need.

Find and set `#define DEBUG_MODE true`, then rebuild and upload sketch.
Don't forget to unplug the BLE before connecting the Arduino to the computer.

After uploading open "Serial Monitor" in Arduino IDE (menu Tools - Serial Monitor)

Additionally you can enable debugging of modules:

`#define DEBUG_BLE true  // bluetooth low energy`

`#define DEBUG_GPS true  // print GPS logs`

`#define DEBUG_LORA true  // print GPS logs`

`#define DEBUG_MEMORY true  // print GPS logs`

`#define DEBUG_AGLORA true  // print GPS logs`

<img width="994" alt="Снимок экрана 2024-01-17 в 13 40 26" src="https://github.com/Udj13/AGLoRa/assets/54446451/ae5b63b0-2508-489f-8b43-8adca578f7d9">


