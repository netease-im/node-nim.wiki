# Interface: NIMOnlineSessionAPI

[def/online_session_def](../wiki/def.online_session_def).NIMOnlineSessionAPI

## Table of contents

### Methods

- [InitEventHandlers](../wiki/def.online_session_def.NIMOnlineSessionAPI#initeventhandlers)
- [QuerySessionList](../wiki/def.online_session_def.NIMOnlineSessionAPI#querysessionlist)
- [QuerySession](../wiki/def.online_session_def.NIMOnlineSessionAPI#querysession)
- [UpdateSession](../wiki/def.online_session_def.NIMOnlineSessionAPI#updatesession)
- [DeleteSession](../wiki/def.online_session_def.NIMOnlineSessionAPI#deletesession)

## Methods

### InitEventHandlers

▸ **InitEventHandlers**(): `void`

#### Returns

`void`

#### Defined in

[ts/def/online_session_def.ts:35](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/online_session_def.ts#L35)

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
| `cb` | [`QueryOnlineSessionListCallback`](../wiki/def.online_session_def#queryonlinesessionlistcallback) |

#### Returns

`void`

#### Defined in

[ts/def/online_session_def.ts:37](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/online_session_def.ts#L37)

___

### QuerySession

▸ **QuerySession**(`to_type`, `session_id`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `to_type` | [`NIMSessionType`](../wiki/def.session_def.NIMSessionType) |
| `session_id` | `string` |
| `cb` | [`QueryOnlineSessionInfoCallback`](../wiki/def.online_session_def#queryonlinesessioninfocallback) |

#### Returns

`void`

#### Defined in

[ts/def/online_session_def.ts:43](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/online_session_def.ts#L43)

___

### UpdateSession

▸ **UpdateSession**(`to_type`, `session_id`, `ext`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `to_type` | [`NIMSessionType`](../wiki/def.session_def.NIMSessionType) |
| `session_id` | `string` |
| `ext` | `string` |
| `cb` | [`UpdateOnlineSessionInfoCallback`](../wiki/def.online_session_def#updateonlinesessioninfocallback) |

#### Returns

`void`

#### Defined in

[ts/def/online_session_def.ts:47](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/online_session_def.ts#L47)

___

### DeleteSession

▸ **DeleteSession**(`param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`DeleteSessionParam`](../wiki/def.online_session_def.DeleteSessionParam) |
| `cb` | [`DeleteOnlineSessionInfoCallback`](../wiki/def.online_session_def#deleteonlinesessioninfocallback) |

#### Returns

`void`

#### Defined in

[ts/def/online_session_def.ts:52](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/online_session_def.ts#L52)
