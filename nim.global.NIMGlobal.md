# Class: NIMGlobal

[nim/global](../wiki/nim.global).NIMGlobal

## Hierarchy

- `EventEmitter`<[`NIMGlobalEvents`](../wiki/nim.global.NIMGlobalEvents)\>

  ↳ **`NIMGlobal`**

## Table of contents

### Methods

- [eventNames](../wiki/nim.global.NIMGlobal#eventnames)
- [listeners](../wiki/nim.global.NIMGlobal#listeners)
- [listenerCount](../wiki/nim.global.NIMGlobal#listenercount)
- [emit](../wiki/nim.global.NIMGlobal#emit)
- [on](../wiki/nim.global.NIMGlobal#on)
- [addListener](../wiki/nim.global.NIMGlobal#addlistener)
- [once](../wiki/nim.global.NIMGlobal#once)
- [removeListener](../wiki/nim.global.NIMGlobal#removelistener)
- [off](../wiki/nim.global.NIMGlobal#off)
- [removeAllListeners](../wiki/nim.global.NIMGlobal#removealllisteners)
- [initEventHandlers](../wiki/nim.global.NIMGlobal#initeventhandlers)
- [setExceptionReportCallback](../wiki/nim.global.NIMGlobal#setexceptionreportcallback)
- [setProxy](../wiki/nim.global.NIMGlobal#setproxy)
- [detectProxy](../wiki/nim.global.NIMGlobal#detectproxy)
- [getSDKCachedFileInfoAsync](../wiki/nim.global.NIMGlobal#getsdkcachedfileinfoasync)
- [deleteSDKCachedFileAsync](../wiki/nim.global.NIMGlobal#deletesdkcachedfileasync)
- [sdkFeedbackAsync](../wiki/nim.global.NIMGlobal#sdkfeedbackasync)
- [uploadSDKLog](../wiki/nim.global.NIMGlobal#uploadsdklog)

### Properties

- [global](../wiki/nim.global.NIMGlobal#global)

### Constructors

- [constructor](../wiki/nim.global.NIMGlobal#constructor)

## Methods

### eventNames

▸ **eventNames**(): ``"dbError"``[]

Return an array listing the events for which the emitter has registered
listeners.

#### Returns

``"dbError"``[]

#### Inherited from

EventEmitter.eventNames

#### Defined in

node_modules/eventemitter3/index.d.ts:15

___

### listeners

▸ **listeners**<`T`\>(`event`): (...`args`: `ArgumentMap`<[`NIMGlobalEvents`](../wiki/nim.global.NIMGlobalEvents)\>[`Extract`<`T`, ``"dbError"``\>]) => `void`[]

Return the listeners registered for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"dbError"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |

#### Returns

(...`args`: `ArgumentMap`<[`NIMGlobalEvents`](../wiki/nim.global.NIMGlobalEvents)\>[`Extract`<`T`, ``"dbError"``\>]) => `void`[]

#### Inherited from

EventEmitter.listeners

#### Defined in

node_modules/eventemitter3/index.d.ts:20

___

### listenerCount

▸ **listenerCount**(`event`): `number`

Return the number of listeners listening to a given event.

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | ``"dbError"`` |

#### Returns

`number`

#### Inherited from

EventEmitter.listenerCount

#### Defined in

node_modules/eventemitter3/index.d.ts:27

___

### emit

▸ **emit**<`T`\>(`event`, ...`args`): `boolean`

Calls each of the listeners registered for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"dbError"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `...args` | `ArgumentMap`<[`NIMGlobalEvents`](../wiki/nim.global.NIMGlobalEvents)\>[`Extract`<`T`, ``"dbError"``\>] |

#### Returns

`boolean`

#### Inherited from

EventEmitter.emit

#### Defined in

node_modules/eventemitter3/index.d.ts:32

___

### on

▸ **on**<`T`\>(`event`, `fn`, `context?`): [`NIMGlobal`](../wiki/nim.global.NIMGlobal)

Add a listener for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"dbError"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`NIMGlobalEvents`](../wiki/nim.global.NIMGlobalEvents)\>[`Extract`<`T`, ``"dbError"``\>]) => `void` |
| `context?` | `any` |

#### Returns

[`NIMGlobal`](../wiki/nim.global.NIMGlobal)

#### Inherited from

EventEmitter.on

#### Defined in

node_modules/eventemitter3/index.d.ts:40

___

### addListener

▸ **addListener**<`T`\>(`event`, `fn`, `context?`): [`NIMGlobal`](../wiki/nim.global.NIMGlobal)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"dbError"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`NIMGlobalEvents`](../wiki/nim.global.NIMGlobalEvents)\>[`Extract`<`T`, ``"dbError"``\>]) => `void` |
| `context?` | `any` |

#### Returns

[`NIMGlobal`](../wiki/nim.global.NIMGlobal)

#### Inherited from

EventEmitter.addListener

#### Defined in

node_modules/eventemitter3/index.d.ts:45

___

### once

▸ **once**<`T`\>(`event`, `fn`, `context?`): [`NIMGlobal`](../wiki/nim.global.NIMGlobal)

Add a one-time listener for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"dbError"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`NIMGlobalEvents`](../wiki/nim.global.NIMGlobalEvents)\>[`Extract`<`T`, ``"dbError"``\>]) => `void` |
| `context?` | `any` |

#### Returns

[`NIMGlobal`](../wiki/nim.global.NIMGlobal)

#### Inherited from

EventEmitter.once

#### Defined in

node_modules/eventemitter3/index.d.ts:54

___

### removeListener

▸ **removeListener**<`T`\>(`event`, `fn?`, `context?`, `once?`): [`NIMGlobal`](../wiki/nim.global.NIMGlobal)

Remove the listeners of a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"dbError"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn?` | (...`args`: `ArgumentMap`<[`NIMGlobalEvents`](../wiki/nim.global.NIMGlobalEvents)\>[`Extract`<`T`, ``"dbError"``\>]) => `void` |
| `context?` | `any` |
| `once?` | `boolean` |

#### Returns

[`NIMGlobal`](../wiki/nim.global.NIMGlobal)

#### Inherited from

EventEmitter.removeListener

#### Defined in

node_modules/eventemitter3/index.d.ts:63

___

### off

▸ **off**<`T`\>(`event`, `fn?`, `context?`, `once?`): [`NIMGlobal`](../wiki/nim.global.NIMGlobal)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"dbError"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn?` | (...`args`: `ArgumentMap`<[`NIMGlobalEvents`](../wiki/nim.global.NIMGlobalEvents)\>[`Extract`<`T`, ``"dbError"``\>]) => `void` |
| `context?` | `any` |
| `once?` | `boolean` |

#### Returns

[`NIMGlobal`](../wiki/nim.global.NIMGlobal)

#### Inherited from

EventEmitter.off

#### Defined in

node_modules/eventemitter3/index.d.ts:69

___

### removeAllListeners

▸ **removeAllListeners**(`event?`): [`NIMGlobal`](../wiki/nim.global.NIMGlobal)

Remove all listeners, or those of the specified event.

#### Parameters

| Name | Type |
| :------ | :------ |
| `event?` | ``"dbError"`` |

#### Returns

[`NIMGlobal`](../wiki/nim.global.NIMGlobal)

#### Inherited from

EventEmitter.removeAllListeners

#### Defined in

node_modules/eventemitter3/index.d.ts:79

___

### initEventHandlers

▸ **initEventHandlers**(): `void`

注册全局回调

#### Returns

`void`

#### Defined in

ts/nim/global.ts:33

___

### setExceptionReportCallback

▸ **setExceptionReportCallback**(`jsonExtension`, `cb`): `Promise`<[[`kNIMSDKExceptionSpaceEmpty`](../wiki/nim_def.global_def.NIMSDKException#knimsdkexceptionspaceempty), `string`]\>

注册输出系统环境异常的回调

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |
| `cb` | ``null`` \| [`ExceptionCallback`](../wiki/nim_def.global_def#exceptioncallback) |  |

#### Returns

`Promise`<[[`kNIMSDKExceptionSpaceEmpty`](../wiki/nim_def.global_def.NIMSDKException#knimsdkexceptionspaceempty), `string`]\>

void 无返回值

#### Defined in

ts/nim/global.ts:42

___

### setProxy

▸ **setProxy**(`type`, `host`, `port`, `user`, `password`): `void`

设置SDK统一的网络代理。不需要代理时，type设置为kNIMProxyNone，其余参数都传空字符串（端口设为0）。有些代理不需要用户名和密码，相应参数也传空字符串。

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `type` | [`NIMProxyType`](../wiki/nim_def.global_def.NIMProxyType) | 代理类型，见NIMProxyType定义 |
| `host` | `string` | 代理地址 |
| `port` | `number` | 代理端口 |
| `user` | `string` | 代理用户名 |
| `password` | `string` | 代理密码 |

#### Returns

`void`

void 无返回值

#### Defined in

ts/nim/global.ts:61

___

### detectProxy

▸ **detectProxy**(`type`, `host`, `port`, `user`, `password`, `cb`): `Promise`<[`boolean`, [`kNIMProxyDetectStepAllComplete`](../wiki/nim_def.global_def.NIMProxyDetectStep#knimproxydetectstepallcomplete), `string`]\>

测试代理

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `type` | [`NIMProxyType`](../wiki/nim_def.global_def.NIMProxyType) | 代理类型，见NIMProxyType定义 |
| `host` | `string` | 代理地址 |
| `port` | `number` | 代理端口 |
| `user` | `string` | 代理用户名 |
| `password` | `string` | 代理密码 |
| `cb` | ``null`` \| [`DetectProxyCallback`](../wiki/nim_def.global_def#detectproxycallback) | 回调函数 |

#### Returns

`Promise`<[`boolean`, [`kNIMProxyDetectStepAllComplete`](../wiki/nim_def.global_def.NIMProxyDetectStep#knimproxydetectstepallcomplete), `string`]\>

void 无返回值

#### Defined in

ts/nim/global.ts:74

___

### getSDKCachedFileInfoAsync

▸ **getSDKCachedFileInfoAsync**(`loginId`, `fileType`, `endTimestamp`, `jsonExtension`, `cb`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`CachedFileInfo`](../wiki/nim_def.global_def.CachedFileInfo)]\>

获取sdk缓存文件信息

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `loginId` | `string` | 查询的账号ID |
| `fileType` | [`NIMCachedFileType`](../wiki/nim_def.global_def.NIMCachedFileType) | 文件类型，常量定义见NIMCachedFileType |
| `endTimestamp` | `number` | 查询时间截止点（查询全部填0） |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |
| `cb` | ``null`` \| [`GetCachedFileInfoCallback`](../wiki/nim_def.global_def#getcachedfileinfocallback) |  |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`CachedFileInfo`](../wiki/nim_def.global_def.CachedFileInfo)]\>

void 无返回值

#### Defined in

ts/nim/global.ts:100

___

### deleteSDKCachedFileAsync

▸ **deleteSDKCachedFileAsync**(`loginId`, `fileType`, `endTimestamp`, `jsonExtension`, `cb`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)]\>

删除sdk缓存文件

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `loginId` | `string` | 查询的账号ID |
| `fileType` | [`NIMCachedFileType`](../wiki/nim_def.global_def.NIMCachedFileType) | 文件类型，常量定义见NIMCachedFileType |
| `endTimestamp` | `number` | 删除时间截止点（查询全部填0） |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |
| `cb` | ``null`` \| [`DeleteCachedFileCallback`](../wiki/nim_def.global_def#deletecachedfilecallback) |  |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)]\>

void 无返回值

#### Defined in

ts/nim/global.ts:125

___

### sdkFeedbackAsync

▸ **sdkFeedbackAsync**(`url`, `jsonExtension`, `cb`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)]\>

SDK 反馈

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `url` | `string` | 开发者需将所需要反馈的文件（dump，应用日志等）上传至nos。 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |
| `cb` | ``null`` \| [`SDKFeedbackCallback`](../wiki/nim_def.global_def#sdkfeedbackcallback) |  |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)]\>

void 无返回值

#### Defined in

ts/nim/global.ts:148

___

### uploadSDKLog

▸ **uploadSDKLog**(`feedbackStr`, `cb`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)]\>

上传SDK日志到服务器

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `feedbackStr` | `string` | 反馈信息 |
| `cb` | ``null`` \| [`UploadSDKLogCallback`](../wiki/nim_def.global_def#uploadsdklogcallback) | 操作结果的回调函数 |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)]\>

void

#### Defined in

ts/nim/global.ts:164

## Properties

### global

• **global**: [`NIMGlobalAPI`](../wiki/nim_def.global_def.NIMGlobalAPI)

#### Defined in

ts/nim/global.ts:26

## Constructors

### constructor

• **new NIMGlobal**()

#### Overrides

EventEmitter&lt;NIMGlobalEvents\&gt;.constructor

#### Defined in

ts/nim/global.ts:27
