# Interface: NIMMsgLogAPI

[msglog_def](../wiki/msglog_def).NIMMsgLogAPI

## Table of contents

### Methods

- [BatchStatusDeleteAsync](../wiki/msglog_def.NIMMsgLogAPI#batchstatusdeleteasync)
- [BatchStatusReadAsync](../wiki/msglog_def.NIMMsgLogAPI#batchstatusreadasync)
- [DeleteAllAsync](../wiki/msglog_def.NIMMsgLogAPI#deleteallasync)
- [DeleteAsync](../wiki/msglog_def.NIMMsgLogAPI#deleteasync)
- [DeleteBySessionTypeAsync](../wiki/msglog_def.NIMMsgLogAPI#deletebysessiontypeasync)
- [DeleteHistoryOnlineAsync](../wiki/msglog_def.NIMMsgLogAPI#deletehistoryonlineasync)
- [DeleteHistoryOnlineAsyncEx](../wiki/msglog_def.NIMMsgLogAPI#deletehistoryonlineasyncex)
- [DeleteMessageSelfAsync](../wiki/msglog_def.NIMMsgLogAPI#deletemessageselfasync)
- [DeleteMsgByTimeAsync](../wiki/msglog_def.NIMMsgLogAPI#deletemsgbytimeasync)
- [ExportDbAsync](../wiki/msglog_def.NIMMsgLogAPI#exportdbasync)
- [FullTextSearchOnlineAsync](../wiki/msglog_def.NIMMsgLogAPI#fulltextsearchonlineasync)
- [ImportDbAsync](../wiki/msglog_def.NIMMsgLogAPI#importdbasync)
- [QueryMessageIsThreadRoot](../wiki/msglog_def.NIMMsgLogAPI#querymessageisthreadroot)
- [QueryMessageOnline](../wiki/msglog_def.NIMMsgLogAPI#querymessageonline)
- [QueryMsgAsync](../wiki/msglog_def.NIMMsgLogAPI#querymsgasync)
- [QueryMsgByIDAysnc](../wiki/msglog_def.NIMMsgLogAPI#querymsgbyidaysnc)
- [QueryMsgByKeywordOnlineAsync](../wiki/msglog_def.NIMMsgLogAPI#querymsgbykeywordonlineasync)
- [QueryMsgByOptionsAsync](../wiki/msglog_def.NIMMsgLogAPI#querymsgbyoptionsasync)
- [QueryMsgOfSpecifiedTypeInASessionAsync](../wiki/msglog_def.NIMMsgLogAPI#querymsgofspecifiedtypeinasessionasync)
- [QueryMsgOnlineAsync](../wiki/msglog_def.NIMMsgLogAPI#querymsgonlineasync)
- [QueryReceivedMsgReceiptSent](../wiki/msglog_def.NIMMsgLogAPI#queryreceivedmsgreceiptsent)
- [QuerySentMessageBeReaded](../wiki/msglog_def.NIMMsgLogAPI#querysentmessagebereaded)
- [QueryThreadHistoryMsg](../wiki/msglog_def.NIMMsgLogAPI#querythreadhistorymsg)
- [ReadAllAsync](../wiki/msglog_def.NIMMsgLogAPI#readallasync)
- [RegDeleteHistoryMessagesNotify](../wiki/msglog_def.NIMMsgLogAPI#regdeletehistorymessagesnotify)
- [RegDeleteMsglogSelfNotify](../wiki/msglog_def.NIMMsgLogAPI#regdeletemsglogselfnotify)
- [RegMessageStatusChangedCb](../wiki/msglog_def.NIMMsgLogAPI#regmessagestatuschangedcb)
- [SendReceiptAsync](../wiki/msglog_def.NIMMsgLogAPI#sendreceiptasync)
- [SetStatusAsync](../wiki/msglog_def.NIMMsgLogAPI#setstatusasync)
- [SetSubStatusAsync](../wiki/msglog_def.NIMMsgLogAPI#setsubstatusasync)
- [UpdateLocalExtAsync](../wiki/msglog_def.NIMMsgLogAPI#updatelocalextasync)
- [WriteMsglogToLocalAsync](../wiki/msglog_def.NIMMsgLogAPI#writemsglogtolocalasync)

## Methods

### BatchStatusDeleteAsync

▸ **BatchStatusDeleteAsync**(`accid`, `to_type`, `revert_by_query_online`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accid` | `string` |
| `to_type` | [`NIMSessionType`](../wiki/session.def.NIMSessionType) |
| `revert_by_query_online` | `boolean` |
| `cb` | [`NIMModifyMultipleMsglogCallback`](../wiki/msglog_def.NIMModifyMultipleMsglogCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/msglog_def.ts:327](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog_def.ts#L327)

___

### BatchStatusReadAsync

▸ **BatchStatusReadAsync**(`accid`, `to_type`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accid` | `string` |
| `to_type` | [`NIMSessionType`](../wiki/session.def.NIMSessionType) |
| `cb` | [`NIMModifyMultipleMsglogCallback`](../wiki/msglog_def.NIMModifyMultipleMsglogCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/msglog_def.ts:322](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog_def.ts#L322)

___

### DeleteAllAsync

▸ **DeleteAllAsync**(`del_session`, `revert_by_query_online`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `del_session` | `boolean` |
| `revert_by_query_online` | `boolean` |
| `cb` | [`NIMDBFunctionCallback`](../wiki/msglog_def.NIMDBFunctionCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/msglog_def.ts:362](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog_def.ts#L362)

___

### DeleteAsync

▸ **DeleteAsync**(`session_id`, `to_type`, `msg_id`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `session_id` | `string` |
| `to_type` | [`NIMSessionType`](../wiki/session.def.NIMSessionType) |
| `msg_id` | `string` |
| `cb` | [`NIMModifySingleMsglogCallback`](../wiki/msglog_def.NIMModifySingleMsglogCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/msglog_def.ts:356](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog_def.ts#L356)

___

### DeleteBySessionTypeAsync

▸ **DeleteBySessionTypeAsync**(`delSessions`, `to_type`, `revert_by_query_online`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `delSessions` | `boolean` |
| `to_type` | [`NIMSessionType`](../wiki/session.def.NIMSessionType) |
| `revert_by_query_online` | `boolean` |
| `cb` | [`NIMModifyMultipleMsglogCallback`](../wiki/msglog_def.NIMModifyMultipleMsglogCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/msglog_def.ts:350](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog_def.ts#L350)

___

### DeleteHistoryOnlineAsync

▸ **DeleteHistoryOnlineAsync**(`accid`, `del_remote`, `json_extension`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accid` | `string` |
| `del_remote` | `boolean` |
| `json_extension` | `string` |
| `cb` | [`NIMDeleteHistoryOnLineAsyncCallback`](../wiki/msglog_def.NIMDeleteHistoryOnLineAsyncCallback) |

#### Returns

`void`

#### Defined in

[ts/api/msglog_def.ts:400](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog_def.ts#L400)

___

### DeleteHistoryOnlineAsyncEx

▸ **DeleteHistoryOnlineAsyncEx**(`accid`, `to_type`, `needs_notify_self`, `json_extension`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accid` | `string` |
| `to_type` | `number` |
| `needs_notify_self` | `boolean` |
| `json_extension` | `string` |
| `cb` | [`NIMDeleteHistoryOnLineAsyncExCallback`](../wiki/msglog_def.NIMDeleteHistoryOnLineAsyncExCallback) |

#### Returns

`void`

#### Defined in

[ts/api/msglog_def.ts:405](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog_def.ts#L405)

___

### DeleteMessageSelfAsync

▸ **DeleteMessageSelfAsync**(`msgs`, `exts`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msgs` | [`NIMMessage`](../wiki/talk_def.NIMMessage)[] |
| `exts` | `string`[] |
| `cb` | [`NIMDeleteMessageSelfAsyncCallback`](../wiki/msglog_def.NIMDeleteMessageSelfAsyncCallback) |

#### Returns

`void`

#### Defined in

[ts/api/msglog_def.ts:415](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog_def.ts#L415)

___

### DeleteMsgByTimeAsync

▸ **DeleteMsgByTimeAsync**(`session_id`, `to_type`, `revert_by_query_online`, `timestamp1`, `timestamp2`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `session_id` | `string` |
| `to_type` | [`NIMSessionType`](../wiki/session.def.NIMSessionType) |
| `revert_by_query_online` | `boolean` |
| `timestamp1` | `number` |
| `timestamp2` | `number` |
| `cb` | [`NIMDBFunctionCallback`](../wiki/msglog_def.NIMDBFunctionCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/msglog_def.ts:367](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog_def.ts#L367)

___

### ExportDbAsync

▸ **ExportDbAsync**(`dst_path`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `dst_path` | `string` |
| `cb` | [`NIMDBFunctionCallback`](../wiki/msglog_def.NIMDBFunctionCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/msglog_def.ts:375](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog_def.ts#L375)

___

### FullTextSearchOnlineAsync

▸ **FullTextSearchOnlineAsync**(`param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`NIMFullTextSearchOnlineAsyncParam`](../wiki/msglog_def.NIMFullTextSearchOnlineAsyncParam) |
| `cb` | [`NIMFullTextSearchOnlineAsyncCallback`](../wiki/msglog_def.NIMFullTextSearchOnlineAsyncCallback) |

#### Returns

`void`

#### Defined in

[ts/api/msglog_def.ts:423](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog_def.ts#L423)

___

### ImportDbAsync

▸ **ImportDbAsync**(`src_path`, `cb`, `prg_cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `src_path` | `string` |
| `cb` | [`NIMDBFunctionCallback`](../wiki/msglog_def.NIMDBFunctionCallback) |
| `prg_cb` | [`NIMImportDbPrgCallback`](../wiki/msglog_def.NIMImportDbPrgCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/msglog_def.ts:379](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog_def.ts#L379)

___

### QueryMessageIsThreadRoot

▸ **QueryMessageIsThreadRoot**(`client_id`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `client_id` | `string` |
| `cb` | [`NIMQueryMessageIsThreadRootCallback`](../wiki/msglog_def.NIMQueryMessageIsThreadRootCallback) |

#### Returns

`void`

#### Defined in

[ts/api/msglog_def.ts:417](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog_def.ts#L417)

___

### QueryMessageOnline

▸ **QueryMessageOnline**(`param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`NIMQueryMsgAsyncParam`](../wiki/msglog_def.NIMQueryMsgAsyncParam) |
| `cb` | [`NIMQueryMessageOnlineCallback`](../wiki/msglog_def.NIMQueryMessageOnlineCallback) |

#### Returns

`void`

#### Defined in

[ts/api/msglog_def.ts:419](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog_def.ts#L419)

___

### QueryMsgAsync

▸ **QueryMsgAsync**(`accid`, `to_type`, `limit_count`, `anchor_msg_time`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accid` | `string` |
| `to_type` | [`NIMSessionType`](../wiki/session.def.NIMSessionType) |
| `limit_count` | `number` |
| `anchor_msg_time` | `number` |
| `cb` | [`NIMQueryMsgCallback`](../wiki/msglog_def.NIMQueryMsgCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/msglog_def.ts:286](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog_def.ts#L286)

___

### QueryMsgByIDAysnc

▸ **QueryMsgByIDAysnc**(`clientMsgId`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `clientMsgId` | `string` |
| `cb` | [`NIMQuerySingleMsgCallback`](../wiki/msglog_def.NIMQuerySingleMsgCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/msglog_def.ts:282](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog_def.ts#L282)

___

### QueryMsgByKeywordOnlineAsync

▸ **QueryMsgByKeywordOnlineAsync**(`param`, `cb`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`NIMQueryMsgByKeywordOnlineParam`](../wiki/msglog_def.NIMQueryMsgByKeywordOnlineParam) |
| `cb` | [`NIMQueryMsgCallback`](../wiki/msglog_def.NIMQueryMsgCallback) |

#### Returns

`boolean`

#### Defined in

[ts/api/msglog_def.ts:296](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog_def.ts#L296)

___

### QueryMsgByOptionsAsync

▸ **QueryMsgByOptionsAsync**(`queryRange`, `ids`, `limit_count`, `fromTime`, `endTime`, `endClientMsgId`, `reverse`, `msgType`, `searchContent`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `queryRange` | [`NIMMsgLogQueryRange`](../wiki/msglog_def.NIMMsgLogQueryRange) |
| `ids` | `string`[] |
| `limit_count` | `number` |
| `fromTime` | `number` |
| `endTime` | `number` |
| `endClientMsgId` | `string` |
| `reverse` | `boolean` |
| `msgType` | [`NIMMessageType`](../wiki/msglog_def.NIMMessageType) |
| `searchContent` | `string` |
| `cb` | [`NIMQueryMsgCallback`](../wiki/msglog_def.NIMQueryMsgCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/msglog_def.ts:310](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog_def.ts#L310)

___

### QueryMsgOfSpecifiedTypeInASessionAsync

▸ **QueryMsgOfSpecifiedTypeInASessionAsync**(`to_type`, `id`, `limit_count`, `fromTime`, `endTime`, `endClientMsgId`, `reverse`, `msgType`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `to_type` | [`NIMSessionType`](../wiki/session.def.NIMSessionType) |
| `id` | `string` |
| `limit_count` | `number` |
| `fromTime` | `number` |
| `endTime` | `number` |
| `endClientMsgId` | `string` |
| `reverse` | `boolean` |
| `msgType` | [`NIMMessageType`](../wiki/msglog_def.NIMMessageType)[] |
| `cb` | [`NIMQueryMsgCallback`](../wiki/msglog_def.NIMQueryMsgCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/msglog_def.ts:299](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog_def.ts#L299)

___

### QueryMsgOnlineAsync

▸ **QueryMsgOnlineAsync**(`param`, `cb`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`NIMQueryMsgOnlineAsyncParam`](../wiki/msglog_def.NIMQueryMsgOnlineAsyncParam) |
| `cb` | [`NIMQueryMsgCallback`](../wiki/msglog_def.NIMQueryMsgCallback) |

#### Returns

`boolean`

#### Defined in

[ts/api/msglog_def.ts:293](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog_def.ts#L293)

___

### QueryReceivedMsgReceiptSent

▸ **QueryReceivedMsgReceiptSent**(`msg`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`NIMMessage`](../wiki/talk_def.NIMMessage) |

#### Returns

`boolean`

#### Defined in

[ts/api/msglog_def.ts:389](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog_def.ts#L389)

___

### QuerySentMessageBeReaded

▸ **QuerySentMessageBeReaded**(`msg`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`NIMMessage`](../wiki/talk_def.NIMMessage) |

#### Returns

`boolean`

#### Defined in

[ts/api/msglog_def.ts:387](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog_def.ts#L387)

___

### QueryThreadHistoryMsg

▸ **QueryThreadHistoryMsg**(`msg`, `param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`NIMMessage`](../wiki/talk_def.NIMMessage) |
| `param` | [`NIMQueryThreadHistoryMsgAsyncParam`](../wiki/msglog_def.NIMQueryThreadHistoryMsgAsyncParam) |
| `cb` | [`NIMQueryThreadHistoryMsgCallback`](../wiki/msglog_def.NIMQueryThreadHistoryMsgCallback) |

#### Returns

`void`

#### Defined in

[ts/api/msglog_def.ts:421](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog_def.ts#L421)

___

### ReadAllAsync

▸ **ReadAllAsync**(`cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMDBFunctionCallback`](../wiki/msglog_def.NIMDBFunctionCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/msglog_def.ts:398](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog_def.ts#L398)

___

### RegDeleteHistoryMessagesNotify

▸ **RegDeleteHistoryMessagesNotify**(`cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMDeleteHistoryMessagesNotifyCallback`](../wiki/msglog_def.NIMDeleteHistoryMessagesNotifyCallback) |

#### Returns

`void`

#### Defined in

[ts/api/msglog_def.ts:413](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog_def.ts#L413)

___

### RegDeleteMsglogSelfNotify

▸ **RegDeleteMsglogSelfNotify**(`cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMDeleteMsglogSelfNotifyCallback`](../wiki/msglog_def.NIMDeleteMsglogSelfNotifyCallback) |

#### Returns

`void`

#### Defined in

[ts/api/msglog_def.ts:411](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog_def.ts#L411)

___

### RegMessageStatusChangedCb

▸ **RegMessageStatusChangedCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMMessageStatusChangedCallback`](../wiki/msglog_def.NIMMessageStatusChangedCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/msglog_def.ts:391](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog_def.ts#L391)

___

### SendReceiptAsync

▸ **SendReceiptAsync**(`msg`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`NIMMessage`](../wiki/talk_def.NIMMessage) |
| `cb` | [`NIMMessageStatusChangedCallback`](../wiki/msglog_def.NIMMessageStatusChangedCallback) |

#### Returns

`void`

#### Defined in

[ts/api/msglog_def.ts:384](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog_def.ts#L384)

___

### SetStatusAsync

▸ **SetStatusAsync**(`msg_id`, `status`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg_id` | `string` |
| `status` | [`NIMMsgLogStatus`](../wiki/msglog_def.NIMMsgLogStatus) |
| `cb` | [`NIMModifySingleMsglogCallback`](../wiki/msglog_def.NIMModifySingleMsglogCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/msglog_def.ts:333](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog_def.ts#L333)

___

### SetSubStatusAsync

▸ **SetSubStatusAsync**(`msg_id`, `status`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg_id` | `string` |
| `status` | [`NIMMsgLogSubStatus`](../wiki/msglog_def.NIMMsgLogSubStatus) |
| `cb` | [`NIMModifySingleMsglogCallback`](../wiki/msglog_def.NIMModifySingleMsglogCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/msglog_def.ts:338](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog_def.ts#L338)

___

### UpdateLocalExtAsync

▸ **UpdateLocalExtAsync**(`msg_id`, `local_ext`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg_id` | `string` |
| `local_ext` | `string` |
| `cb` | [`NIMModifySingleMsglogCallback`](../wiki/msglog_def.NIMModifySingleMsglogCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/msglog_def.ts:393](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog_def.ts#L393)

___

### WriteMsglogToLocalAsync

▸ **WriteMsglogToLocalAsync**(`talkId`, `msg`, `needUpdateSession`, `composeLastMsg`, `excludeMsgType`, `cb`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `talkId` | `string` |
| `msg` | [`NIMMessage`](../wiki/talk_def.NIMMessage) |
| `needUpdateSession` | `boolean` |
| `composeLastMsg` | `boolean` |
| `excludeMsgType` | `number`[] |
| `cb` | [`NIMModifySingleMsglogCallback`](../wiki/msglog_def.NIMModifySingleMsglogCallback) |

#### Returns

`boolean`

#### Defined in

[ts/api/msglog_def.ts:343](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog_def.ts#L343)
