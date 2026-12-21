# 线性鼠标（V1 协议）

`ServiceMouseV1` 是线性鼠标使用的**全新协议**服务，与 `ServiceMouse`（0x5C / 64 字节报文）完全不同，因此独立实现，不继承 `ServiceKeyboard`。

## 协议概览

| 项目 | 说明 |
| --- | --- |
| ReportId | `0x08` |
| 报文长度 | 16 字节 |
| 报文结构 | `[0]=命令`、`[1]=0`、`[2..3]=地址`、`[4]=负载长度 \| 通道`、`[5..14]=负载`、`[15]=校验` |
| 通道 | 鼠标 `0x00`，键盘 `0x80`（与长度相加写入 `[4]`） |
| 校验 | `crc = (0x55 - sum(packet[0..14]) & 0xFF) & 0xFF`，`packet[15] = (crc - 0x08) & 0xFF` |
| 回包 | 同一 ReportId `0x08`，前几字节回显命令（读 EEPROM 时回显地址与长度），负载从 `[5]` 开始 |
| 不支持 | 回包 `[1] === 1`，SDK 抛出 `DEVICE_COMMAND_UNSUPPORTED` |

鼠标配置保存在设备 EEPROM（0x00~0xFF，3955 传感器的 DPI 另存于 0x1B00），SDK 已封装常用地址：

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

## 快速开始

```javascript
import { ServiceMouseV1 } from 'wvke-sdk'

// sensorType 必须与设备传感器一致（3395 / 3311 / 3370 / 3335 / 3950 / 3955 / 8980）
const mouse = new ServiceMouseV1({ sensorType: '3955' })

// 默认使用 V1 独立授权过滤器：VID 0xFFFE / PID 0x1001、VID 0xFFFE / PID 0x0001（2.4G 接收器）
const { devices } = await mouse.requestDevices()
if (!devices.length) throw new Error('未选择设备')

// 不传 deviceId 时默认初始化命中 V1 过滤器的设备（未找到时取第一个已授权设备）
await mouse.init()

const info = await mouse.getDeviceInfo()
console.log(info.connection, info.maxReportRate)

const dpi = await mouse.getDPI()
console.log('当前 DPI', dpi.value)
```

> 传感器型号决定 DPI 换算表与 EEPROM 布局；型号错误会导致 DPI 回读不一致。若设备已由宿主应用识别，可直接 `bindDevice(device)` 绑定已打开的 HIDDevice。

### 默认授权与默认初始化

V1 服务与键盘/鼠标（0x5C 协议）的授权列表完全独立：

- `requestDevices()` 不传 `configs` 时，使用 V1 默认授权过滤器 `MOUSE_V1_DEFAULT_FILTERS`：`VID 0xFFFE / PID 0x1001`（V1 线性鼠标）与 `VID 0xFFFE / PID 0x0001`（线性鼠标 2.4G 接收器）；
- `init()` 不传 `deviceId` 时，优先初始化命中该过滤器的设备；没有命中时才取第一个已授权设备；
- `init('0xFFFE:0x0001')` / `init('0xFFFE:0x1001')` 可按 VID/PID 指定初始化；也支持 WebHID 的唯一 `deviceId`；
- 需要授权其他 V1 设备时，传自定义过滤器：`await mouse.requestDevices([{ vendorId: 0x1234, productId: 0x5678 }])`。

`getDevices()/requestDevices()` 返回的每个设备带 `isDefault` 标记，表示是否命中当前 V1 过滤器。

## 设备管理

