# Module: nim\_def/user\_def

## Table of contents

### Enumerations

- [NIMUserSpecialRelationshipChangeType](../wiki/nim_def.user_def.NIMUserSpecialRelationshipChangeType)
- [NIMUserQueryType](../wiki/nim_def.user_def.NIMUserQueryType)
- [NINPushType](../wiki/nim_def.user_def.NINPushType)

### Interfaces

- [BlackMuteListInfo](../wiki/nim_def.user_def.BlackMuteListInfo)
- [UserNameCard](../wiki/nim_def.user_def.UserNameCard)
- [SpecialRelationshipChangeEvent](../wiki/nim_def.user_def.SpecialRelationshipChangeEvent)
- [NIMUserAPI](../wiki/nim_def.user_def.NIMUserAPI)

### Type Aliases

- [SpecialRelationshipChangedCallback](../wiki/nim_def.user_def#specialrelationshipchangedcallback)
- [UserNameCardChangedCallback](../wiki/nim_def.user_def#usernamecardchangedcallback)
- [SetRelationCallback](../wiki/nim_def.user_def#setrelationcallback)
- [GetSpecialListCallback](../wiki/nim_def.user_def#getspeciallistcallback)
- [GetUserNameCardCallback](../wiki/nim_def.user_def#getusernamecardcallback)
- [UpdateMyUserNameCardCallback](../wiki/nim_def.user_def#updatemyusernamecardcallback)

## Type Aliases

### SpecialRelationshipChangedCallback

Ƭ **SpecialRelationshipChangedCallback**: (`result`: [`SpecialRelationshipChangeEvent`](../wiki/nim_def.user_def.SpecialRelationshipChangeEvent)) => `void`

#### Type declaration

▸ (`result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `result` | [`SpecialRelationshipChangeEvent`](../wiki/nim_def.user_def.SpecialRelationshipChangeEvent) |

##### Returns

`void`

#### Defined in

[ts/nim_def/user_def.ts:49](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/user_def.ts#L49)

___

### UserNameCardChangedCallback

Ƭ **UserNameCardChangedCallback**: (`result`: [`UserNameCard`](../wiki/nim_def.user_def.UserNameCard)[]) => `void`

#### Type declaration

▸ (`result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `result` | [`UserNameCard`](../wiki/nim_def.user_def.UserNameCard)[] |

##### Returns

`void`

#### Defined in

[ts/nim_def/user_def.ts:50](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/user_def.ts#L50)

___

### SetRelationCallback

Ƭ **SetRelationCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `accid`: `string`, `setOpt`: `boolean`) => `void`

#### Type declaration

▸ (`rescode`, `accid`, `setOpt`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `accid` | `string` |
| `setOpt` | `boolean` |

##### Returns

`void`

#### Defined in

[ts/nim_def/user_def.ts:51](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/user_def.ts#L51)

___

### GetSpecialListCallback

Ƭ **GetSpecialListCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `result`: [`BlackMuteListInfo`](../wiki/nim_def.user_def.BlackMuteListInfo)[]) => `void`

#### Type declaration

▸ (`rescode`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `result` | [`BlackMuteListInfo`](../wiki/nim_def.user_def.BlackMuteListInfo)[] |

##### Returns

`void`

#### Defined in

[ts/nim_def/user_def.ts:52](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/user_def.ts#L52)

___

### GetUserNameCardCallback

Ƭ **GetUserNameCardCallback**: (`result`: [`UserNameCard`](../wiki/nim_def.user_def.UserNameCard)[]) => `void`

#### Type declaration

▸ (`result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `result` | [`UserNameCard`](../wiki/nim_def.user_def.UserNameCard)[] |

##### Returns

`void`

#### Defined in

[ts/nim_def/user_def.ts:53](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/user_def.ts#L53)

___

### UpdateMyUserNameCardCallback

Ƭ **UpdateMyUserNameCardCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)) => `void`

#### Type declaration

▸ (`rescode`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |

##### Returns

`void`

#### Defined in

[ts/nim_def/user_def.ts:54](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/user_def.ts#L54)
