# MPLAB® Harmony 3 Reference Applications
MPLAB® Harmony 3 is an extension of the MPLAB® ecosystem for creating embedded firmware solutions for Microchip 32-bit SAM and PIC microcontroller and microprocessor devices. Refer to the following links for more information.

[Microchip 32-bit MCUs](https://www.microchip.com/design-centers/32-bit)  
[Microchip 32-bit MPUs](https://www.microchip.com/design-centers/32-bit-mpus)  
[Microchip MPLAB® X IDE](https://www.microchip.com/mplab/mplab-x-ide)  
[Microchip MPLAB® Harmony](https://www.microchip.com/mplab/mplab-harmony)  
[Microchip MPLAB® Harmony Pages](https://microchip-mplab-harmony.github.io/)  


## Reference Application Overview
This topic provides a brief overview of reference applications built on Microchip’s 32-bit SAM and PIC MCUs using the MPLAB Harmony 3 software framework.

## Description
This distribution package contains a variety of reference application projects that demonstrate the capabilities of Microchip’s 32-bit SAM and PIC MCUs using the MPLAB Harmony 3 software framework.

The reference_apps repository contains applications that are built on Microchip 32-bit SAM and PIC development boards/kits. The development boards/kits provide support to exercise the features of MCU through additional hardware like displays, communication buses, transceivers, sensors, external memories, etc. The additional features are exercised either through hardware available on the MCU development boards/kits or are available as plugins through interface headers like mikroBUS Click or Xplained Pro extensions. 

### Application Types
The **reference_apps** repository contains the following types of applications.
* Large feature-rich applications involving the integration of several technologies like Audio, USB, TCP/IP, Wireless, Security, Low Power, RTOS, etc
* Applications demonstrating capabilities of Microchip’s 32-bit SAM and PIC MCUs development boards/kits (Curiosity, Nano, etc.) which allows extending hardware capability through mikroBUS Click or Xplained Pro extensions.  
_For example_, the application “Fitness Tracker” is built to target the health care industry and wearable products. It is built on the low form factor and low footprint SAM D21 Curiosity Nano development kit. The “Fitness Tracker” application reads the raw human heart rate data and processes it; it then displays in on a very low power consuming display. The heart rate sensor and the low power consuming display is interfaced to SAM D21 through mikroBUS click interfaces. 
* Applications demonstrating certain specific capabilities of the Microchip 32-bit SAM and PIC MCUs. For example Low Power application on SAM L21 Xplained Pro Evaluation Kit demonstrating idle and standby modes
* Getting started applications pertaining to the Microchip's MCU products. These getting started applications demonstrates the usage of MPLAB Harmony 3 framework by exercising commonly used peripheral features.

<img src = "images/Imp.png" width="33" height="33" align="middle">


#### Note:
The applications in this repository are an alternative source of reference covering the above types. Technology specific applications are available in technology repositories like [csp](https://github.com/Microchip-MPLAB-Harmony/csp), [core](https://github.com/Microchip-MPLAB-Harmony/core), [usb](https://github.com/Microchip-MPLAB-Harmony/usb), [net](https://github.com/Microchip-MPLAB-Harmony/net), [audio](https://github.com/Microchip-MPLAB-Harmony/audio), [gfx_aps](https://github.com/Microchip-MPLAB-Harmony/gfx_apps), etc

### TBD
### TBD
### ...
### ...