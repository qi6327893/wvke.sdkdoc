# 性能设置

## 回报率

鼠标协议没有「读取回报率列表」命令，`getRateOfReturnList()` 返回空数组，宿主应使用主题 `BoardID.ratesUsb` / `ratesWireless` 提供可选档位与文案。SDK 的标准换算顺序为 raw 档位递增 = Hz 递增：

| raw 档位 `value` | Hz | `key` |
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

`setRateOfReturn(value)` 同时接受 raw 档位、Hz 数值与 Hz 字符串，返回的 `value` 始终是设备 raw 档位：

```javascript
await mouse.setRateOfReturn(3);        // raw 档位
await mouse.setRateOfReturn(1000);     // Hz 数值
await mouse.setRateOfReturn('1000Hz'); // Hz 字符串
await mouse.setRateOfReturn('2KHz');   // 也支持 KHz
// { code: 0, value: 3, key: '1000Hz', hz: 1000 }
```

## 抬升高度（LOD）

`getLiftOffDistance()` / `setLiftOffDistance(value)` 读写的是设备档位：`0` = 低，`1` = 高。驱动模板通常把 `1.0mm` 映射为 `0`、`2.0mm` 及以上映射为 `1`。

```javascript
const liftOff = await mouse.getLiftOffDistance();
// { code: 0, value: 0 }

await mouse.setLiftOffDistance(1);
// { code: 0, value: 1 }
```

## 设备休眠档位

`getDeviceSleep()` / `setDeviceSleep(value)` 对应主题 `BoardID.sleeps[]` 的 `index`（0 通常为关闭，1 为 2min 等），与 `getLightingSleepTime()` 的分钟值不同：

```javascript
const sleep = await mouse.getDeviceSleep();
// { code: 0, value: 1 }

await mouse.setDeviceSleep(2);
// { code: 0, value: 2 }
```

## 电量

```javascript
const battery = await mouse.getBattery();
// { code: 0, level: 85, charging: true, isCharging: 1 }
```
