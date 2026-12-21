# DPI Settings

0x5C mice read and write DPI one slot per packet. Each slot returns `{ index, x, y, isCur, isActive }`; writes read the target slot back and verify X/Y.

## Read All DPI Slots

`getDpiList(options?)` reads slots one by one. Defaults are `slotCount = 5` and `delayMs = 100` (delay between slots). If a slot does not respond, the SDK logs a warning and continues; the result only contains responding slots.

```javascript
const result = await mouse.getDpiList({ slotCount: 5, delayMs: 80 });
console.log(result.list);
```

Example response:

```json
{
  "code": 0,
  "list": [
    { "index": 0, "x": 400, "y": 400, "isCur": 0, "isActive": 1 },
    { "index": 1, "x": 800, "y": 800, "isCur": 0, "isActive": 1 },
    { "index": 2, "x": 1600, "y": 1600, "isCur": 1, "isActive": 1 },
    { "index": 3, "x": 3200, "y": 3200, "isCur": 0, "isActive": 1 },
    { "index": 4, "x": 6400, "y": 6400, "isCur": 0, "isActive": 1 }
  ]
}
```

The compatibility API `getDPIList(options?)` returns `{ code, list: [x...], detail: [...] }`, where `list` only contains X values.

## Get Current DPI

```javascript
const current = await mouse.getDPI();
// { code: 0, value: 1600, detail: { index: 2, x: 1600, y: 1600, isCur: 1, isActive: 1 } }
```

## Set DPI (X=Y)

`setDPI(value, index = 0)` writes the specified slot, makes it current, waits 100 ms and reads it back. It throws when the readback X/Y differs from the request. `isCur` / `isActive` vary between firmwares and are only logged, not used as the success criterion.

```javascript
await mouse.setDPI(1600, 2);
// { code: 0, index: 2, x: 1600, y: 1600 }
```

## Set Independent X / Y

```javascript
await mouse.setDPIXY(1, 800, 1200);
// { code: 0, index: 1, x: 800, y: 1200 }
```

## Read / Switch Current Slot

```javascript
const stage = await mouse.getCurrentDpiStage({ slotCount: 5, delayMs: 80 });
// { code: 0, value: 2 }; returns { code: 0, value: -1 } when no slot reports isCur

await mouse.setCurrentDpiStage(1); // reads slot 1, then rewrites it as current
// { code: 0, value: 1 }
```

> `setMaxDpiStage()`, `setDPIColor()`, `startDpiMonitor()` / `onDpiChange()` / `stopDpiMonitor()` and other EEPROM stage features belong to the linear mouse V1 protocol, see [Linear Mouse (V1)](/en/api/mouse-v1). On 0x5C mice, DPI key switching on the device is reported through the global report listener.