# Interface: NIMOnlineSessionAPI

[nim_def/online_session_def](../wiki/nim_def.online_session_def).NIMOnlineSessionAPI

## Table of contents

### Methods

- [InitEventHandlers](../wiki/nim_def.online_session_def.NIMOnlineSessionAPI#initeventhandlers)
- [QuerySessionList](../wiki/nim_def.online_session_def.NIMOnlineSessionAPI#querysessionlist)
- [QuerySession](../wiki/nim_def.online_session_def.NIMOnlineSessionAPI#querysession)
- [UpdateSession](../wiki/nim_def.online_session_def.NIMOnlineSessionAPI#updatesession)
- [DeleteSession](../wiki/nim_def.online_session_def.NIMOnlineSessionAPI#deletesession)

## Methods

### InitEventHandlers

▸ **InitEventHandlers**(): `void`

#### Returns

`void`

#### Defined in

ts/nim_def/online_session_def.ts:35

___

### QuerySessionList

▸ **QuerySessionList**(`minTime`, `maxTime`, `needLastMsg`, `limit`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `minTime` | `number` |
| `maxTime` | `number` |
| `needLastMsg` | `boolean` |
| `limit` | `number` |
| `cb` | ``null`` \| [`QueryOnlineSessionListCallback`](../wiki/nim_def.online_session_def#queryonlinesessionlistcallback) |

#### Returns

`void`

#### Defined in

ts/nim_def/online_session_def.ts:37

___

### QuerySession

▸ **QuerySession**(`to_type`, `session_id`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `to_type` | [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType) |
| `session_id` | `string` |
| `cb` | ``null`` \| [`QueryOnlineSessionInfoCallback`](../wiki/nim_def.online_session_def#queryonlinesessioninfocallback) |

#### Returns

`void`

#### Defined in

ts/nim_def/online_session_def.ts:39

___

### UpdateSession

▸ **UpdateSession**(`to_type`, `session_id`, `ext`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `to_type` | [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType) |
| `session_id` | `string` |
| `ext` | `string` |
| `cb` | ``null`` \| [`UpdateOnlineSessionInfoCallback`](../wiki/nim_def.online_session_def#updateonlinesessioninfocallback) |

#### Returns

`void`

#### Defined in

ts/nim_def/online_session_def.ts:41

___

### DeleteSession

▸ **DeleteSession**(`param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`DeleteSessionParam`](../wiki/nim_def.online_session_def.DeleteSessionParam) |
| `cb` | ``null`` \| [`DeleteOnlineSessionInfoCallback`](../wiki/nim_def.online_session_def#deleteonlinesessioninfocallback) |

#### Returns

`void`

#### Defined in

ts/nim_def/online_session_def.ts:43
