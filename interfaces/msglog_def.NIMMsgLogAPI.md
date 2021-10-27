[node-nim](../README.md) / [Exports](../modules.md) / [msglog\_def](../modules/msglog_def.md) / NIMMsgLogAPI

# Interface: NIMMsgLogAPI

[msglog_def](../modules/msglog_def.md).NIMMsgLogAPI

## Table of contents

### Methods

- [BatchStatusDeleteAsync](msglog_def.NIMMsgLogAPI.md#batchstatusdeleteasync)
- [BatchStatusReadAsync](msglog_def.NIMMsgLogAPI.md#batchstatusreadasync)
- [DeleteAllAsync](msglog_def.NIMMsgLogAPI.md#deleteallasync)
- [DeleteAsync](msglog_def.NIMMsgLogAPI.md#deleteasync)
- [DeleteBySessionTypeAsync](msglog_def.NIMMsgLogAPI.md#deletebysessiontypeasync)
- [DeleteHistoryOnlineAsync](msglog_def.NIMMsgLogAPI.md#deletehistoryonlineasync)
- [DeleteHistoryOnlineAsyncEx](msglog_def.NIMMsgLogAPI.md#deletehistoryonlineasyncex)
- [DeleteMessageSelfAsync](msglog_def.NIMMsgLogAPI.md#deletemessageselfasync)
- [DeleteMsgByTimeAsync](msglog_def.NIMMsgLogAPI.md#deletemsgbytimeasync)
- [ExportDbAsync](msglog_def.NIMMsgLogAPI.md#exportdbasync)
- [FullTextSearchOnlineAsync](msglog_def.NIMMsgLogAPI.md#fulltextsearchonlineasync)
- [ImportDbAsync](msglog_def.NIMMsgLogAPI.md#importdbasync)
- [QueryMessageIsThreadRoot](msglog_def.NIMMsgLogAPI.md#querymessageisthreadroot)
- [QueryMessageOnline](msglog_def.NIMMsgLogAPI.md#querymessageonline)
- [QueryMsgAsync](msglog_def.NIMMsgLogAPI.md#querymsgasync)
- [QueryMsgByIDAysnc](msglog_def.NIMMsgLogAPI.md#querymsgbyidaysnc)
- [QueryMsgByKeywordOnlineAsync](msglog_def.NIMMsgLogAPI.md#querymsgbykeywordonlineasync)
- [QueryMsgByOptionsAsync](msglog_def.NIMMsgLogAPI.md#querymsgbyoptionsasync)
- [QueryMsgOfSpecifiedTypeInASessionAsync](msglog_def.NIMMsgLogAPI.md#querymsgofspecifiedtypeinasessionasync)
- [QueryMsgOnlineAsync](msglog_def.NIMMsgLogAPI.md#querymsgonlineasync)
- [QueryReceivedMsgReceiptSent](msglog_def.NIMMsgLogAPI.md#queryreceivedmsgreceiptsent)
- [QuerySentMessageBeReaded](msglog_def.NIMMsgLogAPI.md#querysentmessagebereaded)
- [QueryThreadHistoryMsg](msglog_def.NIMMsgLogAPI.md#querythreadhistorymsg)
- [ReadAllAsync](msglog_def.NIMMsgLogAPI.md#readallasync)
- [RegDeleteHistoryMessagesNotify](msglog_def.NIMMsgLogAPI.md#regdeletehistorymessagesnotify)
- [RegDeleteMsglogSelfNotify](msglog_def.NIMMsgLogAPI.md#regdeletemsglogselfnotify)
- [RegMessageStatusChangedCb](msglog_def.NIMMsgLogAPI.md#regmessagestatuschangedcb)
- [SendReceiptAsync](msglog_def.NIMMsgLogAPI.md#sendreceiptasync)
- [SetStatusAsync](msglog_def.NIMMsgLogAPI.md#setstatusasync)
- [SetSubStatusAsync](msglog_def.NIMMsgLogAPI.md#setsubstatusasync)
- [UpdateLocalExtAsync](msglog_def.NIMMsgLogAPI.md#updatelocalextasync)
- [WriteMsglogToLocalAsync](msglog_def.NIMMsgLogAPI.md#writemsglogtolocalasync)

## Methods

### BatchStatusDeleteAsync

▸ **BatchStatusDeleteAsync**(`accid`, `to_type`, `revert_by_query_online`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accid` | `string` |
| `to_type` | [`NIMSessionType`](../enums/session_def.NIMSessionType.md) |
| `revert_by_query_online` | `boolean` |
| `cb` | [`NIMModifyMultipleMsglogCallback`](msglog_def.NIMModifyMultipleMsglogCallback.md) |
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
| `to_type` | [`NIMSessionType`](../enums/session_def.NIMSessionType.md) |
| `cb` | [`NIMModifyMultipleMsglogCallback`](msglog_def.NIMModifyMultipleMsglogCallback.md) |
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
| `cb` | [`NIMDBFunctionCallback`](msglog_def.NIMDBFunctionCallback.md) |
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
| `to_type` | [`NIMSessionType`](../enums/session_def.NIMSessionType.md) |
| `msg_id` | `string` |
| `cb` | [`NIMModifySingleMsglogCallback`](msglog_def.NIMModifySingleMsglogCallback.md) |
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
| `to_type` | [`NIMSessionType`](../enums/session_def.NIMSessionType.md) |
| `revert_by_query_online` | `boolean` |
| `cb` | [`NIMModifyMultipleMsglogCallback`](msglog_def.NIMModifyMultipleMsglogCallback.md) |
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
| `cb` | [`NIMDeleteHistoryOnLineAsyncCallback`](msglog_def.NIMDeleteHistoryOnLineAsyncCallback.md) |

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
| `cb` | [`NIMDeleteHistoryOnLineAsyncExCallback`](msglog_def.NIMDeleteHistoryOnLineAsyncExCallback.md) |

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
| `msgs` | [`NIMMessage`](talk_def.NIMMessage.md)[] |
| `exts` | `string`[] |
| `cb` | [`NIMDeleteMessageSelfAsyncCallback`](msglog_def.NIMDeleteMessageSelfAsyncCallback.md) |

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
| `to_type` | [`NIMSessionType`](../enums/session_def.NIMSessionType.md) |
| `revert_by_query_online` | `boolean` |
| `timestamp1` | `number` |
| `timestamp2` | `number` |
| `cb` | [`NIMDBFunctionCallback`](msglog_def.NIMDBFunctionCallback.md) |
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
| `cb` | [`NIMDBFunctionCallback`](msglog_def.NIMDBFunctionCallback.md) |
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
| `param` | [`NIMFullTextSearchOnlineAsyncParam`](msglog_def.NIMFullTextSearchOnlineAsyncParam.md) |
| `cb` | [`NIMFullTextSearchOnlineAsyncCallback`](msglog_def.NIMFullTextSearchOnlineAsyncCallback.md) |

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
| `cb` | [`NIMDBFunctionCallback`](msglog_def.NIMDBFunctionCallback.md) |
| `prg_cb` | [`NIMImportDbPrgCallback`](msglog_def.NIMImportDbPrgCallback.md) |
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
| `cb` | [`NIMQueryMessageIsThreadRootCallback`](msglog_def.NIMQueryMessageIsThreadRootCallback.md) |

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
| `param` | [`NIMQueryMsgAsyncParam`](msglog_def.NIMQueryMsgAsyncParam.md) |
| `cb` | [`NIMQueryMessageOnlineCallback`](msglog_def.NIMQueryMessageOnlineCallback.md) |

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
| `to_type` | [`NIMSessionType`](../enums/session_def.NIMSessionType.md) |
| `limit_count` | `number` |
| `anchor_msg_time` | `number` |
| `cb` | [`NIMQueryMsgCallback`](msglog_def.NIMQueryMsgCallback.md) |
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
| `cb` | [`NIMQuerySingleMsgCallback`](msglog_def.NIMQuerySingleMsgCallback.md) |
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
| `param` | [`NIMQueryMsgByKeywordOnlineParam`](msglog_def.NIMQueryMsgByKeywordOnlineParam.md) |
| `cb` | [`NIMQueryMsgCallback`](msglog_def.NIMQueryMsgCallback.md) |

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
| `queryRange` | [`NIMMsgLogQueryRange`](../enums/msglog_def.NIMMsgLogQueryRange.md) |
| `ids` | `string`[] |
| `limit_count` | `number` |
| `fromTime` | `number` |
| `endTime` | `number` |
| `endClientMsgId` | `string` |
| `reverse` | `boolean` |
| `msgType` | [`NIMMessageType`](../enums/msglog_def.NIMMessageType.md) |
| `searchContent` | `string` |
| `cb` | [`NIMQueryMsgCallback`](msglog_def.NIMQueryMsgCallback.md) |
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
| `to_type` | [`NIMSessionType`](../enums/session_def.NIMSessionType.md) |
| `id` | `string` |
| `limit_count` | `number` |
| `fromTime` | `number` |
| `endTime` | `number` |
| `endClientMsgId` | `string` |
| `reverse` | `boolean` |
| `msgType` | [`NIMMessageType`](../enums/msglog_def.NIMMessageType.md)[] |
| `cb` | [`NIMQueryMsgCallback`](msglog_def.NIMQueryMsgCallback.md) |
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
| `param` | [`NIMQueryMsgOnlineAsyncParam`](msglog_def.NIMQueryMsgOnlineAsyncParam.md) |
| `cb` | [`NIMQueryMsgCallback`](msglog_def.NIMQueryMsgCallback.md) |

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
| `msg` | [`NIMMessage`](talk_def.NIMMessage.md) |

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
| `msg` | [`NIMMessage`](talk_def.NIMMessage.md) |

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
| `msg` | [`NIMMessage`](talk_def.NIMMessage.md) |
| `param` | [`NIMQueryThreadHistoryMsgAsyncParam`](msglog_def.NIMQueryThreadHistoryMsgAsyncParam.md) |
| `cb` | [`NIMQueryThreadHistoryMsgCallback`](msglog_def.NIMQueryThreadHistoryMsgCallback.md) |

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
| `cb` | [`NIMDBFunctionCallback`](msglog_def.NIMDBFunctionCallback.md) |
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
| `cb` | [`NIMDeleteHistoryMessagesNotifyCallback`](msglog_def.NIMDeleteHistoryMessagesNotifyCallback.md) |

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
| `cb` | [`NIMDeleteMsglogSelfNotifyCallback`](msglog_def.NIMDeleteMsglogSelfNotifyCallback.md) |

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
| `cb` | [`NIMMessageStatusChangedCallback`](msglog_def.NIMMessageStatusChangedCallback.md) |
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
| `msg` | [`NIMMessage`](talk_def.NIMMessage.md) |
| `cb` | [`NIMMessageStatusChangedCallback`](msglog_def.NIMMessageStatusChangedCallback.md) |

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
| `status` | [`NIMMsgLogStatus`](../enums/msglog_def.NIMMsgLogStatus.md) |
| `cb` | [`NIMModifySingleMsglogCallback`](msglog_def.NIMModifySingleMsglogCallback.md) |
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
| `status` | [`NIMMsgLogSubStatus`](../enums/msglog_def.NIMMsgLogSubStatus.md) |
| `cb` | [`NIMModifySingleMsglogCallback`](msglog_def.NIMModifySingleMsglogCallback.md) |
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
| `cb` | [`NIMModifySingleMsglogCallback`](msglog_def.NIMModifySingleMsglogCallback.md) |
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
| `msg` | [`NIMMessage`](talk_def.NIMMessage.md) |
| `needUpdateSession` | `boolean` |
| `composeLastMsg` | `boolean` |
| `excludeMsgType` | `number`[] |
| `cb` | [`NIMModifySingleMsglogCallback`](msglog_def.NIMModifySingleMsglogCallback.md) |

#### Returns

`boolean`

#### Defined in

[ts/api/msglog_def.ts:343](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog_def.ts#L343)
