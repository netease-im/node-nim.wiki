# Interface: NIMSessionAPI

[def/session_def](../wiki/def.session_def).NIMSessionAPI

## Table of contents

### Methods

- [InitEventHandlers](../wiki/def.session_def.NIMSessionAPI#initeventhandlers)
- [QueryStickTopSessionList](../wiki/def.session_def.NIMSessionAPI#querysticktopsessionlist)
- [SetToStickTopSession](../wiki/def.session_def.NIMSessionAPI#settosticktopsession)
- [UpdateToStickTopSession](../wiki/def.session_def.NIMSessionAPI#updatetosticktopsession)
- [CancelToStickTopSession](../wiki/def.session_def.NIMSessionAPI#canceltosticktopsession)
- [QueryLastFewSessionAsync](../wiki/def.session_def.NIMSessionAPI#querylastfewsessionasync)
- [QueryAllRecentSessionAsync](../wiki/def.session_def.NIMSessionAPI#queryallrecentsessionasync)
- [DeleteRecentSession](../wiki/def.session_def.NIMSessionAPI#deleterecentsession)
- [DeleteAllRecentSession](../wiki/def.session_def.NIMSessionAPI#deleteallrecentsession)
- [DeleteSessionRoamingMessage](../wiki/def.session_def.NIMSessionAPI#deletesessionroamingmessage)
- [SetUnreadCountZeroAsync](../wiki/def.session_def.NIMSessionAPI#setunreadcountzeroasync)
- [SetMultiUnreadCountZeroAsync](../wiki/def.session_def.NIMSessionAPI#setmultiunreadcountzeroasync)
- [SetSessionTop](../wiki/def.session_def.NIMSessionAPI#setsessiontop)
- [SetSessionExtendData](../wiki/def.session_def.NIMSessionAPI#setsessionextenddata)
- [SetAllUnreadCountZeroAsync](../wiki/def.session_def.NIMSessionAPI#setallunreadcountzeroasync)
- [QuerySessionDataById](../wiki/def.session_def.NIMSessionAPI#querysessiondatabyid)
- [QueryHasmoreRoammsg](../wiki/def.session_def.NIMSessionAPI#queryhasmoreroammsg)
- [QueryAllHasmoreRoammsg](../wiki/def.session_def.NIMSessionAPI#queryallhasmoreroammsg)
- [UpdateHasmoreRoammsg](../wiki/def.session_def.NIMSessionAPI#updatehasmoreroammsg)
- [DeleteHasmoreRoammsg](../wiki/def.session_def.NIMSessionAPI#deletehasmoreroammsg)

## Methods

### InitEventHandlers

▸ **InitEventHandlers**(): `void`

#### Returns

`void`

#### Defined in

[ts/def/session_def.ts:104](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/session_def.ts#L104)

___

### QueryStickTopSessionList

▸ **QueryStickTopSessionList**(`cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`QueryStickTopSessionListCallback`](../wiki/def.session_def#querysticktopsessionlistcallback) |

#### Returns

`void`

#### Defined in

[ts/def/session_def.ts:106](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/session_def.ts#L106)

___

### SetToStickTopSession

▸ **SetToStickTopSession**(`session_id`, `to_type`, `ext`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `session_id` | `string` |
| `to_type` | `number` |
| `ext` | `string` |
| `cb` | [`SetToStickTopSessionCallback`](../wiki/def.session_def#settosticktopsessioncallback) |

#### Returns

`void`

#### Defined in

[ts/def/session_def.ts:108](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/session_def.ts#L108)

___

### UpdateToStickTopSession

▸ **UpdateToStickTopSession**(`session_id`, `to_type`, `ext`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `session_id` | `string` |
| `to_type` | `number` |
| `ext` | `string` |
| `cb` | [`UpdateStickTopSessionCallback`](../wiki/def.session_def#updatesticktopsessioncallback) |

#### Returns

`void`

#### Defined in

[ts/def/session_def.ts:110](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/session_def.ts#L110)

___

### CancelToStickTopSession

▸ **CancelToStickTopSession**(`session_id`, `to_type`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `session_id` | `string` |
| `to_type` | `number` |
| `cb` | [`CancelToStickTopSessionCallback`](../wiki/def.session_def#canceltosticktopsessioncallback) |

#### Returns

`void`

#### Defined in

[ts/def/session_def.ts:112](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/session_def.ts#L112)

___

### QueryLastFewSessionAsync

▸ **QueryLastFewSessionAsync**(`limit`, `cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `limit` | `number` |
| `cb` | [`QuerySessionListCallback`](../wiki/def.session_def#querysessionlistcallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/def/session_def.ts:114](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/session_def.ts#L114)

___

### QueryAllRecentSessionAsync

▸ **QueryAllRecentSessionAsync**(`msg_excluded_type_list`, `cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg_excluded_type_list` | [`NIMMessageType`](../wiki/def.msglog_def.NIMMessageType)[] |
| `cb` | [`QuerySessionListCallback`](../wiki/def.session_def#querysessionlistcallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/def/session_def.ts:116](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/session_def.ts#L116)

___

### DeleteRecentSession

▸ **DeleteRecentSession**(`type`, `id`, `cb`, `delete_roaming`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | [`NIMSessionType`](../wiki/def.session_def.NIMSessionType) |
| `id` | `string` |
| `cb` | [`SessionChangeCallback`](../wiki/def.session_def#sessionchangecallback) |
| `delete_roaming` | `boolean` |

#### Returns

`void`

#### Defined in

[ts/def/session_def.ts:118](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/session_def.ts#L118)

___

### DeleteAllRecentSession

▸ **DeleteAllRecentSession**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`SessionChangeCallback`](../wiki/def.session_def#sessionchangecallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/def/session_def.ts:120](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/session_def.ts#L120)

___

### DeleteSessionRoamingMessage

▸ **DeleteSessionRoamingMessage**(`to_type`, `session_id`, `cb`, `ext`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `to_type` | `number` |
| `session_id` | `string` |
| `cb` | [`DeleteSessionRoamingMessageCallback`](../wiki/def.session_def#deletesessionroamingmessagecallback) |
| `ext` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/session_def.ts:122](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/session_def.ts#L122)

___

### SetUnreadCountZeroAsync

▸ **SetUnreadCountZeroAsync**(`type`, `id`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | [`NIMSessionType`](../wiki/def.session_def.NIMSessionType) |
| `id` | `string` |
| `cb` | [`SessionChangeCallback`](../wiki/def.session_def#sessionchangecallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/session_def.ts:124](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/session_def.ts#L124)

___

### SetMultiUnreadCountZeroAsync

▸ **SetMultiUnreadCountZeroAsync**(`is_super_team`, `zero_list`, `cb`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `is_super_team` | `boolean` |
| `zero_list` | [`MultiUnreadCountZeroInfo`](../wiki/def.session_def.MultiUnreadCountZeroInfo)[] |
| `cb` | [`SetMultiUnreadCountZeroAsyncCallback`](../wiki/def.session_def#setmultiunreadcountzeroasynccallback) |

#### Returns

`boolean`

#### Defined in

[ts/def/session_def.ts:126](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/session_def.ts#L126)

___

### SetSessionTop

▸ **SetSessionTop**(`type`, `id`, `top`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | [`NIMSessionType`](../wiki/def.session_def.NIMSessionType) |
| `id` | `string` |
| `top` | `boolean` |
| `cb` | [`SessionChangeCallback`](../wiki/def.session_def#sessionchangecallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/session_def.ts:129](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/session_def.ts#L129)

___

### SetSessionExtendData

▸ **SetSessionExtendData**(`type`, `id`, `data`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | [`NIMSessionType`](../wiki/def.session_def.NIMSessionType) |
| `id` | `string` |
| `data` | `string` |
| `cb` | [`SessionChangeCallback`](../wiki/def.session_def#sessionchangecallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/session_def.ts:131](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/session_def.ts#L131)

___

### SetAllUnreadCountZeroAsync

▸ **SetAllUnreadCountZeroAsync**(`cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`SessionChangeCallback`](../wiki/def.session_def#sessionchangecallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/session_def.ts:133](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/session_def.ts#L133)

___

### QuerySessionDataById

▸ **QuerySessionDataById**(`type`, `id`, `cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | [`NIMSessionType`](../wiki/def.session_def.NIMSessionType) |
| `id` | `string` |
| `cb` | [`QuerySessionDataCallback`](../wiki/def.session_def#querysessiondatacallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/def/session_def.ts:135](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/session_def.ts#L135)

___

### QueryHasmoreRoammsg

▸ **QueryHasmoreRoammsg**(`session_id`, `to_type`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `session_id` | `string` |
| `to_type` | `number` |
| `cb` | [`QueryHasmoreRoammsgCallback`](../wiki/def.session_def#queryhasmoreroammsgcallback) |

#### Returns

`void`

#### Defined in

[ts/def/session_def.ts:137](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/session_def.ts#L137)

___

### QueryAllHasmoreRoammsg

▸ **QueryAllHasmoreRoammsg**(`cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`QueryAllHasmoreRoammsgCallback`](../wiki/def.session_def#queryallhasmoreroammsgcallback) |

#### Returns

`void`

#### Defined in

[ts/def/session_def.ts:139](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/session_def.ts#L139)

___

### UpdateHasmoreRoammsg

▸ **UpdateHasmoreRoammsg**(`msg`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`IMMessage`](../wiki/def.msglog_def.IMMessage) |
| `cb` | [`UpdateHasmoreRoammsgCallback`](../wiki/def.session_def#updatehasmoreroammsgcallback) |

#### Returns

`void`

#### Defined in

[ts/def/session_def.ts:141](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/session_def.ts#L141)

___

### DeleteHasmoreRoammsg

▸ **DeleteHasmoreRoammsg**(`session_id`, `to_type`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `session_id` | `string` |
| `to_type` | [`NIMSessionType`](../wiki/def.session_def.NIMSessionType) |
| `cb` | [`DeleteHasmoreRoammsgCallback`](../wiki/def.session_def#deletehasmoreroammsgcallback) |

#### Returns

`void`

#### Defined in

[ts/def/session_def.ts:143](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/session_def.ts#L143)
