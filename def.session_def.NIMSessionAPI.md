# Interface: NIMSessionAPI

[def/session_def](../wiki/def.session_def).NIMSessionAPI

## Table of contents

### Methods

- [CancelToStickTopSession](../wiki/def.session_def.NIMSessionAPI#canceltosticktopsession)
- [DeleteAllRecentSession](../wiki/def.session_def.NIMSessionAPI#deleteallrecentsession)
- [DeleteHasmoreRoammsg](../wiki/def.session_def.NIMSessionAPI#deletehasmoreroammsg)
- [DeleteRecentSession](../wiki/def.session_def.NIMSessionAPI#deleterecentsession)
- [DeleteSessionRoamingMessage](../wiki/def.session_def.NIMSessionAPI#deletesessionroamingmessage)
- [QueryAllHasmoreRoammsg](../wiki/def.session_def.NIMSessionAPI#queryallhasmoreroammsg)
- [QueryAllRecentSessionAsync](../wiki/def.session_def.NIMSessionAPI#queryallrecentsessionasync)
- [QueryHasmoreRoammsg](../wiki/def.session_def.NIMSessionAPI#queryhasmoreroammsg)
- [QueryLastFewSessionAsync](../wiki/def.session_def.NIMSessionAPI#querylastfewsessionasync)
- [QuerySessionDataById](../wiki/def.session_def.NIMSessionAPI#querysessiondatabyid)
- [QueryStickTopSessionList](../wiki/def.session_def.NIMSessionAPI#querysticktopsessionlist)
- [RegBadgeCountCb](../wiki/def.session_def.NIMSessionAPI#regbadgecountcb)
- [RegCancelStickTopSessionNotifyCB](../wiki/def.session_def.NIMSessionAPI#regcancelsticktopsessionnotifycb)
- [RegChangeCb](../wiki/def.session_def.NIMSessionAPI#regchangecb)
- [RegSetToStickTopSessionNotifyCB](../wiki/def.session_def.NIMSessionAPI#regsettosticktopsessionnotifycb)
- [RegUpdateStickTopSessionNotifyCB](../wiki/def.session_def.NIMSessionAPI#regupdatesticktopsessionnotifycb)
- [SetAllUnreadCountZeroAsync](../wiki/def.session_def.NIMSessionAPI#setallunreadcountzeroasync)
- [SetMultiUnreadCountZeroAsync](../wiki/def.session_def.NIMSessionAPI#setmultiunreadcountzeroasync)
- [SetSessionExtendData](../wiki/def.session_def.NIMSessionAPI#setsessionextenddata)
- [SetSessionTop](../wiki/def.session_def.NIMSessionAPI#setsessiontop)
- [SetToStickTopSession](../wiki/def.session_def.NIMSessionAPI#settosticktopsession)
- [SetUnreadCountZeroAsync](../wiki/def.session_def.NIMSessionAPI#setunreadcountzeroasync)
- [UpdateHasmoreRoammsg](../wiki/def.session_def.NIMSessionAPI#updatehasmoreroammsg)
- [UpdateToStickTopSession](../wiki/def.session_def.NIMSessionAPI#updatetosticktopsession)

## Methods

### CancelToStickTopSession

▸ **CancelToStickTopSession**(`session_id`, `to_type`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `session_id` | `string` |
| `to_type` | `number` |
| `cb` | [`NIMCancelToStickTopSessionCallback`](../wiki/def.session_def.NIMCancelToStickTopSessionCallback) |

#### Returns

`void`

#### Defined in

ts/def/session_def.ts:152

___

### DeleteAllRecentSession

▸ **DeleteAllRecentSession**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMSessionChangeCallback`](../wiki/def.session_def.NIMSessionChangeCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/session_def.ts:160

___

### DeleteHasmoreRoammsg

▸ **DeleteHasmoreRoammsg**(`session_id`, `to_type`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `session_id` | `string` |
| `to_type` | [`NIMSessionType`](../wiki/def.session_def.NIMSessionType) |
| `cb` | [`NIMDeleteHasmoreRoammsgCallback`](../wiki/def.session_def.NIMDeleteHasmoreRoammsgCallback) |

#### Returns

`void`

#### Defined in

ts/def/session_def.ts:182

___

### DeleteRecentSession

▸ **DeleteRecentSession**(`type`, `id`, `cb`, `delete_roaming`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | [`NIMSessionType`](../wiki/def.session_def.NIMSessionType) |
| `id` | `string` |
| `cb` | [`NIMSessionChangeCallback`](../wiki/def.session_def.NIMSessionChangeCallback) |
| `delete_roaming` | `boolean` |

#### Returns

`void`

#### Defined in

ts/def/session_def.ts:158

___

### DeleteSessionRoamingMessage

▸ **DeleteSessionRoamingMessage**(`session_id`, `to_type`, `cb`, `ext`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `session_id` | `string` |
| `to_type` | `number` |
| `cb` | [`NIMDeleteSessionRoamingMessageCallback`](../wiki/def.session_def.NIMDeleteSessionRoamingMessageCallback) |
| `ext` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/session_def.ts:162

___

### QueryAllHasmoreRoammsg

▸ **QueryAllHasmoreRoammsg**(`cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMQueryAllHasmoreRoammsgCallback`](../wiki/def.session_def.NIMQueryAllHasmoreRoammsgCallback) |

#### Returns

`void`

#### Defined in

ts/def/session_def.ts:178

___

### QueryAllRecentSessionAsync

▸ **QueryAllRecentSessionAsync**(`msg_excluded_type_list`, `cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg_excluded_type_list` | [`NIMMessageType`](../wiki/def.msglog_def.NIMMessageType)[] |
| `cb` | [`NIMQuerySessionListCallback`](../wiki/def.session_def.NIMQuerySessionListCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/session_def.ts:156

___

### QueryHasmoreRoammsg

▸ **QueryHasmoreRoammsg**(`session_id`, `to_type`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `session_id` | `string` |
| `to_type` | `number` |
| `cb` | [`NIMQueryHasmoreRoammsgCallback`](../wiki/def.session_def.NIMQueryHasmoreRoammsgCallback) |

#### Returns

`void`

#### Defined in

ts/def/session_def.ts:176

___

### QueryLastFewSessionAsync

▸ **QueryLastFewSessionAsync**(`limit`, `cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `limit` | `number` |
| `cb` | [`NIMQuerySessionListCallback`](../wiki/def.session_def.NIMQuerySessionListCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/session_def.ts:154

___

### QuerySessionDataById

▸ **QuerySessionDataById**(`type`, `id`, `cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | [`NIMSessionType`](../wiki/def.session_def.NIMSessionType) |
| `id` | `string` |
| `cb` | [`NIMQuerySessionDataCallback`](../wiki/def.session_def.NIMQuerySessionDataCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/session_def.ts:174

___

### QueryStickTopSessionList

▸ **QueryStickTopSessionList**(`cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMQueryStickTopSessionListCallback`](../wiki/def.session_def.NIMQueryStickTopSessionListCallback) |

#### Returns

`void`

#### Defined in

ts/def/session_def.ts:146

___

### RegBadgeCountCb

▸ **RegBadgeCountCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMBadgeCountCallback`](../wiki/def.session_def.NIMBadgeCountCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/session_def.ts:138

___

### RegCancelStickTopSessionNotifyCB

▸ **RegCancelStickTopSessionNotifyCB**(`cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMCancelStickTopSessionNotifyCallback`](../wiki/def.session_def.NIMCancelStickTopSessionNotifyCallback) |

#### Returns

`void`

#### Defined in

ts/def/session_def.ts:142

___

### RegChangeCb

▸ **RegChangeCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMSessionChangeCallback`](../wiki/def.session_def.NIMSessionChangeCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/session_def.ts:136

___

### RegSetToStickTopSessionNotifyCB

▸ **RegSetToStickTopSessionNotifyCB**(`cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMSetToStickTopSessionNotifyCallback`](../wiki/def.session_def.NIMSetToStickTopSessionNotifyCallback) |

#### Returns

`void`

#### Defined in

ts/def/session_def.ts:140

___

### RegUpdateStickTopSessionNotifyCB

▸ **RegUpdateStickTopSessionNotifyCB**(`cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMUpdateStickTopSessionNotifyCallback`](../wiki/def.session_def.NIMUpdateStickTopSessionNotifyCallback) |

#### Returns

`void`

#### Defined in

ts/def/session_def.ts:144

___

### SetAllUnreadCountZeroAsync

▸ **SetAllUnreadCountZeroAsync**(`cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMSessionChangeCallback`](../wiki/def.session_def.NIMSessionChangeCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/session_def.ts:172

___

### SetMultiUnreadCountZeroAsync

▸ **SetMultiUnreadCountZeroAsync**(`is_super_team`, `zero_list`, `cb`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `is_super_team` | `boolean` |
| `zero_list` | [`NIMUnreadCountZeroInfo`](../wiki/def.session_def.NIMUnreadCountZeroInfo)[] |
| `cb` | [`NIMSetMultiUnreadCountZeroAsyncCallback`](../wiki/def.session_def.NIMSetMultiUnreadCountZeroAsyncCallback) |

#### Returns

`boolean`

#### Defined in

ts/def/session_def.ts:166

___

### SetSessionExtendData

▸ **SetSessionExtendData**(`type`, `id`, `data`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | [`NIMSessionType`](../wiki/def.session_def.NIMSessionType) |
| `id` | `string` |
| `data` | `string` |
| `cb` | [`NIMSessionChangeCallback`](../wiki/def.session_def.NIMSessionChangeCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/session_def.ts:170

___

### SetSessionTop

▸ **SetSessionTop**(`type`, `id`, `top`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | [`NIMSessionType`](../wiki/def.session_def.NIMSessionType) |
| `id` | `string` |
| `top` | `boolean` |
| `cb` | [`NIMSessionChangeCallback`](../wiki/def.session_def.NIMSessionChangeCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/session_def.ts:168

___

### SetToStickTopSession

▸ **SetToStickTopSession**(`session_id`, `to_type`, `ext`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `session_id` | `string` |
| `to_type` | `number` |
| `ext` | `string` |
| `cb` | [`NIMSetToStickTopSessionCallback`](../wiki/def.session_def.NIMSetToStickTopSessionCallback) |

#### Returns

`void`

#### Defined in

ts/def/session_def.ts:148

___

### SetUnreadCountZeroAsync

▸ **SetUnreadCountZeroAsync**(`type`, `id`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | [`NIMSessionType`](../wiki/def.session_def.NIMSessionType) |
| `id` | `string` |
| `cb` | [`NIMSessionChangeCallback`](../wiki/def.session_def.NIMSessionChangeCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/session_def.ts:164

___

### UpdateHasmoreRoammsg

▸ **UpdateHasmoreRoammsg**(`msg`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`NIMMessage`](../wiki/def.talk_def.NIMMessage) |
| `cb` | [`NIMUpdateHasmoreRoammsgCallback`](../wiki/def.session_def.NIMUpdateHasmoreRoammsgCallback) |

#### Returns

`void`

#### Defined in

ts/def/session_def.ts:180

___

### UpdateToStickTopSession

▸ **UpdateToStickTopSession**(`session_id`, `to_type`, `ext`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `session_id` | `string` |
| `to_type` | `number` |
| `ext` | `string` |
| `cb` | [`NIMUpdateStickTopSessionCallback`](../wiki/def.session_def.NIMUpdateStickTopSessionCallback) |

#### Returns

`void`

#### Defined in

ts/def/session_def.ts:150
