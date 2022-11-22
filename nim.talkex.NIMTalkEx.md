# Class: NIMTalkEx

[nim/talkex](../wiki/nim.talkex).NIMTalkEx

## Hierarchy

- `EventEmitter`<[`NIMTalkExEvents`](../wiki/nim.talkex.NIMTalkExEvents)\>

  ↳ **`NIMTalkEx`**

## Table of contents

### Methods

- [eventNames](../wiki/nim.talkex.NIMTalkEx#eventnames)
- [listeners](../wiki/nim.talkex.NIMTalkEx#listeners)
- [listenerCount](../wiki/nim.talkex.NIMTalkEx#listenercount)
- [emit](../wiki/nim.talkex.NIMTalkEx#emit)
- [on](../wiki/nim.talkex.NIMTalkEx#on)
- [addListener](../wiki/nim.talkex.NIMTalkEx#addlistener)
- [once](../wiki/nim.talkex.NIMTalkEx#once)
- [removeListener](../wiki/nim.talkex.NIMTalkEx#removelistener)
- [off](../wiki/nim.talkex.NIMTalkEx#off)
- [removeAllListeners](../wiki/nim.talkex.NIMTalkEx#removealllisteners)
- [initEventHandlers](../wiki/nim.talkex.NIMTalkEx#initeventhandlers)
- [addCollect](../wiki/nim.talkex.NIMTalkEx#addcollect)
- [removeCollects](../wiki/nim.talkex.NIMTalkEx#removecollects)
- [updateCollectExt](../wiki/nim.talkex.NIMTalkEx#updatecollectext)
- [queryCollectList](../wiki/nim.talkex.NIMTalkEx#querycollectlist)
- [addQuickComment](../wiki/nim.talkex.NIMTalkEx#addquickcomment)
- [removeQuickComment](../wiki/nim.talkex.NIMTalkEx#removequickcomment)
- [queryQuickCommentList](../wiki/nim.talkex.NIMTalkEx#queryquickcommentlist)
- [addPinMessage](../wiki/nim.talkex.NIMTalkEx#addpinmessage)
- [unPinMessage](../wiki/nim.talkex.NIMTalkEx#unpinmessage)
- [updatePinMessage](../wiki/nim.talkex.NIMTalkEx#updatepinmessage)
- [queryAllPinMessage](../wiki/nim.talkex.NIMTalkEx#queryallpinmessage)

### Properties

- [talkex](../wiki/nim.talkex.NIMTalkEx#talkex)

### Constructors

- [constructor](../wiki/nim.talkex.NIMTalkEx#constructor)

## Methods

### eventNames

▸ **eventNames**(): keyof [`NIMTalkExEvents`](../wiki/nim.talkex.NIMTalkExEvents)[]

Return an array listing the events for which the emitter has registered
listeners.

#### Returns

keyof [`NIMTalkExEvents`](../wiki/nim.talkex.NIMTalkExEvents)[]

#### Inherited from

EventEmitter.eventNames

#### Defined in

node_modules/eventemitter3/index.d.ts:15

___

### listeners

▸ **listeners**<`T`\>(`event`): (...`args`: `ArgumentMap`<[`NIMTalkExEvents`](../wiki/nim.talkex.NIMTalkExEvents)\>[`Extract`<`T`, keyof [`NIMTalkExEvents`](../wiki/nim.talkex.NIMTalkExEvents)\>]) => `void`[]

Return the listeners registered for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`NIMTalkExEvents`](../wiki/nim.talkex.NIMTalkExEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |

#### Returns

(...`args`: `ArgumentMap`<[`NIMTalkExEvents`](../wiki/nim.talkex.NIMTalkExEvents)\>[`Extract`<`T`, keyof [`NIMTalkExEvents`](../wiki/nim.talkex.NIMTalkExEvents)\>]) => `void`[]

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
| `event` | keyof [`NIMTalkExEvents`](../wiki/nim.talkex.NIMTalkExEvents) |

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
| `T` | extends keyof [`NIMTalkExEvents`](../wiki/nim.talkex.NIMTalkExEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `...args` | `ArgumentMap`<[`NIMTalkExEvents`](../wiki/nim.talkex.NIMTalkExEvents)\>[`Extract`<`T`, keyof [`NIMTalkExEvents`](../wiki/nim.talkex.NIMTalkExEvents)\>] |

#### Returns

`boolean`

#### Inherited from

EventEmitter.emit

#### Defined in

node_modules/eventemitter3/index.d.ts:32

___

### on

▸ **on**<`T`\>(`event`, `fn`, `context?`): [`NIMTalkEx`](../wiki/nim.talkex.NIMTalkEx)

Add a listener for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`NIMTalkExEvents`](../wiki/nim.talkex.NIMTalkExEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`NIMTalkExEvents`](../wiki/nim.talkex.NIMTalkExEvents)\>[`Extract`<`T`, keyof [`NIMTalkExEvents`](../wiki/nim.talkex.NIMTalkExEvents)\>]) => `void` |
| `context?` | `any` |

#### Returns

[`NIMTalkEx`](../wiki/nim.talkex.NIMTalkEx)

#### Inherited from

EventEmitter.on

#### Defined in

node_modules/eventemitter3/index.d.ts:40

___

### addListener

▸ **addListener**<`T`\>(`event`, `fn`, `context?`): [`NIMTalkEx`](../wiki/nim.talkex.NIMTalkEx)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`NIMTalkExEvents`](../wiki/nim.talkex.NIMTalkExEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`NIMTalkExEvents`](../wiki/nim.talkex.NIMTalkExEvents)\>[`Extract`<`T`, keyof [`NIMTalkExEvents`](../wiki/nim.talkex.NIMTalkExEvents)\>]) => `void` |
| `context?` | `any` |

#### Returns

[`NIMTalkEx`](../wiki/nim.talkex.NIMTalkEx)

#### Inherited from

EventEmitter.addListener

#### Defined in

node_modules/eventemitter3/index.d.ts:45

___

### once

▸ **once**<`T`\>(`event`, `fn`, `context?`): [`NIMTalkEx`](../wiki/nim.talkex.NIMTalkEx)

Add a one-time listener for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`NIMTalkExEvents`](../wiki/nim.talkex.NIMTalkExEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`NIMTalkExEvents`](../wiki/nim.talkex.NIMTalkExEvents)\>[`Extract`<`T`, keyof [`NIMTalkExEvents`](../wiki/nim.talkex.NIMTalkExEvents)\>]) => `void` |
| `context?` | `any` |

#### Returns

[`NIMTalkEx`](../wiki/nim.talkex.NIMTalkEx)

#### Inherited from

EventEmitter.once

#### Defined in

node_modules/eventemitter3/index.d.ts:54

___

### removeListener

▸ **removeListener**<`T`\>(`event`, `fn?`, `context?`, `once?`): [`NIMTalkEx`](../wiki/nim.talkex.NIMTalkEx)

Remove the listeners of a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`NIMTalkExEvents`](../wiki/nim.talkex.NIMTalkExEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn?` | (...`args`: `ArgumentMap`<[`NIMTalkExEvents`](../wiki/nim.talkex.NIMTalkExEvents)\>[`Extract`<`T`, keyof [`NIMTalkExEvents`](../wiki/nim.talkex.NIMTalkExEvents)\>]) => `void` |
| `context?` | `any` |
| `once?` | `boolean` |

#### Returns

[`NIMTalkEx`](../wiki/nim.talkex.NIMTalkEx)

#### Inherited from

EventEmitter.removeListener

#### Defined in

node_modules/eventemitter3/index.d.ts:63

___

### off

▸ **off**<`T`\>(`event`, `fn?`, `context?`, `once?`): [`NIMTalkEx`](../wiki/nim.talkex.NIMTalkEx)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`NIMTalkExEvents`](../wiki/nim.talkex.NIMTalkExEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn?` | (...`args`: `ArgumentMap`<[`NIMTalkExEvents`](../wiki/nim.talkex.NIMTalkExEvents)\>[`Extract`<`T`, keyof [`NIMTalkExEvents`](../wiki/nim.talkex.NIMTalkExEvents)\>]) => `void` |
| `context?` | `any` |
| `once?` | `boolean` |

#### Returns

[`NIMTalkEx`](../wiki/nim.talkex.NIMTalkEx)

#### Inherited from

EventEmitter.off

#### Defined in

node_modules/eventemitter3/index.d.ts:69

___

### removeAllListeners

▸ **removeAllListeners**(`event?`): [`NIMTalkEx`](../wiki/nim.talkex.NIMTalkEx)

Remove all listeners, or those of the specified event.

#### Parameters

| Name | Type |
| :------ | :------ |
| `event?` | keyof [`NIMTalkExEvents`](../wiki/nim.talkex.NIMTalkExEvents) |

#### Returns

[`NIMTalkEx`](../wiki/nim.talkex.NIMTalkEx)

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

ts/nim/talkex.ts:53

___

### addCollect

▸ **addCollect**(`collect_info`, `cb`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`CollectInfo`](../wiki/nim_def.talkex_def.CollectInfo)]\>

添加收藏

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `collect_info` | [`CollectInfo`](../wiki/nim_def.talkex_def.CollectInfo) | 收藏内容 |
| `cb` | ``null`` \| [`AddCollectCallback`](../wiki/nim_def.talkex_def#addcollectcallback) | 执行结果回调函数 |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`CollectInfo`](../wiki/nim_def.talkex_def.CollectInfo)]\>

void 无返回值

#### Defined in

ts/nim/talkex.ts:63

___

### removeCollects

▸ **removeCollects**(`collect_list`, `cb`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `number`]\>

批量删除收藏

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `collect_list` | [`RemoveCollectsParm`](../wiki/nim_def.talkex_def.RemoveCollectsParm) | 要删除的收藏列表 |
| `cb` | ``null`` \| [`RemoveCollectsCallback`](../wiki/nim_def.talkex_def#removecollectscallback) | 执行结果回调函数 |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `number`]\>

void 无返回值

#### Defined in

ts/nim/talkex.ts:79

___

### updateCollectExt

▸ **updateCollectExt**(`collect_match_param`, `ext`, `cb`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`CollectInfo`](../wiki/nim_def.talkex_def.CollectInfo)]\>

更新收藏扩展字段

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `collect_match_param` | [`MatchCollectParm`](../wiki/nim_def.talkex_def.MatchCollectParm) | 根据收藏的id 与 create time去匹配收藏内容 |
| `ext` | `string` | 收藏的扩展字段内容 |
| `cb` | ``null`` \| [`UpdateCollectCallback`](../wiki/nim_def.talkex_def#updatecollectcallback) | 执行结果回调函数 |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`CollectInfo`](../wiki/nim_def.talkex_def.CollectInfo)]\>

void 无返回值

#### Defined in

ts/nim/talkex.ts:96

___

### queryCollectList

▸ **queryCollectList**(`query_collect_list_param`, `cb`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `number`, [`CollectInfoList`](../wiki/nim_def.talkex_def.CollectInfoList)]\>

分页查询收藏列表

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `query_collect_list_param` | [`QueryCollectsParm`](../wiki/nim_def.talkex_def.QueryCollectsParm) | 查询参数 |
| `cb` | ``null`` \| [`QueryCollectsCallback`](../wiki/nim_def.talkex_def#querycollectscallback) | 执行结果回调函数 |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `number`, [`CollectInfoList`](../wiki/nim_def.talkex_def.CollectInfoList)]\>

void 无返回值

#### Defined in

ts/nim/talkex.ts:112

___

### addQuickComment

▸ **addQuickComment**(`msg`, `info`, `cb`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`QuickCommentInfo`](../wiki/nim_def.talkex_def.QuickCommentInfo)]\>

添加快捷回复

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `msg` | [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage) | 被回复的消息 |
| `info` | [`QuickCommentInfo`](../wiki/nim_def.talkex_def.QuickCommentInfo) | 回复的内容及设置 |
| `cb` | ``null`` \| [`AddQuickCommentCallback`](../wiki/nim_def.talkex_def#addquickcommentcallback) | 执行结果回调函数 |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`QuickCommentInfo`](../wiki/nim_def.talkex_def.QuickCommentInfo)]\>

void 无返回值

#### Defined in

ts/nim/talkex.ts:129

___

### removeQuickComment

▸ **removeQuickComment**(`msg`, `param`, `cb`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`]\>

删除快捷回复

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `msg` | [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage) | 被删除的消息 |
| `param` | [`RemoveQuickCommentParam`](../wiki/nim_def.talkex_def.RemoveQuickCommentParam) | 删除设置 |
| `cb` | ``null`` \| [`RemoveQuickCommentCallback`](../wiki/nim_def.talkex_def#removequickcommentcallback) | 执行结果回调函数 |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`]\>

void 无返回值

#### Defined in

ts/nim/talkex.ts:146

___

### queryQuickCommentList

▸ **queryQuickCommentList**(`query_param`, `cb`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`QueryQuickCommentsResponse`](../wiki/nim_def.talkex_def.QueryQuickCommentsResponse)]\>

查询快捷回复

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `query_param` | [`QueryQuickCommentsParam`](../wiki/nim_def.talkex_def.QueryQuickCommentsParam) | 查询参数，一次最多只能查询20条消息的快捷回复 |
| `cb` | ``null`` \| [`QueryQuickCommentCallback`](../wiki/nim_def.talkex_def#queryquickcommentcallback) | 执行结果回调函数 |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`QueryQuickCommentsResponse`](../wiki/nim_def.talkex_def.QueryQuickCommentsResponse)]\>

void 无返回值

#### Defined in

ts/nim/talkex.ts:162

___

### addPinMessage

▸ **addPinMessage**(`msg`, `info`, `cb`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`, `number`, [`PinMessageInfo`](../wiki/nim_def.talkex_def.PinMessageInfo)]\>

Pin某条消息

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `msg` | [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage) | 要Pin的消息 |
| `info` | [`PinMessageInfo`](../wiki/nim_def.talkex_def.PinMessageInfo) | - |
| `cb` | ``null`` \| [`PinMessageCallback`](../wiki/nim_def.talkex_def#pinmessagecallback) | 执行结果回调函数 |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`, `number`, [`PinMessageInfo`](../wiki/nim_def.talkex_def.PinMessageInfo)]\>

void 无返回值

#### Defined in

ts/nim/talkex.ts:180

___

### unPinMessage

▸ **unPinMessage**(`modify_param`, `cb`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`, `number`, `string`]\>

取消Pin某条消息

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `modify_param` | [`ModifyPinMessageParam`](../wiki/nim_def.talkex_def.ModifyPinMessageParam) | UnPin Message 参数 |
| `cb` | ``null`` \| [`UnPinMessageCallback`](../wiki/nim_def.talkex_def#unpinmessagecallback) | 执行结果回调函数 |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`, `number`, `string`]\>

void 无返回值

#### Defined in

ts/nim/talkex.ts:196

___

### updatePinMessage

▸ **updatePinMessage**(`modify_param`, `cb`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`, `number`, [`PinMessageInfo`](../wiki/nim_def.talkex_def.PinMessageInfo)]\>

更新 Pin Message ext字段

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `modify_param` | [`ModifyPinMessageParam`](../wiki/nim_def.talkex_def.ModifyPinMessageParam) | 更新 Pin Message 参数 |
| `cb` | ``null`` \| [`UpdatePinMessageCallback`](../wiki/nim_def.talkex_def#updatepinmessagecallback) | 执行结果回调函数 |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`, `number`, [`PinMessageInfo`](../wiki/nim_def.talkex_def.PinMessageInfo)]\>

void 无返回值

#### Defined in

ts/nim/talkex.ts:212

___

### queryAllPinMessage

▸ **queryAllPinMessage**(`session`, `to_type`, `cb`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`, `number`, [`QueryAllPinMessageResponse`](../wiki/nim_def.talkex_def.QueryAllPinMessageResponse)]\>

查询会话的所有 Pin Message

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `session` | `string` | 会话ID |
| `to_type` | `number` | 会话类型 |
| `cb` | ``null`` \| [`QueryPinMessageCallback`](../wiki/nim_def.talkex_def#querypinmessagecallback) | 执行结果回调函数 |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`, `number`, [`QueryAllPinMessageResponse`](../wiki/nim_def.talkex_def.QueryAllPinMessageResponse)]\>

void 无返回值

#### Defined in

ts/nim/talkex.ts:229

## Properties

### talkex

• **talkex**: [`NIMTalkExAPI`](../wiki/nim_def.talkex_def.NIMTalkExAPI)

#### Defined in

ts/nim/talkex.ts:46

## Constructors

### constructor

• **new NIMTalkEx**()

#### Overrides

EventEmitter&lt;NIMTalkExEvents\&gt;.constructor

#### Defined in

ts/nim/talkex.ts:47
