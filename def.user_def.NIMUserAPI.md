# Interface: NIMUserAPI

[def/user_def](../wiki/def.user_def).NIMUserAPI

## Table of contents

### Methods

- [InitEventHandlers](../wiki/def.user_def.NIMUserAPI#initeventhandlers)
- [SetBlack](../wiki/def.user_def.NIMUserAPI#setblack)
- [SetMute](../wiki/def.user_def.NIMUserAPI#setmute)
- [GetMutelist](../wiki/def.user_def.NIMUserAPI#getmutelist)
- [GetBlacklist](../wiki/def.user_def.NIMUserAPI#getblacklist)
- [GetUserNameCard](../wiki/def.user_def.NIMUserAPI#getusernamecard)
- [GetUserNameCardOnline](../wiki/def.user_def.NIMUserAPI#getusernamecardonline)
- [UpdateMyUserNameCard](../wiki/def.user_def.NIMUserAPI#updatemyusernamecard)
- [QueryUserListByKeyword](../wiki/def.user_def.NIMUserAPI#queryuserlistbykeyword)
- [UpdatePushToken](../wiki/def.user_def.NIMUserAPI#updatepushtoken)

## Methods

### InitEventHandlers

▸ **InitEventHandlers**(): `void`

#### Returns

`void`

#### Defined in

[ts/def/user_def.ts:55](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/user_def.ts#L55)

___

### SetBlack

▸ **SetBlack**(`accid`, `setBlack`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accid` | `string` |
| `setBlack` | `boolean` |
| `cb` | [`SetRelationCallback`](../wiki/def.user_def#setrelationcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/user_def.ts:57](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/user_def.ts#L57)

___

### SetMute

▸ **SetMute**(`accid`, `set_mute`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accid` | `string` |
| `set_mute` | `boolean` |
| `cb` | [`SetRelationCallback`](../wiki/def.user_def#setrelationcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/user_def.ts:59](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/user_def.ts#L59)

___

### GetMutelist

▸ **GetMutelist**(`cb`, `jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`GetSpecialListCallback`](../wiki/def.user_def#getspeciallistcallback) |
| `jsonExtension` | `string` |

#### Returns

`void`

#### Defined in

[ts/def/user_def.ts:61](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/user_def.ts#L61)

___

### GetBlacklist

▸ **GetBlacklist**(`cb`, `jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`GetSpecialListCallback`](../wiki/def.user_def#getspeciallistcallback) |
| `jsonExtension` | `string` |

#### Returns

`void`

#### Defined in

[ts/def/user_def.ts:63](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/user_def.ts#L63)

___

### GetUserNameCard

▸ **GetUserNameCard**(`accids`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accids` | `string`[] |
| `cb` | [`GetUserNameCardCallback`](../wiki/def.user_def#getusernamecardcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/user_def.ts:65](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/user_def.ts#L65)

___

### GetUserNameCardOnline

▸ **GetUserNameCardOnline**(`accids`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accids` | `string`[] |
| `cb` | [`GetUserNameCardCallback`](../wiki/def.user_def#getusernamecardcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/user_def.ts:67](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/user_def.ts#L67)

___

### UpdateMyUserNameCard

▸ **UpdateMyUserNameCard**(`nameCard`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `nameCard` | [`UserNameCard`](../wiki/def.user_def.UserNameCard) |
| `cb` | [`UpdateMyUserNameCardCallback`](../wiki/def.user_def#updatemyusernamecardcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/user_def.ts:69](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/user_def.ts#L69)

___

### QueryUserListByKeyword

▸ **QueryUserListByKeyword**(`keyword`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `keyword` | `string` |
| `cb` | [`GetUserNameCardCallback`](../wiki/def.user_def#getusernamecardcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/user_def.ts:71](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/user_def.ts#L71)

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

[ts/def/user_def.ts:73](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/user_def.ts#L73)
