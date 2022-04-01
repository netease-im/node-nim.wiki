# Interface: NIMMsgLogAPI

[def/msglog_def](../wiki/def.msglog_def).NIMMsgLogAPI

## Table of contents

### Methods

- [InitEventHandlers](../wiki/def.msglog_def.NIMMsgLogAPI#initeventhandlers)
- [QueryMsgByIDAysnc](../wiki/def.msglog_def.NIMMsgLogAPI#querymsgbyidaysnc)
- [QueryMsgAsync](../wiki/def.msglog_def.NIMMsgLogAPI#querymsgasync)
- [QueryMsgOnlineAsync](../wiki/def.msglog_def.NIMMsgLogAPI#querymsgonlineasync)
- [QueryMsgByKeywordOnlineAsync](../wiki/def.msglog_def.NIMMsgLogAPI#querymsgbykeywordonlineasync)
- [QueryMsgOfSpecifiedTypeInASessionAsync](../wiki/def.msglog_def.NIMMsgLogAPI#querymsgofspecifiedtypeinasessionasync)
- [QueryMsgByOptionsAsync](../wiki/def.msglog_def.NIMMsgLogAPI#querymsgbyoptionsasync)
- [BatchStatusReadAsync](../wiki/def.msglog_def.NIMMsgLogAPI#batchstatusreadasync)
- [BatchStatusDeleteAsync](../wiki/def.msglog_def.NIMMsgLogAPI#batchstatusdeleteasync)
- [SetStatusAsync](../wiki/def.msglog_def.NIMMsgLogAPI#setstatusasync)
- [SetSubStatusAsync](../wiki/def.msglog_def.NIMMsgLogAPI#setsubstatusasync)
- [WriteMsglogToLocalAsync](../wiki/def.msglog_def.NIMMsgLogAPI#writemsglogtolocalasync)
- [DeleteBySessionTypeAsync](../wiki/def.msglog_def.NIMMsgLogAPI#deletebysessiontypeasync)
- [DeleteAsync](../wiki/def.msglog_def.NIMMsgLogAPI#deleteasync)
- [DeleteAllAsync](../wiki/def.msglog_def.NIMMsgLogAPI#deleteallasync)
- [DeleteMsgByTimeAsync](../wiki/def.msglog_def.NIMMsgLogAPI#deletemsgbytimeasync)
- [ExportDbAsync](../wiki/def.msglog_def.NIMMsgLogAPI#exportdbasync)
- [ImportDbAsync](../wiki/def.msglog_def.NIMMsgLogAPI#importdbasync)
- [SendReceiptAsync](../wiki/def.msglog_def.NIMMsgLogAPI#sendreceiptasync)
- [QuerySentMessageBeReaded](../wiki/def.msglog_def.NIMMsgLogAPI#querysentmessagebereaded)
- [QueryReceivedMsgReceiptSent](../wiki/def.msglog_def.NIMMsgLogAPI#queryreceivedmsgreceiptsent)
- [UpdateLocalExtAsync](../wiki/def.msglog_def.NIMMsgLogAPI#updatelocalextasync)
- [ReadAllAsync](../wiki/def.msglog_def.NIMMsgLogAPI#readallasync)
- [ExportBackupToRemote](../wiki/def.msglog_def.NIMMsgLogAPI#exportbackuptoremote)
- [ImportBackupToRemote](../wiki/def.msglog_def.NIMMsgLogAPI#importbackuptoremote)
- [CancelImportBackupFromRemote](../wiki/def.msglog_def.NIMMsgLogAPI#cancelimportbackupfromremote)
- [CancelExportBackupToRemote](../wiki/def.msglog_def.NIMMsgLogAPI#cancelexportbackuptoremote)
- [DeleteHistoryOnlineAsync](../wiki/def.msglog_def.NIMMsgLogAPI#deletehistoryonlineasync)
- [DeleteHistoryOnlineAsyncEx](../wiki/def.msglog_def.NIMMsgLogAPI#deletehistoryonlineasyncex)
- [DeleteMessageSelfAsync](../wiki/def.msglog_def.NIMMsgLogAPI#deletemessageselfasync)
- [QueryMessageIsThreadRoot](../wiki/def.msglog_def.NIMMsgLogAPI#querymessageisthreadroot)
- [QueryMessageOnline](../wiki/def.msglog_def.NIMMsgLogAPI#querymessageonline)
- [QueryThreadHistoryMsg](../wiki/def.msglog_def.NIMMsgLogAPI#querythreadhistorymsg)
- [FullTextSearchOnlineAsync](../wiki/def.msglog_def.NIMMsgLogAPI#fulltextsearchonlineasync)

## Methods

### InitEventHandlers

▸ **InitEventHandlers**(): `void`

#### Returns

`void`

#### Defined in

[ts/def/msglog_def.ts:354](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/msglog_def.ts#L354)

___

### QueryMsgByIDAysnc

▸ **QueryMsgByIDAysnc**(`clientMsgId`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `clientMsgId` | `string` |
| `cb` | [`QuerySingleMsgCallback`](../wiki/def.msglog_def#querysinglemsgcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/msglog_def.ts:356](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/msglog_def.ts#L356)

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
| `cb` | [`QueryMsgCallback`](../wiki/def.msglog_def#querymsgcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/msglog_def.ts:360](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/msglog_def.ts#L360)

___

### QueryMsgOnlineAsync

▸ **QueryMsgOnlineAsync**(`param`, `cb`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QueryMsgOnlineAsyncParam`](../wiki/def.msglog_def.QueryMsgOnlineAsyncParam) |
| `cb` | [`QueryMsgCallback`](../wiki/def.msglog_def#querymsgcallback) |

#### Returns

`boolean`

#### Defined in

[ts/def/msglog_def.ts:367](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/msglog_def.ts#L367)

___

### QueryMsgByKeywordOnlineAsync

▸ **QueryMsgByKeywordOnlineAsync**(`param`, `cb`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QueryMsgByKeywordOnlineParam`](../wiki/def.msglog_def.QueryMsgByKeywordOnlineParam) |
| `cb` | [`QueryMsgCallback`](../wiki/def.msglog_def#querymsgcallback) |

#### Returns

`boolean`

#### Defined in

[ts/def/msglog_def.ts:370](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/msglog_def.ts#L370)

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
| `cb` | [`QueryMsgCallback`](../wiki/def.msglog_def#querymsgcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/msglog_def.ts:373](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/msglog_def.ts#L373)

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
| `cb` | [`QueryMsgCallback`](../wiki/def.msglog_def#querymsgcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/msglog_def.ts:384](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/msglog_def.ts#L384)

___

### BatchStatusReadAsync

▸ **BatchStatusReadAsync**(`accid`, `to_type`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accid` | `string` |
| `to_type` | [`NIMSessionType`](../wiki/def.session_def.NIMSessionType) |
| `cb` | [`ModifyMultipleMsglogCallback`](../wiki/def.msglog_def#modifymultiplemsglogcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/msglog_def.ts:396](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/msglog_def.ts#L396)

___

### BatchStatusDeleteAsync

▸ **BatchStatusDeleteAsync**(`accid`, `to_type`, `revert_by_query_online`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accid` | `string` |
| `to_type` | [`NIMSessionType`](../wiki/def.session_def.NIMSessionType) |
| `revert_by_query_online` | `boolean` |
| `cb` | [`ModifyMultipleMsglogCallback`](../wiki/def.msglog_def#modifymultiplemsglogcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/msglog_def.ts:401](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/msglog_def.ts#L401)

___

### SetStatusAsync

▸ **SetStatusAsync**(`msg_id`, `status`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg_id` | `string` |
| `status` | [`NIMMsgLogStatus`](../wiki/def.msglog_def.NIMMsgLogStatus) |
| `cb` | [`ModifySingleMsglogCallback`](../wiki/def.msglog_def#modifysinglemsglogcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/msglog_def.ts:407](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/msglog_def.ts#L407)

___

### SetSubStatusAsync

▸ **SetSubStatusAsync**(`msg_id`, `status`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg_id` | `string` |
| `status` | [`NIMMsgLogSubStatus`](../wiki/def.msglog_def.NIMMsgLogSubStatus) |
| `cb` | [`ModifySingleMsglogCallback`](../wiki/def.msglog_def#modifysinglemsglogcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/msglog_def.ts:412](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/msglog_def.ts#L412)

___

### WriteMsglogToLocalAsync

▸ **WriteMsglogToLocalAsync**(`talkId`, `msg`, `needUpdateSession`, `composeLastMsg`, `excludeMsgType`, `cb`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `talkId` | `string` |
| `msg` | [`IMMessage`](../wiki/def.msglog_def.IMMessage) |
| `needUpdateSession` | `boolean` |
| `composeLastMsg` | `boolean` |
| `excludeMsgType` | `number`[] |
| `cb` | [`ModifySingleMsglogCallback`](../wiki/def.msglog_def#modifysinglemsglogcallback) |

#### Returns

`boolean`

#### Defined in

[ts/def/msglog_def.ts:417](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/msglog_def.ts#L417)

___

### DeleteBySessionTypeAsync

▸ **DeleteBySessionTypeAsync**(`delSessions`, `to_type`, `revert_by_query_online`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `delSessions` | `boolean` |
| `to_type` | [`NIMSessionType`](../wiki/def.session_def.NIMSessionType) |
| `revert_by_query_online` | `boolean` |
| `cb` | [`ModifyMultipleMsglogCallback`](../wiki/def.msglog_def#modifymultiplemsglogcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/msglog_def.ts:424](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/msglog_def.ts#L424)

___

### DeleteAsync

▸ **DeleteAsync**(`session_id`, `to_type`, `msg_id`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `session_id` | `string` |
| `to_type` | [`NIMSessionType`](../wiki/def.session_def.NIMSessionType) |
| `msg_id` | `string` |
| `cb` | [`ModifySingleMsglogCallback`](../wiki/def.msglog_def#modifysinglemsglogcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/msglog_def.ts:430](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/msglog_def.ts#L430)

___

### DeleteAllAsync

▸ **DeleteAllAsync**(`del_session`, `revert_by_query_online`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `del_session` | `boolean` |
| `revert_by_query_online` | `boolean` |
| `cb` | [`DBFunctionCallback`](../wiki/def.msglog_def#dbfunctioncallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/msglog_def.ts:436](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/msglog_def.ts#L436)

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
| `cb` | [`DBFunctionCallback`](../wiki/def.msglog_def#dbfunctioncallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/msglog_def.ts:441](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/msglog_def.ts#L441)

___

### ExportDbAsync

▸ **ExportDbAsync**(`dst_path`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `dst_path` | `string` |
| `cb` | [`DBFunctionCallback`](../wiki/def.msglog_def#dbfunctioncallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/msglog_def.ts:449](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/msglog_def.ts#L449)

___

### ImportDbAsync

▸ **ImportDbAsync**(`src_path`, `db_cb`, `prg_cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `src_path` | `string` |
| `db_cb` | [`DBFunctionCallback`](../wiki/def.msglog_def#dbfunctioncallback) |
| `prg_cb` | [`ImportDbPrgCallback`](../wiki/def.msglog_def#importdbprgcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/msglog_def.ts:453](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/msglog_def.ts#L453)

___

### SendReceiptAsync

▸ **SendReceiptAsync**(`msg`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`IMMessage`](../wiki/def.msglog_def.IMMessage) |
| `cb` | [`MessageStatusChangedCallback`](../wiki/def.msglog_def#messagestatuschangedcallback) |

#### Returns

`void`

#### Defined in

[ts/def/msglog_def.ts:458](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/msglog_def.ts#L458)

___

### QuerySentMessageBeReaded

▸ **QuerySentMessageBeReaded**(`msg`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`IMMessage`](../wiki/def.msglog_def.IMMessage) |

#### Returns

`boolean`

#### Defined in

[ts/def/msglog_def.ts:461](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/msglog_def.ts#L461)

___

### QueryReceivedMsgReceiptSent

▸ **QueryReceivedMsgReceiptSent**(`msg`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`IMMessage`](../wiki/def.msglog_def.IMMessage) |

#### Returns

`boolean`

#### Defined in

[ts/def/msglog_def.ts:463](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/msglog_def.ts#L463)

___

### UpdateLocalExtAsync

▸ **UpdateLocalExtAsync**(`msg_id`, `local_ext`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg_id` | `string` |
| `local_ext` | `string` |
| `cb` | [`ModifySingleMsglogCallback`](../wiki/def.msglog_def#modifysinglemsglogcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/msglog_def.ts:465](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/msglog_def.ts#L465)

___

### ReadAllAsync

▸ **ReadAllAsync**(`cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`DBFunctionCallback`](../wiki/def.msglog_def#dbfunctioncallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/msglog_def.ts:470](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/msglog_def.ts#L470)

___

### ExportBackupToRemote

▸ **ExportBackupToRemote**(`export_info`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `export_info` | [`LogsBackupExportInfo`](../wiki/def.msglog_def.LogsBackupExportInfo) |

#### Returns

`boolean`

#### Defined in

[ts/def/msglog_def.ts:472](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/msglog_def.ts#L472)

___

### ImportBackupToRemote

▸ **ImportBackupToRemote**(`export_info`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `export_info` | [`LogsBackupImportInfo`](../wiki/def.msglog_def.LogsBackupImportInfo) |

#### Returns

`boolean`

#### Defined in

[ts/def/msglog_def.ts:474](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/msglog_def.ts#L474)

___

### CancelImportBackupFromRemote

▸ **CancelImportBackupFromRemote**(): `void`

#### Returns

`void`

#### Defined in

[ts/def/msglog_def.ts:476](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/msglog_def.ts#L476)

___

### CancelExportBackupToRemote

▸ **CancelExportBackupToRemote**(): `void`

#### Returns

`void`

#### Defined in

[ts/def/msglog_def.ts:478](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/msglog_def.ts#L478)

___

### DeleteHistoryOnlineAsync

▸ **DeleteHistoryOnlineAsync**(`accid`, `delete_roaming`, `json_extension`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accid` | `string` |
| `delete_roaming` | `boolean` |
| `json_extension` | `string` |
| `cb` | [`DeleteHistoryOnLineAsyncExCallback`](../wiki/def.msglog_def#deletehistoryonlineasyncexcallback) |

#### Returns

`void`

#### Defined in

[ts/def/msglog_def.ts:480](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/msglog_def.ts#L480)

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
| `cb` | [`DeleteHistoryOnLineAsyncExCallback`](../wiki/def.msglog_def#deletehistoryonlineasyncexcallback) |

#### Returns

`void`

#### Defined in

[ts/def/msglog_def.ts:485](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/msglog_def.ts#L485)

___

### DeleteMessageSelfAsync

▸ **DeleteMessageSelfAsync**(`msg`, `ext`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`IMMessage`](../wiki/def.msglog_def.IMMessage) |
| `ext` | `string` |
| `cb` | [`DeleteMessageSelfAsyncCallback`](../wiki/def.msglog_def#deletemessageselfasynccallback) |

#### Returns

`void`

#### Defined in

[ts/def/msglog_def.ts:491](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/msglog_def.ts#L491)

___

### QueryMessageIsThreadRoot

▸ **QueryMessageIsThreadRoot**(`client_id`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `client_id` | `string` |
| `cb` | [`QueryMessageIsThreadRootCallback`](../wiki/def.msglog_def#querymessageisthreadrootcallback) |

#### Returns

`void`

#### Defined in

[ts/def/msglog_def.ts:493](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/msglog_def.ts#L493)

___

### QueryMessageOnline

▸ **QueryMessageOnline**(`param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QueryMsgAsyncParam`](../wiki/def.msglog_def.QueryMsgAsyncParam) |
| `cb` | [`QueryMessageOnlineCallback`](../wiki/def.msglog_def#querymessageonlinecallback) |

#### Returns

`void`

#### Defined in

[ts/def/msglog_def.ts:495](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/msglog_def.ts#L495)

___

### QueryThreadHistoryMsg

▸ **QueryThreadHistoryMsg**(`msg`, `param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`IMMessage`](../wiki/def.msglog_def.IMMessage) |
| `param` | [`QueryThreadHistoryMsgAsyncParam`](../wiki/def.msglog_def.QueryThreadHistoryMsgAsyncParam) |
| `cb` | [`QueryThreadHistoryMsgCallback`](../wiki/def.msglog_def#querythreadhistorymsgcallback) |

#### Returns

`void`

#### Defined in

[ts/def/msglog_def.ts:497](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/msglog_def.ts#L497)

___

### FullTextSearchOnlineAsync

▸ **FullTextSearchOnlineAsync**(`param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`FullTextSearchOnlineAsyncParam`](../wiki/def.msglog_def.FullTextSearchOnlineAsyncParam) |
| `cb` | [`FullTextSearchOnlineAsyncCallback`](../wiki/def.msglog_def#fulltextsearchonlineasynccallback) |

#### Returns

`void`

#### Defined in

[ts/def/msglog_def.ts:499](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/msglog_def.ts#L499)
