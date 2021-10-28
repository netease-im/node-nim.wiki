# Interface: NIMMsgLogAPI

## Table of contents

### Methods

- [BatchStatusDeleteAsync](../wiki/NIMMsgLogAPI#batchstatusdeleteasync)
- [BatchStatusReadAsync](../wiki/NIMMsgLogAPI#batchstatusreadasync)
- [DeleteAllAsync](../wiki/NIMMsgLogAPI#deleteallasync)
- [DeleteAsync](../wiki/NIMMsgLogAPI#deleteasync)
- [DeleteBySessionTypeAsync](../wiki/NIMMsgLogAPI#deletebysessiontypeasync)
- [DeleteHistoryOnlineAsync](../wiki/NIMMsgLogAPI#deletehistoryonlineasync)
- [DeleteHistoryOnlineAsyncEx](../wiki/NIMMsgLogAPI#deletehistoryonlineasyncex)
- [DeleteMessageSelfAsync](../wiki/NIMMsgLogAPI#deletemessageselfasync)
- [DeleteMsgByTimeAsync](../wiki/NIMMsgLogAPI#deletemsgbytimeasync)
- [ExportDbAsync](../wiki/NIMMsgLogAPI#exportdbasync)
- [FullTextSearchOnlineAsync](../wiki/NIMMsgLogAPI#fulltextsearchonlineasync)
- [ImportDbAsync](../wiki/NIMMsgLogAPI#importdbasync)
- [QueryMessageIsThreadRoot](../wiki/NIMMsgLogAPI#querymessageisthreadroot)
- [QueryMessageOnline](../wiki/NIMMsgLogAPI#querymessageonline)
- [QueryMsgAsync](../wiki/NIMMsgLogAPI#querymsgasync)
- [QueryMsgByIDAysnc](../wiki/NIMMsgLogAPI#querymsgbyidaysnc)
- [QueryMsgByKeywordOnlineAsync](../wiki/NIMMsgLogAPI#querymsgbykeywordonlineasync)
- [QueryMsgByOptionsAsync](../wiki/NIMMsgLogAPI#querymsgbyoptionsasync)
- [QueryMsgOfSpecifiedTypeInASessionAsync](../wiki/NIMMsgLogAPI#querymsgofspecifiedtypeinasessionasync)
- [QueryMsgOnlineAsync](../wiki/NIMMsgLogAPI#querymsgonlineasync)
- [QueryReceivedMsgReceiptSent](../wiki/NIMMsgLogAPI#queryreceivedmsgreceiptsent)
- [QuerySentMessageBeReaded](../wiki/NIMMsgLogAPI#querysentmessagebereaded)
- [QueryThreadHistoryMsg](../wiki/NIMMsgLogAPI#querythreadhistorymsg)
- [ReadAllAsync](../wiki/NIMMsgLogAPI#readallasync)
- [RegDeleteHistoryMessagesNotify](../wiki/NIMMsgLogAPI#regdeletehistorymessagesnotify)
- [RegDeleteMsglogSelfNotify](../wiki/NIMMsgLogAPI#regdeletemsglogselfnotify)
- [RegMessageStatusChangedCb](../wiki/NIMMsgLogAPI#regmessagestatuschangedcb)
- [SendReceiptAsync](../wiki/NIMMsgLogAPI#sendreceiptasync)
- [SetStatusAsync](../wiki/NIMMsgLogAPI#setstatusasync)
- [SetSubStatusAsync](../wiki/NIMMsgLogAPI#setsubstatusasync)
- [UpdateLocalExtAsync](../wiki/NIMMsgLogAPI#updatelocalextasync)
- [WriteMsglogToLocalAsync](../wiki/NIMMsgLogAPI#writemsglogtolocalasync)

## Methods

### BatchStatusDeleteAsync

▸ **BatchStatusDeleteAsync**(`accid`, `to_type`, `revert_by_query_online`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accid` | `string` |
| `to_type` | [`NIMSessionType`](../wiki/NIMSessionType) |
| `revert_by_query_online` | `boolean` |
| `cb` | [`NIMModifyMultipleMsglogCallback`](../wiki/NIMModifyMultipleMsglogCallback) |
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
| `to_type` | [`NIMSessionType`](../wiki/NIMSessionType) |
| `cb` | [`NIMModifyMultipleMsglogCallback`](../wiki/NIMModifyMultipleMsglogCallback) |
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
| `cb` | [`NIMDBFunctionCallback`](../wiki/NIMDBFunctionCallback) |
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
| `to_type` | [`NIMSessionType`](../wiki/NIMSessionType) |
| `msg_id` | `string` |
| `cb` | [`NIMModifySingleMsglogCallback`](../wiki/NIMModifySingleMsglogCallback) |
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
| `to_type` | [`NIMSessionType`](../wiki/NIMSessionType) |
| `revert_by_query_online` | `boolean` |
| `cb` | [`NIMModifyMultipleMsglogCallback`](../wiki/NIMModifyMultipleMsglogCallback) |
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
| `cb` | [`NIMDeleteHistoryOnLineAsyncCallback`](../wiki/NIMDeleteHistoryOnLineAsyncCallback) |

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
| `cb` | [`NIMDeleteHistoryOnLineAsyncExCallback`](../wiki/NIMDeleteHistoryOnLineAsyncExCallback) |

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
| `msgs` | [`NIMMessage`](../wiki/NIMMessage)[] |
| `exts` | `string`[] |
| `cb` | [`NIMDeleteMessageSelfAsyncCallback`](../wiki/NIMDeleteMessageSelfAsyncCallback) |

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
| `to_type` | [`NIMSessionType`](../wiki/NIMSessionType) |
| `revert_by_query_online` | `boolean` |
| `timestamp1` | `number` |
| `timestamp2` | `number` |
| `cb` | [`NIMDBFunctionCallback`](../wiki/NIMDBFunctionCallback) |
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
| `cb` | [`NIMDBFunctionCallback`](../wiki/NIMDBFunctionCallback) |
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
| `param` | [`NIMFullTextSearchOnlineAsyncParam`](../wiki/NIMFullTextSearchOnlineAsyncParam) |
| `cb` | [`NIMFullTextSearchOnlineAsyncCallback`](../wiki/NIMFullTextSearchOnlineAsyncCallback) |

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
| `cb` | [`NIMDBFunctionCallback`](../wiki/NIMDBFunctionCallback) |
| `prg_cb` | [`NIMImportDbPrgCallback`](../wiki/NIMImportDbPrgCallback) |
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
| `cb` | [`NIMQueryMessageIsThreadRootCallback`](../wiki/NIMQueryMessageIsThreadRootCallback) |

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
| `param` | [`NIMQueryMsgAsyncParam`](../wiki/NIMQueryMsgAsyncParam) |
| `cb` | [`NIMQueryMessageOnlineCallback`](../wiki/NIMQueryMessageOnlineCallback) |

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
| `to_type` | [`NIMSessionType`](../wiki/NIMSessionType) |
| `limit_count` | `number` |
| `anchor_msg_time` | `number` |
| `cb` | [`NIMQueryMsgCallback`](../wiki/NIMQueryMsgCallback) |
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
| `cb` | [`NIMQuerySingleMsgCallback`](../wiki/NIMQuerySingleMsgCallback) |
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
| `param` | [`NIMQueryMsgByKeywordOnlineParam`](../wiki/NIMQueryMsgByKeywordOnlineParam) |
| `cb` | [`NIMQueryMsgCallback`](../wiki/NIMQueryMsgCallback) |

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
| `queryRange` | [`NIMMsgLogQueryRange`](../wiki/NIMMsgLogQueryRange) |
| `ids` | `string`[] |
| `limit_count` | `number` |
| `fromTime` | `number` |
| `endTime` | `number` |
| `endClientMsgId` | `string` |
| `reverse` | `boolean` |
| `msgType` | [`NIMMessageType`](../wiki/NIMMessageType) |
| `searchContent` | `string` |
| `cb` | [`NIMQueryMsgCallback`](../wiki/NIMQueryMsgCallback) |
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
| `to_type` | [`NIMSessionType`](../wiki/NIMSessionType) |
| `id` | `string` |
| `limit_count` | `number` |
| `fromTime` | `number` |
| `endTime` | `number` |
| `endClientMsgId` | `string` |
| `reverse` | `boolean` |
| `msgType` | [`NIMMessageType`](../wiki/NIMMessageType)[] |
| `cb` | [`NIMQueryMsgCallback`](../wiki/NIMQueryMsgCallback) |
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
| `param` | [`NIMQueryMsgOnlineAsyncParam`](../wiki/NIMQueryMsgOnlineAsyncParam) |
| `cb` | [`NIMQueryMsgCallback`](../wiki/NIMQueryMsgCallback) |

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
| `msg` | [`NIMMessage`](../wiki/NIMMessage) |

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
| `msg` | [`NIMMessage`](../wiki/NIMMessage) |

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
| `msg` | [`NIMMessage`](../wiki/NIMMessage) |
| `param` | [`NIMQueryThreadHistoryMsgAsyncParam`](../wiki/NIMQueryThreadHistoryMsgAsyncParam) |
| `cb` | [`NIMQueryThreadHistoryMsgCallback`](../wiki/NIMQueryThreadHistoryMsgCallback) |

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
| `cb` | [`NIMDBFunctionCallback`](../wiki/NIMDBFunctionCallback) |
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
| `cb` | [`NIMDeleteHistoryMessagesNotifyCallback`](../wiki/NIMDeleteHistoryMessagesNotifyCallback) |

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
| `cb` | [`NIMDeleteMsglogSelfNotifyCallback`](../wiki/NIMDeleteMsglogSelfNotifyCallback) |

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
| `cb` | [`NIMMessageStatusChangedCallback`](../wiki/NIMMessageStatusChangedCallback) |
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
| `msg` | [`NIMMessage`](../wiki/NIMMessage) |
| `cb` | [`NIMMessageStatusChangedCallback`](../wiki/NIMMessageStatusChangedCallback) |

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
| `status` | [`NIMMsgLogStatus`](../wiki/NIMMsgLogStatus) |
| `cb` | [`NIMModifySingleMsglogCallback`](../wiki/NIMModifySingleMsglogCallback) |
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
| `status` | [`NIMMsgLogSubStatus`](../wiki/NIMMsgLogSubStatus) |
| `cb` | [`NIMModifySingleMsglogCallback`](../wiki/NIMModifySingleMsglogCallback) |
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
| `cb` | [`NIMModifySingleMsglogCallback`](../wiki/NIMModifySingleMsglogCallback) |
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
| `msg` | [`NIMMessage`](../wiki/NIMMessage) |
| `needUpdateSession` | `boolean` |
| `composeLastMsg` | `boolean` |
| `excludeMsgType` | `number`[] |
| `cb` | [`NIMModifySingleMsglogCallback`](../wiki/NIMModifySingleMsglogCallback) |

#### Returns

`boolean`

#### Defined in

ts/def/msglog_def.ts:343
