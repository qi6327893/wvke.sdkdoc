# Switch Related Functions

## Overview

This page matches the Switch Related Functions category from the SDK debug page. These methods focus on identifying the current switch used by each key and assigning a target switch to a specific key.

Current APIs in this category:

- `ServiceKeyboard.getAxisDetails()`
- `ServiceKeyboard.setKeyCustomAxis(params)`

## Get Keyboard Switch Details

ServiceKeyboard.getAxisDetails()

Brief: Returns the current switch metadata used by every key on the keyboard.

### Returns

- Overall type: `Promise<{ code: number, total: number, list: Array<...>, details: Array<...>, layout: Array<Array<...>> }>`

- Notes:

- `list` is the base dataset.
- `details` is suitable for tables.
- `layout` is suitable for keyboard-map rendering.
- When assets are available, switch entries may include `images.icon / z_b / z_y`.
- Custom switches (written by `setKeyCustomAxis` with `custom: true`) are reported as `axis: 255`, `brand: "Custom"`, and `name: "自定义轴体"`.

### Example

```javascript
const axisDetails = await ServiceKeyboard.getAxisDetails();
console.log('Keyboard switch details:', axisDetails.details);
```

## Set Custom Switch For Key

ServiceKeyboard.setKeyCustomAxis(params)

Brief: Assigns a target switch model to one or more keys (batch supported), optionally including max travel and coefficient values.

### Parameters

**Batch mode (recommended)** — pass a `keys` array:

| Field | Type | Description | Required |
|------|------|------|----------|
| keys | Array\<{ keyName: string, hid?: string }\> | Array of key objects, each with `keyName` (e.g. `A`) and optional `hid` | Yes |
| axis | number | Switch index applied to items without their own `axis` | Yes |
| axisRangeMax | number | Maximum switch travel | Yes |
| axisCoefficient | number | Switch coefficient | Yes |
| custom | boolean | Custom switch (not present in the switch library): when `true`, the fixed switch number 255 is used and `axis` is ignored | No |

Each item in `keys` may override `axis` / `axisRangeMax` / `axisCoefficient` / `custom` individually. For entries with `custom: true`, the switch number is fixed at 255 (0xFF) — no `axis` is needed; a top-level `custom` acts as the default and an item can disable it with `custom: false`. Custom entries in the returned `details` include a `custom: true` field.

### Example

```javascript
// Batch mode — assign the same switch to multiple keys
await ServiceKeyboard.setKeyCustomAxis({
	keys: [
		{ keyName: 'W', hid: '0x1A' },
		{ keyName: 'A', hid: '0x04' },
		{ keyName: 'S', hid: '0x16' },
		{ keyName: 'D', hid: '0x07' }
	],
	axis: 24,
	axisRangeMax: 4,
	axisCoefficient: 1000
});

// Custom switch — not present in the switch library; the fixed number 255 is used
await ServiceKeyboard.setKeyCustomAxis({
	keys: [
		{ keyName: 'W', hid: '0x1A' },
		{ keyName: 'A', hid: '0x04' }
	],
	custom: true,
	axisRangeMax: 3.5
});

```

## Recommendations

TIP

- Use `getAxisDetails()` first when building switch-recognition pages because it returns both `details` and `layout` structures.
- Use `getFineTuneAxisList()` from [Client Data API](./key-layout.md) before building switch pickers.
- For switches that are not in the library, use custom switch mode: `custom: true` fixes the switch number at 255, so no `axis` is needed.
- For live debugging, calibration, and travel configuration, use [Switch Travel Functions](./performance.md) for `getADCSample()`, `calibrationStart()`, `calibrationStop()`, `getCalibrationStatus()`, `getPerformance()`, and `setPerformance()`.