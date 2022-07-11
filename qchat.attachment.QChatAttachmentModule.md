# Class: QChatAttachmentModule

[qchat/attachment](../wiki/qchat.attachment).QChatAttachmentModule

## Hierarchy

- `EventEmitter`<[`QChatAttachmentEvents`](../wiki/qchat.attachment.QChatAttachmentEvents)\>

  ↳ **`QChatAttachmentModule`**

## Table of contents

### Methods

- [eventNames](../wiki/qchat.attachment.QChatAttachmentModule#eventnames)
- [listeners](../wiki/qchat.attachment.QChatAttachmentModule#listeners)
- [listenerCount](../wiki/qchat.attachment.QChatAttachmentModule#listenercount)
- [emit](../wiki/qchat.attachment.QChatAttachmentModule#emit)
- [on](../wiki/qchat.attachment.QChatAttachmentModule#on)
- [addListener](../wiki/qchat.attachment.QChatAttachmentModule#addlistener)
- [once](../wiki/qchat.attachment.QChatAttachmentModule#once)
- [removeListener](../wiki/qchat.attachment.QChatAttachmentModule#removelistener)
- [off](../wiki/qchat.attachment.QChatAttachmentModule#off)
- [removeAllListeners](../wiki/qchat.attachment.QChatAttachmentModule#removealllisteners)
- [initEventHandlers](../wiki/qchat.attachment.QChatAttachmentModule#initeventhandlers)
- [upload](../wiki/qchat.attachment.QChatAttachmentModule#upload)
- [stopUpload](../wiki/qchat.attachment.QChatAttachmentModule#stopupload)
- [download](../wiki/qchat.attachment.QChatAttachmentModule#download)
- [stopDownload](../wiki/qchat.attachment.QChatAttachmentModule#stopdownload)

### Properties

- [instance](../wiki/qchat.attachment.QChatAttachmentModule#instance)

### Constructors

- [constructor](../wiki/qchat.attachment.QChatAttachmentModule#constructor)

## Methods

### eventNames

▸ **eventNames**(): keyof [`QChatAttachmentEvents`](../wiki/qchat.attachment.QChatAttachmentEvents)[]

Return an array listing the events for which the emitter has registered
listeners.

#### Returns

keyof [`QChatAttachmentEvents`](../wiki/qchat.attachment.QChatAttachmentEvents)[]

#### Inherited from

EventEmitter.eventNames

___

### listeners

▸ **listeners**<`T`\>(`event`): (...`args`: `ArgumentMap`<[`QChatAttachmentEvents`](../wiki/qchat.attachment.QChatAttachmentEvents)\>[`Extract`<`T`, keyof [`QChatAttachmentEvents`](../wiki/qchat.attachment.QChatAttachmentEvents)\>]) => `void`[]

Return the listeners registered for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`QChatAttachmentEvents`](../wiki/qchat.attachment.QChatAttachmentEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |

#### Returns

(...`args`: `ArgumentMap`<[`QChatAttachmentEvents`](../wiki/qchat.attachment.QChatAttachmentEvents)\>[`Extract`<`T`, keyof [`QChatAttachmentEvents`](../wiki/qchat.attachment.QChatAttachmentEvents)\>]) => `void`[]

#### Inherited from

EventEmitter.listeners

___

### listenerCount

▸ **listenerCount**(`event`): `number`

Return the number of listeners listening to a given event.

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | keyof [`QChatAttachmentEvents`](../wiki/qchat.attachment.QChatAttachmentEvents) |

#### Returns

`number`

#### Inherited from

EventEmitter.listenerCount

___

### emit

▸ **emit**<`T`\>(`event`, ...`args`): `boolean`

Calls each of the listeners registered for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`QChatAttachmentEvents`](../wiki/qchat.attachment.QChatAttachmentEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `...args` | `ArgumentMap`<[`QChatAttachmentEvents`](../wiki/qchat.attachment.QChatAttachmentEvents)\>[`Extract`<`T`, keyof [`QChatAttachmentEvents`](../wiki/qchat.attachment.QChatAttachmentEvents)\>] |

#### Returns

`boolean`

#### Inherited from

EventEmitter.emit

___

### on

▸ **on**<`T`\>(`event`, `fn`, `context?`): [`QChatAttachmentModule`](../wiki/qchat.attachment.QChatAttachmentModule)

Add a listener for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`QChatAttachmentEvents`](../wiki/qchat.attachment.QChatAttachmentEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`QChatAttachmentEvents`](../wiki/qchat.attachment.QChatAttachmentEvents)\>[`Extract`<`T`, keyof [`QChatAttachmentEvents`](../wiki/qchat.attachment.QChatAttachmentEvents)\>]) => `void` |
| `context?` | `any` |

#### Returns

[`QChatAttachmentModule`](../wiki/qchat.attachment.QChatAttachmentModule)

#### Inherited from

EventEmitter.on

___

### addListener

▸ **addListener**<`T`\>(`event`, `fn`, `context?`): [`QChatAttachmentModule`](../wiki/qchat.attachment.QChatAttachmentModule)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`QChatAttachmentEvents`](../wiki/qchat.attachment.QChatAttachmentEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`QChatAttachmentEvents`](../wiki/qchat.attachment.QChatAttachmentEvents)\>[`Extract`<`T`, keyof [`QChatAttachmentEvents`](../wiki/qchat.attachment.QChatAttachmentEvents)\>]) => `void` |
| `context?` | `any` |

#### Returns

[`QChatAttachmentModule`](../wiki/qchat.attachment.QChatAttachmentModule)

#### Inherited from

EventEmitter.addListener

___

### once

▸ **once**<`T`\>(`event`, `fn`, `context?`): [`QChatAttachmentModule`](../wiki/qchat.attachment.QChatAttachmentModule)

Add a one-time listener for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`QChatAttachmentEvents`](../wiki/qchat.attachment.QChatAttachmentEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`QChatAttachmentEvents`](../wiki/qchat.attachment.QChatAttachmentEvents)\>[`Extract`<`T`, keyof [`QChatAttachmentEvents`](../wiki/qchat.attachment.QChatAttachmentEvents)\>]) => `void` |
| `context?` | `any` |

#### Returns

[`QChatAttachmentModule`](../wiki/qchat.attachment.QChatAttachmentModule)

#### Inherited from

EventEmitter.once

___

### removeListener

▸ **removeListener**<`T`\>(`event`, `fn?`, `context?`, `once?`): [`QChatAttachmentModule`](../wiki/qchat.attachment.QChatAttachmentModule)

Remove the listeners of a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`QChatAttachmentEvents`](../wiki/qchat.attachment.QChatAttachmentEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn?` | (...`args`: `ArgumentMap`<[`QChatAttachmentEvents`](../wiki/qchat.attachment.QChatAttachmentEvents)\>[`Extract`<`T`, keyof [`QChatAttachmentEvents`](../wiki/qchat.attachment.QChatAttachmentEvents)\>]) => `void` |
| `context?` | `any` |
| `once?` | `boolean` |

#### Returns

[`QChatAttachmentModule`](../wiki/qchat.attachment.QChatAttachmentModule)

#### Inherited from

EventEmitter.removeListener

___

### off

▸ **off**<`T`\>(`event`, `fn?`, `context?`, `once?`): [`QChatAttachmentModule`](../wiki/qchat.attachment.QChatAttachmentModule)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`QChatAttachmentEvents`](../wiki/qchat.attachment.QChatAttachmentEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn?` | (...`args`: `ArgumentMap`<[`QChatAttachmentEvents`](../wiki/qchat.attachment.QChatAttachmentEvents)\>[`Extract`<`T`, keyof [`QChatAttachmentEvents`](../wiki/qchat.attachment.QChatAttachmentEvents)\>]) => `void` |
| `context?` | `any` |
| `once?` | `boolean` |

#### Returns

[`QChatAttachmentModule`](../wiki/qchat.attachment.QChatAttachmentModule)

#### Inherited from

EventEmitter.off

___

### removeAllListeners

▸ **removeAllListeners**(`event?`): [`QChatAttachmentModule`](../wiki/qchat.attachment.QChatAttachmentModule)

Remove all listeners, or those of the specified event.

#### Parameters

| Name | Type |
| :------ | :------ |
| `event?` | keyof [`QChatAttachmentEvents`](../wiki/qchat.attachment.QChatAttachmentEvents) |

#### Returns

[`QChatAttachmentModule`](../wiki/qchat.attachment.QChatAttachmentModule)

#### Inherited from

EventEmitter.removeAllListeners

___

### initEventHandlers

▸ **initEventHandlers**(): `void`

注册全局回调

#### Returns

`void`

___

### upload

▸ **upload**(`param`): `Promise`<[`QChatAttachmentUploadResp`](../wiki/qchat_def.attachment_def.QChatAttachmentUploadResp)\>

**`Fn`**

upload(param: QChatAttachmentUploadParam)
上传附件

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatAttachmentUploadParam`](../wiki/qchat_def.attachment_def.QChatAttachmentUploadParam) |

#### Returns

`Promise`<[`QChatAttachmentUploadResp`](../wiki/qchat_def.attachment_def.QChatAttachmentUploadResp)\>

void

___

### stopUpload

▸ **stopUpload**(`param`): `void`

**`Fn`**

void StopUpload(const std::string& task_id)
停止上传附件

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatAttachmentStopUploadParam`](../wiki/qchat_def.attachment_def.QChatAttachmentStopUploadParam) |

#### Returns

`void`

void

___

### download

▸ **download**(`param`): `Promise`<[`QChatAttachmentDownloadResp`](../wiki/qchat_def.attachment_def.QChatAttachmentDownloadResp)\>

**`Fn`**

download(param: QChatAttachmentDownloadParam)
下载附件

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatAttachmentDownloadParam`](../wiki/qchat_def.attachment_def.QChatAttachmentDownloadParam) |

#### Returns

`Promise`<[`QChatAttachmentDownloadResp`](../wiki/qchat_def.attachment_def.QChatAttachmentDownloadResp)\>

void

___

### stopDownload

▸ **stopDownload**(`param`): `void`

**`Fn`**

stopDownload(param: QChatAttachmentStopDownloadParam)
停止下载附件

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatAttachmentStopDownloadParam`](../wiki/qchat_def.attachment_def.QChatAttachmentStopDownloadParam) |

#### Returns

`void`

void

## Properties

### instance

• **instance**: `any`

#### Defined in

[ts/qchat/attachment.ts:27](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat/attachment.ts#L27)

## Constructors

### constructor

• **new QChatAttachmentModule**()

#### Overrides

EventEmitter&lt;QChatAttachmentEvents\&gt;.constructor
