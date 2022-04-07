# Module: def/sysmsg\_def

## Table of contents

### Enumerations

- [NIMSysMsgStatus](../wiki/def.sysmsg_def.NIMSysMsgStatus)
- [NIMSysMsgType](../wiki/def.sysmsg_def.NIMSysMsgType)
- [NIMMessageFeature](../wiki/def.sysmsg_def.NIMMessageFeature)

### Interfaces

- [SysMessage](../wiki/def.sysmsg_def.SysMessage)
- [SysMessageSetting](../wiki/def.sysmsg_def.SysMessageSetting)
- [SendMessageArc](../wiki/def.sysmsg_def.SendMessageArc)
- [NIMSysMsgAPI](../wiki/def.sysmsg_def.NIMSysMsgAPI)

### Type aliases

- [SysmsgCallback](../wiki/def.sysmsg_def#sysmsgcallback)
- [SendCustomSysmsgCallback](../wiki/def.sysmsg_def#sendcustomsysmsgcallback)
- [NotifySingleSysmsgCallback](../wiki/def.sysmsg_def#notifysinglesysmsgcallback)
- [NotifySysmsgResCallback](../wiki/def.sysmsg_def#notifysysmsgrescallback)
- [QuerySysmsgCallback](../wiki/def.sysmsg_def#querysysmsgcallback)

## Type aliases

### SysmsgCallback

Ƭ **SysmsgCallback**: (`result`: [`SysMessage`](../wiki/def.sysmsg_def.SysMessage)) => `void`

#### Type declaration

▸ (`result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `result` | [`SysMessage`](../wiki/def.sysmsg_def.SysMessage) |

##### Returns

`void`

#### Defined in

[ts/def/sysmsg_def.ts:76](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/sysmsg_def.ts#L76)

___

### SendCustomSysmsgCallback

Ƭ **SendCustomSysmsgCallback**: (`result`: [`SendMessageArc`](../wiki/def.sysmsg_def.SendMessageArc)) => `void`

#### Type declaration

▸ (`result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `result` | [`SendMessageArc`](../wiki/def.sysmsg_def.SendMessageArc) |

##### Returns

`void`

#### Defined in

[ts/def/sysmsg_def.ts:77](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/sysmsg_def.ts#L77)

___

### NotifySingleSysmsgCallback

Ƭ **NotifySingleSysmsgCallback**: (`res_code`: `number`, `msg_id`: `number`, `unread_count`: `number`) => `void`

#### Type declaration

▸ (`res_code`, `msg_id`, `unread_count`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `res_code` | `number` |
| `msg_id` | `number` |
| `unread_count` | `number` |

##### Returns

`void`

#### Defined in

[ts/def/sysmsg_def.ts:78](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/sysmsg_def.ts#L78)

___

### NotifySysmsgResCallback

Ƭ **NotifySysmsgResCallback**: (`res_code`: `number`, `unread_count`: `number`) => `void`

#### Type declaration

▸ (`res_code`, `unread_count`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `res_code` | `number` |
| `unread_count` | `number` |

##### Returns

`void`

#### Defined in

[ts/def/sysmsg_def.ts:79](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/sysmsg_def.ts#L79)

___

### QuerySysmsgCallback

Ƭ **QuerySysmsgCallback**: (`count`: `number`, `unread_count`: `number`, `result`: [`SysMessage`](../wiki/def.sysmsg_def.SysMessage)[]) => `void`

#### Type declaration

▸ (`count`, `unread_count`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `count` | `number` |
| `unread_count` | `number` |
| `result` | [`SysMessage`](../wiki/def.sysmsg_def.SysMessage)[] |

##### Returns

`void`

#### Defined in

[ts/def/sysmsg_def.ts:80](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/sysmsg_def.ts#L80)
