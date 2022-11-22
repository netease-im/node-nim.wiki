# Class: NIMNOS

[nim/nos](../wiki/nim.nos).NIMNOS

## Hierarchy

- `EventEmitter`<[`NIMNOSEvents`](../wiki/nim.nos.NIMNOSEvents)\>

  ↳ **`NIMNOS`**

## Table of contents

### Methods

- [eventNames](../wiki/nim.nos.NIMNOS#eventnames)
- [listeners](../wiki/nim.nos.NIMNOS#listeners)
- [listenerCount](../wiki/nim.nos.NIMNOS#listenercount)
- [emit](../wiki/nim.nos.NIMNOS#emit)
- [on](../wiki/nim.nos.NIMNOS#on)
- [addListener](../wiki/nim.nos.NIMNOS#addlistener)
- [once](../wiki/nim.nos.NIMNOS#once)
- [removeListener](../wiki/nim.nos.NIMNOS#removelistener)
- [off](../wiki/nim.nos.NIMNOS#off)
- [removeAllListeners](../wiki/nim.nos.NIMNOS#removealllisteners)
- [initEventHandlers](../wiki/nim.nos.NIMNOS#initeventhandlers)
- [initConfig](../wiki/nim.nos.NIMNOS#initconfig)
- [fetchMedia](../wiki/nim.nos.NIMNOS#fetchmedia)
- [stopFetchMedia](../wiki/nim.nos.NIMNOS#stopfetchmedia)
- [uploadResource](../wiki/nim.nos.NIMNOS#uploadresource)
- [stopUploadResource](../wiki/nim.nos.NIMNOS#stopuploadresource)
- [downloadResource](../wiki/nim.nos.NIMNOS#downloadresource)
- [stopDownloadResource](../wiki/nim.nos.NIMNOS#stopdownloadresource)
- [safeURLToOriginURL](../wiki/nim.nos.NIMNOS#safeurltooriginurl)
- [setSupportQuickTrans](../wiki/nim.nos.NIMNOS#setsupportquicktrans)

### Properties

- [nos](../wiki/nim.nos.NIMNOS#nos)

### Constructors

- [constructor](../wiki/nim.nos.NIMNOS#constructor)

## Methods

### eventNames

▸ **eventNames**(): keyof [`NIMNOSEvents`](../wiki/nim.nos.NIMNOSEvents)[]

Return an array listing the events for which the emitter has registered
listeners.

#### Returns

keyof [`NIMNOSEvents`](../wiki/nim.nos.NIMNOSEvents)[]

#### Inherited from

EventEmitter.eventNames

#### Defined in

node_modules/eventemitter3/index.d.ts:15

___

### listeners

▸ **listeners**<`T`\>(`event`): (...`args`: `ArgumentMap`<[`NIMNOSEvents`](../wiki/nim.nos.NIMNOSEvents)\>[`Extract`<`T`, keyof [`NIMNOSEvents`](../wiki/nim.nos.NIMNOSEvents)\>]) => `void`[]

Return the listeners registered for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`NIMNOSEvents`](../wiki/nim.nos.NIMNOSEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |

#### Returns

(...`args`: `ArgumentMap`<[`NIMNOSEvents`](../wiki/nim.nos.NIMNOSEvents)\>[`Extract`<`T`, keyof [`NIMNOSEvents`](../wiki/nim.nos.NIMNOSEvents)\>]) => `void`[]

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
| `event` | keyof [`NIMNOSEvents`](../wiki/nim.nos.NIMNOSEvents) |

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
| `T` | extends keyof [`NIMNOSEvents`](../wiki/nim.nos.NIMNOSEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `...args` | `ArgumentMap`<[`NIMNOSEvents`](../wiki/nim.nos.NIMNOSEvents)\>[`Extract`<`T`, keyof [`NIMNOSEvents`](../wiki/nim.nos.NIMNOSEvents)\>] |

#### Returns

`boolean`

#### Inherited from

EventEmitter.emit

#### Defined in

node_modules/eventemitter3/index.d.ts:32

___

### on

▸ **on**<`T`\>(`event`, `fn`, `context?`): [`NIMNOS`](../wiki/nim.nos.NIMNOS)

Add a listener for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`NIMNOSEvents`](../wiki/nim.nos.NIMNOSEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`NIMNOSEvents`](../wiki/nim.nos.NIMNOSEvents)\>[`Extract`<`T`, keyof [`NIMNOSEvents`](../wiki/nim.nos.NIMNOSEvents)\>]) => `void` |
| `context?` | `any` |

#### Returns

[`NIMNOS`](../wiki/nim.nos.NIMNOS)

#### Inherited from

EventEmitter.on

#### Defined in

node_modules/eventemitter3/index.d.ts:40

___

### addListener

▸ **addListener**<`T`\>(`event`, `fn`, `context?`): [`NIMNOS`](../wiki/nim.nos.NIMNOS)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`NIMNOSEvents`](../wiki/nim.nos.NIMNOSEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`NIMNOSEvents`](../wiki/nim.nos.NIMNOSEvents)\>[`Extract`<`T`, keyof [`NIMNOSEvents`](../wiki/nim.nos.NIMNOSEvents)\>]) => `void` |
| `context?` | `any` |

#### Returns

[`NIMNOS`](../wiki/nim.nos.NIMNOS)

#### Inherited from

EventEmitter.addListener

#### Defined in

node_modules/eventemitter3/index.d.ts:45

___

### once

▸ **once**<`T`\>(`event`, `fn`, `context?`): [`NIMNOS`](../wiki/nim.nos.NIMNOS)

Add a one-time listener for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`NIMNOSEvents`](../wiki/nim.nos.NIMNOSEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`NIMNOSEvents`](../wiki/nim.nos.NIMNOSEvents)\>[`Extract`<`T`, keyof [`NIMNOSEvents`](../wiki/nim.nos.NIMNOSEvents)\>]) => `void` |
| `context?` | `any` |

#### Returns

[`NIMNOS`](../wiki/nim.nos.NIMNOS)

#### Inherited from

EventEmitter.once

#### Defined in

node_modules/eventemitter3/index.d.ts:54

___

### removeListener

▸ **removeListener**<`T`\>(`event`, `fn?`, `context?`, `once?`): [`NIMNOS`](../wiki/nim.nos.NIMNOS)

Remove the listeners of a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`NIMNOSEvents`](../wiki/nim.nos.NIMNOSEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn?` | (...`args`: `ArgumentMap`<[`NIMNOSEvents`](../wiki/nim.nos.NIMNOSEvents)\>[`Extract`<`T`, keyof [`NIMNOSEvents`](../wiki/nim.nos.NIMNOSEvents)\>]) => `void` |
| `context?` | `any` |
| `once?` | `boolean` |

#### Returns

[`NIMNOS`](../wiki/nim.nos.NIMNOS)

#### Inherited from

EventEmitter.removeListener

#### Defined in

node_modules/eventemitter3/index.d.ts:63

___

### off

▸ **off**<`T`\>(`event`, `fn?`, `context?`, `once?`): [`NIMNOS`](../wiki/nim.nos.NIMNOS)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`NIMNOSEvents`](../wiki/nim.nos.NIMNOSEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn?` | (...`args`: `ArgumentMap`<[`NIMNOSEvents`](../wiki/nim.nos.NIMNOSEvents)\>[`Extract`<`T`, keyof [`NIMNOSEvents`](../wiki/nim.nos.NIMNOSEvents)\>]) => `void` |
| `context?` | `any` |
| `once?` | `boolean` |

#### Returns

[`NIMNOS`](../wiki/nim.nos.NIMNOS)

#### Inherited from

EventEmitter.off

#### Defined in

node_modules/eventemitter3/index.d.ts:69

___

### removeAllListeners

▸ **removeAllListeners**(`event?`): [`NIMNOS`](../wiki/nim.nos.NIMNOS)

Remove all listeners, or those of the specified event.

#### Parameters

| Name | Type |
| :------ | :------ |
| `event?` | keyof [`NIMNOSEvents`](../wiki/nim.nos.NIMNOSEvents) |

#### Returns

[`NIMNOS`](../wiki/nim.nos.NIMNOS)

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

ts/nim/nos.ts:38

___

### initConfig

▸ **initConfig**(`param`, `cb`): `Promise`<[[`InitNosResult`](../wiki/nim_def.nos_def.InitNosResult)]\>

Nos模块初始化接口，对上传资源时使用的各场景资源生命周期进行初始化，开发者最多可自定义10个场景，并指定场景资源的生命周期，并可以对缺省场景（kNIMNosDefaultTagResource、kNIMNosDefaultTagIM）进行覆盖（重新指定生命周期）

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`InitNosConfigParam`](../wiki/nim_def.nos_def.InitNosConfigParam) | 初始化参数 |
| `cb` | ``null`` \| [`InitNosResultCallback`](../wiki/nim_def.nos_def#initnosresultcallback) | 结果回调函数 |

#### Returns

`Promise`<[[`InitNosResult`](../wiki/nim_def.nos_def.InitNosResult)]\>

void 无返回值

#### Defined in

ts/nim/nos.ts:47

___

### fetchMedia

▸ **fetchMedia**(`msg`, `jsonExtension`, `res_cb`, `prg_cb`, `speed_cb`, `transfer_cb`): `Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`, `string`, `string`]\>

获取资源

**`Note`**

<pre>
200:成功
10206:下载暂停
408:请求过程超时
其他:参见HTTP协议或CURL错误码
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `msg` | [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage) | 消息内容 |
| `jsonExtension` | `string` | json扩展参数 |
| `res_cb` | ``null`` \| [`DownloadMediaCallback`](../wiki/nim_def.nos_def#downloadmediacallback) | 下载的回调函数 |
| `prg_cb` | ``null`` \| [`ProgressCallback`](../wiki/nim_def.nos_def#progresscallback) | 下载进度的回调函数 |
| `speed_cb` | ``null`` \| [`SpeedCallback`](../wiki/nim_def.nos_def#speedcallback) | 下载速度的回调函数 |
| `transfer_cb` | ``null`` \| [`TransferInfoCallback`](../wiki/nim_def.nos_def#transferinfocallback) | 最终下载信息的回调函数 |

#### Returns

`Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`, `string`, `string`]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/nos.ts:74

___

### stopFetchMedia

▸ **stopFetchMedia**(`msg`): `boolean`

停止获取资源（目前仅对文件消息类型有效）

**`Note`**

错误码	10206:成功

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `msg` | [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage) | 消息内容 |

#### Returns

`boolean`

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/nos.ts:108

___

### uploadResource

▸ **uploadResource**(`local_file`, `tag`, `param`, `res_cb`, `prg_cb`, `speed_cb`, `transfer_cb`): `Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`UploadMediaResult`](../wiki/nim_def.nos_def.UploadMediaResult)]\>

上传资源

**`Note`**

<pre>
200:成功
10200:上传暂停
408:请求过程超时
其他:参见HTTP协议或CURL错误码
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `local_file` | `string` | 本地文件的完整路径，路径名必须是utf-8 |
| `tag` | `string` | 场景标签，主要用于确定文件的保存时间 |
| `param` | [`NOSParams`](../wiki/nim_def.nos_def.NOSParams) | NOS扩展上传\下载接口参数  nim_nos_download_ex" |
| `res_cb` | ``null`` \| [`UploadMediaExCallback`](../wiki/nim_def.nos_def#uploadmediaexcallback) | 扩展上传的回调函数 |
| `prg_cb` | ``null`` \| [`ProgressExCallback`](../wiki/nim_def.nos_def#progressexcallback) | 扩展上传进度的回调函数 |
| `speed_cb` | ``null`` \| [`SpeedCallback`](../wiki/nim_def.nos_def#speedcallback) | 上传速度的回调函数 |
| `transfer_cb` | ``null`` \| [`TransferInfoCallback`](../wiki/nim_def.nos_def#transferinfocallback) | 最终上传信息的回调函数 |

#### Returns

`Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`UploadMediaResult`](../wiki/nim_def.nos_def.UploadMediaResult)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/nos.ts:130

___

### stopUploadResource

▸ **stopUploadResource**(`task_id`, `jsonExtension`): `boolean`

停止上传资源(只能用于调用了UploadResource接口的上传任务)

**`Note`**

<pre>
10200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `task_id` | `string` | 停止上传任务的ID |
| `jsonExtension` | `string` | json扩展参数 |

#### Returns

`boolean`

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/nos.ts:170

___

### downloadResource

▸ **downloadResource**(`nosUrl`, `param`, `res_cb`, `prg_cb`, `speed_cb`, `transfer_cb`): `Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`DownloadMediaResult`](../wiki/nim_def.nos_def.DownloadMediaResult)]\>

下载资源

**`Note`**

<pre>
200:成功
10200:上传暂停
408:请求过程超时
其他:参见HTTP协议或CURL错误码
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `nosUrl` | `string` | 下载资源的URL |
| `param` | [`NOSParams`](../wiki/nim_def.nos_def.NOSParams) | NOS扩展上传\下载接口参数 |
| `res_cb` | ``null`` \| [`DownloadMediaExCallback`](../wiki/nim_def.nos_def#downloadmediaexcallback) | 扩展下载的回调函数 |
| `prg_cb` | ``null`` \| [`ProgressExCallback`](../wiki/nim_def.nos_def#progressexcallback) | 扩展下载进度的回调函数 |
| `speed_cb` | ``null`` \| [`SpeedCallback`](../wiki/nim_def.nos_def#speedcallback) | 下载速度的回调函数 |
| `transfer_cb` | ``null`` \| [`TransferInfoCallback`](../wiki/nim_def.nos_def#transferinfocallback) | 最终下载信息的回调函数 |

#### Returns

`Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`DownloadMediaResult`](../wiki/nim_def.nos_def.DownloadMediaResult)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/nos.ts:190

___

### stopDownloadResource

▸ **stopDownloadResource**(`task_id`, `jsonExtension`): `boolean`

停止下载资源(只能用于调用了DownloadResourceEx接口的下载任务)

**`Note`**

<pre>
10206:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `task_id` | `string` | 停止下载任务的ID |
| `jsonExtension` | `string` | json扩展参数 |

#### Returns

`boolean`

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/nos.ts:228

___

### safeURLToOriginURL

▸ **safeURLToOriginURL**(`safe_url`, `cb`, `jsonExtension`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`]\>

根据安全链接(短链)换取源链接

**`Note`**

<pre>
200:成功
414 不存在该短链或 safe_url 不是一个有效的短链
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `safe_url` | `string` | 安全链接(短链) |
| `cb` | ``null`` \| [`SafeURLToOriginURLCallback`](../wiki/nim_def.nos_def#safeurltooriginurlcallback) | 结果回调 |
| `jsonExtension` | `string` | json扩展参数 |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`]\>

void

#### Defined in

ts/nim/nos.ts:243

___

### setSupportQuickTrans

▸ **setSupportQuickTrans**(`quick`): `void`

打开或关闭文件快传开关

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `quick` | `boolean` | 是否打开 true:打开 false:关闭 |

#### Returns

`void`

void

#### Defined in

ts/nim/nos.ts:262

## Properties

### nos

• **nos**: [`NIMNOSAPI`](../wiki/nim_def.nos_def.NIMNOSAPI)

#### Defined in

ts/nim/nos.ts:31

## Constructors

### constructor

• **new NIMNOS**()

#### Overrides

EventEmitter&lt;NIMNOSEvents\&gt;.constructor

#### Defined in

ts/nim/nos.ts:32
