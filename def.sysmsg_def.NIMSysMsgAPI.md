# Interface: NIMSysMsgAPI

[def/sysmsg_def](../wiki/def.sysmsg_def).NIMSysMsgAPI

## Table of contents

### Methods

- [DeleteAllAsync](../wiki/def.sysmsg_def.NIMSysMsgAPI#deleteallasync)
- [DeleteAsync](../wiki/def.sysmsg_def.NIMSysMsgAPI#deleteasync)
- [DeleteByTypeAsync](../wiki/def.sysmsg_def.NIMSysMsgAPI#deletebytypeasync)
- [QueryMsgAsync](../wiki/def.sysmsg_def.NIMSysMsgAPI#querymsgasync)
- [QueryUnreadCount](../wiki/def.sysmsg_def.NIMSysMsgAPI#queryunreadcount)
- [ReadAllAsync](../wiki/def.sysmsg_def.NIMSysMsgAPI#readallasync)
- [RegSendCustomSysmsgCb](../wiki/def.sysmsg_def.NIMSysMsgAPI#regsendcustomsysmsgcb)
- [RegSysmsgCb](../wiki/def.sysmsg_def.NIMSysMsgAPI#regsysmsgcb)
- [SendCustomNotificationMsg](../wiki/def.sysmsg_def.NIMSysMsgAPI#sendcustomnotificationmsg)
- [SetStatusAsync](../wiki/def.sysmsg_def.NIMSysMsgAPI#setstatusasync)
- [SetStatusByTypeAsync](../wiki/def.sysmsg_def.NIMSysMsgAPI#setstatusbytypeasync)

## Methods

### DeleteAllAsync

▸ **DeleteAllAsync**(`cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMNotifySysmsgResCallback`](../wiki/def.sysmsg_def.NIMNotifySysmsgResCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/sysmsg_def.ts:98

___

### DeleteAsync

▸ **DeleteAsync**(`msg_id`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg_id` | `number` |
| `cb` | [`NIMNotifySingleSysmsgCallback`](../wiki/def.sysmsg_def.NIMNotifySingleSysmsgCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/sysmsg_def.ts:94

___

### DeleteByTypeAsync

▸ **DeleteByTypeAsync**(`type`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | [`NIMSysMsgType`](../wiki/def.sysmsg_def.NIMSysMsgType) |
| `cb` | [`NIMNotifySysmsgResCallback`](../wiki/def.sysmsg_def.NIMNotifySysmsgResCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/sysmsg_def.ts:105

___

### QueryMsgAsync

▸ **QueryMsgAsync**(`limit_count`, `last_time`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `limit_count` | `number` |
| `last_time` | `number` |
| `cb` | [`NIMQuerySysmsgCallback`](../wiki/def.sysmsg_def.NIMQuerySysmsgCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/sysmsg_def.ts:80

___

### QueryUnreadCount

▸ **QueryUnreadCount**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMNotifySysmsgResCallback`](../wiki/def.sysmsg_def.NIMNotifySysmsgResCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/sysmsg_def.ts:85

___

### ReadAllAsync

▸ **ReadAllAsync**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMNotifySysmsgResCallback`](../wiki/def.sysmsg_def.NIMNotifySysmsgResCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/sysmsg_def.ts:92

___

### RegSendCustomSysmsgCb

▸ **RegSendCustomSysmsgCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMSendCustomSysmsgCallback`](../wiki/def.sysmsg_def.NIMSendCustomSysmsgCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/sysmsg_def.ts:76

___

### RegSysmsgCb

▸ **RegSysmsgCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMSysmsgCallback`](../wiki/def.sysmsg_def.NIMSysmsgCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/sysmsg_def.ts:74

___

### SendCustomNotificationMsg

▸ **SendCustomNotificationMsg**(`msg`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`NIMSystemMsg`](../wiki/def.sysmsg_def.NIMSystemMsg) |

#### Returns

`void`

#### Defined in

ts/def/sysmsg_def.ts:78

___

### SetStatusAsync

▸ **SetStatusAsync**(`msg_id`, `status`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg_id` | `number` |
| `status` | [`NIMSysMsgStatus`](../wiki/def.sysmsg_def.NIMSysMsgStatus) |
| `cb` | [`NIMNotifySingleSysmsgCallback`](../wiki/def.sysmsg_def.NIMNotifySingleSysmsgCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/sysmsg_def.ts:87

___

### SetStatusByTypeAsync

▸ **SetStatusByTypeAsync**(`type`, `status`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | [`NIMSysMsgType`](../wiki/def.sysmsg_def.NIMSysMsgType) |
| `status` | [`NIMSysMsgStatus`](../wiki/def.sysmsg_def.NIMSysMsgStatus) |
| `cb` | [`NIMNotifySysmsgResCallback`](../wiki/def.sysmsg_def.NIMNotifySysmsgResCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/sysmsg_def.ts:100
