# Module: nim\_def/online\_session\_def

## Table of contents

### Interfaces

- [SessionInfo](../wiki/nim_def.online_session_def.SessionInfo)
- [QuerySessionListResult](../wiki/nim_def.online_session_def.QuerySessionListResult)
- [DeleteSessionItem](../wiki/nim_def.online_session_def.DeleteSessionItem)
- [DeleteSessionParam](../wiki/nim_def.online_session_def.DeleteSessionParam)
- [NIMOnlineSessionAPI](../wiki/nim_def.online_session_def.NIMOnlineSessionAPI)

### Type Aliases

- [QueryOnlineSessionInfoCallback](../wiki/nim_def.online_session_def#queryonlinesessioninfocallback)
- [QueryOnlineSessionListCallback](../wiki/nim_def.online_session_def#queryonlinesessionlistcallback)
- [UpdateOnlineSessionInfoCallback](../wiki/nim_def.online_session_def#updateonlinesessioninfocallback)
- [DeleteOnlineSessionInfoCallback](../wiki/nim_def.online_session_def#deleteonlinesessioninfocallback)
- [OnlineSessionChangedCallback](../wiki/nim_def.online_session_def#onlinesessionchangedcallback)

## Type Aliases

### QueryOnlineSessionInfoCallback

Ƭ **QueryOnlineSessionInfoCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `result`: [`SessionInfo`](../wiki/nim_def.online_session_def.SessionInfo)) => `void`

#### Type declaration

▸ (`rescode`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `result` | [`SessionInfo`](../wiki/nim_def.online_session_def.SessionInfo) |

##### Returns

`void`

#### Defined in

[ts/nim_def/online_session_def.ts:28](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/online_session_def.ts#L28)

___

### QueryOnlineSessionListCallback

Ƭ **QueryOnlineSessionListCallback**: (`result`: [`QuerySessionListResult`](../wiki/nim_def.online_session_def.QuerySessionListResult)) => `void`

#### Type declaration

▸ (`result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `result` | [`QuerySessionListResult`](../wiki/nim_def.online_session_def.QuerySessionListResult) |

##### Returns

`void`

#### Defined in

[ts/nim_def/online_session_def.ts:29](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/online_session_def.ts#L29)

___

### UpdateOnlineSessionInfoCallback

Ƭ **UpdateOnlineSessionInfoCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)) => `void`

#### Type declaration

▸ (`rescode`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |

##### Returns

`void`

#### Defined in

[ts/nim_def/online_session_def.ts:30](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/online_session_def.ts#L30)

___

### DeleteOnlineSessionInfoCallback

Ƭ **DeleteOnlineSessionInfoCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)) => `void`

#### Type declaration

▸ (`rescode`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |

##### Returns

`void`

#### Defined in

[ts/nim_def/online_session_def.ts:31](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/online_session_def.ts#L31)

___

### OnlineSessionChangedCallback

Ƭ **OnlineSessionChangedCallback**: (`result`: [`SessionInfo`](../wiki/nim_def.online_session_def.SessionInfo)) => `void`

#### Type declaration

▸ (`result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `result` | [`SessionInfo`](../wiki/nim_def.online_session_def.SessionInfo) |

##### Returns

`void`

#### Defined in

[ts/nim_def/online_session_def.ts:32](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/online_session_def.ts#L32)
