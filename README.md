# DOUBLEGUARD
## Password and GSM OTP Based Access Control System with Temperature Monitoring

**Microcontroller:** LPC2129 (ARM7)  
**Programming Language:** Embedded C  
**IDE:** Keil µVision  
**Development Platform:** LPC2129 Development Board

---

## 1. Abstract

DoubleGuard is an embedded access control system developed using the LPC2129 ARM7 microcontroller. The system provides two-stage authentication using a password and a One-Time Password (OTP).

The user first enters a six-digit password through a 4x4 matrix keypad. The entered password is compared with the password stored in an external I2C EEPROM. Upon successful verification, a four-digit OTP is generated and sent to the registered mobile number through a GSM module.

After successful OTP verification, access is granted through a servo-controlled locking mechanism. The system also measures the surrounding temperature using an LM35 sensor connected to an MCP3204 ADC. The ADC communicates with the LPC2129 through SPI0.

The measured temperature is sent to the registered mobile number through SMS. If the temperature exceeds the predefined threshold, the system sends a high-temperature alert.

## 2. Objectives

- Implement two-stage authentication using a password and GSM-based OTP.
- Store password information in external EEPROM.
- Control a locking mechanism using a servo motor.
- Interface an LM35 temperature sensor with the LPC2129 through an external ADC.
- Implement SPI communication with the MCP3204.
- Send OTP and temperature notifications using GSM.
- Restrict access after repeated authentication failures.

## 3. Block Diagram

```text
                  +------------------+
                  |     4x4 Keypad   |
                  +--------+---------+
                           |
                           v
+----------------+   +-----+----------+   +----------------+
| I2C EEPROM     |<->|                |   |   GSM Module   |
| Password Data  |   |    LPC2129     |<->|  SIM800/SIM900 |
+----------------+   |    ARM7        |   +----------------+
                     |                |
+----------------+   |                |   +----------------+
| LM35 Sensor    |-->| MCP3204 ADC    |   |   16x2 LCD     |
+----------------+   |   (SPI0)       |   +----------------+
                     |                |
                     |                |   +----------------+
                     |                |-->|  Servo Motor   |
                     +----------------+   +----------------+
```

## 4. Hardware Components

| Component | Quantity | Purpose |
|---|---:|---|
| LPC2129 Development Board | 1 | Main controller |
| 4x4 Matrix Keypad | 1 | Password and OTP entry |
| 24C02 EEPROM | 1 | Password storage |
| GSM Module (SIM800/SIM900) | 1 | OTP and temperature SMS |
| MCP3204 ADC | 1 | Analog-to-digital conversion |
| LM35 Temperature Sensor | 1 | Temperature measurement |
| SG90 Servo Motor | 1 | Locking mechanism |
| 16x2 LCD | 1 | System status display |
| 4.7 kΩ Resistors | 2 | I2C pull-up resistors |
| 4 V, 2 A Power Supply | 1 | GSM module supply |

## 5. Software Requirements

- Embedded C
- Keil µVision
- Flash Magic
- LPC2129 startup and peripheral support files
- UART, I2C, SPI and PWM drivers

## 6. Hardware Interfacing

| Peripheral | LPC2129 Interface | Function |
|---|---|---|
| Keypad | GPIO | Key input |
| EEPROM | I2C | Password read/write |
| GSM Module | UART0 | SMS communication |
| MCP3204 | SPI0 | ADC communication |
| Servo Motor | PWM5 (P0.21) | Lock control |
| LCD | GPIO | Display messages |

### MCP3204 and LM35 Connections

- MCP3204 VDD: 3.3 V
- MCP3204 VREF: 3.3 V
- MCP3204 CLK: P0.4
- MCP3204 DOUT: P0.5
- MCP3204 DIN: P0.6
- MCP3204 CS: P0.7
- LM35 output: MCP3204 CH0

### Power Supply

The GSM module uses a separate 4 V, 2 A power supply to handle current spikes during transmission. The GSM module and LPC2129 board share a common ground.

## 7. Working Principle

### Step 1: System Initialization

- LCD displays the project title.
- I2C EEPROM is initialized.
- A magic-byte check determines whether the default password needs to be stored.
- Peripheral initialization is performed.

### Step 2: Password Verification

- User enters a six-digit password through the keypad.
- Entered digits are masked on the LCD.
- The password is compared with the value stored in EEPROM.
- Incorrect entries increment the failed-attempt counter.

### Step 3: OTP Verification

- A four-digit OTP is generated.
- GSM module sends the OTP to the registered mobile number.
- User enters the received OTP through the keypad.
- The entered OTP is compared with the generated OTP.

### Step 4: Access Control

- Successful OTP verification grants access.
- The servo motor is controlled through PWM5.
- The servo moves through the configured positions.

