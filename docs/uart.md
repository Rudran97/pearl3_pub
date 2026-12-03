# UART Module

The microcontroller has two Asynchronous Serial Communication modules URT0 and URT1. Each UART modules has separate TX and RX channels and can be configured to simulaneously transmit and receive data. Each module features the following characteristics:

* 16-bit Baud rate generator.
* 8-bit or 9-bit data and one stop bit.
* Separate TX and RX channels.
* Can be configured to raise interrupt after transmission.
* Can be configured to raise interrupt after receiving new data.

The following registers are associated with each UART module:

**Note**: x = [0:1]

## UART Control Register (URTxCON)

| Bit   | Name    | Access | Description                                                                                |
| :---  | :---    | :---   | :---                                                                                       |
| 15:14 | -       | -      | -                                                                                          |
| 13:10 | RXPIN   | RW     | RX pin. Can be mapped to any pins of PORTA and PORTB for URT0 and URT1 respectively.       |
| 9:6   | TXPIN   | RW     | TX pin. Can be mapped to any pins of PORTA and PORTB for URT0 and URT1 respectively.       |
| 5     | FERR    | RO     | Frame error: `1 = Stop bit not received`.                                                  |
| 4     | RXIF    | RO     | Receive flag: `1 = New data received`. `RXIF` is cleared when `RXEN` is cleared.           |
| 3     | TXIF    | RO     | Transmit flag: `1 = Transmission complete`. `TXIF` is cleared when `TXEN` is cleared.      |
| 2     | ENBIT9  | RW     | If set, transmit/receive 9 bits (default 8 bits).                                          |
| 1     | RXEN    | RW     | If set, ready to receive.                                                                  |
| 0     | TXEN    | RW     | If set, start transmit.                                                                    |

Once a data packet is received, `RXEN` must be set to `0`. Similarly, once a data packet is transmitted `TXEN` must be set to `0`.

## UART Baud Rate Generator Register (URTxBRG)

| Bit   | Access | Description      |
| :---  | :---   | :---             |
| 15:0  | RW     | Baud rate value. |

## UART Transmit Register (URTxTX)

| Bit  | Name   | Access | Description                                                                                                    |
| :--- | :---   | :---   | :---                                                                                                           |
| 15:9 | -      | -      | -                                                                                                              |
| 8    | TXBIT9 | RW     | `Bit 9`: If `URTxCON.ENBIT9 = 1` then transmit `TXBIT9` after `TXDATA`. Typically used to transmit parity bit. |
| 7:0  | TXDATA | RW     | 8-bit transmit data.                                                                                           |

## UART Receive Register (URTxRX)

| Bit  | Name   | Access | Description                                                                                         |
| :--- | :---   | :---   | :---                                                                                                |
| 15:9 | -      | -      | -                                                                                                   |
| 8    | RXBIT9 | RW     | `Bit 9`: If `URTxCON.ENBIT9 = 1` then store incoming 9th bit. Typically used to receive parity bit. |
| 7:0  | RXDATA | R0     | 8-bit received data.                                                                                |

# UART Module Operation

The UART modules can be configured as a full-duplex asynchronous system i.e. it can simultaneously transmit and receive data. After device reset, the UART modules are not mapped to any GPIO pins until the user configures them manually. To configure the modules, the following steps must be followed:

### Configuring the RX pin:

1. Set the UART RX pin `URTxCON.RXPIN`:
    - Values `0000` to `1111` maps to PORTA[0] to PORTA[15] for URT0 module.
    - Values `0000` to `1111` maps to PORTB[0] to PORTB[15] for URT1 module.
2. Set the corresponding bit in `DDRA` (for URT0) or `DDRB` (for URT1) register to `1`. This sets the pin as input.

### Configuring the TX pin:

1. Set the UART TX pin `URTxCON.TXPIN`:
    - Values `0000` to `1111` maps to PORTA[0] to PORTA[15] for URT0 module.
    - Values `0000` to `1111` maps to PORTB[0] to PORTB[15] for URT1 module.
2. Set the corresponding bit in `DDRA` (for URT0) or `DDRB` (for URT1) register to `0`. This sets the pin as output.
3. Set `ALTOUTEN` register to `1` (for URT0) or `2` (for URT1) to allow the module to use the GPIO pin.
4. Configure the pin to output alternate peripheral outputs, by setting the corresponding bit in `ALTOUTACON` (for URT0) or `ALTOUTBCON` (for URT1) register to `1`.

### Configuring the baud rate:

Set the `URTxBRG` register to a 16-bit baud rate value according to the following formula:

```math
baud division = SYSCLK / (IOCLKDIV * bd * 2) - 1
```

This gives the required value needed to get the correct baud rate. For `PRVX3IMC48SH`, the core clock `SYSCLK` is `64 MHz` and the peripheral clock division `IOCLKDIV` is `1`. The UART module expects a baud tick at every half period, i.e. twice the actual baud rate frequency. This is why the 2 * factor appear in the equation. For example, to set a baud rate of `9600`, the baud division value to be loaded in the `URTxBRG` register is `3332`.

### Transmit data:

1. Load an 8-bit value in the `URTxTX.TXDATA` register. If `URTxCON.ENBIT9` is set to `1`, load `URTxTX.TXBIT9` with an additional bit (typically used for parity bit).
2. Set `URTxCON.TXEN` bit to `1` to transmit the value in the `URTxTX` register.
3. Set `URTxCON.TXEN` bit to `0` once the data is transmitted.

When `URTxCON.TXEN` bit is set to `1`, the microcontroller starts the uart transmission. A typical UART frame comprises of a `start bit ('0')`, followed by the value of `URTxTX.TXDATA` register, next, if enabled then `URTxTX.TXBIT9` is sent, and finally a `stop bit ('1')`. Once the data is transmitted, the transmit flag `URTxCON.TXIF` is set to `1`. This flag is automatically cleared by hardware once `URTxCON.TXEN` is set to `0`. Additionally the `URTxCON.TXIF` flag can be attached to an interrupt source.

### Receive data:

1. Set `URTxCON.RXEN` bit to `1` to enable the UART module to receive a data packet.
2. Wait until the microcontroller sets the `URTxCON.RXIF` bit to `1` after a data packet is received.
3. Set `URTxCON.RXEN` bit to `0`. This automatically resets the receiver interface by setting `URTxCON.RXIF` bit to `0`.
4. Optionally, set `URTxCON.RXEN` bit to `1` to prepare the UART module to receive a new data.

When `URTxCON.RXEN` bit is set to `1`, the microcontroller waits for a new data to arrive at the RX pin. After a `start bit ('0')` is detected, the microcontroller shifts in the incoming 8-bit data into the `URTxRX.RXDATA` register in least-significant bit order. If the `URTxCON.ENBIT9` is set, the next incoming bit is stored into `URTxRX.RXBIT9`. Once a `stop bit ('1')` is received, the module sets the receive flag `URTxCON.RXIF` to `1`. This flag is automatically cleared by hardware once `URTxCON.RXEN` bit is set to `0`. Additionally the `URTxCON.RXIF` flag can be attached to an interrupt source.

---

## Notes

In addition to using the GPIO pins, the `URT1` module can also be configured to use the `DI` and `DO` pins for RX and TX respectively. This allows the user application to use the programming-debugging pins (`DI` and `DO`) to exchange data packets between the host PC and the microcontroller, essentially acting as a serial monitor. See [programming and debugging](/docs/programming_and_debugging.md) for more details.
