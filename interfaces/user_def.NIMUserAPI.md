[node-nim](../README.md) / [Exports](../modules.md) / [user\_def](../modules/user_def.md) / NIMUserAPI

# Interface: NIMUserAPI

[user_def](../modules/user_def.md).NIMUserAPI

## Table of contents

### Methods

- [GetBlacklist](user_def.NIMUserAPI.md#getblacklist)
- [GetMutelist](user_def.NIMUserAPI.md#getmutelist)
- [GetUserNameCard](user_def.NIMUserAPI.md#getusernamecard)
- [GetUserNameCardOnline](user_def.NIMUserAPI.md#getusernamecardonline)
- [QueryUserListByKeyword](user_def.NIMUserAPI.md#queryuserlistbykeyword)
- [RegSpecialRelationshipChangedCb](user_def.NIMUserAPI.md#regspecialrelationshipchangedcb)
- [RegUserNameCardChangedCb](user_def.NIMUserAPI.md#regusernamecardchangedcb)
- [SetBlack](user_def.NIMUserAPI.md#setblack)
- [SetMute](user_def.NIMUserAPI.md#setmute)
- [UpdateMyUserNameCard](user_def.NIMUserAPI.md#updatemyusernamecard)
- [UpdatePushToken](user_def.NIMUserAPI.md#updatepushtoken)

## Methods

### GetBlacklist

▸ **GetBlacklist**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMGetSpecialListCallback`](user_def.NIMGetSpecialListCallback.md) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/user_def.ts:88](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/user_def.ts#L88)

___

### GetMutelist

▸ **GetMutelist**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMGetSpecialListCallback`](user_def.NIMGetSpecialListCallback.md) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/user_def.ts:86](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/user_def.ts#L86)

___

### GetUserNameCard

▸ **GetUserNameCard**(`accids`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accids` | `string`[] |
| `cb` | [`NIMGetUserNameCardCallback`](user_def.NIMGetUserNameCardCallback.md) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/user_def.ts:90](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/user_def.ts#L90)

___

### GetUserNameCardOnline

▸ **GetUserNameCardOnline**(`accids`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accids` | `string`[] |
| `cb` | [`NIMGetUserNameCardCallback`](user_def.NIMGetUserNameCardCallback.md) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/user_def.ts:92](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/user_def.ts#L92)

___

### QueryUserListByKeyword

▸ **QueryUserListByKeyword**(`keyword`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `keyword` | `string` |
| `cb` | [`NIMGetUserNameCardCallback`](user_def.NIMGetUserNameCardCallback.md) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/user_def.ts:96](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/user_def.ts#L96)

___

### RegSpecialRelationshipChangedCb

▸ **RegSpecialRelationshipChangedCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMSpecialRelationshipChangedCallback`](user_def.NIMSpecialRelationshipChangedCallback.md) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/user_def.ts:78](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/user_def.ts#L78)

___

### RegUserNameCardChangedCb

▸ **RegUserNameCardChangedCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMUserNameCardChangedCallback`](user_def.NIMUserNameCardChangedCallback.md) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/user_def.ts:80](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/user_def.ts#L80)

___

### SetBlack

▸ **SetBlack**(`accid`, `setBlack`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accid` | `string` |
| `setBlack` | `boolean` |
| `cb` | [`NIMSetRelationCallback`](user_def.NIMSetRelationCallback.md) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/user_def.ts:82](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/user_def.ts#L82)

___

### SetMute

▸ **SetMute**(`accid`, `set_mute`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accid` | `string` |
| `set_mute` | `boolean` |
| `cb` | [`NIMSetRelationCallback`](user_def.NIMSetRelationCallback.md) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/user_def.ts:84](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/user_def.ts#L84)

___

### UpdateMyUserNameCard

▸ **UpdateMyUserNameCard**(`nameCard`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `nameCard` | [`NIMUserNameCard`](user_def.NIMUserNameCard.md) |
| `cb` | [`NIMUpdateMyUserNameCardCallback`](user_def.NIMUpdateMyUserNameCardCallback.md) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/user_def.ts:94](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/user_def.ts#L94)

___

### UpdatePushToken

▸ **UpdatePushToken**(`cerName`, `token`, `type`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cerName` | `string` |
| `token` | `string` |
| `type` | [`NINPushType`](../enums/user_def.NINPushType.md) |

#### Returns

`void`

#### Defined in

[ts/api/user_def.ts:98](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/user_def.ts#L98)
