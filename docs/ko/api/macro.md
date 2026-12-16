# Macro

## Overview

A macro is a `type: "MACRO"` entry in a button custom layer: the layer only tells you **which button** carries a macro, while the recorded key sequence must be written to the device through the macro APIs below.

| Device | Read macro buttons | Write macro payload |
|--------|-------------------|---------------------|
| Linear / magnetic keyboard | `ServiceKeyboard.getKeyCustomLayer(layer)` | `ServiceKeyboard.setAdvancedKeyMacro(params)` |
| Mechanical keyboard | `ServiceKeyboardMK.getKeyCustomLayer(layer)` | `ServiceKeyboardMK.setAdvancedKeyMacro(params)` |
| Mouse | `ServiceMouse.getButtonCustomLayer(hids, layer)` | `ServiceMouse.setMacro(hid, records, options)` |

## Read Macro Buttons

`getKeyCustomLayer(layer)` returns the button configuration of a layer; entries with `type === 'MACRO'` are macro buttons.

```javascript
const result = await keyboard.getKeyCustomLayer(0x01);
const macroKeys = result.list.filter(item => item.type === 'MACRO');
```

Mouse buttons reuse the same custom-layer parser:

```javascript
// hids are the physical button HIDs from mouse.map.json; omit them to let the SDK read the default layout
const layer = await mouse.getButtonCustomLayer([0x01, 0x02, 0x04], 0);
const macroButtons = layer.list.filter(item => item.type === 'MACRO');
```

## Write a Macro

`records` is the recorded action list. Every item is `{ type, keyCode }`:

| type | keyCode | Meaning |
|------|---------|---------|
| `keydown` | keyboard VK code | keyboard press |
| `keyup` | keyboard VK code | keyboard release |
| `mousedown` | `1` left / `2` right / `4` middle | mouse button press |
| `mouseup` | `1` left / `2` right / `4` middle | mouse button release |
| `time` | milliseconds | delay |

```javascript
const records = [
  { type: 'keydown', keyCode: 65 },  // A down
  { type: 'time', keyCode: 50 },     // wait 50 ms
  { type: 'keyup', keyCode: 65 },    // A up
  { type: 'mousedown', keyCode: 1 }, // left button down
  { type: 'mouseup', keyCode: 1 },   // left button up
];

// Linear / magnetic keyboard
await keyboard.setAdvancedKeyMacro({ keyName: 'A', records, mode: 0, loop: 1, delay: 30 });

// Mechanical keyboard
await mechanicalKeyboard.setAdvancedKeyMacro({ keyName: 'A', records, mode: 0, loop: 1, delay: 30 });

// Mouse: write by the physical HID of the target button
await mouse.setMacro('0x04', records, { mode: 0, loop: 1, delay: 30 });
```

### Parameters

| Field | Type | Description | Required |
|-------|------|-------------|----------|
| keyName | string | Target key name (`A`, `Esc`, ...); `hid` / `keyHid` can be used instead. | keyboard: yes |
| hid | string \| number | Physical HID of the target mouse button (from `mouse.map.json`). | mouse: yes |
| records | array | Recorded actions, see the table above. | yes |
| mode | number | `0` = run `loop` times; any other value = repeat/loop. Default `0`. | no |
| loop | number | Repeat count (used when `mode` is `0`). Default `0`. | no |
| delay | number | Per-action delay in milliseconds. Default `0`. | no |

The result looks like:

```javascript
{ code: 0, keyName: 'A', hid: '0x04', mode: 6, workingMode: 6, journeyMode: 0,
  data: { mode: 0, loop: 1, delay: 30, recordCount: 5, packetCount: 1 } }
```

> Binding a button to the macro function itself can still be done with `setKeyConfig()` (keyboard) or `setButtonConfig()` (mouse), but the **macro payload (the recorded key sequence) must be written through the macro APIs above** — otherwise the device only gets an empty macro.

## Protocol Notes

Macro payloads are written with `SET_DEVICE_FUNCTION_MACRO_CMD` (`5C 00 20 FF 01 ...`), split into 56-byte packets with `[7] = 0x01` set on the last packet.

`MACRO_TYPE_CMD` sub commands:

| Sub command | Opcode | Description |
|-------------|--------|-------------|
| DELAY | `0x06` | delay |
| KEY_DOWN | `0x84` | keyboard press |
| KEY_UP | `0x04` | keyboard release |
| MOUSE_DOWN | `0x81` | mouse button press |
| MOUSE_UP | `0x01` | mouse button release |
| MOUSE_X | `0x85` | mouse X movement |
| MOUSE_Y | `0x05` | mouse Y movement |
