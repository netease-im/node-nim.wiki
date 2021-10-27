[node-nim](../README.md) / [Exports](../modules.md) / [online\_session\_def](../modules/online_session_def.md) / NIMOnlineSessionAPI

# Interface: NIMOnlineSessionAPI

[online_session_def](../modules/online_session_def.md).NIMOnlineSessionAPI

## Table of contents

### Methods

- [DeleteSession](online_session_def.NIMOnlineSessionAPI.md#deletesession)
- [QuerySession](online_session_def.NIMOnlineSessionAPI.md#querysession)
- [QuerySessionList](online_session_def.NIMOnlineSessionAPI.md#querysessionlist)
- [RegSessionChanged](online_session_def.NIMOnlineSessionAPI.md#regsessionchanged)
- [UpdateSession](online_session_def.NIMOnlineSessionAPI.md#updatesession)

## Methods

### DeleteSession

▸ **DeleteSession**(`param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`NIMDeleteOnlineSession`](online_session_def.NIMDeleteOnlineSession.md)[] |
| `cb` | [`NIMDeleteOnlineSessionInfoCallback`](online_session_def.NIMDeleteOnlineSessionInfoCallback.md) |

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
| `to_type` | [`NIMSessionType`](../enums/session_def.NIMSessionType.md) |
| `session_id` | `string` |
| `cb` | [`NIMQueryOnlineSessionInfoCallback`](online_session_def.NIMQueryOnlineSessionInfoCallback.md) |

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
| `cb` | [`NIMQueryOnlineSessionListCallback`](online_session_def.NIMQueryOnlineSessionListCallback.md) |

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
| `cb` | [`NIMOnlineSessionChangedCallback`](online_session_def.NIMOnlineSessionChangedCallback.md) |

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
| `to_type` | [`NIMSessionType`](../enums/session_def.NIMSessionType.md) |
| `session_id` | `string` |
| `ext` | `string` |
| `cb` | [`NIMUpdateOnlineSessionInfoCallback`](online_session_def.NIMUpdateOnlineSessionInfoCallback.md) |

#### Returns

`void`

#### Defined in

[ts/api/online_session_def.ts:53](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/online_session_def.ts#L53)
