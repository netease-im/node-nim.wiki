# Module: nim\_def/msglog\_def

## Table of contents

### Enumerations

- [NIMNotificationId](../wiki/nim_def.msglog_def.NIMNotificationId)
- [NIMMessageType](../wiki/nim_def.msglog_def.NIMMessageType)
- [NIMMessageFeature](../wiki/nim_def.msglog_def.NIMMessageFeature)
- [NIMMsgLogStatus](../wiki/nim_def.msglog_def.NIMMsgLogStatus)
- [NIMMsgLogSubStatus](../wiki/nim_def.msglog_def.NIMMsgLogSubStatus)
- [NIMMsgLogQueryRange](../wiki/nim_def.msglog_def.NIMMsgLogQueryRange)
- [NIMMsglogSearchDirection](../wiki/nim_def.msglog_def.NIMMsglogSearchDirection)
- [NIMMsglogQuerySource](../wiki/nim_def.msglog_def.NIMMsglogQuerySource)
- [BoolStatus](../wiki/nim_def.msglog_def.BoolStatus)

### Interfaces

- [QueryMsgOnlineAsyncParam](../wiki/nim_def.msglog_def.QueryMsgOnlineAsyncParam)
- [QueryMsgByKeywordOnlineParam](../wiki/nim_def.msglog_def.QueryMsgByKeywordOnlineParam)
- [MessageSetting](../wiki/nim_def.msglog_def.MessageSetting)
- [IMMessageThreadInfo](../wiki/nim_def.msglog_def.IMMessageThreadInfo)
- [IMMessage](../wiki/nim_def.msglog_def.IMMessage)
- [QueryMsgAsyncParam](../wiki/nim_def.msglog_def.QueryMsgAsyncParam)
- [QueryThreadHistoryMsgAsyncParam](../wiki/nim_def.msglog_def.QueryThreadHistoryMsgAsyncParam)
- [FullTextSearchOnlineAsyncParam](../wiki/nim_def.msglog_def.FullTextSearchOnlineAsyncParam)
- [QueryMsglogResult](../wiki/nim_def.msglog_def.QueryMsglogResult)
- [DeleteMsglogSelfNotifyParam](../wiki/nim_def.msglog_def.DeleteMsglogSelfNotifyParam)
- [MessageStatusChangedResult](../wiki/nim_def.msglog_def.MessageStatusChangedResult)
- [MessageStatusChanged](../wiki/nim_def.msglog_def.MessageStatusChanged)
- [LogsBackupExportInfo](../wiki/nim_def.msglog_def.LogsBackupExportInfo)
- [LogsBackupImportInfo](../wiki/nim_def.msglog_def.LogsBackupImportInfo)
- [DeleteMsglogSelfNotifyItemInfo](../wiki/nim_def.msglog_def.DeleteMsglogSelfNotifyItemInfo)
- [QueryMsgByOptionsAsyncParam](../wiki/nim_def.msglog_def.QueryMsgByOptionsAsyncParam)
- [NIMMsgLogAPI](../wiki/nim_def.msglog_def.NIMMsgLogAPI)

### Type Aliases

