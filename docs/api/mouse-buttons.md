# 按键映射

鼠标的物理按键定义来自 SDK 内置的 `mouse.map.json`：左键 `0x01`、右键 `0x02`、中键 `0x04`、前进键 `0x10`、后退键 `0x08`。

## 获取物理按键映射

```javascript
const mapping = await mouse.getButtonMapping();
console.log(mapping);
```

返回示例：

```json
{
  "code": 0,
  "list": [
    { "name": "左键", "task": "leftKey", "value": "leftKey", "hid": "0x01" },
    { "name": "右键", "task": "rightKey", "value": "rightKey", "hid": "0x02" },
    { "name": "中键", "task": "middleKey", "value": "middleKey", "hid": "0x04" },
    { "name": "前进键", "task": "forwardKey", "value": "forwardKey", "hid": "0x10" },
    { "name": "后退键", "task": "backKey", "value": "backKey", "hid": "0x08" }
  ],
  "mapping": { "leftKey": "0x01", "rightKey": "0x02", "middleKey": "0x04", "forwardKey": "0x10", "backKey": "0x08" },
  "left": "0x01",
  "right": "0x02",
  "middle": "0x04",
  "dpi": "",
  "forward": "0x10",
  "backward": "0x08"
}
```

## 设置按键映射

`setButtonMapping` 支持两种形态：

```javascript
// 形态一：按物理 HID 写单个按键（等价于 setButtonConfig）
await mouse.setButtonMapping('0x04', { id: '0x06', type: '0x61' });

// 形态二：按 mouse.map.json 的 value 批量写入
await mouse.setButtonMapping({
  backKey: { id: '0x06', type: '0x61' },
  forwardKey: { id: '0x07', type: '0x00' }
});
// { code: 0, applied: true, count: 2, results: [...] }
```

未知按键名会抛错。

## 读取自定义层

`getButtonCustomLayer(hids?, layer = 0)` 返回 `raw` 与格式化的 `list` / `entries`，默认功能按键会被过滤。

- `hids` 可显式传入物理 HID 顺序；留空时先读取默认键位矩阵，失败则回退 `mouse.map.json` 的 5 个按键 HID。
- `layer`：`0x00` 基础层，`0x01` FN1 层。
- 返回的 `entries[].hid` 可直接用于 `setButtonConfig` / `resetButton`。

```javascript
const layer = await mouse.getButtonCustomLayer(['0x01', '0x02', '0x04', '0x08', '0x10'], 0);
console.log(layer.entries);
```

## 写入单个按键功能

`setButtonConfig(hid, config, layer = 0)` 的 `config` 为 `{ id, type }`，支持十六进制字符串或数字。`type` 对应 `CUSTOM_BUTTON_COMMAND_TYPE_CMD`：

| type | 含义 |
| --- | --- |
| `0x00` | 普通键盘按键（`id` 为 `keyboard.map.json` 中的 HID，如 `0x04` = A） |
| `0x10` / `0x11` / `0x12` | 媒体 / 系统功能（`id` 为 `fn.map.json` 功能码） |
| `0x60` + 修饰位 | HOTKEY（`id` 为按键 HID，`type` 低 4 位为 Ctrl/Shift/Alt/Win） |
| `0x70` | 鼠标功能（`id` 为 `fn.map.json` 中 MOUSE 功能码） |
| `0xE0` | 宏功能 |
| `0xF0` / `0xF1` | 系统功能 |

```javascript
await mouse.setButtonConfig('0x04', { id: '0x06', type: '0x61' }); // 中键绑定 Ctrl+C
// { code: 0, hid: '0x04', layer: 0, config: { id: '0x06', type: '0x61' } }
```

## 编码快捷键

`getButtonHotKeyCode('Ctrl+C')` 把快捷键字符串解析为 `setButtonConfig` 需要的 `{ id, type }`：

```javascript
const hot = await mouse.getButtonHotKeyCode('Ctrl+C');
await mouse.setButtonConfig('0x04', hot.config);
// hot.config = { id: 6, type: 97 }（0x06 / 0x61）
```

## 写入宏

`setMacro(hid, records, options?)` 把录制的动作序列分包写入指定物理按键，不改变按键工作模式。`records` 每项为 `{ type, keyCode }`：

| type | keyCode | 说明 |
| --- | --- | --- |
| `keydown` / `keyup` | 键盘 VK 码（如 A = 65） | 键盘按下 / 抬起 |
| `mousedown` / `mouseup` | `1` 左键 / `2` 右键 / `4` 中键 | 鼠标按下 / 抬起 |
| `time` / `delay` | 毫秒数 | 延时 |

`options` 为 `{ mode, loop, delay }`，缺省按 `0` 处理。`mode` 执行方式（与键盘 `setAdvancedKeyMacro` 一致）：

| mode | 执行方式 | 说明 |
|------|----------|------|
| `0` | 点击执行（默认） | 每次点击执行 `loop` 次后结束，`loop` 需大于 0 |
| `1` | 点击重复执行，再次点击停止 | 重复循环执行，再次点击该宏按键时停止 |
| `2` | 按住重复执行，弹起立即停止 | 按住期间重复循环执行，松开立即停止 |

```javascript
const records = [
  { type: 'keydown', keyCode: 65 },
  { type: 'time', keyCode: 50 },
  { type: 'keyup', keyCode: 65 }
];
await mouse.setMacro('0x04', records, { mode: 0, loop: 0, delay: 0 });
// { code: 0, hid: '0x04', recordCount: 3, packetCount: 1 }
```

## 恢复默认按键

`resetButton(hid)` 把物理按键写回默认功能（写回自身 HID + `type: 0x00`）：

```javascript
await mouse.resetButton('0x02');
// { code: 0, hid: '0x02', isDefault: true, layer: 0, config: { id: '0x02', type: '0x00' } }
```
