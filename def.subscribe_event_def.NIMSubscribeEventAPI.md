# Interface: NIMSubscribeEventAPI

[def/subscribe_event_def](../wiki/def.subscribe_event_def).NIMSubscribeEventAPI

## Table of contents

### Methods

- [InitEventHandlers](../wiki/def.subscribe_event_def.NIMSubscribeEventAPI#initeventhandlers)
- [Publish](../wiki/def.subscribe_event_def.NIMSubscribeEventAPI#publish)
- [Subscribe](../wiki/def.subscribe_event_def.NIMSubscribeEventAPI#subscribe)
- [UnSubscribe](../wiki/def.subscribe_event_def.NIMSubscribeEventAPI#unsubscribe)
- [BatchUnSubscribe](../wiki/def.subscribe_event_def.NIMSubscribeEventAPI#batchunsubscribe)
- [QuerySubscribe](../wiki/def.subscribe_event_def.NIMSubscribeEventAPI#querysubscribe)

## Methods

### InitEventHandlers

▸ **InitEventHandlers**(): `void`

#### Returns

`void`

#### Defined in

[ts/def/subscribe_event_def.ts:88](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/subscribe_event_def.ts#L88)

___

### Publish

▸ **Publish**(`data`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | [`EventData`](../wiki/def.subscribe_event_def.EventData) |
| `cb` | [`PublishEventCallback`](../wiki/def.subscribe_event_def#publisheventcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/subscribe_event_def.ts:90](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/subscribe_event_def.ts#L90)

___

### Subscribe

▸ **Subscribe**(`eventType`, `ttl`, `syncType`, `accids`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventType` | [`NIMEventType`](../wiki/def.subscribe_event_def.NIMEventType) |
| `ttl` | `number` |
| `syncType` | [`NIMEventSubscribeSyncEventType`](../wiki/def.subscribe_event_def.NIMEventSubscribeSyncEventType) |
| `accids` | `string`[] |
| `cb` | [`SubscribeEventCallback`](../wiki/def.subscribe_event_def#subscribeeventcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/subscribe_event_def.ts:92](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/subscribe_event_def.ts#L92)

___

### UnSubscribe

▸ **UnSubscribe**(`eventType`, `accids`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventType` | [`NIMEventType`](../wiki/def.subscribe_event_def.NIMEventType) |
| `accids` | `string`[] |
| `cb` | [`UnSubscribeEventCallback`](../wiki/def.subscribe_event_def#unsubscribeeventcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/subscribe_event_def.ts:99](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/subscribe_event_def.ts#L99)

___

### BatchUnSubscribe

▸ **BatchUnSubscribe**(`eventType`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventType` | [`NIMEventType`](../wiki/def.subscribe_event_def.NIMEventType) |
| `cb` | [`BatchUnSubscribeEventCallback`](../wiki/def.subscribe_event_def#batchunsubscribeeventcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/subscribe_event_def.ts:104](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/subscribe_event_def.ts#L104)

___

### QuerySubscribe

▸ **QuerySubscribe**(`eventType`, `accids`, `cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventType` | [`NIMEventType`](../wiki/def.subscribe_event_def.NIMEventType) |
| `accids` | `string`[] |
| `cb` | [`QuerySubscribeEventCallback`](../wiki/def.subscribe_event_def#querysubscribeeventcallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/def/subscribe_event_def.ts:108](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/subscribe_event_def.ts#L108)
