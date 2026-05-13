# Hardware Protocols Cheat Sheet

---

## Quick Comparison

| Property | UART | SPI | I2C | MDIO | CAN |
|----------|------|-----|-----|------|-----|
| Wires | 2 minimal (TX/RX), 4 with flow control (TX/RX/RTS/CTS) | 4 (MOSI/MISO/CLK/CS) | 2 (SDA/SCL) | 2 (MDC/MDIO) | 2 (CANH/CANL) |
| Total wire count | 2 min, 3 with GND, 5 with GND+RTS/CTS | 4 + GND + 1 CS per extra device| 2 + GND| 2 + GND | 2 + GND |
| Topology | point-to-point | point-to-point (1 master, N slaves via CS) | multi-master bus | point-to-point | multi-master bus |
| Speed | up to 921600 baud | up to 100MHz | 100kHz / 400kHz / 3.4MHz | 2.5MHz | 1Mbps |
| Max Distance | ~15m (RS232), ~1200m (RS485) | <1m (PCB traces) | ~1m typical, 5m max | <1m (PCB only) | ~40m @1Mbps | ~1km @50kbps |
| Clock | none (async) | master provides | master provides | master provides | none (async) |
| Addressing | none | CS pin per device | 7-bit address | 5-bit PHY addr | 11/29-bit message ID |
| Duplex | full duplex | full duplex | half duplex | half duplex | half duplex |
| Use in drones | FC↔companion, telemetry | IMU, flash, radio | sensors, EEPROM, PMU | Ethernet PHY config | automotive, some UAVs |

---

## UART — Universal Asynchronous Receiver Transmitter

### Key Facts
- **Asynchronous** — no clock wire, both sides agree on baud rate beforehand
- **Point-to-point** — TX of one connects to RX of other
- **Full duplex** — can send and receive simultaneously
- **Frame format** — configurable: data bits, parity, stop bits

### Frame Format

```
idle  [start][d0][d1][d2][d3][d4][d5][d6][d7][parity][stop]  idle
  1      0    ←────────── 8 data bits ──────────►              1

start bit = always 0  (marks beginning)
stop bit  = always 1  (marks end, returns to idle)
parity    = optional error check (even/odd/none)
```

### Configuration (must match both sides)

```
115200 8N1   ← most common
  |    ││---- 1 stop bit
  |    │----- N = no parity
  |    ------ 8 data bits
  ----------- boud rate

921600 8N1   ← high speed MAVLink over UART
57600  8N1   ← SiK telemetry radio
```

### Baud Rate — how timing works

```
baud = symbols per second
115200 baud → 1 bit = 1/115200 = 8.68 µs

Both sides must agree — no clock to synchronise on
Tolerance: typically ±2% — beyond that bits are misread
```

### Use in Drones

```
RPi                         Flight Controller
─────────────────────────   ─────────────────
TX  (GPIO14) ─────────────► RX
RX  (GPIO15) ◄───────────── TX
RTS (GPIO17) ─────────────► CTS   (optional flow control)
CTS (GPIO16) ◄───────────── RTS   (optional flow control)
GND          ─────────────── GND  ← always connect!
```

### Common Bugs

```
1. Crossed TX/RX  — TX must go to RX, not TX→TX
2. Voltage mismatch — RPi is 3.3V, some devices 5V → level shifter needed
3. Missing GND     — floating reference → garbage data
4. Baud mismatch   — framing errors, garbage characters
5. No flow control — buffer overflow at high rates
```

---

## SPI — Serial Peripheral Interface

### Key Facts
- **Synchronous** — master provides clock (SCLK)
- **Full duplex** — MOSI and MISO simultaneously
- **Point-to-point** — one CS pin per slave
- **Fast** — up to 100MHz, fastest of the three

### Wires

```
Master          Slave
  MOSI ────────► MOSI   (Master Out Slave In  — data to slave)
  MISO ◄──────── MISO   (Master In Slave Out  — data from master)
  SCLK ────────► SCLK   (clock — always from master)
  CS   ────────► CS     (Chip Select — active low, selects slave)
  GND  ────────── GND
```

### Multiple Slaves

```
Master ──MOSI──┬──────┬──────┐
               │      │      │
         Slave1│ Slave2│ Slave3│
               │      │      │
Master ──CS0───┘      │      │   CS0 selects Slave1
Master ──CS1──────────┘      │   CS1 selects Slave2
Master ──CS2─────────────────┘   CS2 selects Slave3

MOSI, MISO, SCLK shared — CS selects which slave is active
```

