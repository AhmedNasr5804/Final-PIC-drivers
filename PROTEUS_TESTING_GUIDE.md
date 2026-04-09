# Proteus Testing Guide — PIC16F877A Driver Library

This guide walks you through testing every driver in Proteus ISIS from scratch.
No prior Proteus experience needed.

---

## Part 1 — Proteus Basics

### Opening Proteus and Creating a Project

1. Open **Proteus Design Suite** → click **ISIS** (the schematic editor).
2. Go to **File → New Project**.
3. Give it a name (e.g. `PIC_Drivers_Test`), choose a folder, click **Next** through all pages → **Finish**.
4. You now have a blank white schematic canvas.

### Adding Components

1. Click the **Component Mode** button on the left toolbar (looks like a small IC chip icon, shortcut **P**).
2. A "Pick Devices" search window opens.
3. Type a component name in the search box → double-click the result to add it to your parts list.
4. Click once on the schematic canvas to place it. Right-click to stop placing.

### Wiring Components

- Hover near a component pin until you see a small green dot → click to start a wire.
- Click on another pin to finish the wire.
- Wires snap to pins automatically.

### Power and Ground

1. Click the **Power Rail** button on the left toolbar (looks like a `+` symbol, shortcut **P** then search `POWER`).
   - Or press **P**, search `VCC` and `GND` — these are power terminals.
2. Place `VCC` on VDD pins and `GND` on VSS pins.

### Loading the Compiled HEX File

1. In MPLAB X (or your compiler), build the project → locate the `.hex` file
   (usually in `dist/default/production/` or similar).
2. In Proteus, **double-click** the PIC16F877A chip.
3. In the "Program File" field, click the folder icon → browse to your `.hex` file → OK.
4. Set **Clock Frequency** to `4MHz`.

### Running the Simulation

- Press the **Play** button (green triangle) at the bottom-left of the screen.
- Press **Stop** (red square) to end.
- Press **Pause** (yellow bar) to pause and inspect.

### Virtual Instruments

Access from **Debug** menu or the toolbar:
| Instrument | Use |
|-----------|-----|
| Virtual Terminal | UART text input/output |
| Oscilloscope | View PWM waveforms |
| Logic Analyser | View SPI/I2C digital signals |
| DC Voltmeter | Measure analog voltage |

---

## Part 2 — Base Circuit (Required for ALL Tests)

Every test uses this same base schematic. Build it once, then add driver-specific
parts on top.

### Components to Add

| Component Name (search term) | Quantity | Notes |
|------------------------------|----------|-------|
| `PIC16F877A` | 1 | Under Microcontrollers > PIC 16xx |
| `CRYSTAL` | 1 | 4 MHz |
| `CAP` | 2 | 22 pF (capacitors for crystal) |
| `RES` | 1 | 10 kΩ (MCLR pull-up) |
| `VCC` / `GND` | Several | Power rails |

### Wiring the Base Circuit

```
                    VCC
                     │
        10kΩ        MCLR (pin 1)
VCC ────/\/\/────────┤
                     │ PIC16F877A
              OSC1 (pin 13)──┬── CRYSTAL ──┬── OSC2 (pin 14)
                             │             │
                            22pF          22pF
                             │             │
                            GND           GND

VDD  (pin 11) ──── VCC
VDD  (pin 32) ──── VCC
VSS  (pin 12) ──── GND
VSS  (pin 31) ──── GND
```

**Pin numbers for PIC16F877A DIP-40:**

