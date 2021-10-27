[node-nim](../README.md) / [Exports](../modules.md) / [session.def](../modules/session_def.md) / NIMSessionAPI

# Interface: NIMSessionAPI

[session.def](../modules/session_def.md).NIMSessionAPI

## Table of contents

### Methods

- [CancelToStickTopSession](session_def.NIMSessionAPI.md#canceltosticktopsession)
- [DeleteAllRecentSession](session_def.NIMSessionAPI.md#deleteallrecentsession)
- [DeleteHasmoreRoammsg](session_def.NIMSessionAPI.md#deletehasmoreroammsg)
- [DeleteRecentSession](session_def.NIMSessionAPI.md#deleterecentsession)
- [DeleteSessionRoamingMessage](session_def.NIMSessionAPI.md#deletesessionroamingmessage)
- [QueryAllHasmoreRoammsg](session_def.NIMSessionAPI.md#queryallhasmoreroammsg)
- [QueryAllRecentSessionAsync](session_def.NIMSessionAPI.md#queryallrecentsessionasync)
- [QueryHasmoreRoammsg](session_def.NIMSessionAPI.md#queryhasmoreroammsg)
- [QueryLastFewSessionAsync](session_def.NIMSessionAPI.md#querylastfewsessionasync)
- [QuerySessionDataById](session_def.NIMSessionAPI.md#querysessiondatabyid)
- [QueryStickTopSessionList](session_def.NIMSessionAPI.md#querysticktopsessionlist)
- [RegBadgeCountCb](session_def.NIMSessionAPI.md#regbadgecountcb)
- [RegCancelStickTopSessionNotifyCB](session_def.NIMSessionAPI.md#regcancelsticktopsessionnotifycb)
- [RegChangeCb](session_def.NIMSessionAPI.md#regchangecb)
- [RegSetToStickTopSessionNotifyCB](session_def.NIMSessionAPI.md#regsettosticktopsessionnotifycb)
- [RegUpdateStickTopSessionNotifyCB](session_def.NIMSessionAPI.md#regupdatesticktopsessionnotifycb)
- [SetAllUnreadCountZeroAsync](session_def.NIMSessionAPI.md#setallunreadcountzeroasync)
- [SetMultiUnreadCountZeroAsync](session_def.NIMSessionAPI.md#setmultiunreadcountzeroasync)
- [SetSessionExtendData](session_def.NIMSessionAPI.md#setsessionextenddata)
- [SetSessionTop](session_def.NIMSessionAPI.md#setsessiontop)
- [SetToStickTopSession](session_def.NIMSessionAPI.md#settosticktopsession)
- [SetUnreadCountZeroAsync](session_def.NIMSessionAPI.md#setunreadcountzeroasync)
- [UpdateHasmoreRoammsg](session_def.NIMSessionAPI.md#updatehasmoreroammsg)
- [UpdateToStickTopSession](session_def.NIMSessionAPI.md#updatetosticktopsession)

## Methods

### CancelToStickTopSession

▸ **CancelToStickTopSession**(`session_id`, `to_type`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `session_id` | `string` |
| `to_type` | `number` |
| `cb` | [`NIMCancelToStickTopSessionCallback`](session_def.NIMCancelToStickTopSessionCallback.md) |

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
| `cb` | [`NIMSessionChangeCallback`](session_def.NIMSessionChangeCallback.md) |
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
| `to_type` | [`NIMSessionType`](../enums/session_def.NIMSessionType.md) |
| `cb` | [`NIMDeleteHasmoreRoammsgCallback`](session_def.NIMDeleteHasmoreRoammsgCallback.md) |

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
| `type` | [`NIMSessionType`](../enums/session_def.NIMSessionType.md) |
| `id` | `string` |
| `cb` | [`NIMSessionChangeCallback`](session_def.NIMSessionChangeCallback.md) |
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
| `cb` | [`NIMDeleteSessionRoamingMessageCallback`](session_def.NIMDeleteSessionRoamingMessageCallback.md) |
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
| `cb` | [`NIMQueryAllHasmoreRoammsgCallback`](session_def.NIMQueryAllHasmoreRoammsgCallback.md) |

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
| `msg_excluded_type_list` | [`NIMMessageType`](../enums/msglog_def.NIMMessageType.md)[] |
| `cb` | [`NIMQuerySessionListCallback`](session_def.NIMQuerySessionListCallback.md) |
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
| `cb` | [`NIMQueryHasmoreRoammsgCallback`](session_def.NIMQueryHasmoreRoammsgCallback.md) |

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
| `cb` | [`NIMQuerySessionListCallback`](session_def.NIMQuerySessionListCallback.md) |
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
| `type` | [`NIMSessionType`](../enums/session_def.NIMSessionType.md) |
| `id` | `string` |
| `cb` | [`NIMQuerySessionDataCallback`](session_def.NIMQuerySessionDataCallback.md) |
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
| `cb` | [`NIMQueryStickTopSessionListCallback`](session_def.NIMQueryStickTopSessionListCallback.md) |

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
| `cb` | [`NIMBadgeCountCallback`](session_def.NIMBadgeCountCallback.md) |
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
| `cb` | [`NIMCancelStickTopSessionNotifyCallback`](session_def.NIMCancelStickTopSessionNotifyCallback.md) |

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
| `cb` | [`NIMSessionChangeCallback`](session_def.NIMSessionChangeCallback.md) |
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
| `cb` | [`NIMSetToStickTopSessionNotifyCallback`](session_def.NIMSetToStickTopSessionNotifyCallback.md) |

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
| `cb` | [`NIMUpdateStickTopSessionNotifyCallback`](session_def.NIMUpdateStickTopSessionNotifyCallback.md) |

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
| `cb` | [`NIMSessionChangeCallback`](session_def.NIMSessionChangeCallback.md) |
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
| `zero_list` | [`NIMUnreadCountZeroInfo`](session_def.NIMUnreadCountZeroInfo.md)[] |
| `cb` | [`NIMSetMultiUnreadCountZeroAsyncCallback`](session_def.NIMSetMultiUnreadCountZeroAsyncCallback.md) |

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
| `type` | [`NIMSessionType`](../enums/session_def.NIMSessionType.md) |
| `id` | `string` |
| `data` | `string` |
| `cb` | [`NIMSessionChangeCallback`](session_def.NIMSessionChangeCallback.md) |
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
| `type` | [`NIMSessionType`](../enums/session_def.NIMSessionType.md) |
| `id` | `string` |
| `top` | `boolean` |
| `cb` | [`NIMSessionChangeCallback`](session_def.NIMSessionChangeCallback.md) |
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
| `cb` | [`NIMSetToStickTopSessionCallback`](session_def.NIMSetToStickTopSessionCallback.md) |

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
| `type` | [`NIMSessionType`](../enums/session_def.NIMSessionType.md) |
| `id` | `string` |
| `cb` | [`NIMSessionChangeCallback`](session_def.NIMSessionChangeCallback.md) |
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
| `msg` | [`NIMMessage`](talk_def.NIMMessage.md) |
| `cb` | [`NIMUpdateHasmoreRoammsgCallback`](session_def.NIMUpdateHasmoreRoammsgCallback.md) |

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
| `cb` | [`NIMUpdateStickTopSessionCallback`](session_def.NIMUpdateStickTopSessionCallback.md) |

#### Returns

`void`

#### Defined in

[ts/api/session.def.ts:150](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/session.def.ts#L150)
