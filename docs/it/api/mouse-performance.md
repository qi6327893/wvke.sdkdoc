# Performance Settings

## Polling Rate

The mouse protocol has no "read polling rate list" command, so `getRateOfReturnList()` returns an empty array. Hosts should use the theme's `BoardID.ratesUsb` / `ratesWireless` for available options and labels. The SDK's standard mapping is raw slot increasing = Hz increasing:

| raw slot `value` | Hz | `key` |
| --- | --- | --- |
| `0` | 125 | `125Hz` |
| `1` | 250 | `250Hz` |
| `2` | 500 | `500Hz` |
| `3` | 1000 | `1000Hz` |
| `4` | 2000 | `2000Hz` |
| `5` | 4000 | `4000Hz` |
| `6` | 8000 | `8000Hz` |

```javascript
const rateList = await mouse.getRateOfReturnList();
// { code: 0, list: [] }

const current = await mouse.getRateOfReturn();
// { code: 0, value: 3, key: '1000Hz', hz: 1000 }
```

`setRateOfReturn(value)` accepts a raw slot, an Hz number or an Hz string. The returned `value` is always the device raw slot:

```javascript
await mouse.setRateOfReturn(3);        // raw slot
await mouse.setRateOfReturn(1000);     // Hz number
await mouse.setRateOfReturn('1000Hz'); // Hz string
await mouse.setRateOfReturn('2KHz');   // KHz is also supported
// { code: 0, value: 3, key: '1000Hz', hz: 1000 }
```

## Lift-off Distance (LOD)

`getLiftOffDistance()` / `setLiftOffDistance(value)` use the device level: `0` = low, `1` = high. Driver templates usually map `1.0 mm` to `0` and `2.0 mm` or higher to `1`.

```javascript
const liftOff = await mouse.getLiftOffDistance();
// { code: 0, value: 0 }

await mouse.setLiftOffDistance(1);
// { code: 0, value: 1 }
```

## Device Sleep Level

`getDeviceSleep()` / `setDeviceSleep(value)` map to the `index` in theme `BoardID.sleeps[]` (0 is usually off, 1 is 2 min, etc.). This is not the same as the minutes value in `getLightingSleepTime()`:

```javascript
const sleep = await mouse.getDeviceSleep();
// { code: 0, value: 1 }

await mouse.setDeviceSleep(2);
// { code: 0, value: 2 }
```

## Battery

```javascript
const battery = await mouse.getBattery();
// { code: 0, level: 85, charging: true, isCharging: 1 }
```
