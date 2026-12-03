# I2C Module

The microcontroller supports one I2C master interface to communicate with upto 128 I2C devices. The transmission clock SCL, is generated internally by a configurable I2C clock generator. The I2C module has the following characteristics:

* I2C master interface.
* Configurable device address.
* 10-bit clock generator module.
* Can be configured to raise various interrupts after an I2C operation.

The following registers are associated with the I2C module:

## I2C0 Control Register 0 (I2C0CON0)

| Bit   | Name    | Access | Description                                                                   |
| :---  | :---    | :---   | :---                                                                          |
| 15:14 | -       | -      | -                                                                             |
| 13    | CLRF    | RW     | `1 = Clear all status flags and enable signals except I2CEN`.                 |
| 12    | I2CDNF  | RO     | done flag: `1 = I2C module completed execution`.                              |
| 11    | I2CTOTF | RO     | timeout flag: `1 = I2C operation timed-out`.                                  |
| 10    | I2CBCLF | RO     | bus collision flag: `1 = Bus collision occurred executing current operation`. |
| 9     | I2CIF   | RO     | `1 = I2C operation completed without errors`.                                 |
| 8     | ACKSTAT | RO     | Acknowledgement status response from slave: `0 = Ack`, `1 = Nack`.            |
| 7     | ACKDAT  | RW     | Acknowledgement data bit to be sent to the slave.                             |
| 6     | ACKEN   | RW     | If set, transmit `ACKDAT`.                                                    |
| 5     | RXEN    | RW     | If set, receive data from slave.                                              |
| 4     | TXEN    | RW     | If set, transmit contents of `I2C0TX` register.                               |
| 3     | PEN     | RW     | If set, send stop condition.                                                  |
| 2     | RSEN    | RW     | If set, repeat start condition.                                               |
| 1     | SEN     | RW     | If set, send start condition.                                                 |
| 0     | I2CEN   | RW     | Module enable.                                                                |

## I2C0 Control Register 1 (I2C0CON1)

| Bit   | Name | Access | Description                                         |
| :---  | :--- | :---   | :---                                                |
| 15:10 | TOT  | RW     | Timeout timer value. This is set to `TOT x 250 us`. |
| 9:0   | BRG  | RW     | Baud rate value for I2C clock.                      |

## I2C0 Control Register 2 (I2C0CON2)

| Bit   | Name   | Access | Description                                                  |
| :---  | :---   | :---   | :---                                                         |
| 15:12 | -      | -      | -                                                            |
| 11:8  | SHTM   | RW     | Setup and hold timer value. This is set to `SHTM x 0.25 us`. |
| 7:4   | SCLPIN | RW     | I2C clock pin. Can be mapped to any pins of PORTA.           |
| 3:0   | SDAPIN | RW     | I2C data pin. Can be mapped to any pins of PORTA.            |

## I2C0 Transmit Register (I2C0TX)

| Bit  | Name    | Access | Description          |
| :--- | :---    | :---   | :---                 |
| 15:8 | -       | -      | -                    |
| 7:0  | TXDATA  | RW     | 8-bit transmit data. |

## I2C0 Receive Register (I2C0RX)

| Bit  | Name   | Access | Description         |
| :--- | :---   | :---   | :---                |
| 15:8 | -      | -      | -                   |
| 7:0  | RXDATA | RO     | 8-bit receive data. |

## I2C Module Operation

The I2C module allows 8-bit data to be transmitted or received using only two GPIO pins. Additionally, the module can address upto 128 unique I2C devices. After the microcontroller comes out of reset, the I2C module is not mapped to any GPIO pins until the user configures it manually. Unlike other serial communication modules, the microcontroller automatically controls the direction of the `SCL` and `SDA` pins in hardware once the I2C0 module is configured. To configure the module as a master, the following steps must be followed:

### Configuring the SCL pin:

1. Set the I2C master clock pin `I2C0CON2.SCLPIN`:
    - Values `0000` to `1111` maps to PORTA[0] to PORTA[15] for I2C0 module.