### Transfer — full duplex

```
CS goes LOW  (select slave)
    ↓
Master drives MOSI bit by bit on each clock edge
Slave  drives MISO bit by bit simultaneously
    ↓
CS goes HIGH (deselect)

Both sides send AND receive at the same time
If you only want to write → ignore MISO
If you only want to read  → send dummy bytes on MOSI
```

### Clock Modes (CPOL / CPHA)

```
CPOL = clock polarity (idle state of clock)
CPHA = clock phase (when data is sampled)

Mode 0 (CPOL=0, CPHA=0) — most common
Mode 1 (CPOL=0, CPHA=1)
Mode 2 (CPOL=1, CPHA=0)
Mode 3 (CPOL=1, CPHA=1)

Must match between master and slave — check datasheet!
```

### Use in Drones

```
IMU (MPU-6000, ICM-42688)  → SPI up to 20MHz
SPI flash (W25Q128)        → store logs, parameters
Radio modules (nRF24, CC2500)
SD card                    → SPI mode
```

---

## I2C — Inter-Integrated Circuit

### Key Facts
- **Synchronous** — master provides clock (SCL)
- **Half duplex** — one wire (SDA) for data both directions
- **Multi-master bus** — multiple masters possible
- **Addressed** — 7-bit address (128 devices) or 10-bit (1024)
- **Slower** — 100kHz standard, 400kHz fast, 3.4MHz high-speed
- **Open drain** — needs pull-up resistors on SDA and SCL

### Wires

```
Master          Slave(s)
  SDA ◄────────► SDA   (data — bidirectional, open drain)
  SCL ────────► SCL   (clock — from master)
  GND ────────── GND

Pull-up resistors to VCC on both SDA and SCL
Typical: 4.7kΩ for 100kHz, 2.2kΩ for 400kHz
```

### Transaction — Write

```
START  [ADDR 7-bit][W=0]  ACK  [DATA byte]  ACK  [DATA byte]  ACK  STOP
  ↑                         ↑                ↑
master generates          slave ACKs       slave ACKs

START = SDA falls while SCL high  (unique condition)
STOP  = SDA rises while SCL high  (unique condition)
ACK   = slave pulls SDA low on 9th clock pulse
NACK  = slave leaves SDA high (error or done)
```

### Transaction — Read

```
START  [ADDR 7-bit][R=1]  ACK  [DATA byte]  ACK  [DATA byte]  NACK  STOP
                            ↑    ↑
                         slave  slave drives SDA
                         ACKs   master ACKs each byte
                                master NACK on last byte → STOP
```

### Repeated Start — write then read without releasing bus

```
START [ADDR][W] ACK [REG_ADDR] ACK  Sr  [ADDR][R] ACK [DATA] NACK STOP
                                     ↑
                               Repeated START — no STOP in between
                               used to set register address then read it
```

### Use in Drones

```
Barometer (MS5611, BMP280)     → I2C
Magnetometer (HMC5883, QMC5883)→ I2C
OLED display                   → I2C
EEPROM (AT24C256)              → I2C
Power management (INA226)      → I2C
GPS (some modules)             → I2C or UART
```

### I2C vs SPI — when to use which

| Situation | Choose |
|-----------|--------|
| Many devices, few pins | I2C |
| High speed needed | SPI |
| Long distances | SPI (more noise immune) |
| Simple sensors | I2C |
| Flash memory | SPI |
| Already have SPI bus | SPI (add CS pin) |

---

## MDIO — Management Data Input/Output

### Key Facts
- **Ethernet PHY management** — configures and monitors Ethernet PHY chips
- **2 wires only** — MDC (clock) and MDIO (bidirectional data)
- **Slow** — 2.5MHz max
- **Addressed** — 5-bit PHY address (32 PHYs max), 5-bit register address
- **Used in** your Tieto work — Ethernet PHY bring-up

### Wires

```
MAC / CPU       Ethernet PHY
  MDC  ────────► MDC    (Management Data Clock — from MAC)
  MDIO ◄────────►MDIO   (Management Data — bidirectional)
```

### Frame Format

