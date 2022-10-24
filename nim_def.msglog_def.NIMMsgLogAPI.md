# Interface: NIMMsgLogAPI

[nim_def/msglog_def](../wiki/nim_def.msglog_def).NIMMsgLogAPI

## Table of contents

### Methods

- [InitEventHandlers](../wiki/nim_def.msglog_def.NIMMsgLogAPI#initeventhandlers)
- [QueryMsgByIDAysnc](../wiki/nim_def.msglog_def.NIMMsgLogAPI#querymsgbyidaysnc)
- [QueryMsgAsync](../wiki/nim_def.msglog_def.NIMMsgLogAPI#querymsgasync)
- [QueryMsgOnlineAsync](../wiki/nim_def.msglog_def.NIMMsgLogAPI#querymsgonlineasync)
- [QueryMsgByKeywordOnlineAsync](../wiki/nim_def.msglog_def.NIMMsgLogAPI#querymsgbykeywordonlineasync)
- [QueryMsgOfSpecifiedTypeInASessionAsync](../wiki/nim_def.msglog_def.NIMMsgLogAPI#querymsgofspecifiedtypeinasessionasync)
- [QueryMsgByOptionsAsync](../wiki/nim_def.msglog_def.NIMMsgLogAPI#querymsgbyoptionsasync)
- [BatchStatusReadAsync](../wiki/nim_def.msglog_def.NIMMsgLogAPI#batchstatusreadasync)
- [BatchStatusDeleteAsync](../wiki/nim_def.msglog_def.NIMMsgLogAPI#batchstatusdeleteasync)
- [SetStatusAsync](../wiki/nim_def.msglog_def.NIMMsgLogAPI#setstatusasync)
- [SetSubStatusAsync](../wiki/nim_def.msglog_def.NIMMsgLogAPI#setsubstatusasync)
- [WriteMsglogToLocalAsync](../wiki/nim_def.msglog_def.NIMMsgLogAPI#writemsglogtolocalasync)
- [DeleteBySessionTypeAsync](../wiki/nim_def.msglog_def.NIMMsgLogAPI#deletebysessiontypeasync)
- [DeleteAsync](../wiki/nim_def.msglog_def.NIMMsgLogAPI#deleteasync)
- [DeleteAllAsync](../wiki/nim_def.msglog_def.NIMMsgLogAPI#deleteallasync)
- [DeleteMsgByTimeAsync](../wiki/nim_def.msglog_def.NIMMsgLogAPI#deletemsgbytimeasync)
- [ExportDbAsync](../wiki/nim_def.msglog_def.NIMMsgLogAPI#exportdbasync)
- [ImportDbAsync](../wiki/nim_def.msglog_def.NIMMsgLogAPI#importdbasync)
- [SendReceiptAsync](../wiki/nim_def.msglog_def.NIMMsgLogAPI#sendreceiptasync)
- [QuerySentMessageBeReaded](../wiki/nim_def.msglog_def.NIMMsgLogAPI#querysentmessagebereaded)
- [QueryReceivedMsgReceiptSent](../wiki/nim_def.msglog_def.NIMMsgLogAPI#queryreceivedmsgreceiptsent)
- [UpdateLocalExtAsync](../wiki/nim_def.msglog_def.NIMMsgLogAPI#updatelocalextasync)
- [ReadAllAsync](../wiki/nim_def.msglog_def.NIMMsgLogAPI#readallasync)
- [ExportBackupToRemote](../wiki/nim_def.msglog_def.NIMMsgLogAPI#exportbackuptoremote)
- [ImportBackupToRemote](../wiki/nim_def.msglog_def.NIMMsgLogAPI#importbackuptoremote)
- [CancelImportBackupFromRemote](../wiki/nim_def.msglog_def.NIMMsgLogAPI#cancelimportbackupfromremote)
- [CancelExportBackupToRemote](../wiki/nim_def.msglog_def.NIMMsgLogAPI#cancelexportbackuptoremote)
- [DeleteHistoryOnlineAsync](../wiki/nim_def.msglog_def.NIMMsgLogAPI#deletehistoryonlineasync)
- [DeleteHistoryOnlineAsyncEx](../wiki/nim_def.msglog_def.NIMMsgLogAPI#deletehistoryonlineasyncex)
- [DeleteMessageSelfAsync](../wiki/nim_def.msglog_def.NIMMsgLogAPI#deletemessageselfasync)
- [QueryMessageIsThreadRoot](../wiki/nim_def.msglog_def.NIMMsgLogAPI#querymessageisthreadroot)
- [QueryMessageOnline](../wiki/nim_def.msglog_def.NIMMsgLogAPI#querymessageonline)
- [QueryThreadHistoryMsg](../wiki/nim_def.msglog_def.NIMMsgLogAPI#querythreadhistorymsg)
- [FullTextSearchOnlineAsync](../wiki/nim_def.msglog_def.NIMMsgLogAPI#fulltextsearchonlineasync)

## Methods

### InitEventHandlers

▸ **InitEventHandlers**(): `void`

#### Returns

`void`

#### Defined in

ts/nim_def/msglog_def.ts:360

___

### QueryMsgByIDAysnc

▸ **QueryMsgByIDAysnc**(`clientMsgId`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `clientMsgId` | `string` |
| `cb` | [`QuerySingleMsgCallback`](../wiki/nim_def.msglog_def#querysinglemsgcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/msglog_def.ts:362

___

### QueryMsgAsync

▸ **QueryMsgAsync**(`accid`, `to_type`, `limit_count`, `anchor_msg_time`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accid` | `string` |
| `to_type` | [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType) |
| `limit_count` | `number` |
| `anchor_msg_time` | `number` |
| `cb` | [`QueryMsgCallback`](../wiki/nim_def.msglog_def#querymsgcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/msglog_def.ts:364

___

### QueryMsgOnlineAsync

▸ **QueryMsgOnlineAsync**(`param`, `cb`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QueryMsgOnlineAsyncParam`](../wiki/nim_def.msglog_def.QueryMsgOnlineAsyncParam) |
| `cb` | [`QueryMsgCallback`](../wiki/nim_def.msglog_def#querymsgcallback) |

#### Returns

`boolean`

#### Defined in

ts/nim_def/msglog_def.ts:366

___

### QueryMsgByKeywordOnlineAsync

▸ **QueryMsgByKeywordOnlineAsync**(`param`, `cb`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QueryMsgByKeywordOnlineParam`](../wiki/nim_def.msglog_def.QueryMsgByKeywordOnlineParam) |
| `cb` | [`QueryMsgCallback`](../wiki/nim_def.msglog_def#querymsgcallback) |

#### Returns

`boolean`

#### Defined in

ts/nim_def/msglog_def.ts:368

___

### QueryMsgOfSpecifiedTypeInASessionAsync

▸ **QueryMsgOfSpecifiedTypeInASessionAsync**(`to_type`, `id`, `limit_count`, `fromTime`, `endTime`, `endClientMsgId`, `reverse`, `msgType`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `to_type` | [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType) |
| `id` | `string` |
| `limit_count` | `number` |
| `fromTime` | `number` |
| `endTime` | `number` |
| `endClientMsgId` | `string` |
| `reverse` | `boolean` |
| `msgType` | [`NIMMessageType`](../wiki/nim_def.msglog_def.NIMMessageType)[] |
| `cb` | [`QueryMsgCallback`](../wiki/nim_def.msglog_def#querymsgcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/msglog_def.ts:370

___

### QueryMsgByOptionsAsync

▸ **QueryMsgByOptionsAsync**(`param`, `cb`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QueryMsgByOptionsAsyncParam`](../wiki/nim_def.msglog_def.QueryMsgByOptionsAsyncParam) |
| `cb` | [`QueryMsgCallback`](../wiki/nim_def.msglog_def#querymsgcallback) |

#### Returns

`boolean`

#### Defined in

ts/nim_def/msglog_def.ts:383

___

### BatchStatusReadAsync

▸ **BatchStatusReadAsync**(`accid`, `to_type`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accid` | `string` |
| `to_type` | [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType) |
| `cb` | [`ModifyMultipleMsglogCallback`](../wiki/nim_def.msglog_def#modifymultiplemsglogcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/msglog_def.ts:385

___

### BatchStatusDeleteAsync

▸ **BatchStatusDeleteAsync**(`accid`, `to_type`, `revert_by_query_online`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accid` | `string` |
| `to_type` | [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType) |
| `revert_by_query_online` | `boolean` |
| `cb` | [`ModifyMultipleMsglogCallback`](../wiki/nim_def.msglog_def#modifymultiplemsglogcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/msglog_def.ts:387

___

### SetStatusAsync

▸ **SetStatusAsync**(`msg_id`, `status`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg_id` | `string` |
| `status` | [`NIMMsgLogStatus`](../wiki/nim_def.msglog_def.NIMMsgLogStatus) |
| `cb` | [`ModifySingleMsglogCallback`](../wiki/nim_def.msglog_def#modifysinglemsglogcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/msglog_def.ts:395

___

### SetSubStatusAsync

▸ **SetSubStatusAsync**(`msg_id`, `status`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg_id` | `string` |
| `status` | [`NIMMsgLogSubStatus`](../wiki/nim_def.msglog_def.NIMMsgLogSubStatus) |
| `cb` | [`ModifySingleMsglogCallback`](../wiki/nim_def.msglog_def#modifysinglemsglogcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/msglog_def.ts:397

___

### WriteMsglogToLocalAsync

▸ **WriteMsglogToLocalAsync**(`talkId`, `msg`, `needUpdateSession`, `composeLastMsg`, `excludeMsgType`, `cb`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `talkId` | `string` |
| `msg` | [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage) |
| `needUpdateSession` | `boolean` |
| `composeLastMsg` | `boolean` |
| `excludeMsgType` | `number`[] |
| `cb` | [`ModifySingleMsglogCallback`](../wiki/nim_def.msglog_def#modifysinglemsglogcallback) |

#### Returns

`boolean`

#### Defined in

ts/nim_def/msglog_def.ts:399

___

### DeleteBySessionTypeAsync

▸ **DeleteBySessionTypeAsync**(`delSessions`, `to_type`, `revert_by_query_online`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `delSessions` | `boolean` |
| `to_type` | [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType) |
| `revert_by_query_online` | `boolean` |
| `cb` | [`ModifyMultipleMsglogCallback`](../wiki/nim_def.msglog_def#modifymultiplemsglogcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/msglog_def.ts:408

___

### DeleteAsync

▸ **DeleteAsync**(`session_id`, `to_type`, `msg_id`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `session_id` | `string` |
| `to_type` | [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType) |
| `msg_id` | `string` |
| `cb` | [`ModifySingleMsglogCallback`](../wiki/nim_def.msglog_def#modifysinglemsglogcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/msglog_def.ts:416

___

### DeleteAllAsync

▸ **DeleteAllAsync**(`del_session`, `revert_by_query_online`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `del_session` | `boolean` |
| `revert_by_query_online` | `boolean` |
| `cb` | [`DBFunctionCallback`](../wiki/nim_def.msglog_def#dbfunctioncallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/msglog_def.ts:418

___

### DeleteMsgByTimeAsync

▸ **DeleteMsgByTimeAsync**(`session_id`, `to_type`, `revert_by_query_online`, `timestamp1`, `timestamp2`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `session_id` | `string` |
| `to_type` | [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType) |
| `revert_by_query_online` | `boolean` |
| `timestamp1` | `number` |
| `timestamp2` | `number` |
| `cb` | [`DBFunctionCallback`](../wiki/nim_def.msglog_def#dbfunctioncallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/msglog_def.ts:420

___

### ExportDbAsync

▸ **ExportDbAsync**(`dst_path`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `dst_path` | `string` |
| `cb` | [`DBFunctionCallback`](../wiki/nim_def.msglog_def#dbfunctioncallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/msglog_def.ts:430

___

### ImportDbAsync

▸ **ImportDbAsync**(`src_path`, `db_cb`, `prg_cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `src_path` | `string` |
| `db_cb` | [`DBFunctionCallback`](../wiki/nim_def.msglog_def#dbfunctioncallback) |
| `prg_cb` | [`ImportDbPrgCallback`](../wiki/nim_def.msglog_def#importdbprgcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/msglog_def.ts:432

___

### SendReceiptAsync

▸ **SendReceiptAsync**(`msg`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage) |
| `cb` | [`MessageStatusChangedCallback`](../wiki/nim_def.msglog_def#messagestatuschangedcallback) |

#### Returns

`void`

#### Defined in

ts/nim_def/msglog_def.ts:434

___

### QuerySentMessageBeReaded

▸ **QuerySentMessageBeReaded**(`msg`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage) |

#### Returns

`boolean`

#### Defined in

ts/nim_def/msglog_def.ts:436

___

### QueryReceivedMsgReceiptSent

▸ **QueryReceivedMsgReceiptSent**(`msg`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage) |

#### Returns

`boolean`

#### Defined in

ts/nim_def/msglog_def.ts:438

___

### UpdateLocalExtAsync

▸ **UpdateLocalExtAsync**(`msg_id`, `local_ext`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg_id` | `string` |
| `local_ext` | `string` |
| `cb` | [`ModifySingleMsglogCallback`](../wiki/nim_def.msglog_def#modifysinglemsglogcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/msglog_def.ts:440

___

### ReadAllAsync

▸ **ReadAllAsync**(`cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`DBFunctionCallback`](../wiki/nim_def.msglog_def#dbfunctioncallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/msglog_def.ts:442

___

### ExportBackupToRemote

▸ **ExportBackupToRemote**(`export_info`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `export_info` | [`LogsBackupExportInfo`](../wiki/nim_def.msglog_def.LogsBackupExportInfo) |

#### Returns

`boolean`

#### Defined in

ts/nim_def/msglog_def.ts:444

___

### ImportBackupToRemote

▸ **ImportBackupToRemote**(`export_info`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `export_info` | [`LogsBackupImportInfo`](../wiki/nim_def.msglog_def.LogsBackupImportInfo) |

#### Returns

`boolean`

#### Defined in

ts/nim_def/msglog_def.ts:446

___

### CancelImportBackupFromRemote

▸ **CancelImportBackupFromRemote**(): `void`

#### Returns

`void`

#### Defined in

ts/nim_def/msglog_def.ts:448

___

### CancelExportBackupToRemote

▸ **CancelExportBackupToRemote**(): `void`

#### Returns

`void`

#### Defined in

ts/nim_def/msglog_def.ts:450

___

### DeleteHistoryOnlineAsync

▸ **DeleteHistoryOnlineAsync**(`accid`, `delete_roaming`, `jsonExtension`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accid` | `string` |
| `delete_roaming` | `boolean` |
| `jsonExtension` | `string` |
| `cb` | [`DeleteHistoryOnLineAsyncExCallback`](../wiki/nim_def.msglog_def#deletehistoryonlineasyncexcallback) |

#### Returns

`void`

#### Defined in

ts/nim_def/msglog_def.ts:452

___

### DeleteHistoryOnlineAsyncEx

▸ **DeleteHistoryOnlineAsyncEx**(`accid`, `to_type`, `needs_notify_self`, `jsonExtension`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accid` | `string` |
| `to_type` | `number` |
| `needs_notify_self` | `boolean` |
| `jsonExtension` | `string` |
| `cb` | [`DeleteHistoryOnLineAsyncExCallback`](../wiki/nim_def.msglog_def#deletehistoryonlineasyncexcallback) |

#### Returns

`void`

#### Defined in

ts/nim_def/msglog_def.ts:454

___

### DeleteMessageSelfAsync

▸ **DeleteMessageSelfAsync**(`msg`, `ext`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage) |
| `ext` | `string` |
| `cb` | [`DeleteMessageSelfAsyncCallback`](../wiki/nim_def.msglog_def#deletemessageselfasynccallback) |

#### Returns

`void`

#### Defined in

ts/nim_def/msglog_def.ts:456

___

### QueryMessageIsThreadRoot

▸ **QueryMessageIsThreadRoot**(`client_id`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `client_id` | `string` |
| `cb` | [`QueryMessageIsThreadRootCallback`](../wiki/nim_def.msglog_def#querymessageisthreadrootcallback) |

#### Returns

`void`

#### Defined in

ts/nim_def/msglog_def.ts:458

___

### QueryMessageOnline

▸ **QueryMessageOnline**(`param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QueryMsgAsyncParam`](../wiki/nim_def.msglog_def.QueryMsgAsyncParam) |
| `cb` | [`QueryMessageOnlineCallback`](../wiki/nim_def.msglog_def#querymessageonlinecallback) |

#### Returns

`void`

#### Defined in

ts/nim_def/msglog_def.ts:460

___

### QueryThreadHistoryMsg

▸ **QueryThreadHistoryMsg**(`msg`, `param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage) |
| `param` | [`QueryThreadHistoryMsgAsyncParam`](../wiki/nim_def.msglog_def.QueryThreadHistoryMsgAsyncParam) |
| `cb` | [`QueryThreadHistoryMsgCallback`](../wiki/nim_def.msglog_def#querythreadhistorymsgcallback) |

#### Returns

`void`

#### Defined in

ts/nim_def/msglog_def.ts:462

___

### FullTextSearchOnlineAsync

▸ **FullTextSearchOnlineAsync**(`param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`FullTextSearchOnlineAsyncParam`](../wiki/nim_def.msglog_def.FullTextSearchOnlineAsyncParam) |
| `cb` | [`FullTextSearchOnlineAsyncCallback`](../wiki/nim_def.msglog_def#fulltextsearchonlineasynccallback) |

#### Returns

`void`

#### Defined in

ts/nim_def/msglog_def.ts:464