2. Set `ALTOUTEN` register to `2` (for I2C0) to allow the module to use the GPIO pin.
3. Configure the pin to output alternate peripheral outputs, by setting the corresponding bit in `ALTOUTACON` register to `1`.

### Configuring the SDA pin:

1. Set the I2C master data pin `I2C0CON2.SDAPIN`:
    - Values `0000` to `1111` maps to PORTA[0] to PORTA[15] for I2C0 module.
2. Set `ALTOUTEN` register to `2` (for I2C0) to allow the module to use the GPIO pin.
3. Configure the pin to output alternate peripheral outputs, by setting the corresponding bit in `ALTOUTACON` register to `1`.

### Configure the Setup and Hold timer:

The setup and hold time defines the duration that the `SDA` and `SCL` pin must stay stable before the next bit of data is transmitted. This is to ensure that the I2C device has enough time to sample the current bit of data before the next bit arrives. Set the setup and hold time value by writing to the `I2C0CON2.SHTM` register. The value can be calculated according to the following formula:

``` math
setup and hold time = I2C0CON2.SHTM x 0.25 us
```

For `PRVX3IMC48SH`, the factor `0.25` is derived from the `64 MHz` core clock `SYSCLK`.

### Configure the timeout timer:

The timeout timer defines the maximum duration allowable between each I2C bus operation such as sending start bit, transmit and receive data bits etc. If the deivce, or even the microcontroller (due to bus collision), does not complete an operation before the timer expires, the `I2C0CON0.I2CTOTF` flag is set to indicate an error. Set the timeout timer value by writing to the `I2C0CON1.TOT` register. The value of the timeout timer can be calculated according to the following formula:

``` math
timeout timer = I2C0CON1.TOT x 250 us
```

For `PRVX3IMC48SH`, the factor `250` is derived from the `64 MHz` core clock `SYSCLK`. If the `I2C0CON1.TOT` register is set to `0`, by default a timer value of `250 us` is used.

### Configure the baud rate:

Set the `I2C0CON1.BRG` register to a 10-bit baud rate value according to the following formula:

```math
baud division = SYSCLK / (IOCLKDIV * bd * cfact) - 1
```

This gives the required value needed to get the required clock frequency. For `PRVX3IMC48SH`, the core clock `SYSCLK` is `64 MHz` and the peripheral clock division `IOCLKDIV` is `1`.

**Note**: The actual frequency observed at the `SCL` pin is slower for the configured baud rate, thus requiring an additional correction factor `cfact`.

### Data transfer

The I2C module supports both transmit and receive operations in master mode. The programmer must initiate each operation by setting the appropriate control bit in the `I2C0CON0` register. The module performs the requested operation and updates the corresponding status flags when execution is complete.
The following sections describe the sequence of operations required to transmit and receive data.

#### Transmit Operation in Master Mode

To transmit data to an I2C slave device, the following sequence must be followed:

