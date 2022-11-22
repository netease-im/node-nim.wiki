# Interface: NIMUserAPI

[nim_def/user_def](../wiki/nim_def.user_def).NIMUserAPI

## Table of contents

### Methods

- [InitEventHandlers](../wiki/nim_def.user_def.NIMUserAPI#initeventhandlers)
- [SetBlack](../wiki/nim_def.user_def.NIMUserAPI#setblack)
- [SetMute](../wiki/nim_def.user_def.NIMUserAPI#setmute)
- [GetMutelist](../wiki/nim_def.user_def.NIMUserAPI#getmutelist)
- [GetBlacklist](../wiki/nim_def.user_def.NIMUserAPI#getblacklist)
- [GetUserNameCard](../wiki/nim_def.user_def.NIMUserAPI#getusernamecard)
- [GetUserNameCardOnline](../wiki/nim_def.user_def.NIMUserAPI#getusernamecardonline)
- [UpdateMyUserNameCard](../wiki/nim_def.user_def.NIMUserAPI#updatemyusernamecard)
- [QueryUserListByKeyword](../wiki/nim_def.user_def.NIMUserAPI#queryuserlistbykeyword)
- [UpdatePushToken](../wiki/nim_def.user_def.NIMUserAPI#updatepushtoken)

## Methods

### InitEventHandlers

▸ **InitEventHandlers**(): `void`

#### Returns

`void`

#### Defined in

ts/nim_def/user_def.ts:57

___

### SetBlack

▸ **SetBlack**(`accid`, `setBlack`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accid` | `string` |
| `setBlack` | `boolean` |
| `cb` | ``null`` \| [`SetRelationCallback`](../wiki/nim_def.user_def#setrelationcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/user_def.ts:59

___

### SetMute

▸ **SetMute**(`accid`, `set_mute`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accid` | `string` |
| `set_mute` | `boolean` |
| `cb` | ``null`` \| [`SetRelationCallback`](../wiki/nim_def.user_def#setrelationcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/user_def.ts:61

___

### GetMutelist

▸ **GetMutelist**(`cb`, `jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | ``null`` \| [`GetSpecialListCallback`](../wiki/nim_def.user_def#getspeciallistcallback) |
| `jsonExtension` | `string` |

#### Returns

`void`

#### Defined in

ts/nim_def/user_def.ts:63

___

### GetBlacklist

▸ **GetBlacklist**(`cb`, `jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | ``null`` \| [`GetSpecialListCallback`](../wiki/nim_def.user_def#getspeciallistcallback) |
| `jsonExtension` | `string` |

#### Returns

`void`

#### Defined in

ts/nim_def/user_def.ts:65

___

### GetUserNameCard

▸ **GetUserNameCard**(`accids`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accids` | `string`[] |
| `cb` | ``null`` \| [`GetUserNameCardCallback`](../wiki/nim_def.user_def#getusernamecardcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/user_def.ts:67

___

### GetUserNameCardOnline

▸ **GetUserNameCardOnline**(`accids`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accids` | `string`[] |
| `cb` | ``null`` \| [`GetUserNameCardCallback`](../wiki/nim_def.user_def#getusernamecardcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/user_def.ts:69

___

### UpdateMyUserNameCard

▸ **UpdateMyUserNameCard**(`nameCard`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `nameCard` | [`UserNameCard`](../wiki/nim_def.user_def.UserNameCard) |
| `cb` | ``null`` \| [`UpdateMyUserNameCardCallback`](../wiki/nim_def.user_def#updatemyusernamecardcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/user_def.ts:71

___

### QueryUserListByKeyword

▸ **QueryUserListByKeyword**(`keyword`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `keyword` | `string` |
| `cb` | ``null`` \| [`GetUserNameCardCallback`](../wiki/nim_def.user_def#getusernamecardcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/user_def.ts:73

___

### UpdatePushToken

▸ **UpdatePushToken**(`cerName`, `token`, `type`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cerName` | `string` |
| `token` | `string` |
| `type` | [`NINPushType`](../wiki/nim_def.user_def.NINPushType) |

#### Returns

`void`

#### Defined in

ts/nim_def/user_def.ts:75
