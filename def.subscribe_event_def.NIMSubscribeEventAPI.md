# Interface: NIMSubscribeEventAPI

[def/subscribe_event_def](../wiki/def.subscribe_event_def).NIMSubscribeEventAPI

## Table of contents

### Methods

- [BatchUnSubscribe](../wiki/def.subscribe_event_def.NIMSubscribeEventAPI#batchunsubscribe)
- [CreateOnlineEventConfig](../wiki/def.subscribe_event_def.NIMSubscribeEventAPI#createonlineeventconfig)
- [Publish](../wiki/def.subscribe_event_def.NIMSubscribeEventAPI#publish)
- [QuerySubscribe](../wiki/def.subscribe_event_def.NIMSubscribeEventAPI#querysubscribe)
- [RegBatchPushEventCb](../wiki/def.subscribe_event_def.NIMSubscribeEventAPI#regbatchpusheventcb)
- [RegPushEventCb](../wiki/def.subscribe_event_def.NIMSubscribeEventAPI#regpusheventcb)
- [Subscribe](../wiki/def.subscribe_event_def.NIMSubscribeEventAPI#subscribe)
- [UnSubscribe](../wiki/def.subscribe_event_def.NIMSubscribeEventAPI#unsubscribe)

## Methods

### BatchUnSubscribe

▸ **BatchUnSubscribe**(`eventType`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventType` | [`NIMEventType`](../wiki/def.subscribe_event_def.NIMEventType) |
| `cb` | [`NIMBatchUnSubscribeEventCallback`](../wiki/def.subscribe_event_def.NIMBatchUnSubscribeEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/subscribe_event_def.ts:149

___

### CreateOnlineEventConfig

▸ **CreateOnlineEventConfig**(`config`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `config` | [`NIMEventConfig`](../wiki/def.subscribe_event_def.NIMEventConfig) |

#### Returns

`string`

#### Defined in

ts/def/subscribe_event_def.ts:158

___

### Publish

▸ **Publish**(`data`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | [`NIMEventData`](../wiki/def.subscribe_event_def.NIMEventData) |
| `cb` | [`NIMPublishEventCallback`](../wiki/def.subscribe_event_def.NIMPublishEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/subscribe_event_def.ts:135

___

### QuerySubscribe

▸ **QuerySubscribe**(`eventType`, `accids`, `cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventType` | [`NIMEventType`](../wiki/def.subscribe_event_def.NIMEventType) |
| `accids` | `string`[] |
| `cb` | [`NIMQuerySubscribeEventCallback`](../wiki/def.subscribe_event_def.NIMQuerySubscribeEventCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/subscribe_event_def.ts:153

___

### RegBatchPushEventCb

▸ **RegBatchPushEventCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMBatchPushEventCallback`](../wiki/def.subscribe_event_def.NIMBatchPushEventCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/subscribe_event_def.ts:133

___

### RegPushEventCb

▸ **RegPushEventCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMPushEventCallback`](../wiki/def.subscribe_event_def.NIMPushEventCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/subscribe_event_def.ts:131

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
| `cb` | [`NIMSubscribeEventCallback`](../wiki/def.subscribe_event_def.NIMSubscribeEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/subscribe_event_def.ts:137

___

### UnSubscribe

▸ **UnSubscribe**(`eventType`, `accids`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventType` | [`NIMEventType`](../wiki/def.subscribe_event_def.NIMEventType) |
| `accids` | `string`[] |
| `cb` | [`NIMUnSubscribeEventCallback`](../wiki/def.subscribe_event_def.NIMUnSubscribeEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/subscribe_event_def.ts:144