| Pin | Name | Pin | Name |
|-----|------|-----|------|
| 1 | MCLR | 21 | RD0 |
| 2 | RA0/AN0 | 22 | RD1 |
| 3 | RA1/AN1 | 23 | RD2 |
| 4 | RA2/AN2 | 24 | RD3 |
| 5 | RA3/AN3 | 25 | RD4 |
| 6 | RA4 | 26 | RD5 |
| 7 | RA5/AN4 | 27 | RD6 |
| 8 | RE0/AN5 | 28 | RD7 |
| 9 | RE1/AN6 | 29 | VSS |
| 10 | RE2/AN7 | 30 | VDD |
| 11 | VDD | 31 | RD0 |
| 12 | VSS | 32 | RD1 |
| 13 | OSC1 | 33 | RC0 |
| 14 | OSC2 | 34 | RC1 |
| 15 | RC0 | 35 | RC2/CCP1 |
| 16 | RC1 | 36 | RC3/SCK |
| 17 | RC2/CCP1 | 37 | RC4/SDI |
| 18 | RC3/SCK | 38 | RC5/SDO |
| 19 | RC4/SDI | 39 | RC6/TX |
| 20 | RC5/SDO | 40 | RC7/RX |

> For simplicity, Proteus's PIC16F877A symbol shows named pins (RA0, RB0, etc.)
> instead of numbers — use the names below, not pin numbers.

---

## Part 3 — Modifying main.c for Each Test

Since all tests run sequentially in `main.c`, **comment out all test calls except
the one you want to observe**, then recompile and reload the hex.

```c
int main(void)
{
    gpio_test_run();        /* ← keep only this one uncommented */
    // ext_int_test_run();
    // timer0_test_run();
    // uart_test_run();
    // adc_test_run();
    // pwm_test_run();
    // spi_test_run();
    // i2c_test_run();
    while (1) {}
    return 0;
}
```

---

## Test 1 — GPIO

**What the test does:**
- Sets RB0 high, RB1 low.
- Reads RA0.
- Toggles RB0 low then high.

### Extra Components

| Search term | Qty | Notes |
|-------------|-----|-------|
| `LED-RED` | 2 | Visual output on RB0, RB1 |
| `RES` | 2 | 330 Ω current-limiting resistors |
| `LOGICSTATE` | 1 | Drive RA0 input |

### Wiring

```
RB0 ──── 330Ω ──── LED(+) ──── GND     (LED0: should turn ON)
RB1 ──── 330Ω ──── LED(+) ──── GND     (LED1: should stay OFF)
RA0 ──── LOGICSTATE                    (input, doesn't affect outputs here)
```

### What to Observe

| Signal | Expected |
|--------|----------|
| LED on RB0 | Turns ON (RB0 = HIGH) |
| LED on RB1 | Stays OFF (RB1 = LOW) |

### How to Use LOGICSTATE

- Double-click the LOGICSTATE → set value to `0` or `1`.
- It drives the pin it's connected to.

---

## Test 2 — EXT_INT (External Interrupt)

**What the test does:**
- Waits for a falling edge on RB0.
- Each edge toggles RD0.

### Extra Components

| Search term | Qty | Notes |
|-------------|-----|-------|
| `LED-GREEN` | 1 | Connected to RD0 |
| `RES` | 1 | 330 Ω for LED |
| `BUTTON` | 1 | Connected to RB0, active-low |
| `RES` | 1 | 10 kΩ pull-up on RB0 |

### Wiring

```
VCC ──── 10kΩ ──── RB0 ──── BUTTON ──── GND
                   (RB0 = external interrupt input)

RD0 ──── 330Ω ──── LED(+) ──── GND
```

### What to Observe

1. Run the simulation.
2. Click the BUTTON in Proteus to simulate a press (falling edge on RB0).
3. **LED on RD0 toggles** each time you click the button.

---

## Test 3 — TIMER_0

**What the test does:**
- Timer0 overflows every ~65 ms (prescaler 1:256, preload 0x00, 4 MHz).
- Each overflow toggles RD1.

### Extra Components

| Search term | Qty | Notes |
|-------------|-----|-------|
| `LED-YELLOW` | 1 | Connected to RD1 |
| `RES` | 1 | 330 Ω for LED |

### Wiring

```
RD1 ──── 330Ω ──── LED(+) ──── GND
```

### What to Observe

