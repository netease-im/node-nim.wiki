# Module: nim\_def/sysmsg\_def

## Table of contents

### Enumerations

- [NIMSysMsgStatus](../wiki/nim_def.sysmsg_def.NIMSysMsgStatus)
- [NIMSysMsgType](../wiki/nim_def.sysmsg_def.NIMSysMsgType)

### Interfaces

- [SysMessage](../wiki/nim_def.sysmsg_def.SysMessage)
- [SysMessageSetting](../wiki/nim_def.sysmsg_def.SysMessageSetting)
- [NIMSysMsgAPI](../wiki/nim_def.sysmsg_def.NIMSysMsgAPI)

### Type Aliases

- [SysmsgCallback](../wiki/nim_def.sysmsg_def#sysmsgcallback)
- [SendCustomSysmsgCallback](../wiki/nim_def.sysmsg_def#sendcustomsysmsgcallback)
- [NotifySingleSysmsgCallback](../wiki/nim_def.sysmsg_def#notifysinglesysmsgcallback)
- [NotifySysmsgResCallback](../wiki/nim_def.sysmsg_def#notifysysmsgrescallback)
- [QuerySysmsgCallback](../wiki/nim_def.sysmsg_def#querysysmsgcallback)

## Type Aliases

### SysmsgCallback

Ƭ **SysmsgCallback**: (`result`: [`SysMessage`](../wiki/nim_def.sysmsg_def.SysMessage)) => `void`

#### Type declaration

▸ (`result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `result` | [`SysMessage`](../wiki/nim_def.sysmsg_def.SysMessage) |

##### Returns

`void`

#### Defined in

[ts/nim_def/sysmsg_def.ts:59](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/nim_def/sysmsg_def.ts#L59)

___

### SendCustomSysmsgCallback

Ƭ **SendCustomSysmsgCallback**: (`result`: [`SendMessageArc`](../wiki/nim_def.talk_def.SendMessageArc)) => `void`

#### Type declaration

▸ (`result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `result` | [`SendMessageArc`](../wiki/nim_def.talk_def.SendMessageArc) |

##### Returns

`void`

#### Defined in

[ts/nim_def/sysmsg_def.ts:60](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/nim_def/sysmsg_def.ts#L60)

___

### NotifySingleSysmsgCallback

Ƭ **NotifySingleSysmsgCallback**: (`res_code`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `msg_id`: `number`, `unread_count`: `number`) => `void`

#### Type declaration

▸ (`res_code`, `msg_id`, `unread_count`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `res_code` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `msg_id` | `number` |
| `unread_count` | `number` |

##### Returns

`void`

#### Defined in

[ts/nim_def/sysmsg_def.ts:61](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/nim_def/sysmsg_def.ts#L61)

___

### NotifySysmsgResCallback

Ƭ **NotifySysmsgResCallback**: (`res_code`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `unread_count`: `number`) => `void`

#### Type declaration

▸ (`res_code`, `unread_count`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `res_code` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `unread_count` | `number` |

##### Returns

`void`

#### Defined in

[ts/nim_def/sysmsg_def.ts:62](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/nim_def/sysmsg_def.ts#L62)

___

### QuerySysmsgCallback

Ƭ **QuerySysmsgCallback**: (`count`: `number`, `unread_count`: `number`, `result`: [`SysMessage`](../wiki/nim_def.sysmsg_def.SysMessage)[]) => `void`

#### Type declaration

▸ (`count`, `unread_count`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `count` | `number` |
| `unread_count` | `number` |
| `result` | [`SysMessage`](../wiki/nim_def.sysmsg_def.SysMessage)[] |

##### Returns

`void`

#### Defined in

[ts/nim_def/sysmsg_def.ts:63](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/nim_def/sysmsg_def.ts#L63)
