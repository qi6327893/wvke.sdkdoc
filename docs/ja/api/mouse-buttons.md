# Button Mapping

Physical mouse buttons come from the built-in `mouse.map.json`: left `0x01`, right `0x02`, middle `0x04`, forward `0x10`, backward `0x08`.

## Get Physical Button Mapping

```javascript
const mapping = await mouse.getButtonMapping();
console.log(mapping);
```

Example response:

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

## Set Button Mapping

`setButtonMapping` supports two forms:

```javascript
// Form 1: write one button by physical HID (same as setButtonConfig)
await mouse.setButtonMapping('0x04', { id: '0x06', type: '0x61' });

// Form 2: batch write by mouse.map.json value
await mouse.setButtonMapping({
  backKey: { id: '0x06', type: '0x61' },
  forwardKey: { id: '0x07', type: '0x00' }
});
// { code: 0, applied: true, count: 2, results: [...] }
```

Unknown button names throw.

## Read the Custom Layer

`getButtonCustomLayer(hids?, layer = 0)` returns `raw` plus formatted `list` / `entries`; default-function buttons are filtered out.

- `hids` can be passed explicitly; when omitted the SDK reads the default key layout first and falls back to the five HIDs in `mouse.map.json`.
- `layer`: `0x00` base layer, `0x01` FN1 layer.
- `entries[].hid` can be passed directly to `setButtonConfig` / `resetButton`.

```javascript
const layer = await mouse.getButtonCustomLayer(['0x01', '0x02', '0x04', '0x08', '0x10'], 0);
console.log(layer.entries);
```

## Write One Button Function

`setButtonConfig(hid, config, layer = 0)` takes `config` as `{ id, type }` with hex strings or numbers. `type` follows `CUSTOM_BUTTON_COMMAND_TYPE_CMD`:

| type | Meaning |
| --- | --- |
| `0x00` | Normal keyboard key (`id` is the HID from `keyboard.map.json`, e.g. `0x04` = A) |
| `0x10` / `0x11` / `0x12` | Media / system function (`id` is the function code in `fn.map.json`) |
| `0x60` + modifier bits | HOTKEY (`id` is the key HID; low nibble of `type` is Ctrl/Shift/Alt/Win) |
| `0x70` | Mouse function (`id` is the MOUSE function code in `fn.map.json`) |
| `0xE0` | Macro |
| `0xF0` / `0xF1` | System function |

```javascript
await mouse.setButtonConfig('0x04', { id: '0x06', type: '0x61' }); // middle button -> Ctrl+C
// { code: 0, hid: '0x04', layer: 0, config: { id: '0x06', type: '0x61' } }
```

## Encode a Hotkey

`getButtonHotKeyCode('Ctrl+C')` parses a hotkey string into `{ id, type }` for `setButtonConfig`:

```javascript
const hot = await mouse.getButtonHotKeyCode('Ctrl+C');
await mouse.setButtonConfig('0x04', hot.config);
// hot.config = { id: 6, type: 97 } (0x06 / 0x61)
```

## Write a Macro

`setMacro(hid, records, options?)` writes recorded actions to the physical button in packets without changing the button working mode. Each entry in `records` is `{ type, keyCode }`:

| type | keyCode | Meaning |
| --- | --- | --- |
| `keydown` / `keyup` | keyboard VK code (e.g. A = 65) | key press / release |
| `mousedown` / `mouseup` | `1` left / `2` right / `4` middle | mouse press / release |
| `time` / `delay` | milliseconds | delay |

`options` is `{ mode, loop, delay }`; missing values are treated as `0`. `mode` execution mode (same as keyboard `setAdvancedKeyMacro`):

| mode | Execution Mode | Description |
|------|----------------|-------------|
| `0` | Click to execute (default) | Execute `loop` times per click, then stop; `loop` must be greater than 0 |
| `1` | Click to repeat, click again to stop | Repeat until the macro button is clicked again |
| `2` | Hold to repeat, release to stop immediately | Repeat while held and stop immediately on release |

```javascript
const records = [
  { type: 'keydown', keyCode: 65 },
  { type: 'time', keyCode: 50 },
  { type: 'keyup', keyCode: 65 }
];
await mouse.setMacro('0x04', records, { mode: 0, loop: 0, delay: 0 });
// { code: 0, hid: '0x04', recordCount: 3, packetCount: 1 }
```

## Restore the Default Function

`resetButton(hid)` writes the default function back to a physical button (own HID + `type: 0x00`):

```javascript
await mouse.resetButton('0x02');
// { code: 0, hid: '0x02', isDefault: true, layer: 0, config: { id: '0x02', type: '0x00' } }
```