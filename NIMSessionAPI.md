# Interface: NIMSessionAPI

## Table of contents

### Methods

- [CancelToStickTopSession](../wiki/NIMSessionAPI#canceltosticktopsession)
- [DeleteAllRecentSession](../wiki/NIMSessionAPI#deleteallrecentsession)
- [DeleteHasmoreRoammsg](../wiki/NIMSessionAPI#deletehasmoreroammsg)
- [DeleteRecentSession](../wiki/NIMSessionAPI#deleterecentsession)
- [DeleteSessionRoamingMessage](../wiki/NIMSessionAPI#deletesessionroamingmessage)
- [QueryAllHasmoreRoammsg](../wiki/NIMSessionAPI#queryallhasmoreroammsg)
- [QueryAllRecentSessionAsync](../wiki/NIMSessionAPI#queryallrecentsessionasync)
- [QueryHasmoreRoammsg](../wiki/NIMSessionAPI#queryhasmoreroammsg)
- [QueryLastFewSessionAsync](../wiki/NIMSessionAPI#querylastfewsessionasync)
- [QuerySessionDataById](../wiki/NIMSessionAPI#querysessiondatabyid)
- [QueryStickTopSessionList](../wiki/NIMSessionAPI#querysticktopsessionlist)
- [RegBadgeCountCb](../wiki/NIMSessionAPI#regbadgecountcb)
- [RegCancelStickTopSessionNotifyCB](../wiki/NIMSessionAPI#regcancelsticktopsessionnotifycb)
- [RegChangeCb](../wiki/NIMSessionAPI#regchangecb)
- [RegSetToStickTopSessionNotifyCB](../wiki/NIMSessionAPI#regsettosticktopsessionnotifycb)
- [RegUpdateStickTopSessionNotifyCB](../wiki/NIMSessionAPI#regupdatesticktopsessionnotifycb)
- [SetAllUnreadCountZeroAsync](../wiki/NIMSessionAPI#setallunreadcountzeroasync)
- [SetMultiUnreadCountZeroAsync](../wiki/NIMSessionAPI#setmultiunreadcountzeroasync)
- [SetSessionExtendData](../wiki/NIMSessionAPI#setsessionextenddata)
- [SetSessionTop](../wiki/NIMSessionAPI#setsessiontop)
- [SetToStickTopSession](../wiki/NIMSessionAPI#settosticktopsession)
- [SetUnreadCountZeroAsync](../wiki/NIMSessionAPI#setunreadcountzeroasync)
- [UpdateHasmoreRoammsg](../wiki/NIMSessionAPI#updatehasmoreroammsg)
- [UpdateToStickTopSession](../wiki/NIMSessionAPI#updatetosticktopsession)

## Methods

### CancelToStickTopSession

▸ **CancelToStickTopSession**(`session_id`, `to_type`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `session_id` | `string` |
| `to_type` | `number` |
| `cb` | [`NIMCancelToStickTopSessionCallback`](../wiki/NIMCancelToStickTopSessionCallback) |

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
| `cb` | [`NIMSessionChangeCallback`](../wiki/NIMSessionChangeCallback) |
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
| `to_type` | [`NIMSessionType`](../wiki/NIMSessionType) |
| `cb` | [`NIMDeleteHasmoreRoammsgCallback`](../wiki/NIMDeleteHasmoreRoammsgCallback) |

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
| `type` | [`NIMSessionType`](../wiki/NIMSessionType) |
| `id` | `string` |
| `cb` | [`NIMSessionChangeCallback`](../wiki/NIMSessionChangeCallback) |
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
| `cb` | [`NIMDeleteSessionRoamingMessageCallback`](../wiki/NIMDeleteSessionRoamingMessageCallback) |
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
| `cb` | [`NIMQueryAllHasmoreRoammsgCallback`](../wiki/NIMQueryAllHasmoreRoammsgCallback) |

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
| `msg_excluded_type_list` | [`NIMMessageType`](../wiki/NIMMessageType)[] |
| `cb` | [`NIMQuerySessionListCallback`](../wiki/NIMQuerySessionListCallback) |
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
| `cb` | [`NIMQueryHasmoreRoammsgCallback`](../wiki/NIMQueryHasmoreRoammsgCallback) |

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
| `cb` | [`NIMQuerySessionListCallback`](../wiki/NIMQuerySessionListCallback) |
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
| `type` | [`NIMSessionType`](../wiki/NIMSessionType) |
| `id` | `string` |
| `cb` | [`NIMQuerySessionDataCallback`](../wiki/NIMQuerySessionDataCallback) |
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
| `cb` | [`NIMQueryStickTopSessionListCallback`](../wiki/NIMQueryStickTopSessionListCallback) |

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
| `cb` | [`NIMBadgeCountCallback`](../wiki/NIMBadgeCountCallback) |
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
| `cb` | [`NIMCancelStickTopSessionNotifyCallback`](../wiki/NIMCancelStickTopSessionNotifyCallback) |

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
| `cb` | [`NIMSessionChangeCallback`](../wiki/NIMSessionChangeCallback) |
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
| `cb` | [`NIMSetToStickTopSessionNotifyCallback`](../wiki/NIMSetToStickTopSessionNotifyCallback) |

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
| `cb` | [`NIMUpdateStickTopSessionNotifyCallback`](../wiki/NIMUpdateStickTopSessionNotifyCallback) |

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
| `cb` | [`NIMSessionChangeCallback`](../wiki/NIMSessionChangeCallback) |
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
| `zero_list` | [`NIMUnreadCountZeroInfo`](../wiki/NIMUnreadCountZeroInfo)[] |
| `cb` | [`NIMSetMultiUnreadCountZeroAsyncCallback`](../wiki/NIMSetMultiUnreadCountZeroAsyncCallback) |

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
| `type` | [`NIMSessionType`](../wiki/NIMSessionType) |
| `id` | `string` |
| `data` | `string` |
| `cb` | [`NIMSessionChangeCallback`](../wiki/NIMSessionChangeCallback) |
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
| `type` | [`NIMSessionType`](../wiki/NIMSessionType) |
| `id` | `string` |
| `top` | `boolean` |
| `cb` | [`NIMSessionChangeCallback`](../wiki/NIMSessionChangeCallback) |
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
| `cb` | [`NIMSetToStickTopSessionCallback`](../wiki/NIMSetToStickTopSessionCallback) |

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
| `type` | [`NIMSessionType`](../wiki/NIMSessionType) |
| `id` | `string` |
| `cb` | [`NIMSessionChangeCallback`](../wiki/NIMSessionChangeCallback) |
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
| `msg` | [`NIMMessage`](../wiki/NIMMessage) |
| `cb` | [`NIMUpdateHasmoreRoammsgCallback`](../wiki/NIMUpdateHasmoreRoammsgCallback) |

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
| `cb` | [`NIMUpdateStickTopSessionCallback`](../wiki/NIMUpdateStickTopSessionCallback) |

#### Returns

`void`

#### Defined in

ts/def/session_def.ts:150
