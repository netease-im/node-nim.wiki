# Interface: NIMQueryThreadHistoryMsgCallback

[msglog_def](../wiki/msglog_def).NIMQueryThreadHistoryMsgCallback

## Callable

### NIMQueryThreadHistoryMsgCallback

▸ **NIMQueryThreadHistoryMsgCallback**(`rescode`, `root_msg`, `total`, `last_msg_time`, `msg_array`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | `number` |
| `root_msg` | [`NIMMessage`](../wiki/talk_def.NIMMessage) |
| `total` | `number` |
| `last_msg_time` | `number` |
| `msg_array` | [`NIMMessage`](../wiki/talk_def.NIMMessage)[] |

#### Returns

`void`

#### Defined in

[ts/api/msglog_def.ts:260](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog_def.ts#L260)
