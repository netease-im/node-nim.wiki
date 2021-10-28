# Interface: NIMUserAPI

## Table of contents

### Methods

- [GetBlacklist](../wiki/NIMUserAPI#getblacklist)
- [GetMutelist](../wiki/NIMUserAPI#getmutelist)
- [GetUserNameCard](../wiki/NIMUserAPI#getusernamecard)
- [GetUserNameCardOnline](../wiki/NIMUserAPI#getusernamecardonline)
- [QueryUserListByKeyword](../wiki/NIMUserAPI#queryuserlistbykeyword)
- [RegSpecialRelationshipChangedCb](../wiki/NIMUserAPI#regspecialrelationshipchangedcb)
- [RegUserNameCardChangedCb](../wiki/NIMUserAPI#regusernamecardchangedcb)
- [SetBlack](../wiki/NIMUserAPI#setblack)
- [SetMute](../wiki/NIMUserAPI#setmute)
- [UpdateMyUserNameCard](../wiki/NIMUserAPI#updatemyusernamecard)
- [UpdatePushToken](../wiki/NIMUserAPI#updatepushtoken)

## Methods

### GetBlacklist

▸ **GetBlacklist**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMGetSpecialListCallback`](../wiki/NIMGetSpecialListCallback) |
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
| `cb` | [`NIMGetSpecialListCallback`](../wiki/NIMGetSpecialListCallback) |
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
| `cb` | [`NIMGetUserNameCardCallback`](../wiki/NIMGetUserNameCardCallback) |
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
| `cb` | [`NIMGetUserNameCardCallback`](../wiki/NIMGetUserNameCardCallback) |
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
| `cb` | [`NIMGetUserNameCardCallback`](../wiki/NIMGetUserNameCardCallback) |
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
| `cb` | [`NIMSpecialRelationshipChangedCallback`](../wiki/NIMSpecialRelationshipChangedCallback) |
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
| `cb` | [`NIMUserNameCardChangedCallback`](../wiki/NIMUserNameCardChangedCallback) |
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
| `cb` | [`NIMSetRelationCallback`](../wiki/NIMSetRelationCallback) |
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
| `cb` | [`NIMSetRelationCallback`](../wiki/NIMSetRelationCallback) |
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
| `nameCard` | [`NIMUserNameCard`](../wiki/NIMUserNameCard) |
| `cb` | [`NIMUpdateMyUserNameCardCallback`](../wiki/NIMUpdateMyUserNameCardCallback) |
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
| `type` | [`NINPushType`](../wiki/NINPushType) |

#### Returns

`void`

#### Defined in

ts/def/user_def.ts:98
