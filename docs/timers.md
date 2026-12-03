# Timers and Event Capture

The microcontroller supports six timer modules which are divided into two categories - Dual Compare Timer (DCT), and Input Capture Timer (ICT).

## Dual Compare Timer (DCT)

Timer modules TIMER0, TIMER1, TIMER2, and TIMER3 represents the Dual Compare Timers. There are four Dual Compare Timer modules (DCT0, DCT1, DCT2, and DCT3). Each module features the following characteristics:

- Each DCTx have two 16-bit timers.
- 16-bit Prescale for input clock division.
- Both timers can be configured and run independently from each other.
- Can be configured to raise interrupt when TxAF flag is set.
- Can be configured to raise interrupt when TxBF flag is set.

The following registers are associated with each DCT module:

**Note**: x = [0:3]

### DCT Control Register (TxCON)

| Bit  | Name    | Access | Description                                                                                |
| :--- | :---    | :---   | :---                                                                                       |
| 15:6 | -       | -      | -                                                                                          |
| 5    | TxBCLRF | RW     | Clear timer B flag bit (`TFREG.TxBF = 0`). `TxBCLRF` is automatically cleared by Hardware. |
| 4    | TxACLRF | RW     | Clear timer A flag bit (`TFREG.TxAF = 0`). `TxACLRF` is automatically cleared by Hardware. |
| 3    | TxBSET  | RW     | If set, set up Timer B. `TxBSET` is automatically cleared by Hardware.                     |
| 2    | TxASET  | RW     | If set, set up Timer A. `TxASET` is automatically cleared by Hardware.                     |
| 1    | TxBON   | RW     | If set, start Timer B.                                                                     |
| 0    | TxAON   | RW     | If set, start Timer A.                                                                     |

### Timer Input Buffer Low Register (TxL)

| Bit   | Access | Description     |
| :---  | :---   | :---            |
| 15:0  | RW     | Prescale value. |

### Timer Input Buffer High Register (TxH)

| Bit   | Access | Description        |
| :---  | :---   | :---               |
| 15:0  | RW     | Timer match value. |

### Timer A Read Buffer (TxABUF)

| Bit   | Access | Description                           |
| :---  | :---   | :---                                  |
| 15:0  | RO     | Timer A value after timer is stopped. |

### Timer B Read Buffer (TxBBUF)

| Bit   | Access | Description                           |
| :---  | :---   | :---                                  |
| 15:0  | RO     | Timer B value after timer is stopped. |

### DCT Module Operation

The timer A and timer B modules can both operate independently. To configure the timers, the following steps must be followed:

1. Load a 16-bit value in the timer match register `TxH`.
2. Load a 16-bit value in the prescale value register `TxL`.
3. To configure the timer, set the corresponding timer set bit `TxCON.TxASET` or `TxCON.TxBSET` to `1`. This bit is automatically cleared by hardware.

To enable the timer, the corresponding timer on bit `TxCON.TxAON` or `TxCON.TxBON` must be set to `1`. The timer increments the internal prescale counter on every clock cycle until it matches the value of the prescale register and after which the timer resets the counter to `0` and increments the value of the actual timer module register counter. Once the value of the timer module register matches the value of the match register, the corresponding match flag `TFREG.TxAF` or `TFREG.TxBF` is set to `1` and the counter resets to `0`. This flag must be cleared in software by setting the corresponding timer flag clear bit `TxCON.TxACLRF` or `TxCON.TxBCLRF` to `1`. If the timer match flag is attached to an interrupt source, the interrupt controller automatically clears the flag once the interrupt is handled.

When `TxCON.TxAON` or `TxCON.TxBON` is `1`, register `TxABUF` and `TxBBUF` contains the value of the respective timer module register counter.

The timer `TxH` and `TxL` values can be calculated from the following formula:

```math
TxH = SYSCLK / (IOCLKDIV * TxL * freq) - 1
```

