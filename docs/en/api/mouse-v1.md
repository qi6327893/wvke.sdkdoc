# Linear Mouse (V1 Protocol)

`ServiceMouseV1` is a dedicated service for linear mice that use a **completely different protocol** from `ServiceMouse` (0x5C / 64-byte reports). It is implemented standalone and does not extend `ServiceKeyboard`.

## Protocol Overview

| Item | Value |
| --- | --- |
| Report ID | `0x08` |
| Packet length | 16 bytes |
| Packet layout | `[0]=command`, `[1]=0`, `[2..3]=address`, `[4]=payload length \| channel`, `[5..14]=payload`, `[15]=checksum` |
| Channel | mouse `0x00`, keyboard `0x80` (added to the length byte) |
| Checksum | `crc = (0x55 - sum(packet[0..14]) & 0xFF) & 0xFF`, `packet[15] = (crc - 0x08) & 0xFF` |
| Response | Same Report ID `0x08`; leading bytes echo the command (address/length for EEPROM reads), payload starts at `[5]` |
| Unsupported | Response `[1] === 1`, SDK throws `DEVICE_COMMAND_UNSUPPORTED` |

Mouse settings live in device EEPROM (0x00~0xFF; sensor 3955 stores DPI at 0x1B00). Common addresses are exported:

```javascript
import { MOUSE_V1_EEPROM } from 'wvke-sdk'

MOUSE_V1_EEPROM.ReportRate // 0x00
MOUSE_V1_EEPROM.WheelBHOPTime // 0x06
MOUSE_V1_EEPROM.LOD        // 0x0A
MOUSE_V1_EEPROM.DpiValue   // 0x0C
MOUSE_V1_EEPROM.SingleButtonTurnAround // 0xC3
MOUSE_V1_EEPROM.GameId     // 0xC8
MOUSE_V1_EEPROM.SensorFPS20K // 0xE1
MOUSE_V1_EEPROM.DynamicSensitivity // 0x1B30
MOUSE_V1_EEPROM.VirtualCenter // 0x1B48
```

## Quick Start

```javascript
import { ServiceMouseV1 } from 'wvke-sdk'

// sensorType must match the device sensor (3395 / 3311 / 3370 / 3335 / 3950 / 3955 / 8980)
const mouse = new ServiceMouseV1({ sensorType: '3955' })

// Uses the V1-only default permission filter: VID 0xFFFE / PID 0x1001 and VID 0xFFFE / PID 0x0001 (2.4G receiver)
const { devices } = await mouse.requestDevices()
if (!devices.length) throw new Error('No device selected')

// Without deviceId, initializes a device matching the V1 filters by default (falls back to the first authorized device)
await mouse.init()

const info = await mouse.getDeviceInfo()
console.log(info.connection, info.maxReportRate)

const dpi = await mouse.getDPI()
console.log('current DPI', dpi.value)
```

> `sensorType` selects the DPI conversion table and EEPROM layout; a wrong value makes DPI read-back inconsistent. If the host app already opened the device, use `bindDevice(device)` instead of `init()`.

### Default Permission and Default Init

The V1 service keeps its permission list fully independent from the 0x5C keyboard/mouse services:

- `requestDevices()` without `configs` uses `MOUSE_V1_DEFAULT_FILTERS`: `VID 0xFFFE / PID 0x1001` (V1 mouse) and `VID 0xFFFE / PID 0x0001` (2.4G receiver);
- `init()` without `deviceId` prefers a device matching that filter, then falls back to the first authorized device;
- `init('0xFFFE:0x0001')` / `init('0xFFFE:0x1001')` selects by VID/PID; a unique WebHID `deviceId` also works;
- To authorize other V1 devices, pass custom filters: `await mouse.requestDevices([{ vendorId: 0x1234, productId: 0x5678 }])`.

Each device returned by `getDevices()/requestDevices()` carries `isDefault`, indicating whether it matches the current V1 filter.

## Device Management

| Method | Description |
| --- | --- |
| `getDevices()` | Authorized devices `{ devices }` |
| `requestDevices(configs?)` | WebHID picker; `configs` is `[{ vendorId, productId }]`, empty means no filter |
| `init(deviceId?)` | Open and initialize; empty `deviceId` picks the first device |
| `bindDevice(device, { initialize })` | Bind an already-opened HIDDevice |
| `disconnect()` | Detach the service from the device |
| `getDeviceInfo()` / `getDevicesInfo()` | CID / MID / type / connection / max report rate |
| `getOnlineStatus()` | Wireless online state and device address |
| `getBattery()` | Level, charging state, voltage |
| `getVersion()` / `getDongleVersion({ timeoutMs, retries })` | Device / dongle version `{ major, minor, version: 'v1.02' }`; a wired connection may not expose the dongle version, so pass a short timeout |
| `getCurrentProfile()` / `setCurrentProfile(index)` | Active profile |
| `restoreFactory()` | Restore factory settings |

