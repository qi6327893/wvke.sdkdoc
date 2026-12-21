# Global Features

`ServiceMouse` targets 0x5C-protocol mechanical mice (HID usagePage `0xFFA0` / usage `0x01`). It shares the command layer with `ServiceKeyboard`, so device management, profile slots, system settings, shortcut website, serial number, battery, sleep and factory reset can be called directly on a `ServiceMouse` instance.

> Linear mice that use the 0x08 protocol (ReportId `0x08` / 16-byte packets) use `ServiceMouseV1` instead. See [Linear Mouse (V1)](/en/api/mouse-v1).

## Get Authorized Devices

`getDevices()` only reads devices already authorized by the browser (`navigator.hid.getDevices()`) and does not open the picker. It resolves to `{ code, devices }`, where `devices[].type` is `mouse`.

```javascript
import { ServiceMouse } from 'wvke-sdk';

const mouse = new ServiceMouse();
const { code, devices } = await mouse.getDevices();

if (code !== 0 || devices.length === 0) {
  throw new Error('No authorized mouse devices found');
}

console.log(devices);
```

Example response:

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

Call `requestDevices(configs?)` for first-time authorization, where `configs` is `[{ vendorId, productId, usagePage, usage }]`. Its return shape matches `getDevices()`.

## Initialize a Device

`init(deviceId?, options?)` accepts the `id` returned by `getDevices()` or `0xVID:0xPID`. When `deviceId` is omitted, the first authorized device matching `usagePage` is selected.

```javascript
await mouse.init(devices[0].id);
// or specify by VID:PID; omit to use the first authorized device
// await mouse.init('0x1CAA:0x0806');
// await mouse.init();
```

When the host application has already authorized and opened the HID device, bind the handle directly (it does not re-open the device or show a picker):

```javascript
await mouse.bindDevice(hidDevice);
```

## Device Information

```javascript
const info = await mouse.getDevicesInfo();
console.log(info);
```

Example response:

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

## Profile Slot

```javascript
const current = await mouse.getConfig(); // { code: 0, configName: 'Config1', value: 1 }
await mouse.setConfig(2);                // { code: 0, configIndex: 2, current: { configName: 'Config2', value: 2 } }
```

## System Type / WIN Key / Shortcut Site

```javascript
await mouse.getSystemType();      // { code: 0, key: 'WIN', value: 0 }
await mouse.setSystemType('MAC'); // 'WIN' or 'MAC'

await mouse.getWinKeyStatus();    // { code: 0, locked: false, value: 0 }
await mouse.setWinKeyLock(true);  // lock the WIN key (true/1); false/0 unlocks

await mouse.getSite();                       // { code: 0, site: 'https://www.wvke.top' }
await mouse.setSite('https://www.wvke.top'); // up to 57 ASCII characters
```

## Serial Number

```javascript
const sn = await mouse.getSn(20);       // { code: 0, sn: '...', length: 20 }
await mouse.setSn('WVKE20261219', 20);  // padded with 0x00
```

## Battery and Sleep

```javascript
const battery = await mouse.getBattery();
// { code: 0, level: 85, charging: true, isCharging: 1 }

const sleep = await mouse.getLightingSleepTime(); // minutes; 0 = never sleep
await mouse.setLightingSleepTime(10);             // device sleep timeout in minutes
```

The driver template's "device sleep level" (the index in theme `BoardID.sleeps[]`) is read/written by `getDeviceSleep()` / `setDeviceSleep()`, see [Performance Settings](./mouse-performance.md). `getLightingSleepTime()` / `setLightingSleepTime()` use minutes and are a different command.

## Factory Reset

```javascript
const result = await mouse.GFSRestore();
// { code: 0, success: true, message: 'Factory settings restored successfully' }
```

> Firmware upgrades for 0x5C mice use `ServiceFirmwareUpgrade`. The `appToBoot()` / `bootToApp()` / `upgrade()` methods on `ServiceMouse` are compatibility placeholders and do not perform an upgrade. For V1 linear mice use `ServiceMouseV1Upgrade`.