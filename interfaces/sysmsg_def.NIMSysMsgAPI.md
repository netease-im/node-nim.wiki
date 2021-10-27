[node-nim](../README.md) / [Exports](../modules.md) / [sysmsg\_def](../modules/sysmsg_def.md) / NIMSysMsgAPI

# Interface: NIMSysMsgAPI

[sysmsg_def](../modules/sysmsg_def.md).NIMSysMsgAPI

## Table of contents

### Methods

- [DeleteAllAsync](sysmsg_def.NIMSysMsgAPI.md#deleteallasync)
- [DeleteAsync](sysmsg_def.NIMSysMsgAPI.md#deleteasync)
- [DeleteByTypeAsync](sysmsg_def.NIMSysMsgAPI.md#deletebytypeasync)
- [QueryMsgAsync](sysmsg_def.NIMSysMsgAPI.md#querymsgasync)
- [QueryUnreadCount](sysmsg_def.NIMSysMsgAPI.md#queryunreadcount)
- [ReadAllAsync](sysmsg_def.NIMSysMsgAPI.md#readallasync)
- [RegSendCustomSysmsgCb](sysmsg_def.NIMSysMsgAPI.md#regsendcustomsysmsgcb)
- [RegSysmsgCb](sysmsg_def.NIMSysMsgAPI.md#regsysmsgcb)
- [SendCustomNotificationMsg](sysmsg_def.NIMSysMsgAPI.md#sendcustomnotificationmsg)
- [SetStatusAsync](sysmsg_def.NIMSysMsgAPI.md#setstatusasync)
- [SetStatusByTypeAsync](sysmsg_def.NIMSysMsgAPI.md#setstatusbytypeasync)

## Methods

### DeleteAllAsync

▸ **DeleteAllAsync**(`cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMNotifySysmsgResCallback`](sysmsg_def.NIMNotifySysmsgResCallback.md) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/sysmsg_def.ts:98](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/sysmsg_def.ts#L98)

___

### DeleteAsync

▸ **DeleteAsync**(`msg_id`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg_id` | `number` |
| `cb` | [`NIMNotifySingleSysmsgCallback`](sysmsg_def.NIMNotifySingleSysmsgCallback.md) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/sysmsg_def.ts:94](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/sysmsg_def.ts#L94)

___

### DeleteByTypeAsync

▸ **DeleteByTypeAsync**(`type`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | [`NIMSysMsgType`](../enums/sysmsg_def.NIMSysMsgType.md) |
| `cb` | [`NIMNotifySysmsgResCallback`](sysmsg_def.NIMNotifySysmsgResCallback.md) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/sysmsg_def.ts:105](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/sysmsg_def.ts#L105)

___

### QueryMsgAsync

▸ **QueryMsgAsync**(`limit_count`, `last_time`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `limit_count` | `number` |
| `last_time` | `number` |
| `cb` | [`NIMQuerySysmsgCallback`](sysmsg_def.NIMQuerySysmsgCallback.md) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/sysmsg_def.ts:80](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/sysmsg_def.ts#L80)

___

### QueryUnreadCount

▸ **QueryUnreadCount**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMNotifySysmsgResCallback`](sysmsg_def.NIMNotifySysmsgResCallback.md) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/sysmsg_def.ts:85](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/sysmsg_def.ts#L85)

___

### ReadAllAsync

▸ **ReadAllAsync**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMNotifySysmsgResCallback`](sysmsg_def.NIMNotifySysmsgResCallback.md) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/sysmsg_def.ts:92](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/sysmsg_def.ts#L92)

___

### RegSendCustomSysmsgCb

▸ **RegSendCustomSysmsgCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMSendCustomSysmsgCallback`](sysmsg_def.NIMSendCustomSysmsgCallback.md) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/sysmsg_def.ts:76](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/sysmsg_def.ts#L76)

___

### RegSysmsgCb

▸ **RegSysmsgCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMSysmsgCallback`](sysmsg_def.NIMSysmsgCallback.md) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/sysmsg_def.ts:74](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/sysmsg_def.ts#L74)

___

### SendCustomNotificationMsg

▸ **SendCustomNotificationMsg**(`msg`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`NIMSystemMsg`](sysmsg_def.NIMSystemMsg.md) |

#### Returns

`void`

#### Defined in

[ts/api/sysmsg_def.ts:78](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/sysmsg_def.ts#L78)

___

### SetStatusAsync

▸ **SetStatusAsync**(`msg_id`, `status`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg_id` | `number` |
| `status` | [`NIMSysMsgStatus`](../enums/sysmsg_def.NIMSysMsgStatus.md) |
| `cb` | [`NIMNotifySingleSysmsgCallback`](sysmsg_def.NIMNotifySingleSysmsgCallback.md) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/sysmsg_def.ts:87](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/sysmsg_def.ts#L87)

___

### SetStatusByTypeAsync

▸ **SetStatusByTypeAsync**(`type`, `status`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | [`NIMSysMsgType`](../enums/sysmsg_def.NIMSysMsgType.md) |
| `status` | [`NIMSysMsgStatus`](../enums/sysmsg_def.NIMSysMsgStatus.md) |
| `cb` | [`NIMNotifySysmsgResCallback`](sysmsg_def.NIMNotifySysmsgResCallback.md) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/sysmsg_def.ts:100](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/sysmsg_def.ts#L100)
