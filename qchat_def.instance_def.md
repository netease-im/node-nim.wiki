# Module: qchat\_def/instance\_def

## Table of contents

### Interfaces

- [QChatCustomTokenResp](../wiki/qchat_def.instance_def.QChatCustomTokenResp)
- [QChatLoginClientInfo](../wiki/qchat_def.instance_def.QChatLoginClientInfo)
- [QChatKickedResp](../wiki/qchat_def.instance_def.QChatKickedResp)
- [QChatLoginStatusResp](../wiki/qchat_def.instance_def.QChatLoginStatusResp)
- [QChatMultispotLoginResp](../wiki/qchat_def.instance_def.QChatMultispotLoginResp)
- [QChatLoginResp](../wiki/qchat_def.instance_def.QChatLoginResp)
- [QChatLogoutResp](../wiki/qchat_def.instance_def.QChatLogoutResp)
- [QChatKickResp](../wiki/qchat_def.instance_def.QChatKickResp)
- [QChatSDKLogResp](../wiki/qchat_def.instance_def.QChatSDKLogResp)
- [QChatGetRTCTokenResp](../wiki/qchat_def.instance_def.QChatGetRTCTokenResp)
- [QChatEncryptionConfiguration](../wiki/qchat_def.instance_def.QChatEncryptionConfiguration)
- [QChatFCSConfiguration](../wiki/qchat_def.instance_def.QChatFCSConfiguration)
- [QChatMessageCacheConfiguration](../wiki/qchat_def.instance_def.QChatMessageCacheConfiguration)
- [QChatInitParam](../wiki/qchat_def.instance_def.QChatInitParam)
- [QChatCleanupParam](../wiki/qchat_def.instance_def.QChatCleanupParam)
- [QChatLoginParam](../wiki/qchat_def.instance_def.QChatLoginParam)
- [QChatLogoutParam](../wiki/qchat_def.instance_def.QChatLogoutParam)
- [QChatKickParam](../wiki/qchat_def.instance_def.QChatKickParam)
- [QChatGetRTCTokenParam](../wiki/qchat_def.instance_def.QChatGetRTCTokenParam)

### Type Aliases

- [CustomTokenCallback](../wiki/qchat_def.instance_def#customtokencallback)
- [KickedCallback](../wiki/qchat_def.instance_def#kickedcallback)
- [LoginStatusCallback](../wiki/qchat_def.instance_def#loginstatuscallback)
- [MultispotLoginCallback](../wiki/qchat_def.instance_def#multispotlogincallback)
- [SDKLogCallback](../wiki/qchat_def.instance_def#sdklogcallback)
- [QChatLoginCallback](../wiki/qchat_def.instance_def#qchatlogincallback)
- [QChatLogoutCallback](../wiki/qchat_def.instance_def#qchatlogoutcallback)
- [KickCallback](../wiki/qchat_def.instance_def#kickcallback)
- [GetRTCTokenCallback](../wiki/qchat_def.instance_def#getrtctokencallback)

## Type Aliases

### CustomTokenCallback

Ƭ **CustomTokenCallback**: (`resp`: [`QChatCustomTokenResp`](../wiki/qchat_def.instance_def.QChatCustomTokenResp)) => [`QChatCustomTokenResp`](../wiki/qchat_def.instance_def.QChatCustomTokenResp)

#### Type declaration

▸ (`resp`): [`QChatCustomTokenResp`](../wiki/qchat_def.instance_def.QChatCustomTokenResp)

获取自定义token回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatCustomTokenResp`](../wiki/qchat_def.instance_def.QChatCustomTokenResp) |

##### Returns

[`QChatCustomTokenResp`](../wiki/qchat_def.instance_def.QChatCustomTokenResp)

#### Defined in

[ts/qchat_def/instance_def.ts:113](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/instance_def.ts#L113)

___

### KickedCallback

Ƭ **KickedCallback**: (`resp`: [`QChatKickedResp`](../wiki/qchat_def.instance_def.QChatKickedResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

被踢回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatKickedResp`](../wiki/qchat_def.instance_def.QChatKickedResp) |

##### Returns

`void`

#### Defined in

[ts/qchat_def/instance_def.ts:115](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/instance_def.ts#L115)

___

### LoginStatusCallback

Ƭ **LoginStatusCallback**: (`resp`: [`QChatLoginStatusResp`](../wiki/qchat_def.instance_def.QChatLoginStatusResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

登录状态回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatLoginStatusResp`](../wiki/qchat_def.instance_def.QChatLoginStatusResp) |

##### Returns

`void`

#### Defined in

[ts/qchat_def/instance_def.ts:117](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/instance_def.ts#L117)

___

### MultispotLoginCallback

Ƭ **MultispotLoginCallback**: (`resp`: [`QChatMultispotLoginResp`](../wiki/qchat_def.instance_def.QChatMultispotLoginResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

多点登录回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatMultispotLoginResp`](../wiki/qchat_def.instance_def.QChatMultispotLoginResp) |

##### Returns

`void`

#### Defined in

[ts/qchat_def/instance_def.ts:119](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/instance_def.ts#L119)

___

### SDKLogCallback

Ƭ **SDKLogCallback**: (`resp`: [`QChatSDKLogResp`](../wiki/qchat_def.instance_def.QChatSDKLogResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

SDK系统日志回调模板

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatSDKLogResp`](../wiki/qchat_def.instance_def.QChatSDKLogResp) |

##### Returns

`void`

#### Defined in

[ts/qchat_def/instance_def.ts:121](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/instance_def.ts#L121)

___

### QChatLoginCallback

Ƭ **QChatLoginCallback**: (`resp`: [`QChatLoginResp`](../wiki/qchat_def.instance_def.QChatLoginResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

登录回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatLoginResp`](../wiki/qchat_def.instance_def.QChatLoginResp) |

##### Returns

`void`

#### Defined in

[ts/qchat_def/instance_def.ts:123](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/instance_def.ts#L123)

___

### QChatLogoutCallback

Ƭ **QChatLogoutCallback**: (`resp`: [`QChatLogoutResp`](../wiki/qchat_def.instance_def.QChatLogoutResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

登出回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatLogoutResp`](../wiki/qchat_def.instance_def.QChatLogoutResp) |

##### Returns

`void`

#### Defined in

[ts/qchat_def/instance_def.ts:125](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/instance_def.ts#L125)

___

### KickCallback

Ƭ **KickCallback**: (`resp`: [`QChatKickResp`](../wiki/qchat_def.instance_def.QChatKickResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

踢掉自己其他端回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatKickResp`](../wiki/qchat_def.instance_def.QChatKickResp) |

##### Returns

`void`

#### Defined in

[ts/qchat_def/instance_def.ts:127](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/instance_def.ts#L127)

___

### GetRTCTokenCallback

Ƭ **GetRTCTokenCallback**: (`resp`: [`QChatGetRTCTokenResp`](../wiki/qchat_def.instance_def.QChatGetRTCTokenResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

获取RTC频道token回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatGetRTCTokenResp`](../wiki/qchat_def.instance_def.QChatGetRTCTokenResp) |

##### Returns

`void`

#### Defined in

[ts/qchat_def/instance_def.ts:129](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/instance_def.ts#L129)
