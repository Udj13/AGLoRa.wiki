# How to setup memory.

Sketch is supported two types of memory SRAM (by default) or EEPROM.
Memory is needs to save LoRa data received.

Find and set USE_EEPROM_MEMORY constant.

`#define USE_EEPROM_MEMORY false  // "false" by default`

Set "false" to use SRAM memory, "true" to use EEPROM.

EEPROM is permanent memory, data is not lost even if the system is turned off. 
But the write operation is finite and usually capped at 100,000 cycles.
For more information please read: https://docs.arduino.cc/learn/programming/memory-guide

# SRAM settings

`#define SRAM_STORAGE_SIZE 15    // DATA array size`

Not used if USE_EEPROM_MEMORY true, may be zero in this case.
NOTE: Don't use all free memory! It's may broke BLE output. 
You should hold free memory for return String from "sendToPhone"

Free memory size you can see in the build information.

<img width="882" alt="Screenshot 2024-01-17 at 14 34 45" src="https://github.com/Udj13/AGLoRa/assets/54446451/63e1ae48-c454-4623-857d-d6f7c3b34383">


If you enable debug mode, you can see the memory status in the Serial Monitor.

<img width="666" alt="Снимок экрана 2024-01-17 в 13 57 30" src="https://github.com/Udj13/AGLoRa/assets/54446451/d0368f00-b285-41ce-81e3-877a2cda468d">


# EEPROM settings

EEPROM (non-volatile) memory not used if define `USE_EEPROM_MEMORY false`
reserve for storing settings

`#define EEPROM_BEGIN_ADDRESS 0  //bytes`

Reserve part of the memory for other uses, not used if `USE_EEPROM_MEMORY false`

If you enable debug mode, you can see the memory status in the Serial Monitor.

<img width="984" alt="Screenshot 2024-01-17 at 14 42 57" src="https://github.com/Udj13/AGLoRa/assets/54446451/18dfc623-3098-4380-a787-a8ef066039d3">
