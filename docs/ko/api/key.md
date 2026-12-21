# Key Functions

## Overview

This section describes the current SDK APIs related to key layout and per-key configuration.

## Get Keyboard Default Key Layout

ServiceKeyboard.getDefaultKeyLayout(options?)

Brief: Reads the firmware default key layout, auto-detects the physical layout (US / UK / KR / JP / BR) from the reported HID usage codes, and applies the matching keycap map.

### Parameters

| Field | Type | Description | Required |
|------|------|------|----------|
| options.layout | string | Layout mode. `auto` (default, auto-detect), `us`, `uk`, `kr`, `jp`, `br`; locale codes such as `en-US` / `en-GB` / `ko-KR` / `ja-JP` / `pt-BR` are also accepted. Passing a concrete layout skips detection | No |
| options.language | string | Legacy alias of `options.layout`; `default` means `auto` | No |
| options.keyMap | object | Custom key map `{ KEYMAP: [...] }`. When supplied it is used as-is and the built-in layout keycaps are not applied | No |

### Returns

- `code`: `0` on success
- `layout`: 6×21 key objects (`key_name` / `name` / `hid`) already labelled with the detected layout keycaps
- `matrix`: raw HID matrix reported by the device (6 rows)
- `language`: legacy option echo (default `default`)
- `keyboardLayout`: detection result
  - `code`: `us` / `uk` / `kr` / `jp` / `br`
  - `name` / `label` / `locale` / `standard`: layout names and locale, for example `UK` / `UK (ISO)` / `en-GB` / `ISO`
  - `detected`: `false` when no signature was found and the result fell back to US
  - `source`: `auto` (detected) / `option` (caller-specified) / `fallback` (US fallback)
  - `confidence`: `high` / `medium` / `low`
  - `signals`: matched HID usage codes, for example `[{ "hid": "0x32", "name": "Keyboard Non-US # and ~" }]`

### Detection rules

| Layout | Signature |
|------|----------|
| JP (JIS) | `0x87` / `0x88` / `0x89` / `0x8A` / `0x8B`; or `0x87` + `0x90` / `0x91` |
| KR (KS) | `0x90` / `0x91` (한/영, 한자) without JIS-only usages |
| BR (ABNT2) | `0x87` (/ ?), `0x85` (keypad comma), `0x64` without `0x32` |
| UK (ISO) | `0x32` (Non-US # ~), `0x64` (Non-US \ \|) |
| US (ANSI) | none of the above, with `0x31` (\ \|) present |

> If the firmware reports non-US layouts with plain US usages (no signature keys in the matrix), detection falls back to US; pass `options.layout` explicitly in that case. The debug tool's layout panel shows the detected layout and how it was determined.

### Example

```javascript
const result = await ServiceKeyboard.getDefaultKeyLayout();
console.log('Default key layout:', result.layout);
console.log('Current layout:', result.keyboardLayout.code, result.keyboardLayout.label);

// Force a layout (skips auto-detection)
const jp = await ServiceKeyboard.getDefaultKeyLayout({ layout: 'jp' });
```

## Get Key Custom Layer

ServiceKeyboard.getKeyCustomLayer(layer, options?)

Brief: Gets the custom-function mapping of keys for the specified layer. Currently supports the base layer, FN1, FN2, and FN3 layers.

### Parameters

| Field | Type | Description | Required |
|------|------|------|----------|
| layer | number | Layer value. Base layer: `0x00`, FN1 layer: `0x01`, FN2 layer: `0x02`, FN3 layer: `0x03` | Yes |
| options | object | Optional image asset options. Use `includeImages: false` to return empty image fields; use `verifyImages: true` only when the SDK should request image assets to verify accessibility | No |

### Returns

- Overall type: `Promise<{ code: number, layer: number, list: Array<{ hid: string, type: string, name: string, content: string, image: string, fn_code?: string }>, layout: any[] }>`
- Description: Returns the custom-function list for the specified layer together with the current key layout mapping. `image` is the icon resource URL for the custom function; if no icon is available for an item or `{ includeImages: false }` is passed, this field is an empty string. By default, the SDK only returns URLs and does not proactively load images; it requests image assets only when `{ verifyImages: true }` is passed.

### Example

```javascript
const result = await ServiceKeyboard.getKeyCustomLayer(0x00);
console.log('Base layer custom functions:', result);

const resultWithoutImages = await ServiceKeyboard.getKeyCustomLayer(0x00, {
	includeImages: false,
});
```

## Get Custom Hotkey CODE

ServiceKeyboard.getHotKeyCodeCustom(hotKey)

Brief: Gets the protocol CODE from a custom hotkey combination. This API is a client-side helper and supports one or multiple modifier keys.

### Parameters

| Field | Type | Description | Required |
|------|------|------|----------|
| hotKey | string | Hotkey combination, such as `Ctrl+C`, `Ctrl+Shift+S`, or `Ctrl+Alt+Delete`. Supported modifiers are `Ctrl`, `Shift`, `Alt`, and `Win` | Yes |

### Returns

- Overall type: `Promise<{ code: number, hotKey: string, keyName: string, modifiers: string[], shortcutCode: string, id: number, commandType: number, key: string, modifier: string, config: { id: string, type: string } }>`
- Description: `shortcutCode` is the displayable protocol CODE such as `0x06,0x61`; `id` is the numeric HID value for the normal key; `commandType` is the hotkey modifier protocol value; `config` can be passed directly as the third parameter of `setKeyConfig`.

### Example

```javascript
const hotKeyCode = await ServiceKeyboard.getHotKeyCodeCustom('Ctrl+Alt+Delete');
console.log('Custom hotkey CODE:', hotKeyCode.shortcutCode);
await ServiceKeyboard.setKeyConfig('A', '0x00', hotKeyCode.config);
```

## Set Key Config

ServiceKeyboard.setKeyConfig(keyName, layer, config)

Brief: Sets the function configuration for a specific key on a specific layer.

### Parameters

| Field | Type | Description | Required |
|------|------|------|----------|
| keyName | string | Key name, for example `A`, `B`, `Esc`, or `Space`. The SDK resolves the HID from the key name automatically | Yes |
| layer | number | Layer value. Base layer: `0x00`, FN1 layer: `0x01`, FN2 layer: `0x02`, FN3 layer: `0x03` | Yes |
| config | object | Key configuration object. `config.id` is the concrete function value and `config.type` is the modifier of that value. Refer to the protocol table for specific function description values | Yes |

### Returns

- Overall type: `Promise<any>`
- Description: Returns the applied key configuration result.

### Example

```javascript
const result = await ServiceKeyboard.setKeyConfig('A', 0x00, {
	id: 0x05,
	type: 0x00
});
console.log('Set key result:', result);
```