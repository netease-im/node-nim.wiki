# Interface: NIMMsgLogAPI

[nim_def/msglog_def](../wiki/nim_def.msglog_def).NIMMsgLogAPI

## Table of contents

### Methods

- [InitEventHandlers](../wiki/nim_def.msglog_def.NIMMsgLogAPI#initeventhandlers)
- [QueryMsgByIDAysnc](../wiki/nim_def.msglog_def.NIMMsgLogAPI#querymsgbyidaysnc)
- [QueryMsgAsync](../wiki/nim_def.msglog_def.NIMMsgLogAPI#querymsgasync)
- [GetMessagesDynamically](../wiki/nim_def.msglog_def.NIMMsgLogAPI#getmessagesdynamically)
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

ts/nim_def/msglog_def.ts:369

___

### QueryMsgByIDAysnc

▸ **QueryMsgByIDAysnc**(`clientMsgId`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `clientMsgId` | `string` |
| `cb` | ``null`` \| [`QuerySingleMsgCallback`](../wiki/nim_def.msglog_def#querysinglemsgcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/msglog_def.ts:371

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
| `cb` | ``null`` \| [`QueryMsgCallback`](../wiki/nim_def.msglog_def#querymsgcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/msglog_def.ts:373

___

### GetMessagesDynamically

▸ **GetMessagesDynamically**(`session_id`, `to_type`, `from_time`, `to_time`, `limit_count`, `anchor_client_msg_id`, `anchor_server_msg_id`, `direction`, `cb`, `jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `session_id` | `string` |
| `to_type` | [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType) |
| `from_time` | `number` |
| `to_time` | `number` |
| `limit_count` | `number` |
| `anchor_client_msg_id` | `string` |
| `anchor_server_msg_id` | `number` |
| `direction` | [`NIMMsglogSearchDirection`](../wiki/nim_def.msglog_def.NIMMsglogSearchDirection) |
| `cb` | ``null`` \| [`GetMessagesDynamicallyCallback`](../wiki/nim_def.msglog_def#getmessagesdynamicallycallback) |
| `jsonExtension` | `string` |

#### Returns

`void`

#### Defined in

ts/nim_def/msglog_def.ts:382

___

### QueryMsgOnlineAsync

▸ **QueryMsgOnlineAsync**(`param`, `cb`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QueryMsgOnlineAsyncParam`](../wiki/nim_def.msglog_def.QueryMsgOnlineAsyncParam) |
| `cb` | ``null`` \| [`QueryMsgCallback`](../wiki/nim_def.msglog_def#querymsgcallback) |

#### Returns

`boolean`

#### Defined in

ts/nim_def/msglog_def.ts:395

___

### QueryMsgByKeywordOnlineAsync

▸ **QueryMsgByKeywordOnlineAsync**(`param`, `cb`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QueryMsgByKeywordOnlineParam`](../wiki/nim_def.msglog_def.QueryMsgByKeywordOnlineParam) |
| `cb` | ``null`` \| [`QueryMsgCallback`](../wiki/nim_def.msglog_def#querymsgcallback) |

#### Returns

`boolean`

#### Defined in

ts/nim_def/msglog_def.ts:397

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
| `cb` | ``null`` \| [`QueryMsgCallback`](../wiki/nim_def.msglog_def#querymsgcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/msglog_def.ts:399

___

### QueryMsgByOptionsAsync

▸ **QueryMsgByOptionsAsync**(`param`, `cb`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QueryMsgByOptionsAsyncParam`](../wiki/nim_def.msglog_def.QueryMsgByOptionsAsyncParam) |
| `cb` | ``null`` \| [`QueryMsgCallback`](../wiki/nim_def.msglog_def#querymsgcallback) |

#### Returns

`boolean`

#### Defined in

ts/nim_def/msglog_def.ts:412

___

### BatchStatusReadAsync

▸ **BatchStatusReadAsync**(`accid`, `to_type`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accid` | `string` |
| `to_type` | [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType) |
| `cb` | ``null`` \| [`ModifyMultipleMsglogCallback`](../wiki/nim_def.msglog_def#modifymultiplemsglogcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/msglog_def.ts:414

___

### BatchStatusDeleteAsync

▸ **BatchStatusDeleteAsync**(`accid`, `to_type`, `revert_by_query_online`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accid` | `string` |
| `to_type` | [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType) |
| `revert_by_query_online` | `boolean` |
| `cb` | ``null`` \| [`ModifyMultipleMsglogCallback`](../wiki/nim_def.msglog_def#modifymultiplemsglogcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/msglog_def.ts:416

___

### SetStatusAsync

▸ **SetStatusAsync**(`msg_id`, `status`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg_id` | `string` |
| `status` | [`NIMMsgLogStatus`](../wiki/nim_def.msglog_def.NIMMsgLogStatus) |
| `cb` | ``null`` \| [`ModifySingleMsglogCallback`](../wiki/nim_def.msglog_def#modifysinglemsglogcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/msglog_def.ts:424

___

### SetSubStatusAsync

▸ **SetSubStatusAsync**(`msg_id`, `status`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg_id` | `string` |
| `status` | [`NIMMsgLogSubStatus`](../wiki/nim_def.msglog_def.NIMMsgLogSubStatus) |
| `cb` | ``null`` \| [`ModifySingleMsglogCallback`](../wiki/nim_def.msglog_def#modifysinglemsglogcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/msglog_def.ts:426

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
| `cb` | ``null`` \| [`ModifySingleMsglogCallback`](../wiki/nim_def.msglog_def#modifysinglemsglogcallback) |

#### Returns

`boolean`

#### Defined in

ts/nim_def/msglog_def.ts:428

___

### DeleteBySessionTypeAsync

▸ **DeleteBySessionTypeAsync**(`delSessions`, `to_type`, `revert_by_query_online`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `delSessions` | `boolean` |
| `to_type` | [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType) |
| `revert_by_query_online` | `boolean` |
| `cb` | ``null`` \| [`ModifyMultipleMsglogCallback`](../wiki/nim_def.msglog_def#modifymultiplemsglogcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/msglog_def.ts:437

___

### DeleteAsync

▸ **DeleteAsync**(`session_id`, `to_type`, `msg_id`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `session_id` | `string` |
| `to_type` | [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType) |
| `msg_id` | `string` |
| `cb` | ``null`` \| [`ModifySingleMsglogCallback`](../wiki/nim_def.msglog_def#modifysinglemsglogcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/msglog_def.ts:445

___

### DeleteAllAsync

▸ **DeleteAllAsync**(`del_session`, `revert_by_query_online`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `del_session` | `boolean` |
| `revert_by_query_online` | `boolean` |
| `cb` | ``null`` \| [`DBFunctionCallback`](../wiki/nim_def.msglog_def#dbfunctioncallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/msglog_def.ts:447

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
| `cb` | ``null`` \| [`DBFunctionCallback`](../wiki/nim_def.msglog_def#dbfunctioncallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/msglog_def.ts:449

___

### ExportDbAsync

▸ **ExportDbAsync**(`dst_path`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `dst_path` | `string` |
| `cb` | ``null`` \| [`DBFunctionCallback`](../wiki/nim_def.msglog_def#dbfunctioncallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/msglog_def.ts:459

___

### ImportDbAsync

▸ **ImportDbAsync**(`src_path`, `db_cb`, `prg_cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `src_path` | `string` |
| `db_cb` | [`DBFunctionCallback`](../wiki/nim_def.msglog_def#dbfunctioncallback) |
| `prg_cb` | ``null`` \| [`ImportDbPrgCallback`](../wiki/nim_def.msglog_def#importdbprgcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/msglog_def.ts:461

___

### SendReceiptAsync

▸ **SendReceiptAsync**(`msg`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage) |
| `cb` | ``null`` \| [`MessageStatusChangedCallback`](../wiki/nim_def.msglog_def#messagestatuschangedcallback) |

#### Returns

`void`

#### Defined in

ts/nim_def/msglog_def.ts:463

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

ts/nim_def/msglog_def.ts:465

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

ts/nim_def/msglog_def.ts:467

___

### UpdateLocalExtAsync

▸ **UpdateLocalExtAsync**(`msg_id`, `local_ext`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg_id` | `string` |
| `local_ext` | `string` |
| `cb` | ``null`` \| [`ModifySingleMsglogCallback`](../wiki/nim_def.msglog_def#modifysinglemsglogcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/msglog_def.ts:469

___

### ReadAllAsync

▸ **ReadAllAsync**(`cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | ``null`` \| [`DBFunctionCallback`](../wiki/nim_def.msglog_def#dbfunctioncallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/msglog_def.ts:471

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

ts/nim_def/msglog_def.ts:473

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

ts/nim_def/msglog_def.ts:475

___

### CancelImportBackupFromRemote

▸ **CancelImportBackupFromRemote**(): `void`

#### Returns

`void`

#### Defined in

ts/nim_def/msglog_def.ts:477

___

### CancelExportBackupToRemote

▸ **CancelExportBackupToRemote**(): `void`

#### Returns

`void`

#### Defined in

ts/nim_def/msglog_def.ts:479

___

### DeleteHistoryOnlineAsync

▸ **DeleteHistoryOnlineAsync**(`accid`, `delete_roaming`, `jsonExtension`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accid` | `string` |
| `delete_roaming` | `boolean` |
| `jsonExtension` | `string` |
| `cb` | ``null`` \| [`DeleteHistoryOnLineAsyncExCallback`](../wiki/nim_def.msglog_def#deletehistoryonlineasyncexcallback) |

#### Returns

`void`

#### Defined in

ts/nim_def/msglog_def.ts:481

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
| `cb` | ``null`` \| [`DeleteHistoryOnLineAsyncExCallback`](../wiki/nim_def.msglog_def#deletehistoryonlineasyncexcallback) |

#### Returns

`void`

#### Defined in

ts/nim_def/msglog_def.ts:483

___

### DeleteMessageSelfAsync

▸ **DeleteMessageSelfAsync**(`msg`, `ext`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage) |
| `ext` | `string` |
| `cb` | ``null`` \| [`DeleteMessageSelfAsyncCallback`](../wiki/nim_def.msglog_def#deletemessageselfasynccallback) |

#### Returns

`void`

#### Defined in

ts/nim_def/msglog_def.ts:491

___

### QueryMessageIsThreadRoot

▸ **QueryMessageIsThreadRoot**(`client_id`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `client_id` | `string` |
| `cb` | ``null`` \| [`QueryMessageIsThreadRootCallback`](../wiki/nim_def.msglog_def#querymessageisthreadrootcallback) |

#### Returns

`void`

#### Defined in

ts/nim_def/msglog_def.ts:493

___

### QueryMessageOnline

▸ **QueryMessageOnline**(`param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QueryMsgAsyncParam`](../wiki/nim_def.msglog_def.QueryMsgAsyncParam) |
| `cb` | ``null`` \| [`QueryMessageOnlineCallback`](../wiki/nim_def.msglog_def#querymessageonlinecallback) |

#### Returns

`void`

#### Defined in

ts/nim_def/msglog_def.ts:495

___

### QueryThreadHistoryMsg

▸ **QueryThreadHistoryMsg**(`msg`, `param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage) |
| `param` | [`QueryThreadHistoryMsgAsyncParam`](../wiki/nim_def.msglog_def.QueryThreadHistoryMsgAsyncParam) |
| `cb` | ``null`` \| [`QueryThreadHistoryMsgCallback`](../wiki/nim_def.msglog_def#querythreadhistorymsgcallback) |

#### Returns

`void`

#### Defined in

ts/nim_def/msglog_def.ts:497

___

### FullTextSearchOnlineAsync

▸ **FullTextSearchOnlineAsync**(`param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`FullTextSearchOnlineAsyncParam`](../wiki/nim_def.msglog_def.FullTextSearchOnlineAsyncParam) |
| `cb` | ``null`` \| [`FullTextSearchOnlineAsyncCallback`](../wiki/nim_def.msglog_def#fulltextsearchonlineasynccallback) |

#### Returns

`void`

#### Defined in

ts/nim_def/msglog_def.ts:499
