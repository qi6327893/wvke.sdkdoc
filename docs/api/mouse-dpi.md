# DPI设置

0x5C 鼠标的 DPI 按「一档一包」读写：每个档位返回 `{ index, x, y, isCur, isActive }`，写入后会回读目标档位并校验 X/Y。

## 读取全部 DPI 档位

`getDpiList(options?)` 按 `slotCount` 逐档读取；默认 `slotCount = 5`、`delayMs = 100`（档间间隔）。某档位设备无回包时记录日志并继续读取后续档位，结果里只包含有响应的档位。

```javascript
const result = await mouse.getDpiList({ slotCount: 5, delayMs: 80 });
console.log(result.list);
```

返回示例：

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

兼容接口 `getDPIList(options?)` 返回 `{ code, list: [x...], detail: [...] }`，其中 `list` 只有 X 值。

## 获取当前 DPI

```javascript
const current = await mouse.getDPI();
// { code: 0, value: 1600, detail: { index: 2, x: 1600, y: 1600, isCur: 1, isActive: 1 } }
```

## 设置 DPI（X=Y）

`setDPI(value, index = 0)` 写入指定档位并置为当前档，等待 100ms 后回读校验；回读 X/Y 与请求不一致时抛错。`isCur` / `isActive` 由固件差异较大，写入确认只以 X/Y 为准。

```javascript
await mouse.setDPI(1600, 2);
// { code: 0, index: 2, x: 1600, y: 1600 }
```

## 设置独立 X / Y

```javascript
await mouse.setDPIXY(1, 800, 1200);
// { code: 0, index: 1, x: 800, y: 1200 }
```

## 读取 / 切换当前档位

```javascript
const stage = await mouse.getCurrentDpiStage({ slotCount: 5, delayMs: 80 });
// { code: 0, value: 2 }；设备未上报 isCur 时返回 { code: 0, value: -1 }

await mouse.setCurrentDpiStage(1); // 读取第 1 档当前值后重写为当前档
// { code: 0, value: 1 }
```

> `setMaxDpiStage()`、`setDPIColor()`、`startDpiMonitor()` / `onDpiChange()` / `stopDpiMonitor()` 等 EEPROM 档位能力属于线性鼠标 V1 协议，见 [线性鼠标（V1）](./mouse-v1.md)。0x5C 鼠标设备侧的 DPI 键切换通过全局上报通知宿主。
