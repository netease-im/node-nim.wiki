# Module: def/online\_session\_def

## Table of contents

### Interfaces

- [SessionInfo](../wiki/def.online_session_def.SessionInfo)
- [QuerySessionListResult](../wiki/def.online_session_def.QuerySessionListResult)
- [DeleteSessionItem](../wiki/def.online_session_def.DeleteSessionItem)
- [DeleteSessionParam](../wiki/def.online_session_def.DeleteSessionParam)
- [NIMOnlineSessionAPI](../wiki/def.online_session_def.NIMOnlineSessionAPI)

### Type aliases

- [QueryOnlineSessionInfoCallback](../wiki/def.online_session_def#queryonlinesessioninfocallback)
- [QueryOnlineSessionListCallback](../wiki/def.online_session_def#queryonlinesessionlistcallback)
- [UpdateOnlineSessionInfoCallback](../wiki/def.online_session_def#updateonlinesessioninfocallback)
- [DeleteOnlineSessionInfoCallback](../wiki/def.online_session_def#deleteonlinesessioninfocallback)
- [OnlineSessionChangedCallback](../wiki/def.online_session_def#onlinesessionchangedcallback)

## Type aliases

### QueryOnlineSessionInfoCallback

Ƭ **QueryOnlineSessionInfoCallback**: (`rescode`: `number`, `result`: [`SessionInfo`](../wiki/def.online_session_def.SessionInfo)) => `void`

#### Type declaration

▸ (`rescode`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | `number` |
| `result` | [`SessionInfo`](../wiki/def.online_session_def.SessionInfo) |

##### Returns

`void`

#### Defined in

[ts/def/online_session_def.ts:28](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/online_session_def.ts#L28)

___

### QueryOnlineSessionListCallback

Ƭ **QueryOnlineSessionListCallback**: (`result`: [`QuerySessionListResult`](../wiki/def.online_session_def.QuerySessionListResult)) => `void`

#### Type declaration

▸ (`result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `result` | [`QuerySessionListResult`](../wiki/def.online_session_def.QuerySessionListResult) |

##### Returns

`void`

#### Defined in

[ts/def/online_session_def.ts:29](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/online_session_def.ts#L29)

___

### UpdateOnlineSessionInfoCallback

Ƭ **UpdateOnlineSessionInfoCallback**: (`rescode`: `number`) => `void`

#### Type declaration

▸ (`rescode`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | `number` |

##### Returns

`void`

#### Defined in

[ts/def/online_session_def.ts:30](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/online_session_def.ts#L30)

___

### DeleteOnlineSessionInfoCallback

Ƭ **DeleteOnlineSessionInfoCallback**: (`rescode`: `number`) => `void`

#### Type declaration

▸ (`rescode`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | `number` |

##### Returns

`void`

#### Defined in

[ts/def/online_session_def.ts:31](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/online_session_def.ts#L31)

___

### OnlineSessionChangedCallback

Ƭ **OnlineSessionChangedCallback**: (`result`: [`SessionInfo`](../wiki/def.online_session_def.SessionInfo)) => `void`

#### Type declaration

▸ (`result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `result` | [`SessionInfo`](../wiki/def.online_session_def.SessionInfo) |

##### Returns

`void`

#### Defined in

[ts/def/online_session_def.ts:32](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/online_session_def.ts#L32)