1. Enable the I2C module by setting `I2C0CON0.I2CEN` to `1`.
2. Initiate the start condition by setting `I2C0CON0.SEN` to `1`.
3. Wait until the start condition has been completed. This can be done by waiting until `I2C0CON0.I2CIF` is `1`. However, if an error occurred while executing the last I2C operation, the `I2C0CON0.I2CIF` bit will remain `0`. The `I2C0CON0.I2CDNF` flag on the other hand would be set to `1` regardless of the status of the operation.
4. Clear the previous status flags by setting `I2C0CON0.CLRF` to `1`. The `I2C0CON0.CLRF` bit is automatically cleared by the microcontroller.
5. Load the slave address and the write bit into the `I2C0TX` register. Bits `I2C0TX[7:1]` holds the address while `I2C0TX[0]` must be set to `0` to indicate a write operation.
6. Initiate the transmission by setting `I2C0CON0.TXEN`.
7. Wait until the transmission has been completed. This can be done by waiting until `I2C0CON0.I2CIF` is `1`. However, if an error occurred while executing the last I2C operation, the `I2C0CON0.I2CIF` bit will remain `0`. The `I2C0CON0.I2CDNF` flag on the other hand would be set to `1` regardless of the status of the operation.
8. Clear the previous status flags by setting `I2C0CON0.CLRF` to `1`. The `I2C0CON0.CLRF` bit is automatically cleared by the microcontroller.
9. Check the `I2C0CON0.ACKSTAT` flag to determine whether the slave acknowledged the transmitted byte.
10. Repeat steps 5 to 9 for each additional data byte.
11. Initiate the stop condition by setting `I2C0CON0.PEN` to `1`.
12. Wait until the stop condition has been completed. This can be done by waiting until `I2C0CON0.I2CIF` is `1`. However, if an error occurred while executing the last I2C operation, the `I2C0CON0.I2CIF` bit will remain `0`. The `I2C0CON0.I2CDNF` flag on the other hand would be set to `1` regardless of the status of the operation.
13. Clear the previous status flags by setting `I2C0CON0.CLRF` to `1`. The `I2C0CON0.CLRF` bit is automatically cleared by the microcontroller.
14. Disable the I2C module by setting `I2C0CON0.I2CEN` to `0`.

The slave address must be transmitted as part of the first byte of the transaction. For 7-bit addressing, the address byte consists of the 7-bit slave address followed by the read/write bit. The read/write bit must be set to `0` for a write transaction. Load `I2C0TX` register with 8-bit values to transmit subsequent data bytes to the slave.

#### Receive Operation in Master Mode

To receive data from an I2C slave device, the following sequence must be followed:

1. Enable the I2C module by setting `I2C0CON0.I2CEN` to `1`.
2. Initiate the start condition by setting `I2C0CON0.SEN` to `1`.
3. Wait until the start condition has been completed. This can be done by waiting until `I2C0CON0.I2CIF` is `1`. However, if an error occurred while executing the last I2C operation, the `I2C0CON0.I2CIF` bit will remain `0`. The `I2C0CON0.I2CDNF` flag on the other hand would be set to `1` regardless of the status of the operation.
4. Clear the previous status flags by setting `I2C0CON0.CLRF` to `1`. The `I2C0CON0.CLRF` bit is automatically cleared by the microcontroller.
5. Load the slave address and the read bit into the `I2C0TX` register. Bits `I2C0TX[7:1]` holds the address while `I2C0TX[0]` must be set to `1` to indicate a read operation.
6. Initiate the transmission by setting `I2C0CON0.TXEN`.
7. Wait until the transmission has been completed. This can be done by waiting until `I2C0CON0.I2CIF` is `1`. However, if an error occurred while executing the last I2C operation, the `I2C0CON0.I2CIF` bit will remain `0`. The `I2C0CON0.I2CDNF` flag on the other hand would be set to `1` regardless of the status of the operation.
8. Clear the previous status flags by setting `I2C0CON0.CLRF` to `1`. The `I2C0CON0.CLRF` bit is automatically cleared by the microcontroller.
9. Check the `I2C0CON0.ACKSTAT` flag to determine whether the slave acknowledged the address.
10. Initiate the receive operation by setting `I2C0CON0.RXEN`.
11. Wait until the received byte is available. This can be done by waiting until `I2C0CON0.I2CIF` is `1`. However, if an error occurred while executing the last I2C operation, the `I2C0CON0.I2CIF` bit will remain `0`. The `I2C0CON0.I2CDNF` flag on the other hand would be set to `1` regardless of the status of the operation.
12. Clear the previous status flags by setting `I2C0CON0.CLRF` to `1`. The `I2C0CON0.CLRF` bit is automatically cleared by the microcontroller.
13. Read the received data from the `I2C0RX` register.
14. Configure the acknowledgement response using `I2C0CON0.ACKDAT` and initiate the acknowledgement sequence by setting `I2C0CON0.ACKEN` to `1`.
15. Wait until the acknowledgement response has been completed. This can be done by waiting until `I2C0CON0.I2CIF` is `1`. However, if an error occurred while executing the last I2C operation, the `I2C0CON0.I2CIF` bit will remain `0`. The `I2C0CON0.I2CDNF` flag on the other hand would be set to `1` regardless of the status of the operation.
16. Clear the previous status flags by setting `I2C0CON0.CLRF` to `1`. The `I2C0CON0.CLRF` bit is automatically cleared by the microcontroller.
17. Repeat steps 9 to 12 for each additional byte.
18. Initiate the stop condition by setting `I2C0CON0.PEN`.
19. Wait until the stop condition has been completed. This can be done by waiting until `I2C0CON0.I2CIF` is `1`. However, if an error occurred while executing the last I2C operation, the `I2C0CON0.I2CIF` bit will remain `0`. The `I2C0CON0.I2CDNF` flag on the other hand would be set to `1` regardless of the status of the operation.
20. Clear the previous status flags by setting `I2C0CON0.CLRF` to `1`. The `I2C0CON0.CLRF` bit is automatically cleared by the microcontroller.
21. Disable the I2C module by setting `I2C0CON0.I2CEN` to `0`.

