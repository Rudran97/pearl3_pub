# SPI Module

The microcontroller supports one SPI master interface. The transmission clock SCLK, is generated internally by a configurable SPI clock generator. The SPI module has the following characteristics:

* SPI master interface.
* 10-bit clock generator module.
* Can be configured to work in four different SPI modes.
* Automatically works in full-duplex mode.
* Can be configured to raise interrupt after SPI operation is complete.

The following registers are associated with the SPI module:

## SPI0 Control Register 0 (SPI0CON0)

| Bit   | Name    | Access | Description                                                                                      |
| :---  | :---    | :---   | :---                                                                                             |
| 15    | -       | -      | -                                                                                                |
| 14:5  | BRG     | RW     | Baud rate value for SPI clock.                                                                   |
| 4     | CLRF    | RW     | `1 = Clear all status flags and SPIEN`.                                                          |
| 3     | SPIIF   | RO     | SPI flag: `1 = SPI operation complete`. `SPIIF` is cleared when `CLRF` is `1` or `SPIEN` is `0`. |
| 2     | CKP     | RW     | Clock polarity: `0 = SCLK idle at logic low`, `1 = SCLK idle at logic high`.                     |
| 1     | CKE     | RW     | Input sampling phase: `0 = At second clock transition`, `1 = At first clock transition`.         |
| 0     | SPIEN   | RW     | `1 = Start SPI transmit and receive`. Works in full-duplex mode.                                 |

## SPI0 Control Register 1 (SPI0CON1)

| Bit   | Name    | Access | Description                                                         |
| :---  | :---    | :---   | :---                                                                |
| 15:12 | SCLKPIN | RW     | SPI clock pin. Can be mapped to any pins of PORTB.                  |
| 11:8  | SDOPIN  | RW     | MOSI pin. Can be mapped to any pins of PORTB.                       |
| 7:4   | SDIPIN  | RW     | MISO pin. Can be mapped to any pins of PORTB.                       |
| 3:0   | SSPIN   | RW     | Device select pin (active low). Can be mapped to any pins of PORTB. |

## SPI0 Transmit Register (SPI0TX)

| Bit  | Name    | Access | Description          |
| :--- | :---    | :---   | :---                 |
| 15:8 | -       | -      | -                    |
| 7:0  | TXDATA  | RW     | 8-bit transmit data. |

## SPI0 Receive Register (SPI0RX)

| Bit  | Name   | Access | Description         |
| :--- | :---   | :---   | :---                |
| 15:8 | -      | -      | -                   |
| 7:0  | RXDATA | RO     | 8-bit receive data. |

## SPI Module Operation

The SPI module allows 8-bit data to be synchronously transmitted and received in full-duplex mode. After device reset, the SPI module is not mapped to any GPIO pins until the user configures it manually. To configure the module as a master, the following steps must be followed:

### Configuring the SCLK pin:

1. Set the SPI master clock pin `SPI0CON1.SCLKPIN`:
    - Values `0000` to `1111` maps to PORTB[0] to PORTB[15] for SPI0 module.
2. Set the corresponding bit in `DDRB` register to `0`. This sets the pin as output.
3. Set `ALTOUTEN` register to `4` (for SPI0) to allow the module to use the GPIO pin.
4. Configure the pin to output alternate peripheral outputs, by setting the corresponding bit in `ALTOUTBCON` register to `1`.

### Configuring the SDO pin:

1. Set the SPI master data output pin `SPI0CON1.SDOPIN`:
    - Values `0000` to `1111` maps to PORTB[0] to PORTB[15] for SPI0 module.
2. Set the corresponding bit in `DDRB` register to `0`. This sets the pin as output.
3. Set `ALTOUTEN` register to `4` (for SPI0) to allow the module to use the GPIO pin.
4. Configure the pin to output alternate peripheral outputs, by setting the corresponding bit in `ALTOUTBCON` register to `1`.

### Configuring the SDI pin:

1. Set the SPI master data input pin `SPI0CON1.SDIPIN`:
    - Values `0000` to `1111` maps to PORTB[0] to PORTB[15] for SPI0 module.
2. Set the corresponding bit in `DDRB` register to `1`. This sets the pin as input.

### Configuring the SS pin:

The microcontroller automatically selects/deselects a device during data transmission. The device select pin can be set as follows:

1. Set the SPI device select pin `SPI0CON1.SSPIN`:
    - Values `0000` to `1111` maps to PORTB[0] to PORTB[15] for SPI0 module.
2. Set the corresponding bit in `DDRB` register to `0`. This sets the pin as output.
3. Set `ALTOUTEN` register to `4` (for SPI0) to allow the module to use the GPIO pin.
4. Configure the pin to output alternate peripheral outputs, by setting the corresponding bit in `ALTOUTBCON` register to `1`.

### Configuring the SPI mode:

Depending on the SPI clock polarity and transition edge, the SPI module can operate in different modes to accomodate variety of sensors and devices. To configure the standardized modes, bits `SPI0CON0.CKP` and `SPI0CON0.CKE` must be set according to the table shown below:

| Mode | CKP  | CKE  | Description                                                                                                 |
| :--- | ---: | ---: | :---                                                                                                        |
| 0    | 0    | 1    | Clock idles low. Microcontroller samples at rising edge of `SCLK` and transmits at falling edge of `SCLK`.  |
| 1    | 0    | 0    | Clock idles low. Microcontroller samples at falling edge of `SCLK` and transmits at rising edge of `SCLK`.  |
| 2    | 1    | 1    | Clock idles high. Microcontroller samples at falling edge of `SCLK` and transmits at rising edge of `SCLK`. |
| 3    | 1    | 0    | Clock idles high. Microcontroller samples at rising edge of `SCLK` and transmits at falling edge of `SCLK`. |

### Configuring the baud rate:

Set the `SPI0CON0.BRG` register to a 10-bit baud rate value according to the following formula:

```math
baud division = SYSCLK / (IOCLKDIV * bd * cfact) - 1
```

This gives the required value needed to get the required clock frequency. For `PRVX3IMC48SH`, the core clock `SYSCLK` is `64 MHz` and the peripheral clock division `IOCLKDIV` is `1`.

**Note**: The actual frequency observed at the `SCLK` pin is significantly slower for the configured baud rate, thus requiring an additional correction factor `cfact`. For applications demanding highest possbile frequency, set the `SPI0CON0.BRG` register to `0`.

### Full-duplex operation:

1. Load an 8-bit value in the `SPI0TX.TXDATA` register.
2. Set `SPI0CON0.SPIEN` bit to `1` to transmit the value of `SPI0TX.TXDATA` register.
3. The module receives the incoming data and stores it in `SPI0RX.RXDATA` register.
4. Wait until the microcontroller sets the `SPI0CON0.SPIIF` bit after the operation is complete.
5. Set `SPI0CON0.CLRF` bit to `1` or `SPI0CON0.SPIEN` bit to `0` to reset the interface by setting `SPI0CON0.SPIIF` bit to `0`.

Additionally the `SPI0CON0.SPIIF` flag can be attached to an interrupt source. In this case the interrupt controller automatically sets `SPI0CON0.SPIEN` bit and `SPI0CON0.SPIIF` flag to `0` once the interrupt is handled.