For `PRVX3IMC48SH`, the core clock `SYSCLK` is `64 MHz` and the peripheral clock division `IOCLKDIV` is `1`. Adjust the value of `prescale` such that the `TxH` value stays within the 16-bit range.

---

## Input Capture Timer (ICT)

Timer modules TIMER4 and TIMER5 represents the Input Capture Timers. There are two Input Capture Timer modules (ICT0 and ICT1). Each module can be configured either as a regular 16-bit timer or an event counter triggered by external pin event. They feature the following characteristics:

- As timer mode:
    - 16-bit Timer.
    - 16-bit Prescale for input clock division.
    - Can be configured to raise interrupt when TxF flag is set.

- As event counter:
    - 16-bit Counter.
    - 16-bit Prescale for input clock division.
    - Configurable trigger edge for event start and stop pin.
    - ICT0 start and stop pins are multiplexed with PORTB[0:3].
    - ICT1 start and stop pins are multiplexed with PORTB[4:7].
    - Can be configured to raise interrupt when TxICF flag is set.

The following registers are associated with each ICT module:

**Note**: x = [4:5], y = [0:1]

### ICT Control Register (TxCON)

| Bit   | Name        | Access | Description                                                                                        |
| :---  | :---        | :---   | :---                                                                                               |
| 15:12 | -           | -      | -                                                                                                  |
| 11    | TICyCLRF    | RW     | Clear event capture flag bit (`TFREG.TxICF = 0`). `TICyCLRF` is automatically cleared by Hardware. |
| 10    | TxCLRF      | RW     | Clear timer flag bit (`TFREG.TxF = 0`). `TxCLRF` is automatically cleared by Hardware.             |
| 9:8   | ICyPPIN     | RW     | Event counter stop pin. Mapped to PORTB[7:0] (`00000y[ICyPPIN]`).                                  |
| 7:6   | ICySPIN     | RW     | Event counter start pin. Mapped to PORTB[7:0] (`00000y[ICySPIN]`).                                 |
| 5     | TxSET       | RW     | If set, set up Timer. `TxSET` is automatically cleared by Hardware.                                |
| 4     | TICySET     | RW     | If set, set up Event counter. `TICySET` is automatically cleared by Hardware.                      |
| 3     | ICyPPOL     | RW     | `0 = Stop event counter at falling edge`, `1 = Stop event counter at rising edge`.                 |
| 2     | ICySPOL     | RW     | `0 = Start event counter at falling edge`, `1 = Start event counter at rising edge`.               |
| 1     | TxMODE      | RW     | `0 = Timer mode`, `1 = Event counter mode`.                                                        |
| 0     | TxON/TICyON | RW     | If set, start Timer/Event counter.                                                                 |

### Timer Input Buffer Low Register (TxL)

| Bit   | Access | Description     |
| :---  | :---   | :---            |
| 15:0  | RW     | Prescale value. |

### Timer Input Buffer High Register (TxH)

| Bit   | Access | Description                                                                                  |
| :---  | :---   | :---                                                                                         |
| 15:0  | RW     | Timer/Counter match value. In Event counter mode set this to `0xffff` to not overflow early. |

### Timer Read Buffer (TxBUF)

| Bit   | Access | Description                         |
| :---  | :---   | :---                                |
| 15:0  | RO     | Timer value after timer is stopped. |

### Counter Read Buffer (TCyBUF)

| Bit   | Access | Description                                     |
| :---  | :---   | :---                                            |
| 15:0  | RO     | Counter value after an event has been captured. |

### ICT Module Operation

The ICT modules can operate either as a timer or as an event counter.

#### Configuring ICT as a timer:

To configure the module as a timer, the following steps must be followed:

1. Set module mode bit `TxCON.TxMODE` to `0`.
2. Load a 16-bit value in the timer match register `TxH`.
3. Load a 16-bit value in the prescale value register `TxL`.
4. To configure the timer, set the timer set bit `TxCON.TxSET` to `1`. This bit is automatically cleared by hardware.

