# Module: def/session\_def

## Table of contents

### Enumerations

- [NIMSessionType](../wiki/def.session_def.NIMSessionType)
- [NIMSessionCommand](../wiki/def.session_def.NIMSessionCommand)

### Interfaces

- [SessionData](../wiki/def.session_def.SessionData)
- [StickTopSessionInfo](../wiki/def.session_def.StickTopSessionInfo)
- [SessionDataList](../wiki/def.session_def.SessionDataList)
- [StickTopSession](../wiki/def.session_def.StickTopSession)
- [MultiUnreadCountZeroInfo](../wiki/def.session_def.MultiUnreadCountZeroInfo)
- [StickTopSessionList](../wiki/def.session_def.StickTopSessionList)
- [SessionMainTagInfo](../wiki/def.session_def.SessionMainTagInfo)
- [SessionRoamMsgHasMoreTagInfo](../wiki/def.session_def.SessionRoamMsgHasMoreTagInfo)
- [NIMSessionAPI](../wiki/def.session_def.NIMSessionAPI)

### Type aliases

- [SessionChangeCallback](../wiki/def.session_def#sessionchangecallback)
- [DeleteSessionRoamingMessageCallback](../wiki/def.session_def#deletesessionroamingmessagecallback)
- [BadgeCountCallback](../wiki/def.session_def#badgecountcallback)
- [QuerySessionListCallback](../wiki/def.session_def#querysessionlistcallback)
- [QuerySessionDataCallback](../wiki/def.session_def#querysessiondatacallback)
- [SetToStickTopSessionNotifyCallback](../wiki/def.session_def#settosticktopsessionnotifycallback)
- [CancelStickTopSessionNotifyCallback](../wiki/def.session_def#cancelsticktopsessionnotifycallback)
- [UpdateStickTopSessionNotifyCallback](../wiki/def.session_def#updatesticktopsessionnotifycallback)
- [QueryStickTopSessionListCallback](../wiki/def.session_def#querysticktopsessionlistcallback)
- [SetToStickTopSessionCallback](../wiki/def.session_def#settosticktopsessioncallback)
- [UpdateStickTopSessionCallback](../wiki/def.session_def#updatesticktopsessioncallback)
- [CancelToStickTopSessionCallback](../wiki/def.session_def#canceltosticktopsessioncallback)
- [QueryHasmoreRoammsgCallback](../wiki/def.session_def#queryhasmoreroammsgcallback)
- [QueryAllHasmoreRoammsgCallback](../wiki/def.session_def#queryallhasmoreroammsgcallback)
- [UpdateHasmoreRoammsgCallback](../wiki/def.session_def#updatehasmoreroammsgcallback)
- [DeleteHasmoreRoammsgCallback](../wiki/def.session_def#deletehasmoreroammsgcallback)
- [SetMultiUnreadCountZeroAsyncCallback](../wiki/def.session_def#setmultiunreadcountzeroasynccallback)

## Type aliases

### SessionChangeCallback

Ƭ **SessionChangeCallback**: (`rescode`: `number`, `result`: [`SessionData`](../wiki/def.session_def.SessionData), `count`: `number`) => `void`

#### Type declaration

▸ (`rescode`, `result`, `count`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | `number` |
| `result` | [`SessionData`](../wiki/def.session_def.SessionData) |
| `count` | `number` |

##### Returns

`void`

#### Defined in

[ts/def/session_def.ts:85](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/session_def.ts#L85)

___

### DeleteSessionRoamingMessageCallback

Ƭ **DeleteSessionRoamingMessageCallback**: (`rescode`: `number`, `to_type`: `number`, `session_id`: `string`) => `void`

#### Type declaration

▸ (`rescode`, `to_type`, `session_id`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | `number` |
| `to_type` | `number` |
| `session_id` | `string` |

##### Returns

`void`

#### Defined in

[ts/def/session_def.ts:86](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/session_def.ts#L86)

___

### BadgeCountCallback

Ƭ **BadgeCountCallback**: (`result`: `string`) => `void`

#### Type declaration

▸ (`result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `result` | `string` |

##### Returns

`void`

#### Defined in

[ts/def/session_def.ts:87](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/session_def.ts#L87)

___

### QuerySessionListCallback

Ƭ **QuerySessionListCallback**: (`count`: `number`, `result`: [`SessionDataList`](../wiki/def.session_def.SessionDataList)) => `void`

#### Type declaration

▸ (`count`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `count` | `number` |
| `result` | [`SessionDataList`](../wiki/def.session_def.SessionDataList) |

##### Returns

`void`

#### Defined in

[ts/def/session_def.ts:88](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/session_def.ts#L88)

___

### QuerySessionDataCallback

Ƭ **QuerySessionDataCallback**: (`rescode`: `number`, `result`: [`SessionData`](../wiki/def.session_def.SessionData)) => `void`

#### Type declaration

▸ (`rescode`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | `number` |
| `result` | [`SessionData`](../wiki/def.session_def.SessionData) |

##### Returns

`void`

#### Defined in

[ts/def/session_def.ts:89](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/session_def.ts#L89)

___

### SetToStickTopSessionNotifyCallback

Ƭ **SetToStickTopSessionNotifyCallback**: (`result`: `string`) => `void`

#### Type declaration

▸ (`result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `result` | `string` |

##### Returns

`void`

#### Defined in

[ts/def/session_def.ts:90](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/session_def.ts#L90)

___

### CancelStickTopSessionNotifyCallback

Ƭ **CancelStickTopSessionNotifyCallback**: (`session_id`: `string`, `session_type`: [`NIMSessionType`](../wiki/def.session_def.NIMSessionType)) => `void`

#### Type declaration

▸ (`session_id`, `session_type`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `session_id` | `string` |
| `session_type` | [`NIMSessionType`](../wiki/def.session_def.NIMSessionType) |

##### Returns

`void`

#### Defined in

[ts/def/session_def.ts:91](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/session_def.ts#L91)

___

### UpdateStickTopSessionNotifyCallback

Ƭ **UpdateStickTopSessionNotifyCallback**: (`result`: `string`) => `void`

#### Type declaration

▸ (`result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `result` | `string` |

##### Returns

`void`

#### Defined in

[ts/def/session_def.ts:92](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/session_def.ts#L92)

___

### QueryStickTopSessionListCallback

Ƭ **QueryStickTopSessionListCallback**: (`res_code`: `number`, `result`: `string`) => `void`

#### Type declaration

▸ (`res_code`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `res_code` | `number` |
| `result` | `string` |

##### Returns

`void`

#### Defined in

[ts/def/session_def.ts:93](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/session_def.ts#L93)

___

### SetToStickTopSessionCallback

Ƭ **SetToStickTopSessionCallback**: (`res_code`: `number`, `result`: `string`) => `void`

#### Type declaration

▸ (`res_code`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `res_code` | `number` |
| `result` | `string` |

##### Returns

`void`

#### Defined in

[ts/def/session_def.ts:94](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/session_def.ts#L94)

___

### UpdateStickTopSessionCallback

Ƭ **UpdateStickTopSessionCallback**: (`res_code`: `number`, `result`: `string`) => `void`

#### Type declaration

▸ (`res_code`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `res_code` | `number` |
| `result` | `string` |

##### Returns

`void`

#### Defined in

[ts/def/session_def.ts:95](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/session_def.ts#L95)

___

### CancelToStickTopSessionCallback

Ƭ **CancelToStickTopSessionCallback**: (`res_code`: `number`, `session_id`: `string`, `session_type`: [`NIMSessionType`](../wiki/def.session_def.NIMSessionType)) => `void`

#### Type declaration

▸ (`res_code`, `session_id`, `session_type`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `res_code` | `number` |
| `session_id` | `string` |
| `session_type` | [`NIMSessionType`](../wiki/def.session_def.NIMSessionType) |

##### Returns

`void`

#### Defined in

[ts/def/session_def.ts:96](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/session_def.ts#L96)

___

### QueryHasmoreRoammsgCallback

Ƭ **QueryHasmoreRoammsgCallback**: (`res_code`: `number`, `info`: [`SessionRoamMsgHasMoreTagInfo`](../wiki/def.session_def.SessionRoamMsgHasMoreTagInfo)) => `void`

#### Type declaration

▸ (`res_code`, `info`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `res_code` | `number` |
| `info` | [`SessionRoamMsgHasMoreTagInfo`](../wiki/def.session_def.SessionRoamMsgHasMoreTagInfo) |

##### Returns

`void`

#### Defined in

[ts/def/session_def.ts:97](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/session_def.ts#L97)

___

### QueryAllHasmoreRoammsgCallback

Ƭ **QueryAllHasmoreRoammsgCallback**: (`res_code`: `number`, `info_list`: [`SessionRoamMsgHasMoreTagInfo`](../wiki/def.session_def.SessionRoamMsgHasMoreTagInfo)[]) => `void`

#### Type declaration

▸ (`res_code`, `info_list`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `res_code` | `number` |
| `info_list` | [`SessionRoamMsgHasMoreTagInfo`](../wiki/def.session_def.SessionRoamMsgHasMoreTagInfo)[] |

##### Returns

`void`

#### Defined in

[ts/def/session_def.ts:98](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/session_def.ts#L98)

___

### UpdateHasmoreRoammsgCallback

Ƭ **UpdateHasmoreRoammsgCallback**: (`res_code`: `number`) => `void`

#### Type declaration

▸ (`res_code`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `res_code` | `number` |

##### Returns

`void`

#### Defined in

[ts/def/session_def.ts:99](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/session_def.ts#L99)

___

### DeleteHasmoreRoammsgCallback

Ƭ **DeleteHasmoreRoammsgCallback**: (`res_code`: `number`) => `void`

#### Type declaration

▸ (`res_code`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `res_code` | `number` |

##### Returns

`void`

#### Defined in

[ts/def/session_def.ts:100](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/session_def.ts#L100)

___

### SetMultiUnreadCountZeroAsyncCallback

Ƭ **SetMultiUnreadCountZeroAsyncCallback**: (`res_code`: `number`, `data_list`: [`SessionData`](../wiki/def.session_def.SessionData)[], `unread_count`: `number`) => `void`

#### Type declaration

▸ (`res_code`, `data_list`, `unread_count`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `res_code` | `number` |
| `data_list` | [`SessionData`](../wiki/def.session_def.SessionData)[] |
| `unread_count` | `number` |

##### Returns

`void`

#### Defined in

[ts/def/session_def.ts:101](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/session_def.ts#L101)
