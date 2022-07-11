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

Ƭ **PushEventCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `result`: [`EventData`](../wiki/nim_def.subscribe_event_def.EventData)) => `void`

#### Type declaration

▸ (`rescode`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `result` | [`EventData`](../wiki/nim_def.subscribe_event_def.EventData) |

##### Returns

`void`

#### Defined in

[ts/nim_def/subscribe_event_def.ts:80](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/subscribe_event_def.ts#L80)

___

### BatchPushEventCallback

Ƭ **BatchPushEventCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `result`: [`EventData`](../wiki/nim_def.subscribe_event_def.EventData)[]) => `void`

#### Type declaration

▸ (`rescode`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `result` | [`EventData`](../wiki/nim_def.subscribe_event_def.EventData)[] |

##### Returns

`void`

#### Defined in

[ts/nim_def/subscribe_event_def.ts:81](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/subscribe_event_def.ts#L81)

___

### PublishEventCallback

Ƭ **PublishEventCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `eventType`: `number`, `result`: [`EventData`](../wiki/nim_def.subscribe_event_def.EventData)) => `void`

#### Type declaration

▸ (`rescode`, `eventType`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `eventType` | `number` |
| `result` | [`EventData`](../wiki/nim_def.subscribe_event_def.EventData) |

##### Returns

`void`

#### Defined in

[ts/nim_def/subscribe_event_def.ts:82](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/subscribe_event_def.ts#L82)

___

### SubscribeEventCallback

Ƭ **SubscribeEventCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `eventType`: `number`, `failedList`: `string`[]) => `void`

#### Type declaration

▸ (`rescode`, `eventType`, `failedList`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `eventType` | `number` |
| `failedList` | `string`[] |

##### Returns

`void`

#### Defined in

[ts/nim_def/subscribe_event_def.ts:83](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/subscribe_event_def.ts#L83)

___

### UnSubscribeEventCallback

Ƭ **UnSubscribeEventCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `eventType`: `number`, `failedList`: `string`[]) => `void`

#### Type declaration

▸ (`rescode`, `eventType`, `failedList`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `eventType` | `number` |
| `failedList` | `string`[] |

##### Returns

`void`

#### Defined in

[ts/nim_def/subscribe_event_def.ts:84](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/subscribe_event_def.ts#L84)

___

### BatchUnSubscribeEventCallback

Ƭ **BatchUnSubscribeEventCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `eventType`: `number`) => `void`

#### Type declaration

▸ (`rescode`, `eventType`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `eventType` | `number` |

##### Returns

`void`

#### Defined in

[ts/nim_def/subscribe_event_def.ts:85](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/subscribe_event_def.ts#L85)

___

### QuerySubscribeEventCallback

Ƭ **QuerySubscribeEventCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `eventType`: `number`, `result`: [`EventSubscribeData`](../wiki/nim_def.subscribe_event_def.EventSubscribeData)[]) => `void`

#### Type declaration

▸ (`rescode`, `eventType`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `eventType` | `number` |
| `result` | [`EventSubscribeData`](../wiki/nim_def.subscribe_event_def.EventSubscribeData)[] |

##### Returns

`void`

#### Defined in

[ts/nim_def/subscribe_event_def.ts:86](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/subscribe_event_def.ts#L86)
