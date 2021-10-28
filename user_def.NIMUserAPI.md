# Interface: NIMUserAPI

[user_def](../wiki/user_def).NIMUserAPI

## Table of contents

### Methods

- [GetBlacklist](../wiki/user_def.NIMUserAPI#getblacklist)
- [GetMutelist](../wiki/user_def.NIMUserAPI#getmutelist)
- [GetUserNameCard](../wiki/user_def.NIMUserAPI#getusernamecard)
- [GetUserNameCardOnline](../wiki/user_def.NIMUserAPI#getusernamecardonline)
- [QueryUserListByKeyword](../wiki/user_def.NIMUserAPI#queryuserlistbykeyword)
- [RegSpecialRelationshipChangedCb](../wiki/user_def.NIMUserAPI#regspecialrelationshipchangedcb)
- [RegUserNameCardChangedCb](../wiki/user_def.NIMUserAPI#regusernamecardchangedcb)
- [SetBlack](../wiki/user_def.NIMUserAPI#setblack)
- [SetMute](../wiki/user_def.NIMUserAPI#setmute)
- [UpdateMyUserNameCard](../wiki/user_def.NIMUserAPI#updatemyusernamecard)
- [UpdatePushToken](../wiki/user_def.NIMUserAPI#updatepushtoken)

## Methods

### GetBlacklist

▸ **GetBlacklist**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMGetSpecialListCallback`](../wiki/user_def.NIMGetSpecialListCallback) |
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
| `cb` | [`NIMGetSpecialListCallback`](../wiki/user_def.NIMGetSpecialListCallback) |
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
| `cb` | [`NIMGetUserNameCardCallback`](../wiki/user_def.NIMGetUserNameCardCallback) |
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
| `cb` | [`NIMGetUserNameCardCallback`](../wiki/user_def.NIMGetUserNameCardCallback) |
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
| `cb` | [`NIMGetUserNameCardCallback`](../wiki/user_def.NIMGetUserNameCardCallback) |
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
| `cb` | [`NIMSpecialRelationshipChangedCallback`](../wiki/user_def.NIMSpecialRelationshipChangedCallback) |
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
| `cb` | [`NIMUserNameCardChangedCallback`](../wiki/user_def.NIMUserNameCardChangedCallback) |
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
| `cb` | [`NIMSetRelationCallback`](../wiki/user_def.NIMSetRelationCallback) |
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
| `cb` | [`NIMSetRelationCallback`](../wiki/user_def.NIMSetRelationCallback) |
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
| `nameCard` | [`NIMUserNameCard`](../wiki/user_def.NIMUserNameCard) |
| `cb` | [`NIMUpdateMyUserNameCardCallback`](../wiki/user_def.NIMUpdateMyUserNameCardCallback) |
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
| `type` | [`NINPushType`](../wiki/user_def.NINPushType) |

#### Returns

`void`

#### Defined in

[ts/api/user_def.ts:98](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/user_def.ts#L98)
