# Interface: NIMSysMsgAPI

## Table of contents

### Methods

- [DeleteAllAsync](../wiki/NIMSysMsgAPI#deleteallasync)
- [DeleteAsync](../wiki/NIMSysMsgAPI#deleteasync)
- [DeleteByTypeAsync](../wiki/NIMSysMsgAPI#deletebytypeasync)
- [QueryMsgAsync](../wiki/NIMSysMsgAPI#querymsgasync)
- [QueryUnreadCount](../wiki/NIMSysMsgAPI#queryunreadcount)
- [ReadAllAsync](../wiki/NIMSysMsgAPI#readallasync)
- [RegSendCustomSysmsgCb](../wiki/NIMSysMsgAPI#regsendcustomsysmsgcb)
- [RegSysmsgCb](../wiki/NIMSysMsgAPI#regsysmsgcb)
- [SendCustomNotificationMsg](../wiki/NIMSysMsgAPI#sendcustomnotificationmsg)
- [SetStatusAsync](../wiki/NIMSysMsgAPI#setstatusasync)
- [SetStatusByTypeAsync](../wiki/NIMSysMsgAPI#setstatusbytypeasync)

## Methods

### DeleteAllAsync

▸ **DeleteAllAsync**(`cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMNotifySysmsgResCallback`](../wiki/NIMNotifySysmsgResCallback) |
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
| `cb` | [`NIMNotifySingleSysmsgCallback`](../wiki/NIMNotifySingleSysmsgCallback) |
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
| `type` | [`NIMSysMsgType`](../wiki/NIMSysMsgType) |
| `cb` | [`NIMNotifySysmsgResCallback`](../wiki/NIMNotifySysmsgResCallback) |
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
| `cb` | [`NIMQuerySysmsgCallback`](../wiki/NIMQuerySysmsgCallback) |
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
| `cb` | [`NIMNotifySysmsgResCallback`](../wiki/NIMNotifySysmsgResCallback) |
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
| `cb` | [`NIMNotifySysmsgResCallback`](../wiki/NIMNotifySysmsgResCallback) |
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
| `cb` | [`NIMSendCustomSysmsgCallback`](../wiki/NIMSendCustomSysmsgCallback) |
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
| `cb` | [`NIMSysmsgCallback`](../wiki/NIMSysmsgCallback) |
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
| `msg` | [`NIMSystemMsg`](../wiki/NIMSystemMsg) |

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
| `status` | [`NIMSysMsgStatus`](../wiki/NIMSysMsgStatus) |
| `cb` | [`NIMNotifySingleSysmsgCallback`](../wiki/NIMNotifySingleSysmsgCallback) |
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
| `type` | [`NIMSysMsgType`](../wiki/NIMSysMsgType) |
| `status` | [`NIMSysMsgStatus`](../wiki/NIMSysMsgStatus) |
| `cb` | [`NIMNotifySysmsgResCallback`](../wiki/NIMNotifySysmsgResCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/sysmsg_def.ts:100
