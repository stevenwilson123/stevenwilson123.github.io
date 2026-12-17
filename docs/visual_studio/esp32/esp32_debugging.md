---
layout: default
parent: ESP32
title: ESP32 Debugging
nav_order: 1
---

After doing some reading I discovered that the ESP32-S3 has a built in JTAG debugger.
My first thought was to get **openocd** working and connected to the board, and then use Visual Studio to connect to it.


![](/assets/images/esp32-s3.png)

The two USB-C ports are labelled on the underside of the PCB as "USB" and "COM" - to make things easier I added some labels to the photo above.

The JTAG debugger can apparently be accessed via the "USB" port, and the "COM" port is used for the serial console.


When I initially connected the board to my PC, the following device appeared in the Device Manager:

![](/assets/images/esp32_device_manager1.png)

The board began running its default firmware (which was a simple "blink the RGB LED every couple of seconds").
Things **seemed** to be working ok.


I then tried to connect to the board using **openocd** and the following command:
```
openocd -f board/esp32s3-builtin.cfg
```

Which produced the following output:

```
Open On-Chip Debugger 0.12.0+dev-g4fe57a0 (2025-05-25-12:49)
Licensed under GNU GPL v2
For bug reports, read
        http://openocd.org/doc/doxygen/bugs.html
Info : esp_usb_jtag: VID set to 0x303a and PID to 0x1001
Info : esp_usb_jtag: capabilities descriptor set to 0x2000
Info : [esp32s3.cpu0] Hardware thread awareness created
Info : [esp32s3.cpu1] Hardware thread awareness created
force hard breakpoints
adapter speed: 40000 kHz
Info : Listening on port 6666 for tcl connections
Info : Listening on port 4444 for telnet connections
Error: esp_usb_jtag: could not find or open device!
```

So we can see OpenOCD is looking for a USB device with VID=0x303a and PID=0x1001, but it can't seem to find it.

Going back into Device Manager, and digging into the properties of the device, I found out it was showing up as `USB\VID_303A&PID_4001&REV_0100&MI_00`.

The right VID, but the wrong PID for OpenOCD.  

So I tried unplugging the board and plugging it into the other USB-C port (the one labelled "COM").  

This time it showed up as `USB\VID_1A86&PID_55D3&REV_0445`.  Competely different VID and PID.

Hmm...these are not the droids we're looking for. 


## Booting into the bootloader
There was a chance the default firmware was doing something weird with the USB ports, so I tried booting into the bootloader by holding down the "BOOT" and hitting the "RST" button. 

This time the device manager looked like this:

![](/assets/images/esp32_device_manager1.png)

We had a *new* COM port and, perhaps more importantly, under the USB Serial Bus Devices section we had a `USB JTAG/serial debug unit`

Something was definitely different this time.

I took a look at the properties of the new COM port first - it was showing `USB\VID_303A&PID_1001&REV_0101&MI_00`.  This matches the VID and PID that OpenOCD was looking for, so this looked promising.

Time to try OpenOCD again:
```
Open On-Chip Debugger 0.12.0+dev-g4fe57a0 (2025-05-25-12:49)
Licensed under GNU GPL v2
For bug reports, read
        http://openocd.org/doc/doxygen/bugs.html
Info : esp_usb_jtag: VID set to 0x303a and PID to 0x1001
Info : esp_usb_jtag: capabilities descriptor set to 0x2000
Info : [esp32s3.cpu0] Hardware thread awareness created
Info : [esp32s3.cpu1] Hardware thread awareness created
force hard breakpoints
adapter speed: 40000 kHz
Info : Listening on port 6666 for tcl connections
Info : Listening on port 4444 for telnet connections
Info : esp_usb_jtag: Device found. Base speed 40000KHz, div range 1 to 255
Info : clock speed 40000 kHz
Warn : DEPRECATED: auto-selecting transport "jtag". Use 'transport select jtag' to suppress this message.
Info : JTAG tap: esp32s3.cpu0 tap/device found: 0x120034e5 (mfg: 0x272 (Tensilica), part: 0x2003, ver: 0x1)
Info : JTAG tap: esp32s3.cpu1 tap/device found: 0x120034e5 (mfg: 0x272 (Tensilica), part: 0x2003, ver: 0x1)
Info : [esp32s3.cpu0] Examination succeed
Error: Unexpected OCD_ID = 00000000
Error: [esp32s3.cpu1] Examination failed
Warn : target esp32s3.cpu1 examination failed
Info : [esp32s3.cpu0] starting gdb server on 3333
Info : Listening on port 3333 for gdb connections
Error: Unexpected OCD_ID = 00000000
Error: [esp32s3.cpu1] Examination failed
Error: Unexpected OCD_ID = 00000000
Error: [esp32s3.cpu1] Examination failed
Error: Unexpected OCD_ID = 00000000
Error: [esp32s3.cpu1] Examination failed
Error: Unexpected OCD_ID = 00000000
Error: [esp32s3.cpu1] Examination failed
Error: Unexpected OCD_ID = 00000000
Error: [esp32s3.cpu1] Examination failed
```

Looks like OpenOCD is now able to talk to our device


{: .note }
> The Espressif drivers are available from the Espressif GitHub repository at:
>
> https://github.com/espressif/idf-installer#manual-installation-of-drivers 


