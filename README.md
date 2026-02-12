# SMART TRASHBIN - User Guide & Operations Manual

## Table of Contents
1. [System Overview](#system-overview)
2. [Hardware Components](#hardware-components)
3. [Initial Setup](#initial-setup)
4. [LCD Display Guide](#lcd-display-guide)
5. [Physical Controls](#physical-controls)
6. [Web Configuration Portal](#web-configuration-portal)
7. [SMS Alert System](#sms-alert-system)
8. [System States & Operations](#system-states--operations)
9. [Troubleshooting](#troubleshooting)
10. [Technical Specifications](#technical-specifications)

---

## System Overview

The Smart Trashbin is an intelligent waste management system that monitors:
- **Air quality** (Ammonia/NH₃ and Volatile Organic Compounds/VOC levels)
- **Bin fill level** using ultrasonic distance measurement
- **Automatic odor control** via fan-based deodorizer
- **Remote monitoring** through SMS alerts

### Key Features
✅ Real-time air quality monitoring  
✅ Automatic fan activation for odor control  
✅ Bin full detection with SMS alerts  
✅ WiFi configuration portal  
✅ LCD status display  
✅ Manual calibration system  
✅ Lid-aware ultrasonic sensing  

---

## Hardware Components

### Sensors & Actuators
| Component | Function | Pin |
|-----------|----------|-----|
| **MQ-135** | Air quality sensor (NH₃, VOC) | GPIO 33 |
| **HC-SR04** | Ultrasonic distance sensor | TRIG: 26, ECHO: 27 |
| **Relay Module** | Fan control | GPIO 25 |
| **Push Button** | Calibration/Fan test | GPIO 13 |
| **Status LED** | Calibration indicator | GPIO 23 |
| **Lid Switch** | Lid open/close detection | GPIO 32 |

### Communication Modules
| Module | Purpose | Pins |
|--------|---------|------|
| **LCD 20x4 I2C** | Status display | SDA: 21, SCL: 22 |
| **SIM800L** | SMS alerts | RX: 16, TX: 17 |
| **ESP32 WiFi** | Configuration portal | Built-in |

---

## Initial Setup

### 1. Power Up Sequence
1. Connect power supply (5V/2A minimum recommended)
2. System performs **60-second warm-up** for MQ-135 sensor
3. LCD displays: `SYS: WARMING XXs` (countdown timer)
4. SIM800L initializes and registers to GSM network (~30-60 seconds)

### 2. Default Settings
```
Contact Number:  +639474128851
Location:        UNSET
WiFi AP Name:    SMART_TRASHBIN
WiFi Password:   12345678

NH₃ Threshold:   5 ppm
VOC Threshold:   5 ppm
NH₃ Tolerance:   2.0 ppm
VOC Tolerance:   3.0 ppm

Fan Runtime:     5 seconds
Cooldown Time:   30 seconds
Bin Full Level:  20 cm
```

### 3. First-Time Configuration
1. Connect to WiFi network `SMART_TRASHBIN` (password: `12345678`)
2. Open web browser - captive portal should auto-launch
3. If not, navigate to: `http://192.168.4.1`
4. Configure your settings (see Web Configuration section)

---

## LCD Display Guide

### Display Layout (20x4 characters)
```
┌────────────────────┐
│ NH3: XX.Xppm [OK/!!]│  Line 1: Ammonia level
│ VOC: XX.Xppm [OK/!!]│  Line 2: Volatile Organic Compounds
│ BIN LVL: [OK/FULL] │  Line 3: Bin status + distance
│ SYS: [STATUS]      │  Line 4: System state
└────────────────────┘
```

### Line 1 & 2: Gas Readings
- **Numbers**: Current gas concentration in ppm (parts per million)
- **OK**: Level is within safe threshold
- **!!**: Level exceeds threshold (alert condition)
- **--**: System warming up or cooling down

### Line 3: Bin Level
- **OK**: Bin not full (distance > threshold)
- **FULL**: Bin reached full level
- **XX.Xcm**: Current measured distance in centimeters

### Line 4: System Status Messages

| Display | Meaning | Duration |
|---------|---------|----------|
| `SYS: NORMAL` | Normal operation | Continuous |
| `SYS: WARMING XXs` | Sensor warm-up at boot | 60 seconds |
| `SYS: FAN ON` | Deodorizing active | Fan runtime |
| `SYS: COOLING XXs` | Post-deodorize cooldown | 30 seconds (default) |
| `SYS: FAN TEST XXs` | Manual fan test | 5 seconds (default) |
| `SYS: CALIB X/10` | Calibration in progress | ~5 seconds |
| `SYS: CALIB DONE ;)` | Calibration complete | 3 seconds |
| `SYS: ALERT BIN FULL` | Bin full alert active | Until emptied |

---

## Physical Controls

### Push Button (GPIO 13)

#### **SHORT PRESS** (< 2 seconds)
**Function**: Manual Fan Test  
**Conditions**: 
- System must be in NORMAL state
- Cannot activate during warm-up, cooldown, or calibration
- Overrides automatic fan control

**Operation**:
1. Press and release button quickly
2. LCD shows: `SYS: FAN TEST XXs` (countdown)
3. Fan runs for configured duration (default: 5 seconds)
4. System returns to NORMAL automatically

**Use Case**: Test if fan is working properly

---

#### **LONG PRESS** (≥ 3 seconds)
**Function**: Sensor Calibration  
**Conditions**:
- System must be in NORMAL state
- Place sensor in clean air environment before calibrating

**Operation**:
1. Press and hold button for 3+ seconds
2. Release button
3. LED blinks during calibration
4. LCD shows: `SYS: CALIB X/10` (step counter)
5. Takes 10 measurement samples (~2.5 seconds)
6. LCD shows: `SYS: CALIB DONE ;)` for 3 seconds
7. New R₀ value saved to EEPROM
8. Returns to NORMAL

**Important**: 
- Calibrate in clean, outdoor air
- Wait for 60-second warm-up to complete before calibrating
- Calibration affects all future readings

---

### Status LED (GPIO 23)
- **Steady OFF**: System ready, not calibrating
- **Blinking**: Calibration in progress
- **Steady ON**: Calibration complete (briefly)

---

## Web Configuration Portal

### Accessing the Portal

#### Method 1: Captive Portal (Automatic)
1. Connect to WiFi: `SMART_TRASHBIN`
2. Portal should auto-launch in browser
3. Works on most smartphones and computers

#### Method 2: Direct IP
1. Connect to WiFi: `SMART_TRASHBIN`
2. Open browser
3. Navigate to: `http://192.168.4.1`

### Configuration Page Parameters

#### **Contact Information**
```
Contact Number: +639XXXXXXXXX
Format: Include country code
Example: +639474128851
Purpose: Receives all SMS alerts
```

#### **Location Settings**
```
Location: [Your Location Name]
Max Length: 23 characters
Example: "Main Office Lobby"
Purpose: Included in SMS alerts for identification
```

#### **Gas Thresholds**
```
NH₃ Tolerance: [0.1 - 10.0] ppm
VOC Tolerance: [0.1 - 10.0] ppm

Explanation:
- Base threshold is set during calibration
- Tolerance is ADDED to base threshold
- Fan activates when: Reading > (Base + Tolerance)
- Higher tolerance = less sensitive
```

**Example**:
- Base NH₃ threshold: 5 ppm (from calibration)
- NH₃ tolerance: 2 ppm
- Fan activates when NH₃ > 7 ppm

#### **Fan Control Settings**
```
Fan Test Duration: [1 - 60] seconds
Default: 5 seconds
Purpose: How long fan runs during:
  - Manual fan test (short button press)
  - Automatic odor detection

Cooldown Duration: [10 - 300] seconds  
Default: 30 seconds
Purpose: Stabilization time after fan stops
- Sensor readings ignored during cooldown
- Prevents rapid on/off cycling
```

#### **Bin Configuration**
```
Bin Full Level: [5.0 - 100.0] cm
Default: 20 cm
Purpose: Distance threshold for "FULL" alert
- Measured from sensor to trash surface
- Lower number = fuller bin
- Calibrate with empty bin for best results
```

#### **WiFi Settings**
```
AP SSID: [Custom Name]
AP Password: [8+ characters]
Purpose: Change WiFi credentials
Note: Settings apply after save, no reboot needed
```

### Saving Settings
1. Enter desired values in web form
2. Click **Submit** button
3. Settings save to EEPROM immediately
4. Page refreshes showing updated values
5. No restart required (except WiFi changes)

---

## SMS Alert System

### SMS Types & Frequencies

#### **1. Odor Detection Alert**
**Trigger**: NH₃ or VOC exceeds threshold + tolerance  
**Rate Limit**: **Once every 5 minutes**  
**Message Format**:
```
ALERT: Bad odor detected.
Deodorizer ACTIVATED.
Location: [Your Location]
```

**Behavior**:
- Sent when gas level first exceeds threshold
- Additional alerts suppressed for 5 minutes
- If odor persists, new alert sent after 5-minute cooldown
- Fan activates automatically with each alert

---

#### **2. Bin Full Alert**
**Trigger**: Ultrasonic distance ≤ configured threshold  
**Rate Limit**: **Once every 30 minutes**  
**Message Format**:
```
ALERT: Bin FULL (XX.X cm).
Location: [Your Location]
```

**Conditions**:
- Lid must be CLOSED
- System waits 1 second after lid closes before measuring
- Alert sent only once when bin becomes full
- New alert possible after 30 minutes if still full
- Alert clears when distance > threshold + 5cm hysteresis

---

### SMS Queue System
- **Queue Capacity**: 5 messages
- **Processing**: First-in, first-out (FIFO)
- **Threading**: Dedicated SMS task on Core 0
- **Retry Logic**: None (fire-and-forget)
- **Overflow Handling**: New messages dropped if queue full

### Network Requirements
- **Module**: SIM800L
- **Baud Rate**: 9600
- **Network**: 2G GSM (850/900/1800/1900 MHz)
- **SIM Card**: Active with SMS capability
- **Registration Time**: 30-60 seconds at boot

### SMS Delivery Notes
- Messages typically deliver within 5-30 seconds
- Delivery depends on GSM network quality
- No delivery confirmation to user
- Check serial monitor for debugging

---

## System States & Operations

### State Machine Overview

```
┌─────────────┐
│   WARMING   │ (60s at boot)
└──────┬──────┘
       │
       v
┌─────────────┐     Gas Detected
│   NORMAL    ├──────────────────┐
└─────────────┘                  │
       ^                         v
       │                  ┌─────────────┐
       │                  │ DEODORIZING │
       │                  └──────┬──────┘
       │                         │
       │                         v
       │                  ┌─────────────┐
       └──────────────────┤  COOLDOWN   │
                          └─────────────┘
```

### 1. WARMING State
**Duration**: 60 seconds  
**Purpose**: MQ-135 sensor stabilization  
**LCD**: `SYS: WARMING XXs`  
**Behavior**:
- Fan remains OFF
- Gas readings displayed but marked with `--`
- Button inputs ignored
- Ultrasonic sensor active
- Auto-advances to NORMAL when complete

---

### 2. NORMAL State
**Duration**: Continuous  
**LCD**: `SYS: NORMAL`  
**Behavior**:
- All sensors active and monitoring
- Gas readings compared to thresholds
- Button controls enabled
- Fan OFF unless gas detected
- Can trigger: DEODORIZING, FAN_TEST, or CALIBRATING

**Exit Conditions**:
- Gas exceeds threshold → DEODORIZING
- Button short press → FAN_TEST
- Button long press → CALIBRATING

---

### 3. DEODORIZING State
**Duration**: Configurable (default: 5 seconds)  
**LCD**: `SYS: FAN ON`  
**Behavior**:
- Fan relay activated (LOW signal)
- Gas sensor readings **ignored**
- Timer-based operation (not sensor-based)
- SMS alert sent (rate-limited)
- Auto-advances to COOLDOWN when timer expires

**Important**: 
- Fan runs for fixed duration regardless of gas levels
- Prevents short-cycling
- Multiple odor events during cooldown won't retrigger fan

---

### 4. COOLDOWN State
**Duration**: Configurable (default: 30 seconds)  
**LCD**: `SYS: COOLING XXs` (countdown)  
**Behavior**:
- Fan OFF
- Gas sensor readings **ignored**
- Allows MQ-135 to stabilize after airflow
- Live sensor values shown on LCD but not used for decisions
- Auto-returns to NORMAL when timer expires

**Purpose**: 
- Prevents false triggers from residual air movement
- Allows sensor baseline to recover
- Mandatory after every deodorizing cycle

---

### 5. FAN_TEST State
**Duration**: Configurable (default: 5 seconds)  
**LCD**: `SYS: FAN TEST XXs` (countdown)  
**Behavior**:
- Fan ON for testing
- Gas readings continue normally
- Can only be entered from NORMAL state
- Auto-returns to NORMAL after timer
- Does NOT trigger cooldown period

**Access**: Short button press (< 2 seconds)

---

### 6. CALIBRATING State
**Duration**: ~2.5 seconds  
**LCD**: `SYS: CALIB X/10` (step counter)  
**Behavior**:
- Takes 10 measurement samples
- LED blinks during process
- Calculates average R₀ value
- Saves to EEPROM
- Shows `SYS: CALIB DONE ;)` for 3 seconds
- Returns to NORMAL

**Access**: Long button press (≥ 3 seconds)  
**Requirement**: Must be in clean air environment

---

### Ultrasonic Behavior (All States)

**Lid-Aware Sensing**:
- **Lid OPEN**: Ultrasonic disabled (shows `-1.0 cm`)
- **Lid CLOSED**: 
  - Waits 1 second for stabilization
  - Then measures distance continuously
  - Updates every 400ms

**Bin Full Logic**:
```
Distance ≤ Threshold        → BIN FULL alert
Distance > Threshold + 5cm  → Clear alert (hysteresis)
```

**Alert Display**:
- When full: LCD Line 4 shows `SYS: ALERT BIN FULL`
- Overrides other status messages
- Persists until bin emptied beyond hysteresis zone

---

## Troubleshooting

### Problem: No SMS Alerts Received

**Check List**:
1. ✅ Verify SIM card inserted and active
2. ✅ Check GSM antenna connected
3. ✅ Confirm contact number format: `+639XXXXXXXXX`
4. ✅ Wait 60 seconds after boot for network registration
5. ✅ Check serial monitor for `[SIM] ✅ FULLY READY`
6. ✅ Verify carrier supports 2G GSM network
7. ✅ Test with manual fan test to trigger potential alert

**Serial Debug Messages**:
```
Good: [SIM] ✅ Network registered
Good: [SIM] ✅ SMS SENT SUCCESSFULLY
Bad:  [SIM] ❌ Network registration failed
Bad:  [SIM] ⚠️ No AT response - check wiring/power
```

---

### Problem: Fan Not Activating

**Possible Causes**:
1. **System in warm-up**: Wait 60 seconds after boot
2. **Gas below threshold**: Check LCD gas readings vs thresholds
3. **Cooldown active**: Wait for cooldown timer to complete
4. **Calibration active**: Wait for calibration to finish
5. **Relay wiring**: Check relay module connections

**Testing**:
- Use **short button press** for manual fan test
- Should activate immediately if system in NORMAL state
- If manual test fails → hardware issue (relay/wiring)
- If manual test works → check thresholds/tolerance settings

---

### Problem: LCD Shows "---" for Gas Values

**Meaning**: System in non-measurement state  
**Common Causes**:
- Warm-up period (60 seconds)
- Cooldown period (30 seconds default)
- Calibration in progress

**Solution**: Wait for state to return to NORMAL

---

### Problem: Constant "BIN FULL" Alerts

**Causes**:
1. **Bin actually full**: Empty the bin
2. **Threshold too high**: Reduce "Bin Full Level" in web config
3. **Ultrasonic blocked**: Check for obstructions
4. **Lid sensor issue**: Verify lid closes properly

**Calibration**:
1. Empty bin completely
2. Measure distance from sensor to bin bottom
3. Set "Bin Full Level" to 70-80% of that distance
4. Example: 25cm deep bin → set threshold to 18-20cm

---

### Problem: Gas Readings Unstable

**Solutions**:
1. **Recalibrate sensor**:
   - Take unit outdoors or to well-ventilated area
   - Wait for warm-up to complete
   - Long-press button (3 seconds)
   - Wait for calibration to finish

2. **Increase tolerance values**:
   - Access web config
   - Increase NH₃ and VOC tolerance by 0.5-1.0 ppm
   - Reduces sensitivity to minor fluctuations

3. **Extend cooldown time**:
   - Increase cooldown duration to 45-60 seconds
   - Gives sensor more recovery time

---

### Problem: Can't Connect to WiFi Portal

**Troubleshooting**:
1. **Verify AP active**: 
   - Look for `SMART_TRASHBIN` network
   - Default password: `12345678`

2. **Check device WiFi**:
   - Disable mobile data (smartphones)
   - Forget and reconnect to network
   - Try different device

3. **Manual IP access**:
   - Connect to `SMART_TRASHBIN`
   - Open browser
   - Navigate to: `192.168.4.1`
   - Bypass captive portal detection

4. **Reset WiFi credentials**:
   - Restore defaults via serial connection
   - Or reflash firmware

---

### Problem: Button Not Responding

**Check**:
1. ✅ System in NORMAL state (not warming/cooldown/calibrating)
2. ✅ Press duration correct (< 2s short, ≥ 3s long)
3. ✅ Button wiring (GPIO 13, INPUT_PULLUP)
4. ✅ Debounce time (50ms built-in)

**Testing**:
- Monitor serial output for `[BTN]` messages
- Should show press detection and action taken

---

## Technical Specifications

### Power Requirements
```
Input Voltage:    5V DC
Current Draw:     
  - Idle:         ~200-300 mA
  - Fan Active:   ~500-800 mA (depends on fan)
  - Peak:         ~1000 mA (SIM transmitting + fan)
Recommended PSU:  5V / 2A minimum
```

### Sensor Specifications

#### MQ-135 Gas Sensor
```
Type:             Electrochemical semiconductor
Target Gases:     NH₃, NOx, alcohol, benzene, smoke, CO₂
Detection Range:  10 - 1000 ppm
Warm-up Time:     60 seconds (required)
Operating Temp:   -10°C to 50°C
Humidity:         15% to 90% RH
Response Time:    <10 seconds
Recovery Time:    ~30 seconds
```

#### HC-SR04 Ultrasonic Sensor
```
Range:            2 cm - 400 cm
Accuracy:         ±3 mm
Measuring Angle:  15 degrees
Frequency:        40 kHz
Trigger:          10µs pulse
Update Rate:      400 ms (in this implementation)
```

### Communication Modules

#### SIM800L GSM Module
```
Frequency Bands:  850/900/1800/1900 MHz (Quad-band)
Protocol:         GSM Phase 2/2+
SMS Support:      Text mode (AT+CMGF=1)
Baud Rate:        9600 bps
Power:            3.4V - 4.4V (use 5V with regulator)
Current:          
  - Sleep:        1 mA
  - Idle:         7 mA  
  - Transmit:     380 mA peak (2A bursts)
Registration:     30-60 seconds typical
```

#### ESP32 WiFi
```
Standard:         802.11 b/g/n
Frequency:        2.4 GHz
Mode:             AP (Access Point) for configuration
Concurrent Conn:  4 devices maximum
IP Address:       192.168.4.1 (default)
```

### Memory & Storage
```
EEPROM Size:      512 bytes (ESP32 emulated)
Settings Size:    ~200 bytes
Flash Program:    1.3 MB partition
RAM Usage:        
  - TaskMQ:       12 KB stack
  - TaskUltra:    8 KB stack  
  - TaskSMS:      6 KB stack
Free Heap:        ~180 KB (runtime)
```

### Timing Characteristics
```
Boot Time:        ~8-10 seconds
Sensor Warm-up:   60 seconds (mandatory)
Calibration:      ~2.5 seconds (10 samples)
Fan Test:         5 seconds (default, configurable 1-60s)
Cooldown:         30 seconds (default, configurable 10-300s)
LCD Update Rate:  800 ms
Gas Sensor Poll:  500 ms
Ultrasonic Poll:  400 ms
SMS Queue:        5 messages max
```

### Operating Ranges
```
Temperature:      0°C - 50°C (recommended)
Humidity:         10% - 90% RH (non-condensing)
Altitude:         <2000 m (for GSM)
```

### Safety & Compliance
```
Protection:       Reverse polarity (via diode recommended)
EMI:              Basic RF filtering required for GSM
ESD:              Handle components with ESD precautions
Certifications:   Use certified power supply
```

---

## Maintenance & Best Practices

### Daily Operation
- ✅ Monitor LCD for system status
- ✅ Empty bin when FULL alert appears
- ✅ Ensure lid closes properly after use

### Weekly Maintenance
- 🔧 Test fan manually (short button press)
- 🔧 Verify SMS alerts working
- 🔧 Check ultrasonic sensor for dust/debris
- 🔧 Inspect GSM antenna connection

### Monthly Maintenance
- 🛠️ Clean MQ-135 sensor (gentle air blow)
- 🛠️ Recalibrate in clean environment if readings drift
- 🛠️ Verify web portal accessible
- 🛠️ Check all wiring connections

### Calibration Schedule
- **Initial Setup**: Mandatory calibration in clean air
- **After Cleaning**: If sensor physically cleaned
- **Drift Detection**: If readings seem consistently off
- **Environmental Change**: If moved to different location
- **Recommended**: Every 3-6 months

---

## Advanced Configuration

### Modifying Hysteresis (Code Level)
```cpp
// In code (requires recompile):
float hysteresisNH4 = 2.0;  // NH₃ off-threshold gap
float hysteresisTOL = 2.0;  // VOC off-threshold gap
```
**Purpose**: Prevents rapid on/off cycling  
**Note**: Currently not used for fan control (reserved for future adaptive logic)

### Alert Intervals (Code Level)
```cpp
// In code (requires recompile):
unsigned long gasAlertIntervalMs = 5 * 60 * 1000UL;    // 5 minutes
unsigned long ultraAlertIntervalMs = 30 * 60 * 1000UL; // 30 minutes
```
**Purpose**: Minimum time between repeated alerts of same type

### Dual-Core Task Allocation
```
Core 0 (Protocol CPU):
  - TaskMQ: Gas sensor, button, fan, calibration
  - TaskSMS: SMS queue processing
  
Core 1 (Application CPU):
  - TaskUltra: Ultrasonic sensor + LCD display
  - loop(): DNS server for captive portal
```

---

## Serial Monitor Commands

### Viewing Debug Output
**Baud Rate**: 115200  
**Output Format**: JSON + tagged messages

### Key Debug Messages

#### Gas Sensor Data (JSON)
```json
{"nh3":5.23,"voc":4.87,"fan":0,"state":0}
```
Fields:
- `nh3`: NH₃ reading (ppm)
- `voc`: VOC reading (ppm)  
- `fan`: 1=ON, 0=OFF
- `state`: 0=NORMAL, 1=DEODORIZING, 2=COOLDOWN

#### Ultrasonic Data
```
[ULTRA] Lid:CLOSED | Ultra:ON | Dist: 35.2 cm
```

#### Bin Fill Status
```
[BIN] lid:0 ultra:1 dist:18.5 thresh:20.0
```

#### SMS Operations
```
[SIM] ✅ SMS SENT SUCCESSFULLY
[SMS] Queue full, alert dropped
```

#### Button Events
```
[BTN] Short press -> fan test start
[BTN] Long press -> calibration requested
```

#### State Transitions
```
[GAS] Triggered → FAN ON
[GAS] Fan OFF → Cooldown  
[GAS] Cooldown done → NORMAL
[MQ] Warm-up done → controls ENABLED
```

---

## Warranty & Support

### Warranty Information
- Hardware components: Varies by manufacturer
- Custom firmware: Open-source, provided as-is
- Technical support: Community forums/documentation

### Contact Information
- **Emergency SMS**: Configured contact number
- **Configuration**: Web portal at `192.168.4.1`
- **Debugging**: Serial monitor at 115200 baud

---

## Appendix: Default PIN Configuration

```cpp
// Sensors & Input
#define MQ_PIN       33  // MQ-135 analog input
#define calibPin     13  // Push button (INPUT_PULLUP)
#define LID_SW_PIN   32  // Lid switch (INPUT_PULLUP)
#define TRIG_PIN     26  // Ultrasonic trigger
#define ECHO_PIN     27  // Ultrasonic echo

// Output & Control
#define relayPin     25  // Fan relay (LOW=ON)
#define calibLED     23  // Status LED (LOW=ON)

// Communication
#define SIM_RX       16  // UART2 RX (from SIM800L TX)
#define SIM_TX       17  // UART2 TX (to SIM800L RX)
#define I2C_SDA      21  // LCD data line
#define I2C_SCL      22  // LCD clock line
#define LCD_ADDR   0x27  // LCD I2C address
```

---

## Version History

**Current Version**: v1.0 (February 2025)  
**Features**:
- Dual-core ESP32 operation
- Anti-deodorizer state machine with cooldown
- Lid-aware ultrasonic sensing
- Rate-limited SMS alerts
- Web-based configuration
- Non-blocking calibration
- MQ-135 startup warm-up
- JSON serial output

---

**Document Last Updated**: February 12, 2026  
**Firmware Compatibility**: ESP32 Dual-Core (Arduino Framework)  
**Required Libraries**: MQUnifiedsensor, ezButton, LiquidCrystal_I2C, ESPAsyncWebServer, AsyncTCP, DNSServer

---

*End of User Guide*
