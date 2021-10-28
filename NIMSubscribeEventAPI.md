# Interface: NIMSubscribeEventAPI

## Table of contents

### Methods

- [BatchUnSubscribe](../wiki/NIMSubscribeEventAPI#batchunsubscribe)
- [CreateOnlineEventConfig](../wiki/NIMSubscribeEventAPI#createonlineeventconfig)
- [Publish](../wiki/NIMSubscribeEventAPI#publish)
- [QuerySubscribe](../wiki/NIMSubscribeEventAPI#querysubscribe)
- [RegBatchPushEventCb](../wiki/NIMSubscribeEventAPI#regbatchpusheventcb)
- [RegPushEventCb](../wiki/NIMSubscribeEventAPI#regpusheventcb)
- [Subscribe](../wiki/NIMSubscribeEventAPI#subscribe)
- [UnSubscribe](../wiki/NIMSubscribeEventAPI#unsubscribe)

## Methods

### BatchUnSubscribe

▸ **BatchUnSubscribe**(`eventType`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventType` | [`NIMEventType`](../wiki/NIMEventType) |
| `cb` | [`NIMBatchUnSubscribeEventCallback`](../wiki/NIMBatchUnSubscribeEventCallback) |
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
| `config` | [`NIMEventConfig`](../wiki/NIMEventConfig) |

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
| `data` | [`NIMEventData`](../wiki/NIMEventData) |
| `cb` | [`NIMPublishEventCallback`](../wiki/NIMPublishEventCallback) |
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
| `eventType` | [`NIMEventType`](../wiki/NIMEventType) |
| `accids` | `string`[] |
| `cb` | [`NIMQuerySubscribeEventCallback`](../wiki/NIMQuerySubscribeEventCallback) |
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
| `cb` | [`NIMBatchPushEventCallback`](../wiki/NIMBatchPushEventCallback) |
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
| `cb` | [`NIMPushEventCallback`](../wiki/NIMPushEventCallback) |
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
| `eventType` | [`NIMEventType`](../wiki/NIMEventType) |
| `ttl` | `number` |
| `syncType` | [`NIMEventSubscribeSyncEventType`](../wiki/NIMEventSubscribeSyncEventType) |
| `accids` | `string`[] |
| `cb` | [`NIMSubscribeEventCallback`](../wiki/NIMSubscribeEventCallback) |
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
| `eventType` | [`NIMEventType`](../wiki/NIMEventType) |
| `accids` | `string`[] |
| `cb` | [`NIMUnSubscribeEventCallback`](../wiki/NIMUnSubscribeEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/subscribe_event_def.ts:144
