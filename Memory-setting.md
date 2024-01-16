# How to setup memory.

Sketch is supported two types of memory SRAM (by default) or EEPROM.

Find and set USE_EEPROM_MEMORY constant.

`#define USE_EEPROM_MEMORY false  // "false" by default`

Set "false" to use SRAM memory, "true" to use EEPROM.

EEPROM is permanent memory, data is not lost even if the system is turned off. 
But the write operation is finite and usually capped at 100,000 cycles.
For more information please read: https://docs.arduino.cc/learn/programming/memory-guide