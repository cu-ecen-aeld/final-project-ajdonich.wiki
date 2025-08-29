## Video Outline
Watch the video here: **[ECEA5307 Final Project - SPI Device Driver](https://youtu.be/Ar2Ma9GNPYA)**


The video demonstrates:
* An overview of my hardware test setup: TFT display, Raspberry Pi, and ESP32
* A full system and device driver test sequence that includes: 
   + System power up, boot sequence, WIFI interface bring-up, and SSH login
   + Kernel device driver load and unload verification
   + SPI-TFT interface testing: (1) writing simple data to the TFT, (2) decoding and writing animated GIF files to the TFT

## Challenges
My most difficult challenges when implementing this project were:
* Learning how to debug the unwieldy and mysterious beast that is Yocto.
* TFT display commanding. The ILI9341 LCD I used required a sequence of totally undocumented commands and data bytes to be sent to the display to initialize it. I eventually had to reverse engineer the sequence from existing drivers out there, without which I would've been dead in the water.

## Lessons Learned
The most important topics I learned from this project were:
* Learning about the nuances of device trees and overlays and how to plug a custom driver into the embedded Linux driver abstraction architecture.
* Learning enough about how Yocto works to track down root causes when it's not doing what I want.
* Learning to be more careful choosing a TFT display and board vendor, and to beware of poor (or non-existent) hardware documentation if at all possible.
* I learned a lot of great stuff about SPI, UART, and embedded Linux (wireless) network configuration.