| 方法 | 说明 |
| --- | --- |
| `getDevices()` | 获取已授权设备 `{ devices }` |
| `requestDevices(configs?)` | 弹出 WebHID 选择框；`configs` 为 `[{ vendorId, productId }]`，留空不限制 |
| `init(deviceId?)` | 打开并初始化设备；`deviceId` 留空取第一个 |
| `bindDevice(device, { initialize })` | 绑定宿主已打开的 HIDDevice |
| `disconnect()` | 断开服务与设备的关联 |
| `getDeviceInfo()` / `getDevicesInfo()` | CID / MID / 设备类型 / 连接方式 / 最大回报率 |
| `getOnlineStatus()` | 无线鼠标是否在线、设备地址 |
| `getBattery()` | 电量、充电状态、电压 |
| `getVersion()` / `getDongleVersion({ timeoutMs, retries })` | 设备 / 接收器版本 `{ major, minor, version: 'v1.02' }`；有线直连时接收器可能不支持读取，建议传短超时 |
| `getCurrentProfile()` / `setCurrentProfile(index)` | 当前配置档 |
| `restoreFactory()` | 恢复出厂设置 |

设备类型（`getDeviceInfo().type`）：

| 值 | 连接方式 | 最大回报率 |
| --- | --- | --- |
| 0 | 1K dongle | 1000 Hz |
| 1 | 4K dongle | 4000 Hz |
| 2 | 有线 | 1000 Hz |
| 3 | 有线 | 8000 Hz |
| 4 | 2K dongle | 2000 Hz |
| 5 | 8K dongle | 8000 Hz |
| 6 | 充电底座 | - |

## 读取完整配置

```javascript
const { config, sensorType } = await mouse.getMouseConfig()
console.log(config.reportRate, config.dpis, config.sensor, config.lightEffect)
```

返回结构包含：`reportRate`、`maxDpiStage`、`currentDpi`、`dpis[]`、`keyOperation`（含 `keyType` / `comboSwitchDPI`）、`sensor`、`dpiEffect`、`lightEffect`、`sleepTime`、`debounceTime`、`wheelBHOPTime`、`wheelDebounceTime`、`debounceReleaseTime`、`gameId`、`motorIndex`、`singleButtonTurnAround`、`flywheel`、`trigger.left/right`。

## DPI

```javascript
const { list, maxDpiStage, currentDpi, range } = await mouse.getDpiList()

await mouse.setDPI(1600, 0)          // 第 0 档 X=Y=1600，并切到该档（写入后回读校验）
await mouse.setDPI(3200, 2, { activate: false }) // 只改第 2 档的值，不切换当前档
await mouse.setDPIXY(1, 800, 1200)   // 第 1 档 X/Y 独立（不切换当前档）
await mouse.setDPIColor(0, '#ff0000')
await mouse.setMaxDpiStage(5)
await mouse.setCurrentDpiStage(0)
```

- `getDpiRange()` 返回当前传感器支持的 DPI 范围与分段步进。
- `getDpiList({ slotCount: 5 })` 走轻量读取（档数 + 当前档 + 5 档，共 7 个报文，字段为 `index`/`x`/`y`/`value`/`isCur`/`isActive`），适合 DPI 页刷新；不传 `slotCount` 时保持整块 256 字节读取（约 26 个报文，含 `color` 等完整字段）。
- `setDPI` / `setDPIXY` 会在写入后回读目标档位，值不一致时抛错。
- 固件靠 `CurrentDpi`（EEPROM 0x04）决定生效档位：`setDPI` 传了 `index` 时会一并把当前档切到该档（等同老驱动「写值 + 设为当前档」），传 `{ activate: false }` 则只写值；`setDPIXY` / `setDPIColor` 不切换当前档。
- 3955 传感器每档 6 字节（含高位扩展），其他传感器每档 4 字节；由 `sensorType` 自动选择。

### 实时 DPI 档位（0x0A 上报）

用户在鼠标上按 DPI 键切档时，设备主动上报 `0x0A`（StatusChanged）并把第 5 字节 bit0 置位。
监听这条上报并回读 `CurrentDpi` 与该档的值，即可实时同步「当前档位 + 档位值」
（与参考驱动 Control HUB WEB 的 `mouseCfg.currentDpi` 同口径）。

