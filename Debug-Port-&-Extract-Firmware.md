# Debug Port
## Position of debug port on Toniebox-PCB

![https://github.com/toniebox-reverse-engineering/toniebox/blob/master/pics/toniebox_pcb_debug_port.png](https://github.com/toniebox-reverse-engineering/toniebox/blob/master/pics/toniebox_pcb_debug_port.png)

The debug port runs on `3.3 V`

## Layout debug port
```
  10 9 8 7 6 
   1 2 3 4 5  
```

![https://github.com/toniebox-reverse-engineering/toniebox/blob/master/pics/debug_port_pin_out.png](https://github.com/toniebox-reverse-engineering/toniebox/blob/master/pics/debug_port_pin_out.png)


| Pin | Function | Comment               |
| --- | -------- | --------------------- |
| 1   | TX       | 55                    |
| 2   | RX       | 57                    |
| 3   | VCC      | 3.3V                  |
| 4   | RST      | 32                    |
| 5   | GND      |                       |
| 6   | ?        | 45                    |
| 7   | TCK      | 19                    |
| 8   | TMS      | 20                    |
| 9   | SOP2     | 21 (indirect SOP0 35) |
| 10  | ?        | U3                    |

# Tag-Connector for debug port

To connect to the debug port a Tag-Connector can be used.

Datasheet: [Tag Connect TC2050-IDC-NL]https://www.tag-connect.com/wp-content/uploads/bsk-pdf-manager/TC2050-IDC-NL_Datasheet_8.pdf)

Available at: [Tag Connect TC2050-IDC-NL](https://www.tag-connect.com/product/tc2050-idc-nl-10-pin-no-legs-cable-with-ribbon-connector)

# Boot Mode
The CC3200 device implements a sense-on-power (SoP) scheme to switch between two modes that are available within the Tonie project. (To switch between the boot modes a restart of the device is needed.) [CC3200 datasheet 5.9.3](http://www.ti.com/lit/ds/symlink/cc3200.pdf)
## SWD Mode
SOP2 (pin 9) low will activate the functional mode with a 2-wire SWD mapped to TCK (pin 7) and TMS (pin 8) of the debug port 
## UART mode
SOP2 (pin 9) high will activate the UART load mode to flash the system during development and in OEM assembly line

# Extract Firmware
To activate UART Mode, SOP2 (pin 9) needs to be pulled high.
## Introduction
Grab your favourite USB-UART 3.3V interface, recommending those with DTR and RTS port to automate board reset + boot mode (SOP2 / pin9 = high). You may also use a CC3200 Launchpad, but then you will need to reset it by hand.
## Toolset
Use [cc3200tool](https://github.com/toniebox-reverse-engineering/cc3200tool) to extract the firmware.
1. Extract full firmware `cc3200tool -p /dev/ttyUSB2 --sop2 ~dtr --reset rts read_flash firmware.dmp`
2. List files in FatFS `cc3200tool -p /dev/ttyUSB2 --sop2 ~dtr --reset rts list_filesystem`
3. Extract the files you like `cc3200tool -p /dev/ttyUSB2 --sop2 ~dtr --reset rts read_file /sys/mcuimg.bin ./sys/mcuimg.bin`

<!--
 # SWD debug mode
 By pulling SOP2 (pin 9) low, SWD debug mode on TCK (pin 7) and TMS (pin 8) can be activated.

 (...SWD mode needs to be verified. NOT TESTED YET!)
-->