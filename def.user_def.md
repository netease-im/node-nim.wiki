# Module: def/user\_def

## Table of contents

### Enumerations

- [NIMUserSpecialRelationshipChangeType](../wiki/def.user_def.NIMUserSpecialRelationshipChangeType)
- [NIMUserQueryType](../wiki/def.user_def.NIMUserQueryType)
- [NINPushType](../wiki/def.user_def.NINPushType)

### Interfaces

- [BlackMuteListInfo](../wiki/def.user_def.BlackMuteListInfo)
- [UserNameCard](../wiki/def.user_def.UserNameCard)
- [SpecialRelationshipChangeEvent](../wiki/def.user_def.SpecialRelationshipChangeEvent)
- [NIMUserAPI](../wiki/def.user_def.NIMUserAPI)

### Type aliases

- [SpecialRelationshipChangedCallback](../wiki/def.user_def#specialrelationshipchangedcallback)
- [UserNameCardChangedCallback](../wiki/def.user_def#usernamecardchangedcallback)
- [SetRelationCallback](../wiki/def.user_def#setrelationcallback)
- [GetSpecialListCallback](../wiki/def.user_def#getspeciallistcallback)
- [GetUserNameCardCallback](../wiki/def.user_def#getusernamecardcallback)
- [UpdateMyUserNameCardCallback](../wiki/def.user_def#updatemyusernamecardcallback)

## Type aliases

### SpecialRelationshipChangedCallback

Ƭ **SpecialRelationshipChangedCallback**: (`result`: [`SpecialRelationshipChangeEvent`](../wiki/def.user_def.SpecialRelationshipChangeEvent)) => `void`

#### Type declaration

▸ (`result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `result` | [`SpecialRelationshipChangeEvent`](../wiki/def.user_def.SpecialRelationshipChangeEvent) |

##### Returns

`void`

#### Defined in

[ts/def/user_def.ts:47](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/user_def.ts#L47)

___

### UserNameCardChangedCallback

Ƭ **UserNameCardChangedCallback**: (`result`: [`UserNameCard`](../wiki/def.user_def.UserNameCard)[]) => `void`

#### Type declaration

▸ (`result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `result` | [`UserNameCard`](../wiki/def.user_def.UserNameCard)[] |

##### Returns

`void`

#### Defined in

[ts/def/user_def.ts:48](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/user_def.ts#L48)

___

### SetRelationCallback

Ƭ **SetRelationCallback**: (`rescode`: `number`, `accid`: `string`, `setOpt`: `boolean`) => `void`

#### Type declaration

▸ (`rescode`, `accid`, `setOpt`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | `number` |
| `accid` | `string` |
| `setOpt` | `boolean` |

##### Returns

`void`

#### Defined in

[ts/def/user_def.ts:49](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/user_def.ts#L49)

___

### GetSpecialListCallback

Ƭ **GetSpecialListCallback**: (`rescode`: `number`, `result`: [`BlackMuteListInfo`](../wiki/def.user_def.BlackMuteListInfo)[]) => `void`

#### Type declaration

▸ (`rescode`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | `number` |
| `result` | [`BlackMuteListInfo`](../wiki/def.user_def.BlackMuteListInfo)[] |

##### Returns

`void`

#### Defined in

[ts/def/user_def.ts:50](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/user_def.ts#L50)

___

### GetUserNameCardCallback

Ƭ **GetUserNameCardCallback**: (`result`: [`UserNameCard`](../wiki/def.user_def.UserNameCard)[]) => `void`

#### Type declaration

▸ (`result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `result` | [`UserNameCard`](../wiki/def.user_def.UserNameCard)[] |

##### Returns

`void`

#### Defined in

[ts/def/user_def.ts:51](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/user_def.ts#L51)

___

### UpdateMyUserNameCardCallback

Ƭ **UpdateMyUserNameCardCallback**: (`rescode`: `number`) => `void`

#### Type declaration

▸ (`rescode`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | `number` |

##### Returns

`void`

#### Defined in

[ts/def/user_def.ts:52](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/user_def.ts#L52)