```javascript
// 进入 DPI 页时开始监听（默认先读一次当前档），离开立即停止
await mouse.startDpiMonitor()

const off = mouse.onDpiChange(({ index, x, y, updatedAt }) => {
  console.log(index, x, y, updatedAt) // 当前档位（0 起）+ 该档 X/Y
})

// 也可以随时单独回读当前档与该档的值
const detail = await mouse.getCurrentDpiDetail() // { index, x, y, maxDpiStage }

off()
await mouse.stopDpiMonitor()
```

- 同一条 `0x0A` 上报还带第 13/14 字节的按键行程，见下文「实时按键行程」；两个监听互不影响。
- 与参考驱动同口径：bit0 置位就回读 `CurrentDpi`（单包），读到新档位立即推送，档位值再补一包；只保留 50ms 合并下限，避免 bit0 常置位时刷爆读队列。
- 监听期间还有兜底轮询（`startDpiMonitor({ pollMs: 200 })`，默认 200ms，传 0 关闭）：固件切档后不发 bit0 也能同步。
- 监听读包固定 250ms 超时且不重试，丢包只等下一次上报 / 轮询，不会像普通命令那样 800ms 超时 + 重试堵住队列。
- 实时档位用到的读包（监听回读、DPI 列表刷新、写档后的回读校验）会以 `sendReport(..., { bypassInterval: true })` 豁免宿主应用的板级发送间隔——2.4G 未配置时默认 100ms/包，不豁免的话切一次档要排 200ms 以上、DPI 页刷新要 700ms 左右；写包仍严格按板级配置限速。

## 回报率

```javascript
await mouse.setReportRate(1000) // 支持 125 / 250 / 500 / 1000 / 2000 / 4000 / 8000
const { value, raw } = await mouse.getReportRate()
```

## 传感器与性能

```javascript
await mouse.setLOD(2)               // 档位含义随传感器：3395/3950: 1=1mm 2=2mm；3955: 1=0.7mm…5=1.5mm
await mouse.setDebounceTime(8)
await mouse.setMotionSync(1)
await mouse.setAngle(1)             // 直线修正
await mouse.setRipple(1)            // 波纹控制
await mouse.setPerformanceState(1)  // 火力全开
await mouse.setPerformanceTime(30)  // 单位 0.1s，30 = 3s
await mouse.setSensorMode(1)        // 0=LP, 1=HP
await mouse.setSensorFPS20K(0)
await mouse.setAngleTune(-5)        // -30 ~ 30
await mouse.setSleepTime(5)
```

读取：`getLOD()`、`getDebounceTime()`、`getMotionSync()`、`getAngle()`、`getRipple()`、`getPerformance()`、`getSensorMode()`、`getSensorFPS20K()`、`getAngleTune()`、`getSleepTime()`。

> 20K FPS、Sensor 模式等能力与回报率/有线模式相关；`getSensorFPS20K().supported` 为 `false` 表示设备不支持该配置。

## 滚轮 / BHOP

BHOP 时间的协议原始值单位是 10ms，`0` 表示关闭；驱动里的 100 / 300 / 1000ms 对应 `10 / 30 / 100`。

```javascript
const bhop = await mouse.getWheelBHOPTime() // { value, supported }
await mouse.setWheelBHOPTime(10)            // 100ms

await mouse.setWheelDebounceTime(50)        // 滚轮防抖 10~100ms
await mouse.setDebounceReleaseTime(10)      // 抬起防抖 0~30ms
```

## 按键功能

```javascript
const { list } = await mouse.getKeyFunctions(8)
console.log(list[0]) // { index, type, typeHex, param, paramHex, dpi, valid }

await mouse.setKeyFunction(0, 1, 0x0100)   // 左键 = 鼠标左键
await mouse.setKeyFunction(1, 10, 1600)   // DPI 锁：按 1600 实际 DPI 编码
```

按键功能表存放在 EEPROM `0x60 + index * 4`，每键 4 字节 `[type, paramHi, paramLo, crc]`。常用 `type`：`0` 禁用、`1` 鼠标键、`2` DPI 切换、`4` 火力键、`5` 快捷键、`6` 宏、`7` 回报率切换、`8` 灯光开关、`9` 配置切换、`10` DPI 锁、`11` 上下滚轮。`MOUSE_V1_KEY_FUNCTION` 已导出上述常量。

