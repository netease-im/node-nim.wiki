# Interface: NIMSubscribeEventAPI

[nim_def/subscribe_event_def](../wiki/nim_def.subscribe_event_def).NIMSubscribeEventAPI

## Table of contents

### Methods

- [InitEventHandlers](../wiki/nim_def.subscribe_event_def.NIMSubscribeEventAPI#initeventhandlers)
- [Publish](../wiki/nim_def.subscribe_event_def.NIMSubscribeEventAPI#publish)
- [Subscribe](../wiki/nim_def.subscribe_event_def.NIMSubscribeEventAPI#subscribe)
- [UnSubscribe](../wiki/nim_def.subscribe_event_def.NIMSubscribeEventAPI#unsubscribe)
- [BatchUnSubscribe](../wiki/nim_def.subscribe_event_def.NIMSubscribeEventAPI#batchunsubscribe)
- [QuerySubscribe](../wiki/nim_def.subscribe_event_def.NIMSubscribeEventAPI#querysubscribe)

## Methods

### InitEventHandlers

▸ **InitEventHandlers**(): `void`

#### Returns

`void`

#### Defined in

ts/nim_def/subscribe_event_def.ts:89

___

### Publish

▸ **Publish**(`data`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | [`EventData`](../wiki/nim_def.subscribe_event_def.EventData) |
| `cb` | ``null`` \| [`PublishEventCallback`](../wiki/nim_def.subscribe_event_def#publisheventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/subscribe_event_def.ts:91

___

### Subscribe

▸ **Subscribe**(`eventType`, `ttl`, `syncType`, `accids`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventType` | [`NIMEventType`](../wiki/nim_def.subscribe_event_def.NIMEventType) |
| `ttl` | `number` |
| `syncType` | [`NIMEventSubscribeSyncEventType`](../wiki/nim_def.subscribe_event_def.NIMEventSubscribeSyncEventType) |
| `accids` | `string`[] |
| `cb` | ``null`` \| [`SubscribeEventCallback`](../wiki/nim_def.subscribe_event_def#subscribeeventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/subscribe_event_def.ts:93

___

### UnSubscribe

▸ **UnSubscribe**(`eventType`, `accids`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventType` | [`NIMEventType`](../wiki/nim_def.subscribe_event_def.NIMEventType) |
| `accids` | `string`[] |
| `cb` | ``null`` \| [`UnSubscribeEventCallback`](../wiki/nim_def.subscribe_event_def#unsubscribeeventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/subscribe_event_def.ts:102

___

### BatchUnSubscribe

▸ **BatchUnSubscribe**(`eventType`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventType` | [`NIMEventType`](../wiki/nim_def.subscribe_event_def.NIMEventType) |
| `cb` | ``null`` \| [`BatchUnSubscribeEventCallback`](../wiki/nim_def.subscribe_event_def#batchunsubscribeeventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/subscribe_event_def.ts:104

___

### QuerySubscribe

▸ **QuerySubscribe**(`eventType`, `accids`, `cb`, `jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventType` | [`NIMEventType`](../wiki/nim_def.subscribe_event_def.NIMEventType) |
| `accids` | `string`[] |
| `cb` | ``null`` \| [`QuerySubscribeEventCallback`](../wiki/nim_def.subscribe_event_def#querysubscribeeventcallback) |
| `jsonExtension` | `string` |

#### Returns

`void`

#### Defined in

ts/nim_def/subscribe_event_def.ts:106