```
Read:
  PRE(32 ones) ST(01) OP(10) PHYAD(5) REGAD(5) TA(Z0) DATA(16) IDLE

Write:
  PRE(32 ones) ST(01) OP(01) PHYAD(5) REGAD(5) TA(10) DATA(16) IDLE

PRE   = preamble — 32 ones (synchronise PHY)
ST    = start of frame (01)
OP    = operation (10=read, 01=write)
PHYAD = PHY address (which PHY chip)
REGAD = register address (which register)
TA    = turnaround (bus direction change)
DATA  = 16-bit register value
```

### Common PHY Registers

```
Reg 0  = Basic Control    (reset, speed, duplex, autoneg)
Reg 1  = Basic Status     (link up/down, autoneg complete)
Reg 2  = PHY ID 1         (OUI upper 16 bits)
Reg 3  = PHY ID 2         (OUI lower 6 bits + model + revision)
Reg 4  = Autoneg Advertise (what speeds this PHY supports)
Reg 5  = Autoneg Partner   (what link partner advertises)
```

### Use

```c
// Linux kernel — read PHY register
int val = mdiobus_read(bus, phy_addr, MII_BMSR);  // Basic Status
if (val & BMSR_LSTATUS) {
    printk("link is up\n");
}
```

---

## CAN — Controller Area Network

### Key Facts
- **Differential bus** — CANH and CANL (noise immune)
- **Multi-master** — any node can transmit
- **Message-based** — no addresses, nodes filter by message ID
- **Priority** — lower ID = higher priority (wins bus arbitration)
- **Error detection** — CRC, bit stuffing, acknowledgement
- **Speed** — up to 1Mbps (classic), 8Mbps (CAN FD)

### Wires

```
Node A    Node B    Node C
  CANH ────────────────────── 120Ω terminator
  CANL ────────────────────── 120Ω terminator
  GND  ────────────────────── (common ground)

Differential: CANH - CANL
  dominant  (0): CANH=3.5V, CANL=1.5V → difference = 2V
  recessive (1): CANH=CANL=2.5V       → difference = 0V
```

### Bus Arbitration — non-destructive

```
Two nodes transmit simultaneously:
  Node A sends ID: 0b00000001010  (lower = higher priority)
  Node B sends ID: 0b00000001100

Bit by bit comparison:
  bit 3: A sends 0, B sends 1
  → A wins (dominant 0 overrides recessive 1)
  → B detects mismatch, backs off, retries later
  → A's message transmitted without corruption
```

### Frame Format

```
SOF│ ID(11bit) │RTR│IDE│r0│DLC(4)│ DATA(0-8B) │ CRC(15) │ACK│EOF
 1    11         1   1   1    4      0-64 bits     15       2   7
```

### Use in Drones

```
Less common than UART/SPI/I2C in small drones
Used in:
  - larger UAVs with distributed avionics
  - automotive-grade components
  - UAVCAN / DroneCAN protocol (CAN-based drone protocol)
    → ESC control, GPS, airspeed sensors
    → replaces PWM for ESC control
```

---

## Protocol Selection Guide

```
Need to...                          Use
──────────────────────────────────────────────────────
Connect FC to companion computer  → UART (MAVLink)
Connect FC to telemetry radio     → UART
Read IMU at high speed            → SPI
Read barometer / magnetometer     → I2C
Configure Ethernet PHY            → MDIO
Many sensors, few GPIO pins       → I2C
Long cable runs, noise immunity   → CAN or RS-485
ESC control (modern)              → DroneCAN (CAN)
ESC control (traditional)         → PWM
Debug / console                   → UART
SPI flash / SD card               → SPI
```

---

## Signal Levels

| Protocol | Voltage | Notes |
|----------|---------|-------|
| UART (RPi) | 3.3V | NOT 5V tolerant — use level shifter for 5V devices |
| UART (Arduino) | 5V | level shifter needed for 3.3V devices |
| SPI | 3.3V or 5V | match to device |
| I2C | 3.3V or 5V | open drain — pull-ups set voltage |
| CAN | differential | 120Ω termination at each end of bus |
| MDIO | 3.3V | |

---

## Oscilloscope / Logic Analyser Tips

```
UART: set baud rate in analyser → it decodes bytes automatically
SPI:  set CPOL/CPHA, identify CS/CLK/MOSI/MISO
I2C:  analyser auto-detects start/stop, shows address + data
CAN:  set bit rate, analyser shows ID + DLC + data

Common debug: Saleae Logic, sigrok/PulseView (open source)
On Cortex-M: ITM trace, SWO pin for printf without UART
```

---

*Generated during prep session · Swarmer Integration Engineer · 2026*
