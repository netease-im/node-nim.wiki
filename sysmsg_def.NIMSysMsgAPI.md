# Interface: NIMSysMsgAPI

[sysmsg_def](../wiki/sysmsg_def).NIMSysMsgAPI

## Table of contents

### Methods

- [DeleteAllAsync](../wiki/sysmsg_def.NIMSysMsgAPI#deleteallasync)
- [DeleteAsync](../wiki/sysmsg_def.NIMSysMsgAPI#deleteasync)
- [DeleteByTypeAsync](../wiki/sysmsg_def.NIMSysMsgAPI#deletebytypeasync)
- [QueryMsgAsync](../wiki/sysmsg_def.NIMSysMsgAPI#querymsgasync)
- [QueryUnreadCount](../wiki/sysmsg_def.NIMSysMsgAPI#queryunreadcount)
- [ReadAllAsync](../wiki/sysmsg_def.NIMSysMsgAPI#readallasync)
- [RegSendCustomSysmsgCb](../wiki/sysmsg_def.NIMSysMsgAPI#regsendcustomsysmsgcb)
- [RegSysmsgCb](../wiki/sysmsg_def.NIMSysMsgAPI#regsysmsgcb)
- [SendCustomNotificationMsg](../wiki/sysmsg_def.NIMSysMsgAPI#sendcustomnotificationmsg)
- [SetStatusAsync](../wiki/sysmsg_def.NIMSysMsgAPI#setstatusasync)
- [SetStatusByTypeAsync](../wiki/sysmsg_def.NIMSysMsgAPI#setstatusbytypeasync)

## Methods

### DeleteAllAsync

▸ **DeleteAllAsync**(`cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMNotifySysmsgResCallback`](../wiki/sysmsg_def.NIMNotifySysmsgResCallback) |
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
| `cb` | [`NIMNotifySingleSysmsgCallback`](../wiki/sysmsg_def.NIMNotifySingleSysmsgCallback) |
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
| `type` | [`NIMSysMsgType`](../wiki/sysmsg_def.NIMSysMsgType) |
| `cb` | [`NIMNotifySysmsgResCallback`](../wiki/sysmsg_def.NIMNotifySysmsgResCallback) |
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
| `cb` | [`NIMQuerySysmsgCallback`](../wiki/sysmsg_def.NIMQuerySysmsgCallback) |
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
| `cb` | [`NIMNotifySysmsgResCallback`](../wiki/sysmsg_def.NIMNotifySysmsgResCallback) |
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
| `cb` | [`NIMNotifySysmsgResCallback`](../wiki/sysmsg_def.NIMNotifySysmsgResCallback) |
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
| `cb` | [`NIMSendCustomSysmsgCallback`](../wiki/sysmsg_def.NIMSendCustomSysmsgCallback) |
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
| `cb` | [`NIMSysmsgCallback`](../wiki/sysmsg_def.NIMSysmsgCallback) |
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
| `msg` | [`NIMSystemMsg`](../wiki/sysmsg_def.NIMSystemMsg) |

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
| `status` | [`NIMSysMsgStatus`](../wiki/sysmsg_def.NIMSysMsgStatus) |
| `cb` | [`NIMNotifySingleSysmsgCallback`](../wiki/sysmsg_def.NIMNotifySingleSysmsgCallback) |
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
| `type` | [`NIMSysMsgType`](../wiki/sysmsg_def.NIMSysMsgType) |
| `status` | [`NIMSysMsgStatus`](../wiki/sysmsg_def.NIMSysMsgStatus) |
| `cb` | [`NIMNotifySysmsgResCallback`](../wiki/sysmsg_def.NIMNotifySysmsgResCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/sysmsg_def.ts:100](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/sysmsg_def.ts#L100)
