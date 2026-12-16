# 初始化设备

## 概览

调试工具左侧的“准备开始 / 初始化设备”分类包含设备连接前使用的三个接口：

- `keyboard.requestDevices()`
- `keyboard.getDevices()`
- `keyboard.init(id, options)`

后续所有需要访问设备的键盘接口，都应在 `init` 成功后再调用。

## 调试工具普通监听行为

调试工具中部分普通接口带有 `开始监听` / `停止监听` 能力，例如自定义灯光回报、Logo 灯回报、ADC 实时采样和校准状态预览。通过这些接口开启的普通监听只属于当前接口面板；当点击左侧其它接口或切换到“准备开始”页面时，调试工具会先自动停止当前接口相关的监听、轮询或心跳，再打开新的接口页面。

主动上报全局监听 `startGlobalReportListener()` 属于独立的全局监听能力，不按普通接口面板自动停止；不再需要全局主动上报时，请显式调用 `stopGlobalReportListener()`。

## 请求浏览器授权设备

keyboard.requestDevices(configs)

简要描述：调起浏览器 WebHID 授权选择器，并返回用户授权的合法键盘设备列表。可通过 `configs` 临时传入允许连接的合法设备 VID/PID 数组；未传入时，SDK 会使用 `ServiceKeyboard` 实例中的默认 `configs` 生成 WebHID filters。

### 参数

| 字段 | 类型 | 描述 | 是否必需 |
|------|------|------|----------|
| configs | Array<{ vendorId: number; productId: number; usagePage?: number; usage?: number }> | 允许连接的合法设备过滤数组。调试 SDK 中默认展示当前内置合法设备 VID/PID 列表（来源于 `src/lib/config/hid-filters.js` 统一入口，该文件由平台后台「HID 授权过滤」清单在构建前置物化，请勿手改），可直接编辑后传入 | 否 |

### 返回值

总体类型：`Promise<{ code: number; devices: Device[] }>`

返回的 `devices` 与 `keyboard.getDevices()` 一致，已按设备唯一标识去重。

### 使用示例

```javascript
const { devices } = await keyboard.requestDevices([
	{ vendorId: 0x1CAA, productId: 0x0806, usagePage: 0xFFA0, usage: 0x01 }
]);
console.log('已授权设备:', devices);
```

## 获取已授权设备列表

keyboard.getDevices()

简要描述：获取当前浏览器已经授权过的键盘设备列表。此方法不会调起浏览器授权选择器；如需让用户授权新设备，请先调用 `keyboard.requestDevices()`。

### 参数

此方法不需要参数。

### 返回值

总体类型：`Promise<{ code: number; devices: Device[] }>`

`devices` 数组中的 `Device` 结构：

| 字段 | 类型 | 描述 | 示例 |
|------|------|------|------|
| data | object | 设备数据对象 | - |
| id | string | 设备唯一标识符 | "7338:2054" |
| usage | number | 设备用途值 | 1 |
| usagePage | number | 设备用途页值 | 65440 |
| vendorId | number | 厂商 ID | 7338 |
| productId | number | 产品 ID | 2054 |
| productName | string | 产品名称 | "GT60 PRO" |

### 使用示例

```javascript
import { ServiceKeyboard } from 'wvke-sdk';

const keyboard = new ServiceKeyboard({
	configs: [
		{ vendorId: 0x1caa, productId: 0x0806, usagePage: 0xffa0, usage: 0x01 }
	],
	usage: 0x01,
	usagePage: 0xffa0,
});

const { code, devices } = await keyboard.getDevices();
if (code !== 0 || devices.length === 0) {
	throw new Error('未找到已授权键盘设备，请先调用 requestDevices');
}

console.log('发现的设备:', devices);
```

## 初始化指定的键盘设备

keyboard.init(id, options?)

简要描述：初始化指定键盘设备，并打开 WebHID 连接，供后续接口复用。固件新增上位机通讯合法性检查（COMM_AUTH）后，可通过 `options.commAuth` 选择是否在初始化时执行握手校验；没有该机制的旧型号保持关闭即可。

### 参数

| 字段 | 类型 | 描述 | 是否必需 |
|------|------|------|----------|
| id | string | 要初始化的设备唯一标识符。可从 `keyboard.requestDevices()` 或 `keyboard.getDevices()` 返回的 `devices` 数组中获取 | 是 |
| options | object | 初始化选项 | 否 |
| options.commAuth | boolean | 是否进行通讯合法性检查握手（固件 `KB2_CMD_COMM_AUTH` 0x06）。默认 `false`，兼容没有该机制的旧型号；开启后初始化会先完成握手校验，失败时抛出 `code` 为 `COMM_AUTH_FAILED`（设备锁定为 `COMM_AUTH_REQUIRED`）的错误并附带 `status` 状态码 | 否 |
| options.commPassword | string | 型号通讯密码（对应型号配置 `MODEL_COMM_PASSWORD`，UTF-8 最长 32 字节）。`commAuth` 为 `true` 时必填 | `commAuth` 为 `true` 时必需 |

说明：设备固件开启通讯合法性检查后，未握手时普通命令会被拒绝（错误码 `0x0F`）；此时调用其它接口会抛出 `COMM_AUTH_REQUIRED`，需使用正确密码重新 `init`。握手时间戳必须在设备时间 ±60 秒内且不能回退。

### 返回值

总体类型：`Promise<{ code: number; info: string; commAuth: boolean }>`

| 字段 | 类型 | 描述 |
|------|------|------|
| code | number | `0` 表示初始化成功 |
| info | string | 初始化结果说明 |
| commAuth | boolean | 本次初始化是否启用了通讯合法性检查握手 |

### 使用示例

```javascript
const { devices } = await keyboard.requestDevices();

if (!devices.length) {
	throw new Error('未找到可初始化的设备');
}

// 旧型号 / 未启用通讯合法性检查的固件：保持默认关闭
const result = await keyboard.init(devices[0].id);
console.log('设备初始化结果:', result);

// 固件启用了通讯合法性检查：开启握手并填写型号通讯密码
const secured = await keyboard.init(devices[0].id, {
	commAuth: true,
	commPassword: 'WVKE_COMM_2026',
});
console.log('通讯合法性握手结果:', secured);
```

## 调试工具位置

在 SDK 调试页面中，这些接口位于：

`准备开始` → `初始化设备`

完成 `requestDevices` / `getDevices` 和 `init` 后，再进入“线性轴键盘”“固件升级”等分类调用其它接口。