When the mode is correctly set, setting the module on bit `TxCON.TxON` to `1` would start the timer. The module behaves exactly like the DCT modules. Once the value of the timer module register matches the value of the match register, the corresponding match flag `TFREG.TxF` is set to `1` and the counter resets to `0`. This flag must be cleared in software by setting the clear bit `TxCON.TxCLRF` to `1`. If the timer match flag is attached to an interrupt source, the interrupt controller automatically clears the flag once the interrupt is handled.

When `TxCON.TxON` is `1`, register `TxBUF` contains the value of the timer module register counter.

#### Configuring ICT as a counter:

To configure the module as an event counter, the following steps must be followed:

1. Set module mode bit `TxCON.TxMODE` to `1`.
2. Load `0xFFFF` in the timer match register `TxH`. This sets the `TxH` register to the maximum possible value thus reduces the overflow/reset risk of the timer module register counter.
3. Load a 16-bit value in the prescale value register `TxL`.
4. Set the event counter start pin `TxCON.ICySPIN`:
    - Values `00` to `11` maps to PORTB[0] to PORTB[3] for ICT0 module.
    - Values `00` to `11` maps to PORTB[4] to PORTB[7] for ICT1 module.
5. Set the event counter stop pin `TxCON.ICyPPIN`:
    - Values `00` to `11` maps to PORTB[0] to PORTB[3] for ICT0 module.
    - Values `00` to `11` maps to PORTB[4] to PORTB[7] for ICT1 module.
6. Set the trigger edge of the start and stop pins by setting `TxCON.ICySPOL` and `TxCON.ICyPPOL` respectively.
7. To configure the module as event counter, set the `TxCON.TICySET` bit to `1`. This bit is automatically cleared by hardware.
8. Set `TxCON.TICyON` to `1` which will enable the module and the event counter would wait for the start condition.

The purpose of the event counter is to capture the duration of an event. Example of such events could be - measuring the width of a pulse (on the same pin) or starting the counter on a rising edge of a pin and stopping the counter on the falling edge of another pin and so on. One important distinction between the timer and event counter is that, unlike the timer which sets the `TFREG.TxF` on a timer module register match, the event counter sets the `TFREG.TxICF` flag when a stop event is detected, assuming that the counter was already started by a start event. However, the value of the event counter register resets to `0` when it is equal to the value of the match register. Thus, it is recommended to set the value of the match reigster `TxH` to `0xFFFF`, which is the largest possible 16-bit value, and only adjust the prescale register `TxL` to get the desired resolution. The `TFREG.TxICF` flag must be cleared in software by setting the clear bit `TxCON.TICyCLRF` to `1`. If the event counter flag is attached to an interrupt source, the interrupt controller automatically clears the flag once the interrupt is handled.

When `TxCON.TICyON` is `1`, register `TCyBUF` contains the value of the event counter register.

---

## Timer Flag Register (TFREG)

The microcontroller stores the timer match and event capture flags in a dedicated register:

| Bit   | Name   | Access | Description                 |
| :---  | :---   | :---   | :---                        |
| 15:12 | -      | -      | -                           |
| 11    | T5ICF  | RO     | Timer 5 input capture flag. |
| 10    | T5F    | RO     | Timer 5 match flag.         |
| 9     | T4ICF  | RO     | Timer 4 input capture flag. |
| 8     | T4F    | RO     | Timer 4 match flag.         |
| 7     | T3BF   | RO     | Timer 3B match flag.        |
| 6     | T3AF   | RO     | Timer 3A match flag.        |
| 5     | T2BF   | RO     | Timer 2B match flag.        |
| 4     | T2AF   | RO     | Timer 2A match flag.        |
| 3     | T1BF   | RO     | Timer 1B match flag.        |
| 2     | T1AF   | RO     | Timer 1A match flag.        |
| 1     | T0BF   | RO     | Timer 0B match flag.        |
| 0     | T0AF   | RO     | Timer 0A match flag.        |
