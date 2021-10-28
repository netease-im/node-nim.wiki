# Interface: NIMMsgLogAPI

[def/msglog_def](../wiki/def.msglog_def).NIMMsgLogAPI

## Table of contents

### Methods

- [BatchStatusDeleteAsync](../wiki/def.msglog_def.NIMMsgLogAPI#batchstatusdeleteasync)
- [BatchStatusReadAsync](../wiki/def.msglog_def.NIMMsgLogAPI#batchstatusreadasync)
- [DeleteAllAsync](../wiki/def.msglog_def.NIMMsgLogAPI#deleteallasync)
- [DeleteAsync](../wiki/def.msglog_def.NIMMsgLogAPI#deleteasync)
- [DeleteBySessionTypeAsync](../wiki/def.msglog_def.NIMMsgLogAPI#deletebysessiontypeasync)
- [DeleteHistoryOnlineAsync](../wiki/def.msglog_def.NIMMsgLogAPI#deletehistoryonlineasync)
- [DeleteHistoryOnlineAsyncEx](../wiki/def.msglog_def.NIMMsgLogAPI#deletehistoryonlineasyncex)
- [DeleteMessageSelfAsync](../wiki/def.msglog_def.NIMMsgLogAPI#deletemessageselfasync)
- [DeleteMsgByTimeAsync](../wiki/def.msglog_def.NIMMsgLogAPI#deletemsgbytimeasync)
- [ExportDbAsync](../wiki/def.msglog_def.NIMMsgLogAPI#exportdbasync)
- [FullTextSearchOnlineAsync](../wiki/def.msglog_def.NIMMsgLogAPI#fulltextsearchonlineasync)
- [ImportDbAsync](../wiki/def.msglog_def.NIMMsgLogAPI#importdbasync)
- [QueryMessageIsThreadRoot](../wiki/def.msglog_def.NIMMsgLogAPI#querymessageisthreadroot)
- [QueryMessageOnline](../wiki/def.msglog_def.NIMMsgLogAPI#querymessageonline)
- [QueryMsgAsync](../wiki/def.msglog_def.NIMMsgLogAPI#querymsgasync)
- [QueryMsgByIDAysnc](../wiki/def.msglog_def.NIMMsgLogAPI#querymsgbyidaysnc)
- [QueryMsgByKeywordOnlineAsync](../wiki/def.msglog_def.NIMMsgLogAPI#querymsgbykeywordonlineasync)
- [QueryMsgByOptionsAsync](../wiki/def.msglog_def.NIMMsgLogAPI#querymsgbyoptionsasync)
- [QueryMsgOfSpecifiedTypeInASessionAsync](../wiki/def.msglog_def.NIMMsgLogAPI#querymsgofspecifiedtypeinasessionasync)
- [QueryMsgOnlineAsync](../wiki/def.msglog_def.NIMMsgLogAPI#querymsgonlineasync)
- [QueryReceivedMsgReceiptSent](../wiki/def.msglog_def.NIMMsgLogAPI#queryreceivedmsgreceiptsent)
- [QuerySentMessageBeReaded](../wiki/def.msglog_def.NIMMsgLogAPI#querysentmessagebereaded)
- [QueryThreadHistoryMsg](../wiki/def.msglog_def.NIMMsgLogAPI#querythreadhistorymsg)
- [ReadAllAsync](../wiki/def.msglog_def.NIMMsgLogAPI#readallasync)
- [RegDeleteHistoryMessagesNotify](../wiki/def.msglog_def.NIMMsgLogAPI#regdeletehistorymessagesnotify)
- [RegDeleteMsglogSelfNotify](../wiki/def.msglog_def.NIMMsgLogAPI#regdeletemsglogselfnotify)
- [RegMessageStatusChangedCb](../wiki/def.msglog_def.NIMMsgLogAPI#regmessagestatuschangedcb)
- [SendReceiptAsync](../wiki/def.msglog_def.NIMMsgLogAPI#sendreceiptasync)
- [SetStatusAsync](../wiki/def.msglog_def.NIMMsgLogAPI#setstatusasync)
- [SetSubStatusAsync](../wiki/def.msglog_def.NIMMsgLogAPI#setsubstatusasync)
- [UpdateLocalExtAsync](../wiki/def.msglog_def.NIMMsgLogAPI#updatelocalextasync)
- [WriteMsglogToLocalAsync](../wiki/def.msglog_def.NIMMsgLogAPI#writemsglogtolocalasync)

## Methods

### BatchStatusDeleteAsync

▸ **BatchStatusDeleteAsync**(`accid`, `to_type`, `revert_by_query_online`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accid` | `string` |
| `to_type` | [`NIMSessionType`](../wiki/def.session_def.NIMSessionType) |
| `revert_by_query_online` | `boolean` |
| `cb` | [`NIMModifyMultipleMsglogCallback`](../wiki/def.msglog_def.NIMModifyMultipleMsglogCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/msglog_def.ts:327

___

### BatchStatusReadAsync

▸ **BatchStatusReadAsync**(`accid`, `to_type`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accid` | `string` |
| `to_type` | [`NIMSessionType`](../wiki/def.session_def.NIMSessionType) |
| `cb` | [`NIMModifyMultipleMsglogCallback`](../wiki/def.msglog_def.NIMModifyMultipleMsglogCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/msglog_def.ts:322

___

### DeleteAllAsync

▸ **DeleteAllAsync**(`del_session`, `revert_by_query_online`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `del_session` | `boolean` |
| `revert_by_query_online` | `boolean` |
| `cb` | [`NIMDBFunctionCallback`](../wiki/def.msglog_def.NIMDBFunctionCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/msglog_def.ts:362

___

### DeleteAsync

▸ **DeleteAsync**(`session_id`, `to_type`, `msg_id`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `session_id` | `string` |
| `to_type` | [`NIMSessionType`](../wiki/def.session_def.NIMSessionType) |
| `msg_id` | `string` |
| `cb` | [`NIMModifySingleMsglogCallback`](../wiki/def.msglog_def.NIMModifySingleMsglogCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/msglog_def.ts:356

___

### DeleteBySessionTypeAsync

▸ **DeleteBySessionTypeAsync**(`delSessions`, `to_type`, `revert_by_query_online`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `delSessions` | `boolean` |
| `to_type` | [`NIMSessionType`](../wiki/def.session_def.NIMSessionType) |
| `revert_by_query_online` | `boolean` |
| `cb` | [`NIMModifyMultipleMsglogCallback`](../wiki/def.msglog_def.NIMModifyMultipleMsglogCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/msglog_def.ts:350

___

### DeleteHistoryOnlineAsync

▸ **DeleteHistoryOnlineAsync**(`accid`, `del_remote`, `json_extension`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accid` | `string` |
| `del_remote` | `boolean` |
| `json_extension` | `string` |
| `cb` | [`NIMDeleteHistoryOnLineAsyncCallback`](../wiki/def.msglog_def.NIMDeleteHistoryOnLineAsyncCallback) |

#### Returns

`void`

#### Defined in

ts/def/msglog_def.ts:400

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
| `cb` | [`NIMDeleteHistoryOnLineAsyncExCallback`](../wiki/def.msglog_def.NIMDeleteHistoryOnLineAsyncExCallback) |

#### Returns

`void`

#### Defined in

ts/def/msglog_def.ts:405

___

### DeleteMessageSelfAsync

▸ **DeleteMessageSelfAsync**(`msgs`, `exts`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msgs` | [`NIMMessage`](../wiki/def.talk_def.NIMMessage)[] |
| `exts` | `string`[] |
| `cb` | [`NIMDeleteMessageSelfAsyncCallback`](../wiki/def.msglog_def.NIMDeleteMessageSelfAsyncCallback) |

#### Returns

`void`

#### Defined in

ts/def/msglog_def.ts:415

___

### DeleteMsgByTimeAsync

▸ **DeleteMsgByTimeAsync**(`session_id`, `to_type`, `revert_by_query_online`, `timestamp1`, `timestamp2`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `session_id` | `string` |
| `to_type` | [`NIMSessionType`](../wiki/def.session_def.NIMSessionType) |
| `revert_by_query_online` | `boolean` |
| `timestamp1` | `number` |
| `timestamp2` | `number` |
| `cb` | [`NIMDBFunctionCallback`](../wiki/def.msglog_def.NIMDBFunctionCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/msglog_def.ts:367

___

### ExportDbAsync

▸ **ExportDbAsync**(`dst_path`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `dst_path` | `string` |
| `cb` | [`NIMDBFunctionCallback`](../wiki/def.msglog_def.NIMDBFunctionCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/msglog_def.ts:375

___

### FullTextSearchOnlineAsync

▸ **FullTextSearchOnlineAsync**(`param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`NIMFullTextSearchOnlineAsyncParam`](../wiki/def.msglog_def.NIMFullTextSearchOnlineAsyncParam) |
| `cb` | [`NIMFullTextSearchOnlineAsyncCallback`](../wiki/def.msglog_def.NIMFullTextSearchOnlineAsyncCallback) |

#### Returns

`void`

#### Defined in

ts/def/msglog_def.ts:423

___

### ImportDbAsync

▸ **ImportDbAsync**(`src_path`, `cb`, `prg_cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `src_path` | `string` |
| `cb` | [`NIMDBFunctionCallback`](../wiki/def.msglog_def.NIMDBFunctionCallback) |
| `prg_cb` | [`NIMImportDbPrgCallback`](../wiki/def.msglog_def.NIMImportDbPrgCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/msglog_def.ts:379

___

### QueryMessageIsThreadRoot

▸ **QueryMessageIsThreadRoot**(`client_id`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `client_id` | `string` |
| `cb` | [`NIMQueryMessageIsThreadRootCallback`](../wiki/def.msglog_def.NIMQueryMessageIsThreadRootCallback) |

#### Returns

`void`

#### Defined in

ts/def/msglog_def.ts:417

___

### QueryMessageOnline

▸ **QueryMessageOnline**(`param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`NIMQueryMsgAsyncParam`](../wiki/def.msglog_def.NIMQueryMsgAsyncParam) |
| `cb` | [`NIMQueryMessageOnlineCallback`](../wiki/def.msglog_def.NIMQueryMessageOnlineCallback) |

#### Returns

`void`

#### Defined in

ts/def/msglog_def.ts:419

___

### QueryMsgAsync

▸ **QueryMsgAsync**(`accid`, `to_type`, `limit_count`, `anchor_msg_time`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accid` | `string` |
| `to_type` | [`NIMSessionType`](../wiki/def.session_def.NIMSessionType) |
| `limit_count` | `number` |
| `anchor_msg_time` | `number` |
| `cb` | [`NIMQueryMsgCallback`](../wiki/def.msglog_def.NIMQueryMsgCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/msglog_def.ts:286

___

### QueryMsgByIDAysnc

▸ **QueryMsgByIDAysnc**(`clientMsgId`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `clientMsgId` | `string` |
| `cb` | [`NIMQuerySingleMsgCallback`](../wiki/def.msglog_def.NIMQuerySingleMsgCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/msglog_def.ts:282

___

### QueryMsgByKeywordOnlineAsync

▸ **QueryMsgByKeywordOnlineAsync**(`param`, `cb`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`NIMQueryMsgByKeywordOnlineParam`](../wiki/def.msglog_def.NIMQueryMsgByKeywordOnlineParam) |
| `cb` | [`NIMQueryMsgCallback`](../wiki/def.msglog_def.NIMQueryMsgCallback) |

#### Returns

`boolean`

#### Defined in

ts/def/msglog_def.ts:296

___

### QueryMsgByOptionsAsync

▸ **QueryMsgByOptionsAsync**(`queryRange`, `ids`, `limit_count`, `fromTime`, `endTime`, `endClientMsgId`, `reverse`, `msgType`, `searchContent`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `queryRange` | [`NIMMsgLogQueryRange`](../wiki/def.msglog_def.NIMMsgLogQueryRange) |
| `ids` | `string`[] |
| `limit_count` | `number` |
| `fromTime` | `number` |
| `endTime` | `number` |
| `endClientMsgId` | `string` |
| `reverse` | `boolean` |
| `msgType` | [`NIMMessageType`](../wiki/def.msglog_def.NIMMessageType) |
| `searchContent` | `string` |
| `cb` | [`NIMQueryMsgCallback`](../wiki/def.msglog_def.NIMQueryMsgCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/msglog_def.ts:310

___

### QueryMsgOfSpecifiedTypeInASessionAsync

▸ **QueryMsgOfSpecifiedTypeInASessionAsync**(`to_type`, `id`, `limit_count`, `fromTime`, `endTime`, `endClientMsgId`, `reverse`, `msgType`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `to_type` | [`NIMSessionType`](../wiki/def.session_def.NIMSessionType) |
| `id` | `string` |
| `limit_count` | `number` |
| `fromTime` | `number` |
| `endTime` | `number` |
| `endClientMsgId` | `string` |
| `reverse` | `boolean` |
| `msgType` | [`NIMMessageType`](../wiki/def.msglog_def.NIMMessageType)[] |
| `cb` | [`NIMQueryMsgCallback`](../wiki/def.msglog_def.NIMQueryMsgCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/msglog_def.ts:299

___

### QueryMsgOnlineAsync

▸ **QueryMsgOnlineAsync**(`param`, `cb`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`NIMQueryMsgOnlineAsyncParam`](../wiki/def.msglog_def.NIMQueryMsgOnlineAsyncParam) |
| `cb` | [`NIMQueryMsgCallback`](../wiki/def.msglog_def.NIMQueryMsgCallback) |

#### Returns

`boolean`

#### Defined in

ts/def/msglog_def.ts:293

___

### QueryReceivedMsgReceiptSent

▸ **QueryReceivedMsgReceiptSent**(`msg`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`NIMMessage`](../wiki/def.talk_def.NIMMessage) |

#### Returns

`boolean`

#### Defined in

ts/def/msglog_def.ts:389

___

### QuerySentMessageBeReaded

▸ **QuerySentMessageBeReaded**(`msg`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`NIMMessage`](../wiki/def.talk_def.NIMMessage) |

#### Returns

`boolean`

#### Defined in

ts/def/msglog_def.ts:387

___

### QueryThreadHistoryMsg

▸ **QueryThreadHistoryMsg**(`msg`, `param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`NIMMessage`](../wiki/def.talk_def.NIMMessage) |
| `param` | [`NIMQueryThreadHistoryMsgAsyncParam`](../wiki/def.msglog_def.NIMQueryThreadHistoryMsgAsyncParam) |
| `cb` | [`NIMQueryThreadHistoryMsgCallback`](../wiki/def.msglog_def.NIMQueryThreadHistoryMsgCallback) |

#### Returns

`void`

#### Defined in

ts/def/msglog_def.ts:421

___

### ReadAllAsync

▸ **ReadAllAsync**(`cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMDBFunctionCallback`](../wiki/def.msglog_def.NIMDBFunctionCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/msglog_def.ts:398

___

### RegDeleteHistoryMessagesNotify

▸ **RegDeleteHistoryMessagesNotify**(`cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMDeleteHistoryMessagesNotifyCallback`](../wiki/def.msglog_def.NIMDeleteHistoryMessagesNotifyCallback) |

#### Returns

`void`

#### Defined in

ts/def/msglog_def.ts:413

___

### RegDeleteMsglogSelfNotify

▸ **RegDeleteMsglogSelfNotify**(`cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMDeleteMsglogSelfNotifyCallback`](../wiki/def.msglog_def.NIMDeleteMsglogSelfNotifyCallback) |

#### Returns

`void`

#### Defined in

ts/def/msglog_def.ts:411

___

### RegMessageStatusChangedCb

▸ **RegMessageStatusChangedCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMMessageStatusChangedCallback`](../wiki/def.msglog_def.NIMMessageStatusChangedCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/msglog_def.ts:391

___

### SendReceiptAsync

▸ **SendReceiptAsync**(`msg`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`NIMMessage`](../wiki/def.talk_def.NIMMessage) |
| `cb` | [`NIMMessageStatusChangedCallback`](../wiki/def.msglog_def.NIMMessageStatusChangedCallback) |

#### Returns

`void`

#### Defined in

ts/def/msglog_def.ts:384

___

### SetStatusAsync

▸ **SetStatusAsync**(`msg_id`, `status`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg_id` | `string` |
| `status` | [`NIMMsgLogStatus`](../wiki/def.msglog_def.NIMMsgLogStatus) |
| `cb` | [`NIMModifySingleMsglogCallback`](../wiki/def.msglog_def.NIMModifySingleMsglogCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/msglog_def.ts:333

___

### SetSubStatusAsync

▸ **SetSubStatusAsync**(`msg_id`, `status`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg_id` | `string` |
| `status` | [`NIMMsgLogSubStatus`](../wiki/def.msglog_def.NIMMsgLogSubStatus) |
| `cb` | [`NIMModifySingleMsglogCallback`](../wiki/def.msglog_def.NIMModifySingleMsglogCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/msglog_def.ts:338

___

### UpdateLocalExtAsync

▸ **UpdateLocalExtAsync**(`msg_id`, `local_ext`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg_id` | `string` |
| `local_ext` | `string` |
| `cb` | [`NIMModifySingleMsglogCallback`](../wiki/def.msglog_def.NIMModifySingleMsglogCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/msglog_def.ts:393

___

### WriteMsglogToLocalAsync

▸ **WriteMsglogToLocalAsync**(`talkId`, `msg`, `needUpdateSession`, `composeLastMsg`, `excludeMsgType`, `cb`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `talkId` | `string` |
| `msg` | [`NIMMessage`](../wiki/def.talk_def.NIMMessage) |
| `needUpdateSession` | `boolean` |
| `composeLastMsg` | `boolean` |
| `excludeMsgType` | `number`[] |
| `cb` | [`NIMModifySingleMsglogCallback`](../wiki/def.msglog_def.NIMModifySingleMsglogCallback) |

#### Returns

`boolean`

#### Defined in

ts/def/msglog_def.ts:343
