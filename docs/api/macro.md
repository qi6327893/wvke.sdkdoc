# 宏

## 概述

宏是按键自定义层里 `type: "MACRO"` 的功能项：自定义层只表明**哪个按键**挂了宏，录制的按键序列则必须由下面的宏写入接口下发到设备。

| 设备 | 读取宏按键 | 写入宏内容 |
|------|-----------|-----------|
| 线性 / 磁轴键盘 | `ServiceKeyboard.getKeyCustomLayer(layer)` | `ServiceKeyboard.setAdvancedKeyMacro(params)` |
| 机械键盘 | `ServiceKeyboardMK.getKeyCustomLayer(layer)` | `ServiceKeyboardMK.setAdvancedKeyMacro(params)` |
| 鼠标 | `ServiceMouse.getButtonCustomLayer(hids, layer)` | `ServiceMouse.setMacro(hid, records, options)` |

## 读取宏按键

使用 `getKeyCustomLayer(layer)` 读取指定层级的按键配置，返回的 `list` 中 `type` 为 `"MACRO"` 的项即为宏按键。

```javascript
// 读取 FN1 层的所有按键配置
const result = await ServiceKeyboard.getKeyCustomLayer(0x01);

// 筛选宏按键
const macroKeys = result.list.filter(item => item.type === 'MACRO');
console.log('FN1 层宏按键:', macroKeys);
```

鼠标按键复用同一套自定义层解析：

```javascript
// hids 为 mouse.map.json 里的物理按键 HID 顺序，省略时 SDK 自动读取默认键位矩阵
const layer = await mouse.getButtonCustomLayer([0x01, 0x02, 0x04], 0);
const macroButtons = layer.list.filter(item => item.type === 'MACRO');
```

## 写入宏内容

`records` 是录制得到的动作列表，每个动作都是 `{ type, keyCode }`：

| type | keyCode | 说明 |
|------|---------|------|
| `keydown` | 键盘 VK 码 | 键盘按下 |
| `keyup` | 键盘 VK 码 | 键盘抬起 |
| `mousedown` | `1` 左键 / `2` 右键 / `4` 中键 | 鼠标按下 |
| `mouseup` | `1` 左键 / `2` 右键 / `4` 中键 | 鼠标抬起 |
| `time` | 毫秒数 | 延时 |

```javascript
const records = [
  { type: 'keydown', keyCode: 65 },  // A 按下
  { type: 'time', keyCode: 50 },     // 延时 50ms
  { type: 'keyup', keyCode: 65 },    // A 抬起
  { type: 'mousedown', keyCode: 1 }, // 左键按下
  { type: 'mouseup', keyCode: 1 },   // 左键抬起
];

// 线性 / 磁轴键盘
await keyboard.setAdvancedKeyMacro({ keyName: 'A', records, mode: 0, loop: 1, delay: 30 });

// 机械键盘
await mechanicalKeyboard.setAdvancedKeyMacro({ keyName: 'A', records, mode: 0, loop: 1, delay: 30 });

// 鼠标：按目标按键的物理 HID 写入
await mouse.setMacro('0x04', records, { mode: 0, loop: 1, delay: 30 });
```

### 参数说明

| 字段 | 类型 | 描述 | 是否必需 |
|------|------|------|----------|
| keyName | string | 目标按键名称，例如 `A`、`Esc`；也可改用 `hid` / `keyHid` 直接指定 HID。 | 键盘：是 |
| hid | string \| number | 目标鼠标按键的物理 HID（来自 `mouse.map.json`）。 | 鼠标：是 |
| records | array | 录制的动作列表，见上表。 | 是 |
| mode | number | 执行方式：`0` = 点击执行；`1` = 点击重复执行，再次点击停止；`2` = 按住重复执行，弹起立即停止。默认 `0`。 | 否 |
| loop | number | 执行次数（`mode` 为 `0` 时生效，需大于 0）。默认 `0`。 | 否 |
| delay | number | 动作间隔（毫秒，0-255）。默认 `0`。 | 否 |

### 执行方式

`mode` 决定宏被触发后如何执行，共 3 种（与驱动宏设置页的“设置执行方式”一致）：

| mode | 执行方式 | 执行行为 | loop |
|------|----------|----------|------|
| `0` | 点击执行（默认） | 每次按下宏键，把 `records` 完整执行 `loop` 次后结束。 | 生效，需大于 0 |
| `1` | 点击重复执行，再次点击停止 | 按下宏键后重复循环执行 `records`，再次按下同一个宏键时停止。 | 忽略 |
| `2` | 按住重复执行，弹起立即停止 | 按住宏键期间重复循环执行 `records`，松开（弹起）宏键立即停止。 | 忽略 |

```javascript
// mode 0：点击执行，每次按下执行 3 遍后结束
await keyboard.setAdvancedKeyMacro({ keyName: 'A', records, mode: 0, loop: 3, delay: 30 });

// mode 1：点击重复执行，再次点击停止
await keyboard.setAdvancedKeyMacro({ keyName: 'A', records, mode: 1 });

// mode 2：按住重复执行，弹起立即停止
await keyboard.setAdvancedKeyMacro({ keyName: 'A', records, mode: 2 });
```

`ServiceKeyboardMK.setAdvancedKeyMacro(params)` 与 `ServiceMouse.setMacro(hid, records, options)` 的 `mode` 取值和含义相同。

返回值形如：

```javascript
{ code: 0, keyName: 'A', hid: '0x04', mode: 6, workingMode: 6, journeyMode: 0,
  data: { mode: 0, loop: 1, delay: 30, recordCount: 5, packetCount: 1 } }
```

> 把某个按键绑定成宏功能本身仍可由 `setKeyConfig()`（键盘）或 `setButtonConfig()`（鼠标）完成，但**宏内容（录制的按键序列）必须通过上面的宏写入接口下发**，否则设备上只会得到一个空宏。

## 协议相关

宏内容使用 `SET_DEVICE_FUNCTION_MACRO_CMD`（`5C 00 20 FF 01 ...`）下发，数据按 56 字节分包，最后一包的 `[7]` 置 `0x01`。

宏类型子命令（`MACRO_TYPE_CMD`）包括：

| 子类型 | 指令 | 描述 |
|--------|------|------|
| DELAY | `0x06` | 延时 |
| KEY_DOWN | `0x84` | 按键按下 |
| KEY_UP | `0x04` | 按键抬起 |
| MOUSE_DOWN | `0x81` | 鼠标按下 |
| MOUSE_UP | `0x01` | 鼠标抬起 |
| MOUSE_X | `0x85` | 鼠标 X 轴移动 |
| MOUSE_Y | `0x05` | 鼠标 Y 轴移动 |