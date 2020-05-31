# Functional description

## Overview
The IMXRT Module contains a crossover MCU from NXP capable of runnign from real time applications alogn with complex GUIs. Low power artificial intelligence task can be implemented using the NXP/ARM NN libraries.

![imagen1](https://user-images.githubusercontent.com/19773555/83347890-71b61880-a328-11ea-8fc4-045bdddad21a.JPG)

The processor has a flexible I/O capable of implementing different interfaces.

## Features
* IMXRT Module
  * i.MX RT1050/RT1060 crossover MCU
  * Arm® Cortex®-M7 core at 600 MHz.
  * 512KB/1MB internal RAM memory
  * Optional external RAM memory up to 64MB
  * External flash memory
  * Optional EdgeLock SE050 Plug & Trust security authenticator EAL 6+ certified
  * M.2 main connector and FPC expansion connector
  * Boot from internal flash memory or external SD card
* Power and controlled LED
* Single 3V3 power supply
* Wakeup signal for ultralow power design
* 10/100 Ethernet using RGMII and MDIO
* USB Host and OTG
* 16 bit color display
* 8 bit CMOS camera bus
* 2 ADC
* 90 configurable I/O
* FreeRTOS support
* Multiple graphic libraries available
* Artificial intelligence libraries support
* MCUXpresso example projects
* uCpython support
* uCLinux support

## Block diagram

![imagen2](https://user-images.githubusercontent.com/19773555/83348482-5f8aa900-a32d-11ea-82c2-826fa2ed0506.JPG)

## Power
The module has three power supply inputs, each one powers a different domain in the MCU:

| power domain | M.2 Pin  | Description |
|---|---|---|
| Main 3V3  | 2,4,5  | Main power supply for the MCU and memories |
| SNVS Backup | 8  | Bakcup power for the RTC and security related peripherals in the MCU |
| Analog 3V3  | 10  | Power supply for the ADCs |

Main 3V3 and SNVS are needed for module to work. If the aplication does not need to backcup the RTC when the power is removed, both supplies can be connected to the same external power supply.

Place a 100nF and 10uF capacitor for Main 3V3. When using a battery select low leackage capacitors in SNVS in order to maximize battery life.

Analog 3V3 is needed when the ADCs are used. This can be connected to Main 3V3, but if a precise meassurement is needed provide a filtered power supply to this pin or supply it from an LDO.

![imagen3](https://user-images.githubusercontent.com/19773555/83353605-f8ccb600-a353-11ea-948d-aa545f6b8f64.JPG)

For details regarding the power supplies and modile power consumption consult [Electrical characteristics chapter](https://github.com/danielamormartinrbz/var_doc/wiki/Home/_edit#electrical-characteristics).

## Pinout

### Pin location

#### M.2 Connector
![imagen9](https://user-images.githubusercontent.com/19773555/83353844-793fe680-a355-11ea-9e4d-7b925e4d71c2.JPG)

#### FPC expansion connector

![imagen10](https://user-images.githubusercontent.com/19773555/83353881-d2a81580-a355-11ea-9c9a-f4ac5becfcc9.JPG)

### Pin description

#### M.2 Connector

#### FPC expansion connector

## LEDs

## Debug

## Display

## Camera

## Ethernet

## Security

## GPIOs and peripherals

## Memory map

# Electrical characteristics

## Absolute maximum ratings

## Recommended operating conditions

## I/O characteristics

# Mechanical characteristics

## Module dimensions

## Footprint

# Reference schematics