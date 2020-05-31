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

| M.2 PIN | CPU PIN | FUNC      | ALT           | ALT1      | ALT2         | ALT3      |
|---------|---------|-----------|---------------|-----------|--------------|-----------|
| 20      | M4      | CAN1 RX   | GPIO          | PWM2_B3   | SAI1_MCLK    |           |
| 21      | M3      | CAN1 TX   | GPIO          | PWM2_A3   | SAI1_TX_D1   |           |
| 22      | J14     | CSI_D02   | GPIO/ADC      | SPI3_SCK  | SAI1_TX_SYNC | SDIO_D7   |
| 23      | G12     | CSI_D03   | GPIO/ADC/COMP | SPI2_SDO  | SAI1_TX_BCLK | SDIO_D6   |
| 24      | H11     | CSI_D04   | GPIO/ADC/COMP | SPI3_SDI  | SAI1_TX_D0   | SDIO2_D5  |
| 25      | H12     | CSI_D05   | GPIO/ADC/COMP | SPI3_CS0  | SAI1_RX_D0   | SDIO2_D4  |
| 26      | J13     | CSI_D06   | GPIO/ADC/COMP | UART8_RX  | SAI1_RX_BCLK | SDIO2_RST |
| 27      | L13     | CSI_D07   | GPIO/ADC/COMP | UART8_TX  | SAI1_RX_SYNC | SDIO2_WP  |
| 28      | M13     | CSI_D08   | GPIO/ADC/COMP |           | -            | SDIO2_CLK |
| 29      | H13     | CSI_D09   | GPIO/ADC/COMP |           | -            | SDIO2_CMD |
| 30      | K10     | HSYNC     | GPIO/ADC/COMP | I2C3_SCL  | UART3_RX     | SDIO2_D3  |
| 31      | K12     | MCLK      | GPIO/ADC/COMP |           | UART3_RTS    | SDIO2_D1  |
| 32      | L12     | PIXCLK    | GPIO/ADC/COMP |           | UART3_CTS    | SDIO2_D0  |
| 33      | J12     | VSYNC     | GPIO/ADC/COMP | I2C3_SDA  | UART3_TX     | SDIO2_D2  |
| 34      | A7      | MDC       | GPIO          | -         | -            | -         |
| 35      | C7      | MDIO      | GPIO          | -         | -            | -         |
| 36      | E12     | RX_D0     | GPIO          | SPI4_CS0  | -            | -         |
| 37      | D12     | RX_D1     | GPIO          | SPI4_SDI  | -            | -         |
| 38      | C12     | RX_EN     | GPIO          | SPI4_SDO  | -            | -         |
| 39      | C13     | RX_ER     | GPIO          | SPI4_CS3  | -            | -         |
| 40      | B13     | TX_CLK    | GPIO          | -         | -            | -         |
| 41      | B12     | TX_D0     | GPIO          | SPI4_SCK  | -            | -         |
| 42      | A12     | TX_D1     | GPIO          | -         | -            | -         |
| 43      | A13     | TX_EN     | GPIO          | -         | -            | -         |
| 44      | P2      | I2C1_SCL  | GPIO          | -         | -            | -         |
| 45      | N3      | I2C1_SDA  | GPIO          | -         | -            | -         |
| 46      | L14     | UART1_RX  | GPIO/ADC      | I2C4_SDA  | -            | -         |
| 47      | K14     | UART1_TX  | GPIO/ADC/COMP | I2C4_SCL  | -            | -         |
| 48      | M8      | USB1_DN   | -             | -         | -            | -         |
| 49      | L8      | USB1_DP   | -             | -         | -            | -         |
| 50      | L11     | USB1_ID   | -             | -         | -            | -         |
| 51      | M12     | USB1_OC   | -             | -         | -            | -         |
| 52      | M11     | USB1_PWR  | -             | -         | -            | -         |
| 53      | N6      | USB1_VBUS | -             | -         | -            | -         |
| 54      | N7      | USB2_DN   | -             | -         | -            | -         |
| 55      | P7      | USB2_DP   | -             | -         | -            | -         |
| 56      | P6      | USB2_VBUS | -             | -         | -            | -         |
| 57      | D13     | SD1_CD    | GPIO          | -         | -            | -         |
| 58      | J3      | SD1_CLK   | GPIO          | I2C3_SDA  | SPI1_CS0     | -         |
| 59      | J4      | SD1_CMD   | GPIO          | I2C3_SCL  | SPI1_CLK     | -         |
| 60      | J1      | SD1_D0    | GPIO          | UART8_CTS | SPI1_SDO     | -         |
| 61      | K1      | SD1_D1    | GPIO          | UART8_RTS | SPI1_SDI     | -         |
| 62      | H2      | SD1_D2    | GPIO          | UART8_TX  | -            | -         |
| 63      | J2      | SD1_D3    | GPIO          | UART8_RX  | -            | -         |

