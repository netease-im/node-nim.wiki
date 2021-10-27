[node-nim](../README.md) / [Exports](../modules.md) / [subscribe\_event\_def](../modules/subscribe_event_def.md) / NIMSubscribeEventAPI

# Interface: NIMSubscribeEventAPI

[subscribe_event_def](../modules/subscribe_event_def.md).NIMSubscribeEventAPI

## Table of contents

### Methods

- [BatchUnSubscribe](subscribe_event_def.NIMSubscribeEventAPI.md#batchunsubscribe)
- [CreateOnlineEventConfig](subscribe_event_def.NIMSubscribeEventAPI.md#createonlineeventconfig)
- [Publish](subscribe_event_def.NIMSubscribeEventAPI.md#publish)
- [QuerySubscribe](subscribe_event_def.NIMSubscribeEventAPI.md#querysubscribe)
- [RegBatchPushEventCb](subscribe_event_def.NIMSubscribeEventAPI.md#regbatchpusheventcb)
- [RegPushEventCb](subscribe_event_def.NIMSubscribeEventAPI.md#regpusheventcb)
- [Subscribe](subscribe_event_def.NIMSubscribeEventAPI.md#subscribe)
- [UnSubscribe](subscribe_event_def.NIMSubscribeEventAPI.md#unsubscribe)

## Methods

### BatchUnSubscribe

▸ **BatchUnSubscribe**(`eventType`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventType` | [`NIMEventType`](../enums/subscribe_event_def.NIMEventType.md) |
| `cb` | [`NIMBatchUnSubscribeEventCallback`](subscribe_event_def.NIMBatchUnSubscribeEventCallback.md) |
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
| `config` | [`NIMEventConfig`](subscribe_event_def.NIMEventConfig.md) |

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
| `data` | [`NIMEventData`](subscribe_event_def.NIMEventData.md) |
| `cb` | [`NIMPublishEventCallback`](subscribe_event_def.NIMPublishEventCallback.md) |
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
| `eventType` | [`NIMEventType`](../enums/subscribe_event_def.NIMEventType.md) |
| `accids` | `string`[] |
| `cb` | [`NIMQuerySubscribeEventCallback`](subscribe_event_def.NIMQuerySubscribeEventCallback.md) |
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
| `cb` | [`NIMBatchPushEventCallback`](subscribe_event_def.NIMBatchPushEventCallback.md) |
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
| `cb` | [`NIMPushEventCallback`](subscribe_event_def.NIMPushEventCallback.md) |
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
| `eventType` | [`NIMEventType`](../enums/subscribe_event_def.NIMEventType.md) |
| `ttl` | `number` |
| `syncType` | [`NIMEventSubscribeSyncEventType`](../enums/subscribe_event_def.NIMEventSubscribeSyncEventType.md) |
| `accids` | `string`[] |
| `cb` | [`NIMSubscribeEventCallback`](subscribe_event_def.NIMSubscribeEventCallback.md) |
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
| `eventType` | [`NIMEventType`](../enums/subscribe_event_def.NIMEventType.md) |
| `accids` | `string`[] |
| `cb` | [`NIMUnSubscribeEventCallback`](subscribe_event_def.NIMUnSubscribeEventCallback.md) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/subscribe_event_def.ts:144](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/subscribe_event_def.ts#L144)
