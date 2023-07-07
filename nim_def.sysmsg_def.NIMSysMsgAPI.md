# Interface: NIMSysMsgAPI

[nim_def/sysmsg_def](../wiki/nim_def.sysmsg_def).NIMSysMsgAPI

## Table of contents

### Methods

- [InitEventHandlers](../wiki/nim_def.sysmsg_def.NIMSysMsgAPI#initeventhandlers)
- [SendCustomNotificationMsg](../wiki/nim_def.sysmsg_def.NIMSysMsgAPI#sendcustomnotificationmsg)
- [QueryMsgAsync](../wiki/nim_def.sysmsg_def.NIMSysMsgAPI#querymsgasync)
- [QueryUnreadCount](../wiki/nim_def.sysmsg_def.NIMSysMsgAPI#queryunreadcount)
- [SetStatusAsync](../wiki/nim_def.sysmsg_def.NIMSysMsgAPI#setstatusasync)
- [ReadAllAsync](../wiki/nim_def.sysmsg_def.NIMSysMsgAPI#readallasync)
- [DeleteAsync](../wiki/nim_def.sysmsg_def.NIMSysMsgAPI#deleteasync)
- [DeleteAllAsync](../wiki/nim_def.sysmsg_def.NIMSysMsgAPI#deleteallasync)
- [SetStatusByTypeAsync](../wiki/nim_def.sysmsg_def.NIMSysMsgAPI#setstatusbytypeasync)
- [DeleteByTypeAsync](../wiki/nim_def.sysmsg_def.NIMSysMsgAPI#deletebytypeasync)

## Methods

### InitEventHandlers

▸ **InitEventHandlers**(): `void`

#### Returns

`void`

#### Defined in

ts/nim_def/sysmsg_def.ts:66

___

### SendCustomNotificationMsg

▸ **SendCustomNotificationMsg**(`msg`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`SysMessage`](../wiki/nim_def.sysmsg_def.SysMessage) |

#### Returns

`void`

#### Defined in

ts/nim_def/sysmsg_def.ts:68

___

### QueryMsgAsync

▸ **QueryMsgAsync**(`limit_count`, `last_time`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `limit_count` | `number` |
| `last_time` | `number` |
| `cb` | ``null`` \| [`QuerySysmsgCallback`](../wiki/nim_def.sysmsg_def#querysysmsgcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/sysmsg_def.ts:70

___

### QueryUnreadCount

▸ **QueryUnreadCount**(`cb`, `jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | ``null`` \| [`NotifySysmsgResCallback`](../wiki/nim_def.sysmsg_def#notifysysmsgrescallback) |
| `jsonExtension` | `string` |

#### Returns

`void`

#### Defined in

ts/nim_def/sysmsg_def.ts:72

___

### SetStatusAsync

▸ **SetStatusAsync**(`msg_id`, `status`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg_id` | `string` |
| `status` | [`NIMSysMsgStatus`](../wiki/nim_def.sysmsg_def.NIMSysMsgStatus) |
| `cb` | ``null`` \| [`NotifySingleSysmsgCallback`](../wiki/nim_def.sysmsg_def#notifysinglesysmsgcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/sysmsg_def.ts:74

___

### ReadAllAsync

▸ **ReadAllAsync**(`cb`, `jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | ``null`` \| [`NotifySysmsgResCallback`](../wiki/nim_def.sysmsg_def#notifysysmsgrescallback) |
| `jsonExtension` | `string` |

#### Returns

`void`

#### Defined in

ts/nim_def/sysmsg_def.ts:76

___

### DeleteAsync

▸ **DeleteAsync**(`msg_id`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg_id` | `string` |
| `cb` | ``null`` \| [`NotifySingleSysmsgCallback`](../wiki/nim_def.sysmsg_def#notifysinglesysmsgcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/sysmsg_def.ts:78

___

### DeleteAllAsync

▸ **DeleteAllAsync**(`cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | ``null`` \| [`NotifySysmsgResCallback`](../wiki/nim_def.sysmsg_def#notifysysmsgrescallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/sysmsg_def.ts:80

___

### SetStatusByTypeAsync

▸ **SetStatusByTypeAsync**(`type`, `status`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | [`NIMSysMsgType`](../wiki/nim_def.sysmsg_def.NIMSysMsgType) |
| `status` | [`NIMSysMsgStatus`](../wiki/nim_def.sysmsg_def.NIMSysMsgStatus) |
| `cb` | ``null`` \| [`NotifySysmsgResCallback`](../wiki/nim_def.sysmsg_def#notifysysmsgrescallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/sysmsg_def.ts:82

___

### DeleteByTypeAsync

▸ **DeleteByTypeAsync**(`type`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | [`NIMSysMsgType`](../wiki/nim_def.sysmsg_def.NIMSysMsgType) |
| `cb` | ``null`` \| [`NotifySysmsgResCallback`](../wiki/nim_def.sysmsg_def#notifysysmsgrescallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/sysmsg_def.ts:84