### Step 5: Temperature Monitoring

- LM35 generates an analog voltage corresponding to temperature.
- MCP3204 converts the analog voltage into a 12-bit digital value.
- LPC2129 reads the ADC data through SPI0.
- Eight ADC samples are averaged to obtain the temperature reading.
- The measured temperature is sent through GSM SMS.
- If the configured temperature limit is exceeded, an alert SMS is generated.

### Step 6: Failed Authentication

- Each incorrect password or OTP increments the attempt counter.
- After four failed attempts, the system enters lockout mode.
- Hardware reset is required to restart the system.

## 8. System Flowchart

```text
       +----------------+
       |   Power ON     |
       +-------+--------+
               |
               v
       +----------------+
       | Initialization |
       +-------+--------+
               |
               v
       +----------------+
       | Enter Password |
       +-------+--------+
               |
               v
       +----------------+
       | Verify Password|
       +-------+--------+
               |
          +----+----+
          |         |
       Correct    Wrong
          |         |
          v         v
    +-----------+  Attempts++
    | Generate  |     |
    | OTP       |     v
    +-----+-----+  Limit reached?
          |         |
          v         +---- Yes ---> SYSTEM LOCKED
    +-----------+
    | Send OTP  |
    | via GSM   |
    +-----+-----+
          |
          v
    +-----------+
    | Verify OTP|
    +-----+-----+
          |
     +----+----+
     |         |
   Correct    Wrong
     |         |
     v         v
 +----------+ Attempts++
 |  Access  |     |
 | Granted  |     +----> Check lockout
 +----+-----+
      |
      v
 +----------------+
 | Read LM35 via  |
 | MCP3204 (SPI)  |
 +-------+--------+
         |
         v
 +----------------+
 | Send Temperature|
 | SMS / Alert SMS |
 +-------+--------+
         |
         v
 +----------------+
 | Servo Operation|
 +-------+--------+
         |
         v
 +----------------+
 | Return to Prompt|
 +----------------+
```

## 9. Project Configuration

| Parameter | Value |
|---|---|
| Password Length | 6 digits |
| OTP Length | 4 digits |
| Maximum Failed Attempts | 4 |
| EEPROM Address | 0x50 |
| EEPROM Magic Address | 0x20 |
| EEPROM Magic Value | 0xA5 |
| ADC Resolution | 12-bit |
| ADC Reference Voltage | 3.3 V |
| LM35 Channel | CH0 |
| Temperature Alert Limit | 40.0 °C |
| Servo PWM Frequency | 50 Hz |

## 10. Project Files

| File | Description |
|---|---|
| main.c | Main program and authentication logic |
| lcd.h | LCD interfacing functions |
| I2C.H | I2C communication functions |
| EEPROM.H | EEPROM read/write operations |
| KEYPAD.H | Matrix keypad scanning |
| random_number.h | OTP generation |
| uart.h | UART communication with GSM module |

## 11. Testing and Verification

The following tests are used to verify the system:

| Test Case | Expected Result |
|---|---|
| Correct password | Password verification successful |
| Incorrect password | Failed-attempt counter increases |
| Correct OTP | Access granted |
| Incorrect OTP | Failed-attempt counter increases |
| Four failed attempts | System enters lockout |
| Power cycle | Stored password remains available |
| New login | New OTP generated |
| Temperature below limit | Normal temperature SMS |
| Temperature above limit | High-temperature alert SMS |
| Successful authentication | Servo operation |

## 12. Limitations

- GSM communication requires network coverage.
- SMS delivery time depends on network availability.
- Password is stored in plain text in EEPROM.
- OTP has four digits and does not have an expiry mechanism.
- GSM communication uses fixed delays instead of modem response parsing.
- Lockout can only be cleared through hardware reset.
- The system supports one registered mobile number.

## 13. Future Enhancements

- Password modification through keypad.
- OTP expiry and timed lockout.
- GSM response verification.
- Buzzer notification during unauthorized access.
- RFID-based authentication.
- Access history storage using an RTC.

## 14. Conclusion

DoubleGuard demonstrates the interfacing of multiple embedded peripherals with the LPC2129 ARM7 microcontroller. The project combines keypad input, I2C EEPROM, UART-based GSM communication, SPI-based ADC interfacing and PWM motor control.

It demonstrates the practical application of embedded C programming, peripheral interfacing, sensor data acquisition and hardware-based access control.

## 15. References

- NXP LPC2129 Datasheet and User Manual
- Microchip MCP3204 Datasheet
- Microchip 24C02 EEPROM Datasheet
- Texas Instruments LM35 Datasheet
- SIMCom SIM800 AT Command Manual
- SG90 Servo Motor Datasheet
