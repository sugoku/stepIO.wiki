### Where can I get a stepIO board?
Until the project is in a relatively finished state you can't get one, and that's a while from now. If you want to help with development it would certainly speed up this process.

### Where can I get a brokeIO board?
When the brokeIO part of the codebase is finished and the hardware is tested to work on an official cabinet, I plan to sell these.

### Where can I download the files to make my own PCB?
There are several footprints in the PCB files as well as in the schematic which are not licensed to be redistributed in their original form. However, if these footprints could be made from scratch, then the schematic and PCB files may legally be redistributed. The schematics for the boards will be released in PDF form as soon as possible after completion, however.

### What about the GHETT-io/BARR-io?
As of now, despite the GHETT-io and BARR-io using the considerably powerful CY8CKIT-059 as well as prioritizing DMA support for low latency/fast internal polling, it supports a maximum of USB 2.0 Full Speed, meaning that it can reach 1ms polling. The brokeIO, even with its considerably less powerful ATmega32u4, is capable of Full Speed as well and thus can reach 1ms polling too. The stepIO board supports USB 2.0 High Speed, allowing one to poll at 0.125ms, an 8x improvement.

The brokeIO, however, is not meant to replace the GHETT-io or BARR-io, as it replaces the PIUIO and JAMMA boards inside the arcade machine and not the stage PCB inside the pads (which is what the GHETT-io and BARR-io do). You would need an expansion board to use the connectors inside a dance pad with the brokeIO.

### Is 1ms polling possible for legacy PIUIO mode?
In official Pump games, the legacy PIUIO is polled at 50Hz (20ms polling), due to using the outdated USB 1.1 protocol. The official PIUIO is USB 2.0 High Speed and is theoretically capable of 0.125ms polling but it is only possible with kernel drivers such as djpohly's. The stepIO board should be able to match the official PIUIO in speed.

### How do I switch modes/change settings/update firmware?
Changing any settings can be done using the stepIO Configuration Tool. stepIO boards are capable of storing settings in EEPROM, and when plugged into a PC can be configured using the tool. If an update is needed, the process of flashing new code is possible through the Arduino IDE and a custom board configuration.

### How do I determine which board is player 1 or player 2 for stepIO?
If the extension board should be player 1 (left side) and the main board should be player 2 (right side), wire pin MI_07 to GND. Otherwise, you don't have to do anything. This behavior can be swapped or disabled in software. brokeIO matches the original arcade pinouts.

### Can I use stepIO without 12V power?
stepIO will operate even without 12V power except that pad lights will not work. brokeIO is the same, with the addition that some of the JAMMA pinouts for power will not work (including some of the 5V connections assuming you leave the 4-pin Molex connector unplugged.