#### FPC expansion connector

| FPC PIN | PIN | FUNC        | ALT  | ALT1 | ALT2 | ALT3 |
|---------|-----|-------------|------|------|------|------|
| 1       | G11 | CAN2 RX     | GPIO | XBAR | -    | -    |
| 2       | H14 | CAN2 TX     | GPIO | XBAR | -    | -    |
| 3       | D7  | LCDIF_CLK   | GPIO | -    | -    | -    |
| 4       | C8  | LCDIF_D0    | GPIO | -    | -    | -    |
| 5       | B8  | LCDIF_D1    | GPIO | -    | -    | -    |
| 6       | A8  | LCDIF_D2    | GPIO | -    | -    | -    |
| 7       | A9  | LCDIF_D3    | GPIO | -    | -    | -    |
| 8       | B9  | LCDIF_D4    | GPIO | -    | -    | -    |
| 9       | C9  | LCDIF_D5    | GPIO | -    | -    | -    |
| 10      | D9  | LCDIF_D6    | GPIO | -    | -    | -    |
| 11      | A10 | LCDIF_D7    | GPIO | -    | -    | -    |
| 12      | C10 | LCDIF_D8    | GPIO | -    | -    | -    |
| 13      | D10 | LCDIF_D9    | GPIO | -    | -    | -    |
| 14      | E10 | LCDIF_D10   | GPIO | -    | -    | -    |
| 15      | E11 | LCDIF_D11   | GPIO | -    | -    | -    |
| 16      | A11 | LCDIF_D12   | GPIO | -    | -    | -    |
| 17      | B11 | LCDIF_D13   | GPIO | -    | -    | -    |
| 18      | C11 | LCDIF_D14   | GPIO | -    | -    | -    |
| 19      | D11 | LCDIF_D15   | GPIO | -    | -    | -    |
| 20      | E7  | LCDIF_EN    | GPIO | -    | -    | -    |
| 21      | E8  | LCDIF_HSYNC | GPIO | -    | -    | -    |
| 22      | D8  | LCDIF_VSYNC | GPIO | -    | -    | -    |

#### Internal

| Internal | PIN | FUNC     | ALT  | ALT1 | ALT2 | ALT3 | INTERFACE |
|----------|-----|----------|------|------|------|------|-----------|
| 1        | M5  | UART4_RX | GPIO | -    | -    | -    | INTERNAL  |
| 2        | L5  | UART4_TX | GPIO | -    | -    | -    | INTERNAL  |
| 3        | -   | SEMC     | -    | -    | -    | -    | INTERNAL  |
| 4        | -   | FLEXSPI  | -    | -    | -    | -    | INTERNAL  |

## LEDs
The board contain two LEDs:
* A red LED showing that there is input power
* A green LED controlled by GPIO5_01

![imagen11](https://user-images.githubusercontent.com/19773555/83354427-d5f0d080-a358-11ea-9e02-705c74e2e654.JPG)

Each LED is rated to 0.8mA. If a deep low power application is needed please request the modules without the LEDs mounted.

## Debug
The MCU can be debugged using SWD which is exposed in the M.2 connector and also in the module itself.

![imagen12](https://user-images.githubusercontent.com/19773555/83354488-50215500-a359-11ea-8b5c-ef3d6cc7f06e.JPG)

## Boot
By default the module boots from internal QSPI memory.

When requiring the SD booting tie the Boot pin the the expansion connector directly to 3V3. If using a resistor do not place a value larger than 1k.

The boot media when booting from SD is the SD1 interface exposed in the M.2 connector. Refer to the SW manual on instructions on how to generate an image for SD booting.

## Display

The MCU can drive a display up to XXX by XXX pixel @YY FPS. Be aware that versions without external memory can drive displays as large as the internal buffer reserved for them, which is smaller that the maximum resolution available.

The display signals are available in the FPC expansion connector, including display Enable (EN) and a PWM for brightness control.

![imagen13](https://user-images.githubusercontent.com/19773555/83355153-e192c600-a35d-11ea-8dd7-849d71c29d16.JPG)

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

## Compatible connectors

# Reference schematics