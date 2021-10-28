# Interface: NIMOnlineSessionAPI

## Table of contents

### Methods

- [DeleteSession](../wiki/NIMOnlineSessionAPI#deletesession)
- [QuerySession](../wiki/NIMOnlineSessionAPI#querysession)
- [QuerySessionList](../wiki/NIMOnlineSessionAPI#querysessionlist)
- [RegSessionChanged](../wiki/NIMOnlineSessionAPI#regsessionchanged)
- [UpdateSession](../wiki/NIMOnlineSessionAPI#updatesession)

## Methods

### DeleteSession

▸ **DeleteSession**(`param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`NIMDeleteOnlineSession`](../wiki/NIMDeleteOnlineSession)[] |
| `cb` | [`NIMDeleteOnlineSessionInfoCallback`](../wiki/NIMDeleteOnlineSessionInfoCallback) |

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
| `to_type` | [`NIMSessionType`](../wiki/NIMSessionType) |
| `session_id` | `string` |
| `cb` | [`NIMQueryOnlineSessionInfoCallback`](../wiki/NIMQueryOnlineSessionInfoCallback) |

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
| `cb` | [`NIMQueryOnlineSessionListCallback`](../wiki/NIMQueryOnlineSessionListCallback) |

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
| `cb` | [`NIMOnlineSessionChangedCallback`](../wiki/NIMOnlineSessionChangedCallback) |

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
| `to_type` | [`NIMSessionType`](../wiki/NIMSessionType) |
| `session_id` | `string` |
| `ext` | `string` |
| `cb` | [`NIMUpdateOnlineSessionInfoCallback`](../wiki/NIMUpdateOnlineSessionInfoCallback) |

#### Returns

`void`

#### Defined in

ts/def/online_session_def.ts:53
