# Interface: NIMOnlineSessionAPI

[def/online_session_def](../wiki/def.online_session_def).NIMOnlineSessionAPI

## Table of contents

### Methods

- [DeleteSession](../wiki/def.online_session_def.NIMOnlineSessionAPI#deletesession)
- [QuerySession](../wiki/def.online_session_def.NIMOnlineSessionAPI#querysession)
- [QuerySessionList](../wiki/def.online_session_def.NIMOnlineSessionAPI#querysessionlist)
- [RegSessionChanged](../wiki/def.online_session_def.NIMOnlineSessionAPI#regsessionchanged)
- [UpdateSession](../wiki/def.online_session_def.NIMOnlineSessionAPI#updatesession)

## Methods

### DeleteSession

▸ **DeleteSession**(`param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`NIMDeleteOnlineSession`](../wiki/def.online_session_def.NIMDeleteOnlineSession)[] |
| `cb` | [`NIMDeleteOnlineSessionInfoCallback`](../wiki/def.online_session_def.NIMDeleteOnlineSessionInfoCallback) |

#### Returns

`void`

#### Defined in

ts/def/online_session_def.ts:58

___

### QuerySession

▸ **QuerySession**(`to_type`, `session_id`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `to_type` | [`NIMSessionType`](../wiki/def.session_def.NIMSessionType) |
| `session_id` | `string` |
| `cb` | [`NIMQueryOnlineSessionInfoCallback`](../wiki/def.online_session_def.NIMQueryOnlineSessionInfoCallback) |

#### Returns

`void`

#### Defined in

ts/def/online_session_def.ts:49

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
| `cb` | [`NIMQueryOnlineSessionListCallback`](../wiki/def.online_session_def.NIMQueryOnlineSessionListCallback) |

#### Returns

`void`

#### Defined in

ts/def/online_session_def.ts:43

___

### RegSessionChanged

▸ **RegSessionChanged**(`cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMOnlineSessionChangedCallback`](../wiki/def.online_session_def.NIMOnlineSessionChangedCallback) |

#### Returns

`void`

#### Defined in

ts/def/online_session_def.ts:60

___

### UpdateSession

▸ **UpdateSession**(`to_type`, `session_id`, `ext`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `to_type` | [`NIMSessionType`](../wiki/def.session_def.NIMSessionType) |
| `session_id` | `string` |
| `ext` | `string` |
| `cb` | [`NIMUpdateOnlineSessionInfoCallback`](../wiki/def.online_session_def.NIMUpdateOnlineSessionInfoCallback) |

#### Returns

`void`

#### Defined in

ts/def/online_session_def.ts:53
