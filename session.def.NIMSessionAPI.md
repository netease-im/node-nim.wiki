# Interface: NIMSessionAPI

[session.def](../wiki/session.def).NIMSessionAPI

## Table of contents

### Methods

- [CancelToStickTopSession](../wiki/session.def.NIMSessionAPI#canceltosticktopsession)
- [DeleteAllRecentSession](../wiki/session.def.NIMSessionAPI#deleteallrecentsession)
- [DeleteHasmoreRoammsg](../wiki/session.def.NIMSessionAPI#deletehasmoreroammsg)
- [DeleteRecentSession](../wiki/session.def.NIMSessionAPI#deleterecentsession)
- [DeleteSessionRoamingMessage](../wiki/session.def.NIMSessionAPI#deletesessionroamingmessage)
- [QueryAllHasmoreRoammsg](../wiki/session.def.NIMSessionAPI#queryallhasmoreroammsg)
- [QueryAllRecentSessionAsync](../wiki/session.def.NIMSessionAPI#queryallrecentsessionasync)
- [QueryHasmoreRoammsg](../wiki/session.def.NIMSessionAPI#queryhasmoreroammsg)
- [QueryLastFewSessionAsync](../wiki/session.def.NIMSessionAPI#querylastfewsessionasync)
- [QuerySessionDataById](../wiki/session.def.NIMSessionAPI#querysessiondatabyid)
- [QueryStickTopSessionList](../wiki/session.def.NIMSessionAPI#querysticktopsessionlist)
- [RegBadgeCountCb](../wiki/session.def.NIMSessionAPI#regbadgecountcb)
- [RegCancelStickTopSessionNotifyCB](../wiki/session.def.NIMSessionAPI#regcancelsticktopsessionnotifycb)
- [RegChangeCb](../wiki/session.def.NIMSessionAPI#regchangecb)
- [RegSetToStickTopSessionNotifyCB](../wiki/session.def.NIMSessionAPI#regsettosticktopsessionnotifycb)
- [RegUpdateStickTopSessionNotifyCB](../wiki/session.def.NIMSessionAPI#regupdatesticktopsessionnotifycb)
- [SetAllUnreadCountZeroAsync](../wiki/session.def.NIMSessionAPI#setallunreadcountzeroasync)
- [SetMultiUnreadCountZeroAsync](../wiki/session.def.NIMSessionAPI#setmultiunreadcountzeroasync)
- [SetSessionExtendData](../wiki/session.def.NIMSessionAPI#setsessionextenddata)
- [SetSessionTop](../wiki/session.def.NIMSessionAPI#setsessiontop)
- [SetToStickTopSession](../wiki/session.def.NIMSessionAPI#settosticktopsession)
- [SetUnreadCountZeroAsync](../wiki/session.def.NIMSessionAPI#setunreadcountzeroasync)
- [UpdateHasmoreRoammsg](../wiki/session.def.NIMSessionAPI#updatehasmoreroammsg)
- [UpdateToStickTopSession](../wiki/session.def.NIMSessionAPI#updatetosticktopsession)

## Methods

### CancelToStickTopSession

▸ **CancelToStickTopSession**(`session_id`, `to_type`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `session_id` | `string` |
| `to_type` | `number` |
| `cb` | [`NIMCancelToStickTopSessionCallback`](../wiki/session.def.NIMCancelToStickTopSessionCallback) |

#### Returns

`void`

#### Defined in

[ts/api/session.def.ts:152](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/session.def.ts#L152)

___

### DeleteAllRecentSession

▸ **DeleteAllRecentSession**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMSessionChangeCallback`](../wiki/session.def.NIMSessionChangeCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/session.def.ts:160](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/session.def.ts#L160)

___

### DeleteHasmoreRoammsg

▸ **DeleteHasmoreRoammsg**(`session_id`, `to_type`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `session_id` | `string` |
| `to_type` | [`NIMSessionType`](../wiki/session.def.NIMSessionType) |
| `cb` | [`NIMDeleteHasmoreRoammsgCallback`](../wiki/session.def.NIMDeleteHasmoreRoammsgCallback) |

#### Returns

`void`

#### Defined in

[ts/api/session.def.ts:182](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/session.def.ts#L182)

___

### DeleteRecentSession

▸ **DeleteRecentSession**(`type`, `id`, `cb`, `delete_roaming`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | [`NIMSessionType`](../wiki/session.def.NIMSessionType) |
| `id` | `string` |
| `cb` | [`NIMSessionChangeCallback`](../wiki/session.def.NIMSessionChangeCallback) |
| `delete_roaming` | `boolean` |

#### Returns

`void`

#### Defined in

[ts/api/session.def.ts:158](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/session.def.ts#L158)

___

### DeleteSessionRoamingMessage

▸ **DeleteSessionRoamingMessage**(`session_id`, `to_type`, `cb`, `ext`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `session_id` | `string` |
| `to_type` | `number` |
| `cb` | [`NIMDeleteSessionRoamingMessageCallback`](../wiki/session.def.NIMDeleteSessionRoamingMessageCallback) |
| `ext` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/session.def.ts:162](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/session.def.ts#L162)

___

### QueryAllHasmoreRoammsg

▸ **QueryAllHasmoreRoammsg**(`cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMQueryAllHasmoreRoammsgCallback`](../wiki/session.def.NIMQueryAllHasmoreRoammsgCallback) |

#### Returns

`void`

#### Defined in

[ts/api/session.def.ts:178](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/session.def.ts#L178)

___

### QueryAllRecentSessionAsync

▸ **QueryAllRecentSessionAsync**(`msg_excluded_type_list`, `cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg_excluded_type_list` | [`NIMMessageType`](../wiki/msglog_def.NIMMessageType)[] |
| `cb` | [`NIMQuerySessionListCallback`](../wiki/session.def.NIMQuerySessionListCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/session.def.ts:156](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/session.def.ts#L156)

___

### QueryHasmoreRoammsg

▸ **QueryHasmoreRoammsg**(`session_id`, `to_type`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `session_id` | `string` |
| `to_type` | `number` |
| `cb` | [`NIMQueryHasmoreRoammsgCallback`](../wiki/session.def.NIMQueryHasmoreRoammsgCallback) |

#### Returns

`void`

#### Defined in

[ts/api/session.def.ts:176](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/session.def.ts#L176)

___

### QueryLastFewSessionAsync

▸ **QueryLastFewSessionAsync**(`limit`, `cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `limit` | `number` |
| `cb` | [`NIMQuerySessionListCallback`](../wiki/session.def.NIMQuerySessionListCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/session.def.ts:154](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/session.def.ts#L154)

___

### QuerySessionDataById

▸ **QuerySessionDataById**(`type`, `id`, `cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | [`NIMSessionType`](../wiki/session.def.NIMSessionType) |
| `id` | `string` |
| `cb` | [`NIMQuerySessionDataCallback`](../wiki/session.def.NIMQuerySessionDataCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/session.def.ts:174](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/session.def.ts#L174)

___

### QueryStickTopSessionList

▸ **QueryStickTopSessionList**(`cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMQueryStickTopSessionListCallback`](../wiki/session.def.NIMQueryStickTopSessionListCallback) |

#### Returns

`void`

#### Defined in

[ts/api/session.def.ts:146](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/session.def.ts#L146)

___

### RegBadgeCountCb

▸ **RegBadgeCountCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMBadgeCountCallback`](../wiki/session.def.NIMBadgeCountCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/session.def.ts:138](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/session.def.ts#L138)

___

### RegCancelStickTopSessionNotifyCB

▸ **RegCancelStickTopSessionNotifyCB**(`cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMCancelStickTopSessionNotifyCallback`](../wiki/session.def.NIMCancelStickTopSessionNotifyCallback) |

#### Returns

`void`

#### Defined in

[ts/api/session.def.ts:142](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/session.def.ts#L142)

___

### RegChangeCb

▸ **RegChangeCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMSessionChangeCallback`](../wiki/session.def.NIMSessionChangeCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/session.def.ts:136](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/session.def.ts#L136)

___

### RegSetToStickTopSessionNotifyCB

▸ **RegSetToStickTopSessionNotifyCB**(`cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMSetToStickTopSessionNotifyCallback`](../wiki/session.def.NIMSetToStickTopSessionNotifyCallback) |

#### Returns

`void`

#### Defined in

[ts/api/session.def.ts:140](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/session.def.ts#L140)

___

### RegUpdateStickTopSessionNotifyCB

▸ **RegUpdateStickTopSessionNotifyCB**(`cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMUpdateStickTopSessionNotifyCallback`](../wiki/session.def.NIMUpdateStickTopSessionNotifyCallback) |

#### Returns

`void`

#### Defined in

[ts/api/session.def.ts:144](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/session.def.ts#L144)

___

### SetAllUnreadCountZeroAsync

▸ **SetAllUnreadCountZeroAsync**(`cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMSessionChangeCallback`](../wiki/session.def.NIMSessionChangeCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/session.def.ts:172](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/session.def.ts#L172)

___

### SetMultiUnreadCountZeroAsync

▸ **SetMultiUnreadCountZeroAsync**(`is_super_team`, `zero_list`, `cb`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `is_super_team` | `boolean` |
| `zero_list` | [`NIMUnreadCountZeroInfo`](../wiki/session.def.NIMUnreadCountZeroInfo)[] |
| `cb` | [`NIMSetMultiUnreadCountZeroAsyncCallback`](../wiki/session.def.NIMSetMultiUnreadCountZeroAsyncCallback) |

#### Returns

`boolean`

#### Defined in

[ts/api/session.def.ts:166](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/session.def.ts#L166)

___

### SetSessionExtendData

▸ **SetSessionExtendData**(`type`, `id`, `data`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | [`NIMSessionType`](../wiki/session.def.NIMSessionType) |
| `id` | `string` |
| `data` | `string` |
| `cb` | [`NIMSessionChangeCallback`](../wiki/session.def.NIMSessionChangeCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/session.def.ts:170](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/session.def.ts#L170)

___

### SetSessionTop

▸ **SetSessionTop**(`type`, `id`, `top`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | [`NIMSessionType`](../wiki/session.def.NIMSessionType) |
| `id` | `string` |
| `top` | `boolean` |
| `cb` | [`NIMSessionChangeCallback`](../wiki/session.def.NIMSessionChangeCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/session.def.ts:168](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/session.def.ts#L168)

___

### SetToStickTopSession

▸ **SetToStickTopSession**(`session_id`, `to_type`, `ext`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `session_id` | `string` |
| `to_type` | `number` |
| `ext` | `string` |
| `cb` | [`NIMSetToStickTopSessionCallback`](../wiki/session.def.NIMSetToStickTopSessionCallback) |

#### Returns

`void`

#### Defined in

[ts/api/session.def.ts:148](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/session.def.ts#L148)

___

### SetUnreadCountZeroAsync

▸ **SetUnreadCountZeroAsync**(`type`, `id`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | [`NIMSessionType`](../wiki/session.def.NIMSessionType) |
| `id` | `string` |
| `cb` | [`NIMSessionChangeCallback`](../wiki/session.def.NIMSessionChangeCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/session.def.ts:164](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/session.def.ts#L164)

___

### UpdateHasmoreRoammsg

▸ **UpdateHasmoreRoammsg**(`msg`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`NIMMessage`](../wiki/talk_def.NIMMessage) |
| `cb` | [`NIMUpdateHasmoreRoammsgCallback`](../wiki/session.def.NIMUpdateHasmoreRoammsgCallback) |

#### Returns

`void`

#### Defined in

[ts/api/session.def.ts:180](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/session.def.ts#L180)

___

### UpdateToStickTopSession

▸ **UpdateToStickTopSession**(`session_id`, `to_type`, `ext`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `session_id` | `string` |
| `to_type` | `number` |
| `ext` | `string` |
| `cb` | [`NIMUpdateStickTopSessionCallback`](../wiki/session.def.NIMUpdateStickTopSessionCallback) |

#### Returns

`void`

#### Defined in

[ts/api/session.def.ts:150](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/session.def.ts#L150)
