# 全局功能

`ServiceMouse` 面向 0x5C 协议的机械鼠标（HID usagePage `0xFFA0` / usage `0x01`），与 `ServiceKeyboard` 共用同一套命令层，因此设备管理、配置槽位、系统设置、快捷网站、SN、电量、休眠与恢复出厂等接口可直接在 `ServiceMouse` 实例上调用。

> 0x08 协议（ReportId `0x08` / 16 字节报文）的线性鼠标请使用 `ServiceMouseV1`，见 [线性鼠标（V1）](./mouse-v1.md)。

## 获取已授权设备

`getDevices()` 只读取浏览器已授权（`navigator.hid.getDevices()`）的设备，不会弹出授权窗口，返回 `{ code, devices }`；`devices[].type` 为 `mouse`。

```javascript
import { ServiceMouse } from 'wvke-sdk';

const mouse = new ServiceMouse();
const { code, devices } = await mouse.getDevices();

if (code !== 0 || devices.length === 0) {
  throw new Error('未找到已授权的鼠标设备');
}

console.log(devices);
```

返回示例：

```json
{
  "code": 0,
  "devices": [
    {
      "id": "7338:2054",
      "usage": 1,
      "usagePage": 65440,
      "vendorId": 7338,
      "productId": 2054,
      "productName": "Mechanical Mouse",
      "data": {},
      "type": "mouse"
    }
  ]
}
```

需要首次授权时调用 `requestDevices(configs?)`，`configs` 为 `[{ vendorId, productId, usagePage, usage }]`，返回结构与 `getDevices()` 相同。

## 初始化设备

`init(deviceId?, options?)` 支持传入 `getDevices()` 返回的 `id` 或 `0xVID:0xPID`；`deviceId` 留空时自动选择第一台符合 `usagePage` 的已授权设备。

```javascript
await mouse.init(devices[0].id);
// 或按 VID:PID 指定，留空取第一台已授权设备
// await mouse.init('0x1CAA:0x0806');
// await mouse.init();
```

宿主应用已自行完成 WebHID 授权与 `open()` 时，可以直接绑定句柄（不会重复打开设备，也不会弹授权框）：

```javascript
await mouse.bindDevice(hidDevice);
```

## 获取设备信息

```javascript
const info = await mouse.getDevicesInfo();
console.log(info);
```

返回示例：

```json
{
  "code": 0,
  "BoardID": 3145730,
  "FWsize": 0,
  "RunMode": 0,
  "SN": "54817806657765148212548",
  "Version": "1.0.1.0",
  "ConnectMode": 0,
  "RFVer": 0
}
```

## 配置槽位

```javascript
const current = await mouse.getConfig(); // { code: 0, configName: 'Config1', value: 1 }
await mouse.setConfig(2);                // { code: 0, configIndex: 2, current: { configName: 'Config2', value: 2 } }
```

## 系统类型 / WIN 键 / 快捷网站

```javascript
await mouse.getSystemType();     // { code: 0, key: 'WIN', value: 0 }
await mouse.setSystemType('MAC'); // 'WIN' 或 'MAC'

await mouse.getWinKeyStatus();   // { code: 0, locked: false, value: 0 }
await mouse.setWinKeyLock(true); // 锁定 WIN 键（true/1）；false/0 解锁

await mouse.getSite();                    // { code: 0, site: 'https://www.wvke.top' }
await mouse.setSite('https://www.wvke.top'); // 最多 57 个 ASCII 字符
```

## SN

```javascript
const sn = await mouse.getSn(20);        // { code: 0, sn: '...', length: 20 }
await mouse.setSn('WVKE20261219', 20);   // 不足长度以 0x00 填充
```

## 电量与休眠

```javascript
const battery = await mouse.getBattery();
// { code: 0, level: 85, charging: true, isCharging: 1 }

const sleep = await mouse.getLightingSleepTime(); // 分钟值，0 表示从不睡眠
await mouse.setLightingSleepTime(10);             // 设备休眠时间（分钟）
```

鼠标模板里的「设备休眠档位」（主题 `BoardID.sleeps[]` 的 index）由 `getDeviceSleep()` / `setDeviceSleep()` 读写，见 [性能设置](./mouse-performance.md)；`getLightingSleepTime()` / `setLightingSleepTime()` 使用分钟值，两者不是同一条命令。

## 恢复出厂设置

```javascript
const result = await mouse.GFSRestore();
// { code: 0, success: true, message: 'Factory settings restored successfully' }
```

> 0x5C 鼠标的固件升级由 `ServiceFirmwareUpgrade` 负责；`ServiceMouse` 上的 `appToBoot()` / `bootToApp()` / `upgrade()` 仅为兼容占位，不会执行升级。线性鼠标 V1 请使用 `ServiceMouseV1Upgrade`。