Device types (`getDeviceInfo().type`):

| Value | Connection | Max report rate |
| --- | --- | --- |
| 0 | 1K dongle | 1000 Hz |
| 1 | 4K dongle | 4000 Hz |
| 2 | wired | 1000 Hz |
| 3 | wired | 8000 Hz |
| 4 | 2K dongle | 2000 Hz |
| 5 | 8K dongle | 8000 Hz |
| 6 | charging base | - |

## Read the Full Configuration

```javascript
const { config, sensorType } = await mouse.getMouseConfig()
console.log(config.reportRate, config.dpis, config.sensor, config.lightEffect)
```

The result includes `reportRate`, `maxDpiStage`, `currentDpi`, `dpis[]`, `keyOperation` (including `keyType` / `comboSwitchDPI`), `sensor`, `dpiEffect`, `lightEffect`, `sleepTime`, `debounceTime`, `wheelBHOPTime`, `wheelDebounceTime`, `debounceReleaseTime`, `gameId`, `motorIndex`, `singleButtonTurnAround`, `flywheel`, and `trigger.left/right`.

## DPI

```javascript
const { list, maxDpiStage, currentDpi, range } = await mouse.getDpiList()

await mouse.setDPI(1600, 0)          // stage 0, X=Y=1600 and switch to it (verified by read-back)
await mouse.setDPI(3200, 2, { activate: false }) // write stage 2 only, keep the current stage
await mouse.setDPIXY(1, 800, 1200)   // stage 1, independent X/Y (does not switch stage)
await mouse.setDPIColor(0, '#ff0000')
await mouse.setMaxDpiStage(5)
await mouse.setCurrentDpiStage(0)
```

