# Interface: NIMSessionAPI

[nim_def/session_def](../wiki/nim_def.session_def).NIMSessionAPI

## Table of contents

### Methods

- [InitEventHandlers](../wiki/nim_def.session_def.NIMSessionAPI#initeventhandlers)
- [QueryStickTopSessionList](../wiki/nim_def.session_def.NIMSessionAPI#querysticktopsessionlist)
- [SetToStickTopSession](../wiki/nim_def.session_def.NIMSessionAPI#settosticktopsession)
- [UpdateToStickTopSession](../wiki/nim_def.session_def.NIMSessionAPI#updatetosticktopsession)
- [CancelToStickTopSession](../wiki/nim_def.session_def.NIMSessionAPI#canceltosticktopsession)
- [QueryLastFewSessionAsync](../wiki/nim_def.session_def.NIMSessionAPI#querylastfewsessionasync)
- [QueryAllRecentSessionAsync](../wiki/nim_def.session_def.NIMSessionAPI#queryallrecentsessionasync)
- [DeleteRecentSession](../wiki/nim_def.session_def.NIMSessionAPI#deleterecentsession)
- [DeleteAllRecentSession](../wiki/nim_def.session_def.NIMSessionAPI#deleteallrecentsession)
- [DeleteSessionRoamingMessage](../wiki/nim_def.session_def.NIMSessionAPI#deletesessionroamingmessage)
- [SetUnreadCountZeroAsync](../wiki/nim_def.session_def.NIMSessionAPI#setunreadcountzeroasync)
- [SetMultiUnreadCountZeroAsync](../wiki/nim_def.session_def.NIMSessionAPI#setmultiunreadcountzeroasync)
- [SetSessionTop](../wiki/nim_def.session_def.NIMSessionAPI#setsessiontop)
- [SetSessionExtendData](../wiki/nim_def.session_def.NIMSessionAPI#setsessionextenddata)
- [SetAllUnreadCountZeroAsync](../wiki/nim_def.session_def.NIMSessionAPI#setallunreadcountzeroasync)
- [QuerySessionDataById](../wiki/nim_def.session_def.NIMSessionAPI#querysessiondatabyid)
- [QueryHasmoreRoammsg](../wiki/nim_def.session_def.NIMSessionAPI#queryhasmoreroammsg)
- [QueryAllHasmoreRoammsg](../wiki/nim_def.session_def.NIMSessionAPI#queryallhasmoreroammsg)
- [UpdateHasmoreRoammsg](../wiki/nim_def.session_def.NIMSessionAPI#updatehasmoreroammsg)
- [DeleteHasmoreRoammsg](../wiki/nim_def.session_def.NIMSessionAPI#deletehasmoreroammsg)

## Methods

### InitEventHandlers

▸ **InitEventHandlers**(): `void`

#### Returns

`void`

#### Defined in

ts/nim_def/session_def.ts:105

___

### QueryStickTopSessionList

▸ **QueryStickTopSessionList**(`cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | ``null`` \| [`QueryStickTopSessionListCallback`](../wiki/nim_def.session_def#querysticktopsessionlistcallback) |

#### Returns

`void`

#### Defined in

ts/nim_def/session_def.ts:107

___

### SetToStickTopSession

▸ **SetToStickTopSession**(`session_id`, `to_type`, `ext`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `session_id` | `string` |
| `to_type` | `number` |
| `ext` | `string` |
| `cb` | ``null`` \| [`SetToStickTopSessionCallback`](../wiki/nim_def.session_def#settosticktopsessioncallback) |

#### Returns

`void`

#### Defined in

ts/nim_def/session_def.ts:109

___

### UpdateToStickTopSession

▸ **UpdateToStickTopSession**(`session_id`, `to_type`, `ext`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `session_id` | `string` |
| `to_type` | `number` |
| `ext` | `string` |
| `cb` | ``null`` \| [`UpdateStickTopSessionCallback`](../wiki/nim_def.session_def#updatesticktopsessioncallback) |

#### Returns

`void`

#### Defined in

ts/nim_def/session_def.ts:111

___

### CancelToStickTopSession

▸ **CancelToStickTopSession**(`session_id`, `to_type`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `session_id` | `string` |
| `to_type` | `number` |
| `cb` | ``null`` \| [`CancelToStickTopSessionCallback`](../wiki/nim_def.session_def#canceltosticktopsessioncallback) |

#### Returns

`void`

#### Defined in

ts/nim_def/session_def.ts:113

___

### QueryLastFewSessionAsync

▸ **QueryLastFewSessionAsync**(`limit`, `cb`, `jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `limit` | `number` |
| `cb` | ``null`` \| [`QuerySessionListCallback`](../wiki/nim_def.session_def#querysessionlistcallback) |
| `jsonExtension` | `string` |

#### Returns

`void`

#### Defined in

ts/nim_def/session_def.ts:115

___

### QueryAllRecentSessionAsync

▸ **QueryAllRecentSessionAsync**(`msg_excluded_type_list`, `cb`, `jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg_excluded_type_list` | [`NIMMessageType`](../wiki/nim_def.msglog_def.NIMMessageType)[] |
| `cb` | ``null`` \| [`QuerySessionListCallback`](../wiki/nim_def.session_def#querysessionlistcallback) |
| `jsonExtension` | `string` |

#### Returns

`void`

#### Defined in

ts/nim_def/session_def.ts:117

___

### DeleteRecentSession

▸ **DeleteRecentSession**(`type`, `id`, `cb`, `delete_roaming`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType) |
| `id` | `string` |
| `cb` | ``null`` \| [`SessionChangeCallback`](../wiki/nim_def.session_def#sessionchangecallback) |
| `delete_roaming` | `boolean` |

#### Returns

`void`

#### Defined in

ts/nim_def/session_def.ts:119

___

### DeleteAllRecentSession

▸ **DeleteAllRecentSession**(`cb`, `jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | ``null`` \| [`SessionChangeCallback`](../wiki/nim_def.session_def#sessionchangecallback) |
| `jsonExtension` | `string` |

#### Returns

`void`

#### Defined in

ts/nim_def/session_def.ts:121

___

### DeleteSessionRoamingMessage

▸ **DeleteSessionRoamingMessage**(`to_type`, `session_id`, `cb`, `ext`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `to_type` | `number` |
| `session_id` | `string` |
| `cb` | ``null`` \| [`DeleteSessionRoamingMessageCallback`](../wiki/nim_def.session_def#deletesessionroamingmessagecallback) |
| `ext` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/session_def.ts:123

___

### SetUnreadCountZeroAsync

▸ **SetUnreadCountZeroAsync**(`type`, `id`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType) |
| `id` | `string` |
| `cb` | ``null`` \| [`SessionChangeCallback`](../wiki/nim_def.session_def#sessionchangecallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/session_def.ts:125

___

### SetMultiUnreadCountZeroAsync

▸ **SetMultiUnreadCountZeroAsync**(`is_super_team`, `zero_list`, `cb`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `is_super_team` | `boolean` |
| `zero_list` | [`MultiUnreadCountZeroInfo`](../wiki/nim_def.session_def.MultiUnreadCountZeroInfo)[] |
| `cb` | ``null`` \| [`SetMultiUnreadCountZeroAsyncCallback`](../wiki/nim_def.session_def#setmultiunreadcountzeroasynccallback) |

#### Returns

`boolean`

#### Defined in

ts/nim_def/session_def.ts:127

___

### SetSessionTop

▸ **SetSessionTop**(`type`, `id`, `top`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType) |
| `id` | `string` |
| `top` | `boolean` |
| `cb` | ``null`` \| [`SessionChangeCallback`](../wiki/nim_def.session_def#sessionchangecallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/session_def.ts:129

___

### SetSessionExtendData

▸ **SetSessionExtendData**(`type`, `id`, `data`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType) |
| `id` | `string` |
| `data` | `string` |
| `cb` | ``null`` \| [`SessionChangeCallback`](../wiki/nim_def.session_def#sessionchangecallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/session_def.ts:131

___

### SetAllUnreadCountZeroAsync

▸ **SetAllUnreadCountZeroAsync**(`cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | ``null`` \| [`SessionChangeCallback`](../wiki/nim_def.session_def#sessionchangecallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/session_def.ts:133

___

### QuerySessionDataById

▸ **QuerySessionDataById**(`type`, `id`, `cb`, `jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType) |
| `id` | `string` |
| `cb` | ``null`` \| [`QuerySessionDataCallback`](../wiki/nim_def.session_def#querysessiondatacallback) |
| `jsonExtension` | `string` |

#### Returns

`void`

#### Defined in

ts/nim_def/session_def.ts:135

___

### QueryHasmoreRoammsg

▸ **QueryHasmoreRoammsg**(`session_id`, `to_type`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `session_id` | `string` |
| `to_type` | `number` |
| `cb` | ``null`` \| [`QueryHasmoreRoammsgCallback`](../wiki/nim_def.session_def#queryhasmoreroammsgcallback) |

#### Returns

`void`

#### Defined in

ts/nim_def/session_def.ts:137

___

### QueryAllHasmoreRoammsg

▸ **QueryAllHasmoreRoammsg**(`cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | ``null`` \| [`QueryAllHasmoreRoammsgCallback`](../wiki/nim_def.session_def#queryallhasmoreroammsgcallback) |

#### Returns

`void`

#### Defined in

ts/nim_def/session_def.ts:139

___

### UpdateHasmoreRoammsg

▸ **UpdateHasmoreRoammsg**(`msg`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage) |
| `cb` | ``null`` \| [`UpdateHasmoreRoammsgCallback`](../wiki/nim_def.session_def#updatehasmoreroammsgcallback) |

#### Returns

`void`

#### Defined in

ts/nim_def/session_def.ts:141

___

### DeleteHasmoreRoammsg

▸ **DeleteHasmoreRoammsg**(`session_id`, `to_type`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `session_id` | `string` |
| `to_type` | [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType) |
| `cb` | ``null`` \| [`DeleteHasmoreRoammsgCallback`](../wiki/nim_def.session_def#deletehasmoreroammsgcallback) |

#### Returns

`void`

#### Defined in

ts/nim_def/session_def.ts:143
