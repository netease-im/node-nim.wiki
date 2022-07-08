# Module: nim\_def/subscribe\_event\_def

## Table of contents

### Enumerations

- [NIMEventBroadcastType](../wiki/nim_def.subscribe_event_def.NIMEventBroadcastType)
- [NIMEventSyncType](../wiki/nim_def.subscribe_event_def.NIMEventSyncType)
- [NIMEventSubscribeSyncEventType](../wiki/nim_def.subscribe_event_def.NIMEventSubscribeSyncEventType)
- [NIMEventType](../wiki/nim_def.subscribe_event_def.NIMEventType)
- [NIMEventOnlineStateValue](../wiki/nim_def.subscribe_event_def.NIMEventOnlineStateValue)
- [NIMOnlineState](../wiki/nim_def.subscribe_event_def.NIMOnlineState)
- [NIMNetState](../wiki/nim_def.subscribe_event_def.NIMNetState)

### Interfaces

- [EventData](../wiki/nim_def.subscribe_event_def.EventData)
- [EventSubscribeData](../wiki/nim_def.subscribe_event_def.EventSubscribeData)
- [NIMSubscribeEventAPI](../wiki/nim_def.subscribe_event_def.NIMSubscribeEventAPI)

### Type Aliases

- [PushEventCallback](../wiki/nim_def.subscribe_event_def#pusheventcallback)
- [BatchPushEventCallback](../wiki/nim_def.subscribe_event_def#batchpusheventcallback)
- [PublishEventCallback](../wiki/nim_def.subscribe_event_def#publisheventcallback)
- [SubscribeEventCallback](../wiki/nim_def.subscribe_event_def#subscribeeventcallback)
- [UnSubscribeEventCallback](../wiki/nim_def.subscribe_event_def#unsubscribeeventcallback)
- [BatchUnSubscribeEventCallback](../wiki/nim_def.subscribe_event_def#batchunsubscribeeventcallback)
- [QuerySubscribeEventCallback](../wiki/nim_def.subscribe_event_def#querysubscribeeventcallback)

## Type Aliases

### PushEventCallback

Ƭ **PushEventCallback**: (`rescode`: `number`, `result`: [`EventData`](../wiki/nim_def.subscribe_event_def.EventData)) => `void`

#### Type declaration

▸ (`rescode`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | `number` |
| `result` | [`EventData`](../wiki/nim_def.subscribe_event_def.EventData) |

##### Returns

`void`

#### Defined in

[ts/nim_def/subscribe_event_def.ts:78](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/nim_def/subscribe_event_def.ts#L78)

___

### BatchPushEventCallback

Ƭ **BatchPushEventCallback**: (`rescode`: `number`, `result`: [`EventData`](../wiki/nim_def.subscribe_event_def.EventData)[]) => `void`

#### Type declaration

▸ (`rescode`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | `number` |
| `result` | [`EventData`](../wiki/nim_def.subscribe_event_def.EventData)[] |

##### Returns

`void`

#### Defined in

[ts/nim_def/subscribe_event_def.ts:79](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/nim_def/subscribe_event_def.ts#L79)

___

### PublishEventCallback

Ƭ **PublishEventCallback**: (`rescode`: `number`, `eventType`: `number`, `result`: [`EventData`](../wiki/nim_def.subscribe_event_def.EventData)) => `void`

#### Type declaration

▸ (`rescode`, `eventType`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | `number` |
| `eventType` | `number` |
| `result` | [`EventData`](../wiki/nim_def.subscribe_event_def.EventData) |

##### Returns

`void`

#### Defined in

[ts/nim_def/subscribe_event_def.ts:80](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/nim_def/subscribe_event_def.ts#L80)

___

### SubscribeEventCallback

Ƭ **SubscribeEventCallback**: (`rescode`: `number`, `eventType`: `number`, `failedList`: `string`[]) => `void`

#### Type declaration

▸ (`rescode`, `eventType`, `failedList`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | `number` |
| `eventType` | `number` |
| `failedList` | `string`[] |

##### Returns

`void`

#### Defined in

[ts/nim_def/subscribe_event_def.ts:81](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/nim_def/subscribe_event_def.ts#L81)

___

### UnSubscribeEventCallback

Ƭ **UnSubscribeEventCallback**: (`rescode`: `number`, `eventType`: `number`, `failedList`: `string`[]) => `void`

#### Type declaration

▸ (`rescode`, `eventType`, `failedList`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | `number` |
| `eventType` | `number` |
| `failedList` | `string`[] |

##### Returns

`void`

#### Defined in

[ts/nim_def/subscribe_event_def.ts:82](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/nim_def/subscribe_event_def.ts#L82)

___

### BatchUnSubscribeEventCallback

Ƭ **BatchUnSubscribeEventCallback**: (`rescode`: `number`, `eventType`: `number`) => `void`

#### Type declaration

▸ (`rescode`, `eventType`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | `number` |
| `eventType` | `number` |

##### Returns

`void`

#### Defined in

[ts/nim_def/subscribe_event_def.ts:83](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/nim_def/subscribe_event_def.ts#L83)

___

### QuerySubscribeEventCallback

Ƭ **QuerySubscribeEventCallback**: (`rescode`: `number`, `eventType`: `number`, `result`: [`EventSubscribeData`](../wiki/nim_def.subscribe_event_def.EventSubscribeData)[]) => `void`

#### Type declaration

▸ (`rescode`, `eventType`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | `number` |
| `eventType` | `number` |
| `result` | [`EventSubscribeData`](../wiki/nim_def.subscribe_event_def.EventSubscribeData)[] |

##### Returns

`void`

#### Defined in

[ts/nim_def/subscribe_event_def.ts:84](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/nim_def/subscribe_event_def.ts#L84)