## 飞轮与按键触发

```javascript
await mouse.setFlywheelState(1) // 0=滚轮 1=飞轮
await mouse.setFlywheelParams({ maxSpeed: 2, maxSpeedTime: 2, reduceSpeed: 2 })

await mouse.setButtonTrigger(0, 3)                       // 左键触发点 0~19（20 档，数值越大触发越深）
await mouse.setButtonFastTrigger(0, 1, 2)                // 左键快速触发开，power 1~10（每档 -25；state=0 只关 bit7，power 仍保留）
await mouse.setButtonTactileFeedback(0, 1, 4)            // 左键触觉反馈：sound=1，强度 0~9（固件档位；网页 1~10 档 = 固件 0~9）
const trigger = await mouse.getButtonTrigger(0)
```

## 实时按键行程（0x0A 上报）

设备会主动上报 `0x0A`（StatusChanged）：第 5/6 字节是状态位掩码，第 13/14 字节是左右键当前行程
（bit7 为符号位，`& 0x7f` 后取 0~100，与参考驱动 Control HUB WEB 的
`mouseCfg.trigger.left/right.currentRoute` 同口径）。监听这条上报即可实时拿到按键行程，不需要下发命令。

```javascript
// 进入触发点 / 快速触发页时开始监听，离开立即停止（避免空转回调）
await mouse.startKeyTravelMonitor()

// 每次 0x0A 上报触发一次；高回报率设备很密集，页面侧请按帧合并后再渲染
const off = mouse.onKeyTravel(({ left, right, max, updatedAt }) => {
  console.log(left, right, max, updatedAt) // 0~100 / 0~100 / 100 / 时间戳
})

// 也可以随时读最新值；active 为 false 表示当前没在监听
const travel = await mouse.getKeyTravelStatus()

off()
await mouse.stopKeyTravelMonitor()
```

- 校准模式（`startMagneticCalibration`）下同一份上报的 13/14 字节是校准行程，行程监听与校准监听互不影响。
- 触发点页的刻度尺即按 `floor(行程 × 档位上限 ÷ 100)` 把实时行程换算成档位点亮刻度。

## 校准（0x2E）

```javascript
await mouse.startMagneticCalibration({ type: 0, key: 3 }) // type: 0=霍尔 1=霍尔按键 2=电感轴 3=马达；key: 1=左键 2=右键 3=左右
const status = await mouse.getMagneticCalibrationStatus()   // { active, left: { currentRoute, pressCalCompleted, releaseCalCompleted }, right: {...} }
await mouse.stopMagneticCalibration()                      // 结束校准模式
```

`0x2E` 是模式命令：多数固件不回 ack，校准进度 / 完成标记只从 `0x0A` 上报读。SDK 只发一次包、短超时等结果，
超时按「固件不回 ack」处理（不会重发，避免马达校准被同一条命令重复触发而起振两次）；
同一轮校准已经开始 / 已经结束时，重复的 `startMagneticCalibration` / `stopMagneticCalibration` 调用也不会再发包。
马达校准（`type: 3`）由固件自动执行，`0x0A` 里的按键行程不参与马达校准的完成判断；
它也**不需要停止包**：`stopMagneticCalibration()` 对这一类型只收本地状态、不发 `0x2E`
（多补一条模式命令会让马达再起振一次，听感上是「震动两次」）。
只有设备明确回「不支持」时才会抛 `DEVICE_COMMAND_UNSUPPORTED`。

## 单键转身 / 游戏 ID / 按键手感

单键转身存放在 EEPROM `0xC3` 起 5 字节：`[0..1]` 为方向（bit15）+ 次数（15bit，100~6000），`[2..3]` 为时间（100~1000ms），`[4]` 为校验；游戏 ID、马达波形（按键手感）共用 `0xC8` 起 5 字节块。

