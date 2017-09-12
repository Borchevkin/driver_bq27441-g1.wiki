# Welcome to the driver_bq27441-g1 wiki!

This wiki is dedicated to a project driver_bq27441-g1 -  implementation of driver BQ27441-G1.

## Modules which were used in test project:

1. Fuel Tank MKII Battery BoosterPack Plug-In Module, (include BQ27441-G1)
2. EFM32 Wonder Gecko Starter Kit

## Links to a software:
1. [Simplicity Studio](https://www.silabs.com/products/development-tools/software/simplicity-studio)

## Fuel Tank MKII Battery BoosterPack Plug-In Module
1. [Product page - Fuel Tank BoosterPack](http://www.ti.com/tool/boostxl-batpakmkii)
1. [User guide](http://www.ti.com/lit/ug/slau618/slau618.pdf)
2. [Quick Start Guide](http://www.ti.com/lit/ml/slau619/slau619.pdf)
3. [BQ27441-G1 Datasheet ](http://www.ti.com/lit/ds/symlink/bq27441-g1.pdf)
4. [BQ27441-G1 Technical Reference Manual](http://www.ti.com/lit/ds/symlink/bq27441-g1.pdf)

### BQ24250 pinout in Fuel Tank BoosterPack Module

* J1.9.  I2C SCL
* J1.10. I2C SDA
* J4.40. BIN

## EFM32 Wonder Gecko Starter Kit
1. [Product page EFM32WG-STK3800](https://www.silabs.com/products/development-tools/mcu/32-bit/efm32-wonder-gecko-starter-kit)
2. [EFM32 Wonder Gecko Starter Kit User Guide](https://www.silabs.com/documents/public/user-guides/efm32wg-stk3800-ug.pdf)
3. [Wonder Gecko Reference Manual](https://www.silabs.com/documents/public/reference-manuals/EFM32WG-RM.pdf)

### Characteristics of EFM32 Wonder Gecko Starter Kit

* Microcontroller - EFM32WG990F256
* Voltage - 3.3 V

## Pins of test project
Format: [Fuel Tank BoosterPack] <-> [Pin EFM32]

* J1.10 <-> PC4
* J1.9  <-> PC5
* J3.22 <-> GND
