# Interface: NIMUserAPI

[def/user_def](../wiki/def.user_def).NIMUserAPI

## Table of contents

### Methods

- [GetBlacklist](../wiki/def.user_def.NIMUserAPI#getblacklist)
- [GetMutelist](../wiki/def.user_def.NIMUserAPI#getmutelist)
- [GetUserNameCard](../wiki/def.user_def.NIMUserAPI#getusernamecard)
- [GetUserNameCardOnline](../wiki/def.user_def.NIMUserAPI#getusernamecardonline)
- [QueryUserListByKeyword](../wiki/def.user_def.NIMUserAPI#queryuserlistbykeyword)
- [RegSpecialRelationshipChangedCb](../wiki/def.user_def.NIMUserAPI#regspecialrelationshipchangedcb)
- [RegUserNameCardChangedCb](../wiki/def.user_def.NIMUserAPI#regusernamecardchangedcb)
- [SetBlack](../wiki/def.user_def.NIMUserAPI#setblack)
- [SetMute](../wiki/def.user_def.NIMUserAPI#setmute)
- [UpdateMyUserNameCard](../wiki/def.user_def.NIMUserAPI#updatemyusernamecard)
- [UpdatePushToken](../wiki/def.user_def.NIMUserAPI#updatepushtoken)

## Methods

### GetBlacklist

▸ **GetBlacklist**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMGetSpecialListCallback`](../wiki/def.user_def.NIMGetSpecialListCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/user_def.ts:88

___

### GetMutelist

▸ **GetMutelist**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMGetSpecialListCallback`](../wiki/def.user_def.NIMGetSpecialListCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/user_def.ts:86

___

### GetUserNameCard

▸ **GetUserNameCard**(`accids`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accids` | `string`[] |
| `cb` | [`NIMGetUserNameCardCallback`](../wiki/def.user_def.NIMGetUserNameCardCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/user_def.ts:90

___

### GetUserNameCardOnline

▸ **GetUserNameCardOnline**(`accids`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accids` | `string`[] |
| `cb` | [`NIMGetUserNameCardCallback`](../wiki/def.user_def.NIMGetUserNameCardCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/user_def.ts:92

___

### QueryUserListByKeyword

▸ **QueryUserListByKeyword**(`keyword`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `keyword` | `string` |
| `cb` | [`NIMGetUserNameCardCallback`](../wiki/def.user_def.NIMGetUserNameCardCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/user_def.ts:96

___

### RegSpecialRelationshipChangedCb

▸ **RegSpecialRelationshipChangedCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMSpecialRelationshipChangedCallback`](../wiki/def.user_def.NIMSpecialRelationshipChangedCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/user_def.ts:78

___

### RegUserNameCardChangedCb

▸ **RegUserNameCardChangedCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMUserNameCardChangedCallback`](../wiki/def.user_def.NIMUserNameCardChangedCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/user_def.ts:80

___

### SetBlack

▸ **SetBlack**(`accid`, `setBlack`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accid` | `string` |
| `setBlack` | `boolean` |
| `cb` | [`NIMSetRelationCallback`](../wiki/def.user_def.NIMSetRelationCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/user_def.ts:82

___

### SetMute

▸ **SetMute**(`accid`, `set_mute`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accid` | `string` |
| `set_mute` | `boolean` |
| `cb` | [`NIMSetRelationCallback`](../wiki/def.user_def.NIMSetRelationCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/user_def.ts:84

___

### UpdateMyUserNameCard

▸ **UpdateMyUserNameCard**(`nameCard`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `nameCard` | [`NIMUserNameCard`](../wiki/def.user_def.NIMUserNameCard) |
| `cb` | [`NIMUpdateMyUserNameCardCallback`](../wiki/def.user_def.NIMUpdateMyUserNameCardCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/user_def.ts:94

___

### UpdatePushToken

▸ **UpdatePushToken**(`cerName`, `token`, `type`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cerName` | `string` |
| `token` | `string` |
| `type` | [`NINPushType`](../wiki/def.user_def.NINPushType) |

#### Returns

`void`

#### Defined in

ts/def/user_def.ts:98
