# Interface: NIMSubscribeEventAPI

[subscribe_event_def](../wiki/subscribe_event_def).NIMSubscribeEventAPI

## Table of contents

### Methods

- [BatchUnSubscribe](../wiki/subscribe_event_def.NIMSubscribeEventAPI#batchunsubscribe)
- [CreateOnlineEventConfig](../wiki/subscribe_event_def.NIMSubscribeEventAPI#createonlineeventconfig)
- [Publish](../wiki/subscribe_event_def.NIMSubscribeEventAPI#publish)
- [QuerySubscribe](../wiki/subscribe_event_def.NIMSubscribeEventAPI#querysubscribe)
- [RegBatchPushEventCb](../wiki/subscribe_event_def.NIMSubscribeEventAPI#regbatchpusheventcb)
- [RegPushEventCb](../wiki/subscribe_event_def.NIMSubscribeEventAPI#regpusheventcb)
- [Subscribe](../wiki/subscribe_event_def.NIMSubscribeEventAPI#subscribe)
- [UnSubscribe](../wiki/subscribe_event_def.NIMSubscribeEventAPI#unsubscribe)

## Methods

### BatchUnSubscribe

▸ **BatchUnSubscribe**(`eventType`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventType` | [`NIMEventType`](../wiki/subscribe_event_def.NIMEventType) |
| `cb` | [`NIMBatchUnSubscribeEventCallback`](../wiki/subscribe_event_def.NIMBatchUnSubscribeEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/subscribe_event_def.ts:149](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/subscribe_event_def.ts#L149)

___

### CreateOnlineEventConfig

▸ **CreateOnlineEventConfig**(`config`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `config` | [`NIMEventConfig`](../wiki/subscribe_event_def.NIMEventConfig) |

#### Returns

`string`

#### Defined in

[ts/api/subscribe_event_def.ts:158](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/subscribe_event_def.ts#L158)

___

### Publish

▸ **Publish**(`data`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | [`NIMEventData`](../wiki/subscribe_event_def.NIMEventData) |
| `cb` | [`NIMPublishEventCallback`](../wiki/subscribe_event_def.NIMPublishEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/subscribe_event_def.ts:135](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/subscribe_event_def.ts#L135)

___

### QuerySubscribe

▸ **QuerySubscribe**(`eventType`, `accids`, `cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventType` | [`NIMEventType`](../wiki/subscribe_event_def.NIMEventType) |
| `accids` | `string`[] |
| `cb` | [`NIMQuerySubscribeEventCallback`](../wiki/subscribe_event_def.NIMQuerySubscribeEventCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/subscribe_event_def.ts:153](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/subscribe_event_def.ts#L153)

___

### RegBatchPushEventCb

▸ **RegBatchPushEventCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMBatchPushEventCallback`](../wiki/subscribe_event_def.NIMBatchPushEventCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/subscribe_event_def.ts:133](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/subscribe_event_def.ts#L133)

___

### RegPushEventCb

▸ **RegPushEventCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMPushEventCallback`](../wiki/subscribe_event_def.NIMPushEventCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/subscribe_event_def.ts:131](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/subscribe_event_def.ts#L131)

___

### Subscribe

▸ **Subscribe**(`eventType`, `ttl`, `syncType`, `accids`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventType` | [`NIMEventType`](../wiki/subscribe_event_def.NIMEventType) |
| `ttl` | `number` |
| `syncType` | [`NIMEventSubscribeSyncEventType`](../wiki/subscribe_event_def.NIMEventSubscribeSyncEventType) |
| `accids` | `string`[] |
| `cb` | [`NIMSubscribeEventCallback`](../wiki/subscribe_event_def.NIMSubscribeEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/subscribe_event_def.ts:137](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/subscribe_event_def.ts#L137)

___

### UnSubscribe

▸ **UnSubscribe**(`eventType`, `accids`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventType` | [`NIMEventType`](../wiki/subscribe_event_def.NIMEventType) |
| `accids` | `string`[] |
| `cb` | [`NIMUnSubscribeEventCallback`](../wiki/subscribe_event_def.NIMUnSubscribeEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/subscribe_event_def.ts:144](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/subscribe_event_def.ts#L144)