The read/write bit must be set to `1` for a read transaction.

When receiving multiple bytes, the master should acknowledge each received byte except the final byte. A NACK must be transmitted after the final byte to indicate that the master does not require any further data.

The `I2C0CON0.ACKDAT` bit determines the acknowledgement response:

| ACKDAT | Response | Description                                                           |
| :----- | :------ | :---                                                                   |
| 0      | ACK     | Acknowledge the received byte and request further data.                |
| 1      | NACK    | Do not acknowledge the received byte and terminate the read operation. |

#### Repeated Start Condition

A repeated start condition can be used when the master needs to change the direction of a transaction without releasing the I2C bus, i.e., combining the write and read sequence in a single transmission. This is commonly required when reading data from slave devices that use an internal register address. The following sequence must be used:

1. Initiate a start condition.
2. Transmit the slave address with the write bit.
3. Transmit the internal register address.
4. Initiate a repeated start condition by setting `I2C0CON0.RSEN` to `1`.
1. Wait until the start condition has been completed. This can be done by waiting until `I2C0CON0.I2CIF` is `1`. However, if an error occurred while executing the last I2C operation, the `I2C0CON0.I2CIF` bit will remain `0`. The `I2C0CON0.I2CDNF` flag on the other hand would be set to `1` regardless of the status of the operation.
2. Clear the previous status flags by setting `I2C0CON0.CLRF` to `1`. The `I2C0CON0.CLRF` bit is automatically cleared by the microcontroller.
5. Transmit the slave address with the read bit.
6. Receive the required data bytes.
7. Send a NACK after the final byte.
8. Initiate the stop condition.

The repeated start condition allows the master to perform a write operation followed by a read operation without generating an intermediate stop condition.

#### Status Flags

The I2C module provides status flags to indicate the completion of an operation and to report errors during a transaction.

| Flag      | Description                                                          |
| :---      | :---                                                                 |
| `I2CDNF`  | Indicates that the I2C module has completed the requested operation. |
| `I2CIF`   | Indicates that the I2C operation completed without errors.           |
| `I2CTOTF` | Indicates that the operation timed out.                              |
| `I2CBCLF` | Indicates that a bus collision occurred.                             |
| `ACKSTAT` | Indicates whether the slave acknowledged the transmitted byte.       |

The user should check the relevant status flags after each operation before proceeding with the next step. If a timeout or bus collision occurs, the current transaction should be terminated and the status flags cleared before initiating a new operation.

Additionally the flags can be attached to an interrupt source. Unlike the `SPI` and the `UART` modules, the user must clear any pending flags in software by setting `I2C0CON0.CLRF` to `1`.
