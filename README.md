Custom Micropython Firmware for ESP32-P4 Nano (C6 WIFI version)
License: MIT.

Whats included:
espelt-micropython.bin -- custom firmware with a usb-host module.
bootloader.bin -- ESP32-P4 bootloader (only needed for first flash).
partition-table.bin -- flash partition table (only needed for first flash).
README.md -- the file you are reading right now, presumably.

Prerequisites:
=Waveshare ESP32-P4 Nano
=USB Keyboard (Wired or Wireless dongle) plugged into the USB-A port found on the Waveshare ESP32-P4 Nano board.
=esptool installed (pip install esptool)

Flashing: 

esptool --chip esp32p4 -p /dev/ttyACM0 write-flash 0x10000 espelt-micropython.bin

If you are flashing for the first time (no existing MicroPython install), use:
esptool --chip esp32p4 -p /dev/ttyACM0 -b 460800 --before default-reset --after hard-reset write-flash --flash-mode dio --flash-size 16MB --flash-freq 40m 0x2000 bootloader.bin 0x8000 partition-table.bin 0x10000 espelt-micropython.bin

Replace /dev/ttyACM0 with your port (depending on your OS, you must check.) 
Replace espelt-micropython.bin with the path of the espelt-micropython.bin

If you want to test it, heres usage (Example code):

import usb_host

KEY_MAP = {
    0x04: 'a', 0x05: 'b', 0x06: 'c', 0x07: 'd', 0x08: 'e', 0x09: 'f',
    0x0a: 'g', 0x0b: 'h', 0x0c: 'i', 0x0d: 'j', 0x0e: 'k', 0x0f: 'l',
    0x10: 'm', 0x11: 'n', 0x12: 'o', 0x13: 'p', 0x14: 'q', 0x15: 'r',
    0x16: 's', 0x17: 't', 0x18: 'u', 0x19: 'v', 0x1a: 'w', 0x1b: 'x',
    0x1c: 'y', 0x1d: 'z', 0x1e: '1', 0x1f: '2', 0x20: '3', 0x21: '4',
    0x22: '5', 0x23: '6', 0x24: '7', 0x25: '8', 0x26: '9', 0x27: '0',
    0x28: '\n', 0x2c: ' ', 0x2d: '-', 0x2e: '=', 0x2f: '[', 0x30: ']',
    0x33: ';', 0x34: "'", 0x36: ',', 0x37: '.', 0x38: '/',
}

while True:
    r = usb_host.read()
    if r and r[2] != 0:
        key = KEY_MAP.get(r[2], '?')
        print(key, end='')
        
By the way, this code is simple and does not support modifiers, you will need to write it yourself if you want one. This is just a basic test code, any unknown letters just get a "?" in the REPL.

NOTE: This custom mpy firmware only supports the Waveshare ESP32 P4 Nano. Support for other boards might be done later on. If you have questions, dm me on discord: antacidav

Thanks for reading!
