# Interface: NIMSysMsgAPI

[def/sysmsg_def](../wiki/def.sysmsg_def).NIMSysMsgAPI

## Table of contents

### Methods

- [InitEventHandlers](../wiki/def.sysmsg_def.NIMSysMsgAPI#initeventhandlers)
- [SendCustomNotificationMsg](../wiki/def.sysmsg_def.NIMSysMsgAPI#sendcustomnotificationmsg)
- [QueryMsgAsync](../wiki/def.sysmsg_def.NIMSysMsgAPI#querymsgasync)
- [QueryUnreadCount](../wiki/def.sysmsg_def.NIMSysMsgAPI#queryunreadcount)
- [SetStatusAsync](../wiki/def.sysmsg_def.NIMSysMsgAPI#setstatusasync)
- [ReadAllAsync](../wiki/def.sysmsg_def.NIMSysMsgAPI#readallasync)
- [DeleteAsync](../wiki/def.sysmsg_def.NIMSysMsgAPI#deleteasync)
- [DeleteAllAsync](../wiki/def.sysmsg_def.NIMSysMsgAPI#deleteallasync)
- [SetStatusByTypeAsync](../wiki/def.sysmsg_def.NIMSysMsgAPI#setstatusbytypeasync)
- [DeleteByTypeAsync](../wiki/def.sysmsg_def.NIMSysMsgAPI#deletebytypeasync)

## Methods

### InitEventHandlers

▸ **InitEventHandlers**(): `void`

#### Returns

`void`

#### Defined in

[ts/def/sysmsg_def.ts:83](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/sysmsg_def.ts#L83)

___

### SendCustomNotificationMsg

▸ **SendCustomNotificationMsg**(`msg`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`SysMessage`](../wiki/def.sysmsg_def.SysMessage) |

#### Returns

`void`

#### Defined in

[ts/def/sysmsg_def.ts:85](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/sysmsg_def.ts#L85)

___

### QueryMsgAsync

▸ **QueryMsgAsync**(`limit_count`, `last_time`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `limit_count` | `number` |
| `last_time` | `number` |
| `cb` | [`QuerySysmsgCallback`](../wiki/def.sysmsg_def#querysysmsgcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/sysmsg_def.ts:87](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/sysmsg_def.ts#L87)

___

### QueryUnreadCount

▸ **QueryUnreadCount**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NotifySysmsgResCallback`](../wiki/def.sysmsg_def#notifysysmsgrescallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/def/sysmsg_def.ts:92](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/sysmsg_def.ts#L92)

___

### SetStatusAsync

▸ **SetStatusAsync**(`msg_id`, `status`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg_id` | `number` |
| `status` | [`NIMSysMsgStatus`](../wiki/def.sysmsg_def.NIMSysMsgStatus) |
| `cb` | [`NotifySingleSysmsgCallback`](../wiki/def.sysmsg_def#notifysinglesysmsgcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/sysmsg_def.ts:94](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/sysmsg_def.ts#L94)

___

### ReadAllAsync

▸ **ReadAllAsync**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NotifySysmsgResCallback`](../wiki/def.sysmsg_def#notifysysmsgrescallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/def/sysmsg_def.ts:99](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/sysmsg_def.ts#L99)

___

### DeleteAsync

▸ **DeleteAsync**(`msg_id`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg_id` | `number` |
| `cb` | [`NotifySingleSysmsgCallback`](../wiki/def.sysmsg_def#notifysinglesysmsgcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/sysmsg_def.ts:101](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/sysmsg_def.ts#L101)

___

### DeleteAllAsync

▸ **DeleteAllAsync**(`cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NotifySysmsgResCallback`](../wiki/def.sysmsg_def#notifysysmsgrescallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/sysmsg_def.ts:105](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/sysmsg_def.ts#L105)

___

### SetStatusByTypeAsync

▸ **SetStatusByTypeAsync**(`type`, `status`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | [`NIMSysMsgType`](../wiki/def.sysmsg_def.NIMSysMsgType) |
| `status` | [`NIMSysMsgStatus`](../wiki/def.sysmsg_def.NIMSysMsgStatus) |
| `cb` | [`NotifySysmsgResCallback`](../wiki/def.sysmsg_def#notifysysmsgrescallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/sysmsg_def.ts:107](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/sysmsg_def.ts#L107)

___

### DeleteByTypeAsync

▸ **DeleteByTypeAsync**(`type`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | [`NIMSysMsgType`](../wiki/def.sysmsg_def.NIMSysMsgType) |
| `cb` | [`NotifySysmsgResCallback`](../wiki/def.sysmsg_def#notifysysmsgrescallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/sysmsg_def.ts:112](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/sysmsg_def.ts#L112)