- [QueryMsgCallback](../wiki/nim_def.msglog_def#querymsgcallback)
- [QuerySingleMsgCallback](../wiki/nim_def.msglog_def#querysinglemsgcallback)
- [ModifyMultipleMsglogCallback](../wiki/nim_def.msglog_def#modifymultiplemsglogcallback)
- [ModifySingleMsglogCallback](../wiki/nim_def.msglog_def#modifysinglemsglogcallback)
- [DBFunctionCallback](../wiki/nim_def.msglog_def#dbfunctioncallback)
- [DeleteMsglogSelfNotifyCallback](../wiki/nim_def.msglog_def#deletemsglogselfnotifycallback)
- [DeleteHistoryMessagesNotifyCallback](../wiki/nim_def.msglog_def#deletehistorymessagesnotifycallback)
- [DeleteMessageSelfAsyncCallback](../wiki/nim_def.msglog_def#deletemessageselfasynccallback)
- [MessageStatusChangedCallback](../wiki/nim_def.msglog_def#messagestatuschangedcallback)
- [ImportDbPrgCallback](../wiki/nim_def.msglog_def#importdbprgcallback)
- [DeleteHistoryOnLineAsyncCallback](../wiki/nim_def.msglog_def#deletehistoryonlineasynccallback)
- [DeleteHistoryOnLineAsyncExCallback](../wiki/nim_def.msglog_def#deletehistoryonlineasyncexcallback)
- [QueryMessageIsThreadRootCallback](../wiki/nim_def.msglog_def#querymessageisthreadrootcallback)
- [QueryMessageOnlineCallback](../wiki/nim_def.msglog_def#querymessageonlinecallback)
- [QueryThreadHistoryMsgCallback](../wiki/nim_def.msglog_def#querythreadhistorymsgcallback)
- [FullTextSearchOnlineAsyncCallback](../wiki/nim_def.msglog_def#fulltextsearchonlineasynccallback)

## Type Aliases

### QueryMsgCallback

Ƭ **QueryMsgCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `id`: `string`, `to_type`: [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType), `result`: [`QueryMsglogResult`](../wiki/nim_def.msglog_def.QueryMsglogResult)) => `void`

#### Type declaration

▸ (`rescode`, `id`, `to_type`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `id` | `string` |
| `to_type` | [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType) |
| `result` | [`QueryMsglogResult`](../wiki/nim_def.msglog_def.QueryMsglogResult) |

##### Returns

`void`

#### Defined in

[ts/nim_def/msglog_def.ts:336](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/msglog_def.ts#L336)

___

### QuerySingleMsgCallback

Ƭ **QuerySingleMsgCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `id`: `string`, `msg`: [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage)) => `void`

#### Type declaration

▸ (`rescode`, `id`, `msg`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `id` | `string` |
| `msg` | [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage) |

##### Returns

`void`

#### Defined in

[ts/nim_def/msglog_def.ts:337](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/msglog_def.ts#L337)

___

### ModifyMultipleMsglogCallback

Ƭ **ModifyMultipleMsglogCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `uid`: `string`, `to_type`: [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType)) => `void`

#### Type declaration

▸ (`rescode`, `uid`, `to_type`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `uid` | `string` |
| `to_type` | [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType) |

##### Returns

`void`

#### Defined in

[ts/nim_def/msglog_def.ts:338](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/msglog_def.ts#L338)

___

### ModifySingleMsglogCallback

Ƭ **ModifySingleMsglogCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `msg_id`: `string`) => `void`

#### Type declaration

▸ (`rescode`, `msg_id`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `msg_id` | `string` |

##### Returns

`void`

#### Defined in

[ts/nim_def/msglog_def.ts:339](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/msglog_def.ts#L339)

___

### DBFunctionCallback

Ƭ **DBFunctionCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)) => `void`

#### Type declaration

▸ (`rescode`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |

##### Returns

`void`

#### Defined in

[ts/nim_def/msglog_def.ts:340](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/msglog_def.ts#L340)

___

### DeleteMsglogSelfNotifyCallback

Ƭ **DeleteMsglogSelfNotifyCallback**: (`result`: [`DeleteMsglogSelfNotifyItemInfo`](../wiki/nim_def.msglog_def.DeleteMsglogSelfNotifyItemInfo)[]) => `void`

#### Type declaration

▸ (`result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `result` | [`DeleteMsglogSelfNotifyItemInfo`](../wiki/nim_def.msglog_def.DeleteMsglogSelfNotifyItemInfo)[] |

##### Returns

`void`

#### Defined in

[ts/nim_def/msglog_def.ts:341](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/msglog_def.ts#L341)

___

### DeleteHistoryMessagesNotifyCallback

Ƭ **DeleteHistoryMessagesNotifyCallback**: (`result`: [`DeleteMsglogSelfNotifyParam`](../wiki/nim_def.msglog_def.DeleteMsglogSelfNotifyParam)[]) => `void`

#### Type declaration

▸ (`result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `result` | [`DeleteMsglogSelfNotifyParam`](../wiki/nim_def.msglog_def.DeleteMsglogSelfNotifyParam)[] |

##### Returns

`void`

#### Defined in

[ts/nim_def/msglog_def.ts:342](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/msglog_def.ts#L342)

___

### DeleteMessageSelfAsyncCallback

Ƭ **DeleteMessageSelfAsyncCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)) => `void`

#### Type declaration

▸ (`rescode`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |

##### Returns

`void`

#### Defined in

[ts/nim_def/msglog_def.ts:343](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/msglog_def.ts#L343)

___

### MessageStatusChangedCallback

Ƭ **MessageStatusChangedCallback**: (`result`: [`MessageStatusChangedResult`](../wiki/nim_def.msglog_def.MessageStatusChangedResult)) => `void`

#### Type declaration

▸ (`result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `result` | [`MessageStatusChangedResult`](../wiki/nim_def.msglog_def.MessageStatusChangedResult) |

##### Returns

`void`

#### Defined in

[ts/nim_def/msglog_def.ts:344](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/msglog_def.ts#L344)

___

### ImportDbPrgCallback

Ƭ **ImportDbPrgCallback**: (`importedCount`: `number`, `totalCount`: `number`) => `void`

#### Type declaration

▸ (`importedCount`, `totalCount`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `importedCount` | `number` |
| `totalCount` | `number` |

##### Returns

`void`

#### Defined in

[ts/nim_def/msglog_def.ts:345](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/msglog_def.ts#L345)

___

### DeleteHistoryOnLineAsyncCallback

Ƭ **DeleteHistoryOnLineAsyncCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `accid`: `string`) => `void`

#### Type declaration

▸ (`rescode`, `accid`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `accid` | `string` |

##### Returns

`void`

#### Defined in

[ts/nim_def/msglog_def.ts:346](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/msglog_def.ts#L346)

___

### DeleteHistoryOnLineAsyncExCallback

Ƭ **DeleteHistoryOnLineAsyncExCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `accid`: `string`, `to_type`: `number`, `timestamp`: `number`, `jsonExtension`: `string`) => `void`

#### Type declaration

▸ (`rescode`, `accid`, `to_type`, `timestamp`, `jsonExtension`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `accid` | `string` |
| `to_type` | `number` |
| `timestamp` | `number` |
| `jsonExtension` | `string` |

##### Returns

`void`

#### Defined in

[ts/nim_def/msglog_def.ts:347](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/msglog_def.ts#L347)

___

### QueryMessageIsThreadRootCallback

Ƭ **QueryMessageIsThreadRootCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `client_id`: `string`, `is_root`: `boolean`) => `void`

#### Type declaration

▸ (`rescode`, `client_id`, `is_root`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `client_id` | `string` |
| `is_root` | `boolean` |

##### Returns

`void`

#### Defined in

[ts/nim_def/msglog_def.ts:348](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/msglog_def.ts#L348)

___

### QueryMessageOnlineCallback

Ƭ **QueryMessageOnlineCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `client_id`: `string`, `msg`: [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage)) => `void`

#### Type declaration

▸ (`rescode`, `client_id`, `msg`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `client_id` | `string` |
| `msg` | [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage) |

##### Returns

`void`

#### Defined in

[ts/nim_def/msglog_def.ts:349](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/msglog_def.ts#L349)

___

### QueryThreadHistoryMsgCallback

Ƭ **QueryThreadHistoryMsgCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `root_msg`: [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage), `total`: `number`, `last_msg_time`: `number`, `msg_array`: [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage)[]) => `void`

#### Type declaration

▸ (`rescode`, `root_msg`, `total`, `last_msg_time`, `msg_array`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `root_msg` | [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage) |
| `total` | `number` |
| `last_msg_time` | `number` |
| `msg_array` | [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage)[] |

##### Returns

`void`

#### Defined in

[ts/nim_def/msglog_def.ts:350](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/msglog_def.ts#L350)

___

### FullTextSearchOnlineAsyncCallback

Ƭ **FullTextSearchOnlineAsyncCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `result`: [`QueryMsglogResult`](../wiki/nim_def.msglog_def.QueryMsglogResult)) => `void`

#### Type declaration

▸ (`rescode`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `result` | [`QueryMsglogResult`](../wiki/nim_def.msglog_def.QueryMsglogResult) |

##### Returns

`void`

#### Defined in

[ts/nim_def/msglog_def.ts:357](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/msglog_def.ts#L357)