- LED on RD1 **blinks automatically** every ~65 ms (you'll see it flashing during simulation).
- To make it more visible, increase the prescaler in `TIMER_0_Config.h`:
  - Keep `TIMER0_PS_BITS = 0x07` (prescaler 1:256) — that's already the slowest setting.

---

## Test 4 — USART (UART)

**What the test does:**
- Sends `"UART:OK\r\n"` on TX at startup.
- Echoes any received byte back to TX (interrupt-driven RX).

### Extra Components

| Search term | Qty | Notes |
|-------------|-----|-------|
| `VIRTUAL TERMINAL` | 1 | Bidirectional serial console |

### Wiring

```
RC6 (TX) ──── RXD of Virtual Terminal
RC7 (RX) ──── TXD of Virtual Terminal
```

### Virtual Terminal Settings

Double-click the Virtual Terminal → set:
- **Baud Rate:** 9600
- **Data Bits:** 8
- **Parity:** None
- **Stop Bits:** 1

### What to Observe

1. Run simulation → Virtual Terminal displays `UART:OK`.
2. Click inside the Virtual Terminal window and type any character.
3. That character is **echoed back** and appears in the terminal.

---

## Test 5 — ADC

**What the test does:**
- Reads AN0 (RA0) — result is 0 to 1023.
- If result > 512, drives RD2 HIGH; otherwise LOW.

### Extra Components

| Search term | Qty | Notes |
|-------------|-----|-------|
| `POT-HG` | 1 | Potentiometer on RA0 for variable voltage |
| `LED-BLUE` | 1 | Connected to RD2 |
| `RES` | 1 | 330 Ω for LED |

### Wiring

```
VCC ──── POT (pin 1)
         POT (wiper) ──── RA0
GND ──── POT (pin 3)

RD2 ──── 330Ω ──── LED(+) ──── GND
```

### Potentiometer Setup

- Double-click the `POT-HG` → set resistance and initial position.
- During simulation, click the potentiometer arrows to increase/decrease voltage on RA0.

### What to Observe

| POT position | RA0 voltage | ADC result | RD2 / LED |
|-------------|-------------|------------|-----------|
| Below 50% | < 2.5 V | < 512 | OFF |
| Above 50% | > 2.5 V | > 512 | ON |

> Note: RA0 must be configured as analog. `ADC_Init()` sets `ADCON1` so AN0–AN7
> are all analog by default — no extra steps needed.

---

## Test 6 — PWM

**What the test does:**
- Initialises CCP1 PWM at 4 kHz on RC2.
- Ramps: 25% → 50% → 75% duty cycle, then stops.
- Each step holds for ~100 ms (counted loop delay).

### Extra Components

| Search term | Qty | Notes |
|-------------|-----|-------|
| `OSCILLOSCOPE` | 1 | View PWM waveform on RC2 |

### Wiring

```
RC2 (CCP1) ──── Channel A of Oscilloscope
GND        ──── GND of Oscilloscope
```

### How to Use the Oscilloscope

1. Run simulation.
2. Go to **Debug → Oscilloscope** to open the window.
3. Set **Time/Div** to about `100 µs` to see the PWM cycles clearly.
4. Set **Volts/Div** to `2V`.

### What to Observe

| Phase | Duty Cycle | High time per cycle (4 kHz = 250 µs period) |
|-------|-----------|---------------------------------------------|
| Step 1 | 25% | ~62.5 µs HIGH, ~187.5 µs LOW |
| Step 2 | 50% | ~125 µs HIGH, ~125 µs LOW |
| Step 3 | 75% | ~187.5 µs HIGH, ~62.5 µs LOW |
| Step 4 | 0% (stopped) | Flat LOW |

> The steps happen quickly (~100 ms each). Use **Pause** to freeze the scope at each step.

---

## Test 7 — SPI

> **Prerequisite:** Set `MSSP_ACTIVE_MODE = MSSP_MODE_SPI` in `MCAL/MSSP_config.h`
> and recompile.

**What the test does:**
- Initialises SPI Master at 1 MHz (Fosc/4).
- Asserts SS (RA1 LOW) → transmits `0xA5` → receives dummy → full-duplex `0x3C` → deasserts SS.

### Extra Components

| Search term | Qty | Notes |
|-------------|-----|-------|
| `LOGICANALYSER` | 1 | Capture SCK, SDO, SDI, SS |
| `LOGICSTATE` | 1 | Drive SDI (RC4) with a test value |

### Wiring

```
RC3 (SCK) ──── Logic Analyser channel 0
RC5 (SDO) ──── Logic Analyser channel 1
RC4 (SDI) ──── Logic Analyser channel 2 + LOGICSTATE (set to 0 or 1)
RA1 (SS)  ──── Logic Analyser channel 3
```

### Logic Analyser Settings

1. Run simulation → go to **Debug → Logic Analyser**.
2. Set **Time/Div** to `5 µs`.
3. Look for:
   - **SS (RA1)** goes LOW at start of transaction.
   - **SCK** pulses 8 times per byte.
   - **SDO** carries `0xA5` then `0xFF` (dummy receive) then `0x3C`.
   - **SS** returns HIGH after transaction.

### What to Observe

| Signal | Expected pattern |
|--------|-----------------|
| SS (RA1) | LOW during transfer, HIGH at idle |
| SCK | 8 clock pulses per byte, 1 MHz |
| SDO | `10100101` (0xA5), then `11111111` (0xFF), then `00111100` (0x3C) |

---

## Test 8 — I2C

> **Prerequisite:** Set `MSSP_ACTIVE_MODE = MSSP_MODE_I2C` in `MCAL/MSSP_config.h`
> and recompile.

**What the test does:**
- Initialises I2C Master at 100 kHz.
- Sends a write transaction to slave address `0x50` (EEPROM).
- Sends a read transaction from the same address.

### Extra Components

| Search term | Qty | Notes |
|-------------|-----|-------|
| `24LC256` (or `24C02`) | 1 | I2C EEPROM slave at address 0x50 |
| `RES` | 2 | 4.7 kΩ pull-up resistors on SDA and SCL |
| `LOGICANALYSER` | 1 | Optional — capture raw I2C |

### Wiring

```
VCC ──── 4.7kΩ ──── RC3 (SCL) ──── SCL of 24LC256
VCC ──── 4.7kΩ ──── RC4 (SDA) ──── SDA of 24LC256

24LC256 A0, A1, A2 ──── GND    (sets I2C address to 0x50)
24LC256 WP         ──── GND    (write protect disabled)
24LC256 VCC        ──── VCC
24LC256 GND        ──── GND
```

### What to Observe

1. Run simulation.
2. Open **Debug → I2C Debugger** (Proteus has a built-in one).
3. You should see:

```
START
ADDR 0xA0 (0x50 << 1 | WRITE)  →  ACK
DATA 0x00                        →  ACK
DATA 0x00                        →  ACK
DATA 0xAB                        →  ACK
STOP

START
ADDR 0xA0                        →  ACK
DATA 0x00                        →  ACK
DATA 0x00                        →  ACK
REPEATED START
ADDR 0xA1 (0x50 << 1 | READ)    →  ACK
DATA (read byte)                 →  NACK
STOP
```

---

## Test 9 — LED (HAL)

> Tested indirectly through other tests. For a standalone LED test, add this to main.c:

```c
#include "HAL/LED/LED_interface.h"
#include "MCAL/GPIO/GPIO_interface.h"

int main(void) {
    GPIO_Init();
    LED_Init(GPIO_PORTB, GPIO_PIN0);
    LED_On(GPIO_PORTB, GPIO_PIN0);
    while (1) {}
}
```

**Circuit:** Same as GPIO Test 1 — LED + 330 Ω resistor on RB0.  
**Expected:** LED stays ON.

---

## Test 10 — BUTTON (HAL)

```c
#include "HAL/BUTTON/BUTTON_interface.h"
#include "HAL/LED/LED_interface.h"
#include "MCAL/GPIO/GPIO_interface.h"

int main(void) {
    GPIO_Init();
    BUTTON_Init(GPIO_PORTB, GPIO_PIN1);
    LED_Init(GPIO_PORTB, GPIO_PIN0);
    while (1) {
        if (BUTTON_Read(GPIO_PORTB, GPIO_PIN1) == BUTTON_PRESSED)
            LED_On(GPIO_PORTB, GPIO_PIN0);
        else
            LED_Off(GPIO_PORTB, GPIO_PIN0);
    }
}
```

**Circuit:**

```
VCC ──── 10kΩ ──── RB1 ──── BUTTON ──── GND
RB0 ──── 330Ω ──── LED ──── GND
```

**Expected:** LED turns ON when button is pressed, OFF when released.

---

## Test 11 — MOTOR (HAL)

```c
#include "HAL/MOTOR/MOTOR_interface.h"

int main(void) {
    GPIO_Init();
    MOTOR_Init();
    MOTOR_SetDirection(MOTOR_CW);
    MOTOR_SetSpeed(600);   /* 60% */
    while (1) {}
}
```

### Extra Components

| Search term | Qty | Notes |
|-------------|-----|-------|
| `L293D` | 1 | H-bridge motor driver |
| `MOTOR` | 1 | DC motor (search `DC MOTOR`) |
| `OSCILLOSCOPE` | 1 | View PWM on RC2 (ENA pin of L293D) |

### Wiring

```
RC0 (IN1) ──── IN1 of L293D
RC1 (IN2) ──── IN2 of L293D
RC2 (PWM) ──── ENA of L293D

L293D OUT1, OUT2 ──── Motor terminals
L293D VCC1 ──── VCC (logic supply)
L293D VCC2 ──── Motor supply (e.g. 12V or VCC for simulation)
```

**Expected:**
- Motor spins clockwise (IN1=HIGH, IN2=LOW).
- PWM on ENA shows 60% duty cycle on oscilloscope.

---

## Test 12 — SENSOR (HAL)

Same circuit as **ADC Test 5** — potentiometer on RA0.

```c
#include "HAL/SENSOR/SENSOR_interface.h"
#include "MCAL/ADC/ADC_interface.h"
#include "MCAL/GPIO/GPIO_interface.h"

int main(void) {
    GPIO_Init();
    SENSOR_Init(ADC_CH0);
    while (1) {
        u16 val = SENSOR_Read(ADC_CH0);
        GPIO_SetPinDirection(GPIO_PORTD, GPIO_PIN0, GPIO_OUTPUT);
        GPIO_SetPinValue(GPIO_PORTD, GPIO_PIN0, (val > 512) ? GPIO_HIGH : GPIO_LOW);
    }
}
```

**Expected:** Same as ADC test — LED on RD0 turns on when potentiometer exceeds 50%.

---

## Quick Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| PIC does nothing | Hex file not loaded | Double-click PIC → set Program File |
| PIC does nothing | Wrong clock | Set Clock Frequency to `4MHz` in PIC properties |
| PIC does nothing | MCLR floating | Add 10 kΩ pull-up from MCLR to VCC |
| LED never turns on | LED polarity reversed | Flip LED: anode to resistor, cathode to GND |
| UART shows garbage | Wrong baud rate | Set Virtual Terminal to 9600, 8N1 |
| ADC always reads 0 | RA0 not connected | Confirm potentiometer wiper → RA0 wire |
| PWM not visible | Wrong oscilloscope scale | Set Time/Div to 100 µs |
| I2C no ACK | Missing pull-ups | Add 4.7 kΩ from SDA and SCL to VCC |
| SPI looks wrong | MSSP mode not SPI | Check `MSSP_ACTIVE_MODE` in `MSSP_config.h` |