```javascript
const turn = await mouse.getSingleButtonTurnAround() // { supported, direction, count, time }
await mouse.setSingleButtonTurnAround({ direction: 1, count: 1000, time: 200 })
await mouse.setSingleButtonTurnAroundCount(1500)     // 只改次数，其余沿用设备值

const game = await mouse.getGameId()                 // { supported, gameId, motorIndex }
await mouse.setGameId(7)                             // 保留马达波形
await mouse.setMotorIndex(3)                         // 保留游戏 ID

// 按键手感：0x38 逐个读波形名称（最多 10 个），索引写 0xC9
const feel = await mouse.getMotorWaveform() // { supported, motorIndex, maxMotorWaveform, names }
await mouse.setMotorWaveformIndex(1)        // 0 = names[0]（如「柔和」），1 = names[1]（如「清脆」）
```

按键操作打包位（EEPROM `0x08`）除左右键外还有按键类型与组合键切换 DPI：

```javascript
await mouse.setKeyOperation({ leftKeyOperation: 1, keyType: 1, comboSwitchDPI: 1 })
const op = await mouse.getKeyOperation() // { leftKeyOperation, rightKeyOperation, keyType, comboSwitchDPI, raw }
```

## 虚拟中心 / 动态灵敏度

```javascript
const center = await mouse.getVirtualCenter() // { supported, state, location, anyState, x, y }
await mouse.setVirtualCenterState(1)          // 0x1B48
await mouse.setVirtualCenterLocation(120)     // 0x1B4A
await mouse.setAnyVirtualCenterState(1)       // 0x1B50
await mouse.setAnyVirtualCenterLocation(10, 20)

const dynamic = await mouse.getDynamicSensitivity() // { supported, state, mode, points: [{ rate, speed }] }
await mouse.setDynamicSensitivityState(1)           // 0x1B30
await mouse.setDynamicSensitivityMode(2)            // 0x1B32
await mouse.setDynamicSensitivityPoint(0, 1.5, 10)  // 0x1B34 + index*4：倍率 0.10~6.00、平滑速度
await mouse.setDynamicSensitivity({ state: 1, points: [{ rate: 1, speed: 0 }] })
```

> 这些块都用「字节累加 == 0x55」判断是否已写入；`supported` 为 `false` 时字段返回 0。动态灵敏度点共 5 个，读取时需 5 个点校验全部通过才返回 `points`。

## 灯光

```javascript
await mouse.setDpiLightMode(1)        // DPI 指示灯：0=关 1=常亮 2=呼吸
await mouse.setDpiLightBrightness(5)  // 1~10
await mouse.setDpiLightSpeed(3)       // 1~5
await mouse.setDpiLightOff()

await mouse.setLightMode(1)           // 装饰灯模式
await mouse.setLightColor('#00ff00')
await mouse.setLightSpeed(3)          // 0~9
await mouse.setLightBrightness(5)     // 0~9
await mouse.setMovingOffState(1)      // 移动时关闭装饰灯
```

## 原始 EEPROM / 命令

```javascript
const flash = await mouse.getFlash(0x00, 16)   // 按 10 字节分包读取
await mouse.setFlash(0x00, [0x08, 0x4d])       // 按 10 字节分包写入

// 发送任意 V1 命令（payload 最多 10 字节）
const result = await mouse.sendCommand(0x03, [], { address: 0 })
console.log(result.response)
```

- `sendCommand(command, payload, { address, channel, timeoutMs, retries })` 返回 `{ request, response, payload }`，便于调试未封装的命令。
- 单条命令默认超时 800ms，超时重试 1 次，可通过构造参数 `timeoutMs` / `retries` 调整。

## TypeScript

```typescript
import { ServiceMouseV1, type MouseV1Config, type MouseV1DpiStage } from 'wvke-sdk'

const mouse = new ServiceMouseV1({ sensorType: '3395' })
const config: MouseV1Config = (await mouse.getMouseConfig()).config
const stages: MouseV1DpiStage[] = (await mouse.getDpiList()).list
```
