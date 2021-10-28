# Interface: NIMOnlineSessionAPI

[online_session_def](../wiki/online_session_def).NIMOnlineSessionAPI

## Table of contents

### Methods

- [DeleteSession](../wiki/online_session_def.NIMOnlineSessionAPI#deletesession)
- [QuerySession](../wiki/online_session_def.NIMOnlineSessionAPI#querysession)
- [QuerySessionList](../wiki/online_session_def.NIMOnlineSessionAPI#querysessionlist)
- [RegSessionChanged](../wiki/online_session_def.NIMOnlineSessionAPI#regsessionchanged)
- [UpdateSession](../wiki/online_session_def.NIMOnlineSessionAPI#updatesession)

## Methods

### DeleteSession

▸ **DeleteSession**(`param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`NIMDeleteOnlineSession`](../wiki/online_session_def.NIMDeleteOnlineSession)[] |
| `cb` | [`NIMDeleteOnlineSessionInfoCallback`](../wiki/online_session_def.NIMDeleteOnlineSessionInfoCallback) |

#### Returns

`void`

#### Defined in

[ts/api/online_session_def.ts:58](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/online_session_def.ts#L58)

___

### QuerySession

▸ **QuerySession**(`to_type`, `session_id`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `to_type` | [`NIMSessionType`](../wiki/session.def.NIMSessionType) |
| `session_id` | `string` |
| `cb` | [`NIMQueryOnlineSessionInfoCallback`](../wiki/online_session_def.NIMQueryOnlineSessionInfoCallback) |

#### Returns

`void`

#### Defined in

[ts/api/online_session_def.ts:49](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/online_session_def.ts#L49)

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
| `cb` | [`NIMQueryOnlineSessionListCallback`](../wiki/online_session_def.NIMQueryOnlineSessionListCallback) |

#### Returns

`void`

#### Defined in

[ts/api/online_session_def.ts:43](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/online_session_def.ts#L43)

___

### RegSessionChanged

▸ **RegSessionChanged**(`cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMOnlineSessionChangedCallback`](../wiki/online_session_def.NIMOnlineSessionChangedCallback) |

#### Returns

`void`

#### Defined in

[ts/api/online_session_def.ts:60](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/online_session_def.ts#L60)

___

### UpdateSession

▸ **UpdateSession**(`to_type`, `session_id`, `ext`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `to_type` | [`NIMSessionType`](../wiki/session.def.NIMSessionType) |
| `session_id` | `string` |
| `ext` | `string` |
| `cb` | [`NIMUpdateOnlineSessionInfoCallback`](../wiki/online_session_def.NIMUpdateOnlineSessionInfoCallback) |

#### Returns

`void`

#### Defined in

[ts/api/online_session_def.ts:53](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/online_session_def.ts#L53)