- `getDpiRange()` returns the supported DPI range and per-range step.
- `getDpiList({ slotCount: 5 })` takes the light path (stage count + current stage + 5 stages, 7 packets, fields `index`/`x`/`y`/`value`/`isCur`/`isActive`), which suits DPI page refreshes; without `slotCount` the call still reads the whole 256-byte block (~26 packets, including `color` and the other full fields).
- `setDPI` / `setDPIXY` read the stage back and throw when the value differs.
- The active stage lives in `CurrentDpi` (EEPROM 0x04): `setDPI` with an `index` also switches the current stage to it (same as the legacy driver's "write value + set current"); pass `{ activate: false }` to write the value only. `setDPIXY` / `setDPIColor` never switch the stage.
- Sensor 3955 uses 6 bytes per stage (with high-bit extension); other sensors use 4 bytes. `sensorType` selects the layout.

### Live DPI stage (0x0A report)

When the user presses the DPI button on the mouse, the device reports `0x0A` (StatusChanged) with bit 0 of
byte 5 set. Listening to that report and reading `CurrentDpi` plus that stage's value keeps the current
stage and its value in sync in real time (same semantics as `mouseCfg.currentDpi` in the reference
Control HUB WEB driver).

```javascript
// Start when entering the DPI page (reads the current stage once by default), stop when leaving
await mouse.startDpiMonitor()

const off = mouse.onDpiChange(({ index, x, y, updatedAt }) => {
  console.log(index, x, y, updatedAt) // current stage (0-based) + its X/Y
})

// Read the current stage and its value on demand
const detail = await mouse.getCurrentDpiDetail() // { index, x, y, maxDpiStage }

off()
await mouse.stopDpiMonitor()
```

- The same `0x0A` report carries the key travel in bytes 13/14 (see "Live key travel" below); the two listeners are independent.
- Same as the reference driver: bit 0 set means read `CurrentDpi` (one packet) and push the new stage immediately, with the stage value following in a second packet; only a 50 ms coalescing floor is kept so a held bit cannot flood the read queue.
- While monitoring there is also a fallback poll (`startDpiMonitor({ pollMs: 200 })`, 200 ms by default, pass 0 to disable), so devices that never raise bit 0 still stay in sync.
- Monitor reads use a fixed 250 ms timeout with no retry: a lost packet waits for the next report / poll instead of blocking the queue for the usual 800 ms plus retry.
- Every read on the live-DPI path (monitor read-back, DPI list refresh, write verification) is sent as `sendReport(..., { bypassInterval: true })` to bypass the host's board send-interval gate: an unconfigured 2.4G link defaults to 100 ms per packet, which would otherwise cost 200 ms+ per stage switch and ~700 ms per DPI page refresh. Writes still obey the board interval strictly.

## Report Rate

```javascript
await mouse.setReportRate(1000) // 125 / 250 / 500 / 1000 / 2000 / 4000 / 8000
const { value, raw } = await mouse.getReportRate()
```

## Sensor and Performance

```javascript
await mouse.setLOD(2)               // meaning depends on sensor
await mouse.setDebounceTime(8)
await mouse.setMotionSync(1)
await mouse.setAngle(1)             // angle snap
await mouse.setRipple(1)            // ripple control
await mouse.setPerformanceState(1)
await mouse.setPerformanceTime(30)  // 0.1s units, 30 = 3s
await mouse.setSensorMode(1)        // 0=LP, 1=HP
await mouse.setSensorFPS20K(0)
await mouse.setAngleTune(-5)        // -30 ~ 30
await mouse.setSleepTime(5)
```

Getters: `getLOD()`, `getDebounceTime()`, `getMotionSync()`, `getAngle()`, `getRipple()`, `getPerformance()`, `getSensorMode()`, `getSensorFPS20K()`, `getAngleTune()`, `getSleepTime()`.

## Wheel / BHOP

BHOP time uses a 10 ms raw unit; `0` disables it. The driver's 100 / 300 / 1000 ms values map to `10 / 30 / 100`.

```javascript
const bhop = await mouse.getWheelBHOPTime() // { value, supported }
await mouse.setWheelBHOPTime(10)            // 100 ms

await mouse.setWheelDebounceTime(50)        // wheel debounce 10~100 ms
await mouse.setDebounceReleaseTime(10)      // release debounce 0~30 ms
```

## Button Functions

```javascript
const { list } = await mouse.getKeyFunctions(8)
console.log(list[0]) // { index, type, typeHex, param, paramHex, dpi, valid }

await mouse.setKeyFunction(0, 1, 0x0100)   // left button = mouse left click
await mouse.setKeyFunction(1, 10, 1600)   // DPI lock encoded from the real DPI
```

Button functions are stored at EEPROM `0x60 + index * 4`, 4 bytes per key: `[type, paramHi, paramLo, crc]`. Common `type` values: `0` disable, `1` mouse key, `2` DPI switch, `4` fire key, `5` shortcut, `6` macro, `7` report-rate switch, `8` light switch, `9` profile switch, `10` DPI lock, `11` up/down scroll. `MOUSE_V1_KEY_FUNCTION` exports these constants.

## Flywheel and Button Triggers

```javascript
await mouse.setFlywheelState(1) // 0=wheel, 1=flywheel
await mouse.setFlywheelParams({ maxSpeed: 2, maxSpeedTime: 2, reduceSpeed: 2 })

await mouse.setButtonTrigger(0, 3)                // left trigger point 0~19 (20 levels, larger = deeper)
await mouse.setButtonFastTrigger(0, 1, 2)         // left fast trigger on, power 1~10 (25 per step down, 0 = off)
await mouse.setButtonTactileFeedback(0, 1, 4)     // left tactile feedback: sound 1, strength 0~9 (firmware; web levels 1~10 = firmware 0~9)
const trigger = await mouse.getButtonTrigger(0)
```

## Calibration (0x2E)

```javascript
await mouse.startMagneticCalibration({ type: 0, key: 3 }) // type: 0=hall 1=hall key 2=inductive 3=motor; key: 1=left 2=right 3=both
const status = await mouse.getMagneticCalibrationStatus()   // { active, left: { currentRoute, pressCalCompleted, releaseCalCompleted }, right: {...} }
await mouse.stopMagneticCalibration()                      // leave calibration mode
```

`0x2E` is a mode command: most firmware does not ack it, and progress / completion flags only come from
`0x0A` reports. The SDK sends the packet once with a short wait and treats a timeout as "no ack"
(it never resends, so a motor calibration is not restarted twice by the same command).
Repeated `startMagneticCalibration` / `stopMagneticCalibration` calls for the same session also send nothing new.
Motor calibration (`type: 3`) is fully firmware-driven, so key-travel bytes in `0x0A` do not mark it complete,
and it needs **no stop packet**: `stopMagneticCalibration()` only clears local state for this type and sends no
`0x2E` (a second mode command restarts the motor, which users hear as "vibrating twice").
Only an explicit "unsupported" reply rejects with `DEVICE_COMMAND_UNSUPPORTED`.

## Single-Button Turn-Around / Game ID / Key Feel

The turn-around block starts at EEPROM `0xC3` and spans 5 bytes: `[0..1]` direction (bit 15) plus count (15 bits, 100~6000), `[2..3]` time (100~1000 ms), `[4]` checksum. Game ID and the motor waveform (key feel) share the 5-byte block at `0xC8`.

```javascript
const turn = await mouse.getSingleButtonTurnAround() // { supported, direction, count, time }
await mouse.setSingleButtonTurnAround({ direction: 1, count: 1000, time: 200 })
await mouse.setSingleButtonTurnAroundCount(1500)     // count only, other fields kept

const game = await mouse.getGameId()                 // { supported, gameId, motorIndex }
await mouse.setGameId(7)                             // keeps the motor waveform
await mouse.setMotorIndex(3)                         // keeps the game id

// Key feel: 0x38 lists waveform names (up to 10); the index is written to 0xC9
const feel = await mouse.getMotorWaveform() // { supported, motorIndex, maxMotorWaveform, names }
await mouse.setMotorWaveformIndex(1)        // 0 = names[0] (e.g. "Soft"), 1 = names[1] (e.g. "Crisp")
```

The key-operation byte (EEPROM `0x08`) now also exposes key type and combo-switch-DPI:

```javascript
await mouse.setKeyOperation({ leftKeyOperation: 1, keyType: 1, comboSwitchDPI: 1 })
const op = await mouse.getKeyOperation() // { leftKeyOperation, rightKeyOperation, keyType, comboSwitchDPI, raw }
```

## Virtual Center / Dynamic Sensitivity

```javascript
const center = await mouse.getVirtualCenter() // { supported, state, location, anyState, x, y }
await mouse.setVirtualCenterState(1)          // 0x1B48
await mouse.setVirtualCenterLocation(120)     // 0x1B4A
await mouse.setAnyVirtualCenterState(1)       // 0x1B50
await mouse.setAnyVirtualCenterLocation(10, 20)

const dynamic = await mouse.getDynamicSensitivity() // { supported, state, mode, points: [{ rate, speed }] }
await mouse.setDynamicSensitivityState(1)           // 0x1B30
await mouse.setDynamicSensitivityMode(2)            // 0x1B32
await mouse.setDynamicSensitivityPoint(0, 1.5, 10)  // 0x1B34 + index*4: rate 0.10~6.00, smoothing speed
await mouse.setDynamicSensitivity({ state: 1, points: [{ rate: 1, speed: 0 }] })
```

> These blocks use "byte sum == 0x55" to decide whether they were written; fields return 0 when `supported` is `false`. Dynamic sensitivity has 5 points and `points` is only returned when all five checksums pass.

## Lighting

```javascript
await mouse.setDpiLightMode(1)        // 0=off 1=steady 2=breathing
await mouse.setDpiLightBrightness(5)  // 1~10
await mouse.setDpiLightSpeed(3)       // 1~5
await mouse.setDpiLightOff()

await mouse.setLightMode(1)
await mouse.setLightColor('#00ff00')
await mouse.setLightSpeed(3)          // 0~9
await mouse.setLightBrightness(5)     // 0~9
await mouse.setMovingOffState(1)
```

## Raw EEPROM / Commands

```javascript
const flash = await mouse.getFlash(0x00, 16)   // chunked by 10 bytes
await mouse.setFlash(0x00, [0x08, 0x4d])

// Send any V1 command (payload up to 10 bytes)
const result = await mouse.sendCommand(0x03, [], { address: 0 })
console.log(result.response)
```

- `sendCommand(command, payload, { address, channel, timeoutMs, retries })` returns `{ request, response, payload }` for debugging commands that are not wrapped yet.
- Default timeout is 800 ms with one retry; tune via `timeoutMs` / `retries` constructor options.

## TypeScript

```typescript
import { ServiceMouseV1, type MouseV1Config, type MouseV1DpiStage } from 'wvke-sdk'

const mouse = new ServiceMouseV1({ sensorType: '3395' })
const config: MouseV1Config = (await mouse.getMouseConfig()).config
const stages: MouseV1DpiStage[] = (await mouse.getDpiList()).list
```
