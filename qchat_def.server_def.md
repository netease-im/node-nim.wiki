# Module: qchat\_def/server\_def

## Table of contents

### Interfaces

- [QChatServerCreateResp](../wiki/qchat_def.server_def.QChatServerCreateResp)
- [QChatServerGetServersResp](../wiki/qchat_def.server_def.QChatServerGetServersResp)
- [QChatServerGetServersPageResp](../wiki/qchat_def.server_def.QChatServerGetServersPageResp)
- [QChatServerInviteResp](../wiki/qchat_def.server_def.QChatServerInviteResp)
- [QChatServerApplyResp](../wiki/qchat_def.server_def.QChatServerApplyResp)
- [QChatServerGetMembersResp](../wiki/qchat_def.server_def.QChatServerGetMembersResp)
- [QChatServerGetMembersPageResp](../wiki/qchat_def.server_def.QChatServerGetMembersPageResp)
- [QChatServerSubscribeResp](../wiki/qchat_def.server_def.QChatServerSubscribeResp)
- [QChatMemberBanInfo](../wiki/qchat_def.server_def.QChatMemberBanInfo)
- [QChatServerGetBannedMembersPageResp](../wiki/qchat_def.server_def.QChatServerGetBannedMembersPageResp)
- [NIMQChatServerUnreadInfo](../wiki/qchat_def.server_def.NIMQChatServerUnreadInfo)
- [QChatServerUnreadResp](../wiki/qchat_def.server_def.QChatServerUnreadResp)
- [QChatServerGenerateInviteCodeResp](../wiki/qchat_def.server_def.QChatServerGenerateInviteCodeResp)
- [QChatServerGetInviteApplyRecordOfServerResp](../wiki/qchat_def.server_def.QChatServerGetInviteApplyRecordOfServerResp)
- [QChatServerCreateParam](../wiki/qchat_def.server_def.QChatServerCreateParam)
- [QChatServerDeleteParam](../wiki/qchat_def.server_def.QChatServerDeleteParam)
- [QChatServerUpdateParam](../wiki/qchat_def.server_def.QChatServerUpdateParam)
- [QChatServerGetServersParam](../wiki/qchat_def.server_def.QChatServerGetServersParam)
- [QChatServerGetServersPageParam](../wiki/qchat_def.server_def.QChatServerGetServersPageParam)
- [QChatServerInviteParam](../wiki/qchat_def.server_def.QChatServerInviteParam)
- [QChatServerAcceptInviteParam](../wiki/qchat_def.server_def.QChatServerAcceptInviteParam)
- [QChatServerRejectInviteParam](../wiki/qchat_def.server_def.QChatServerRejectInviteParam)
- [QChatServerApplyParam](../wiki/qchat_def.server_def.QChatServerApplyParam)
- [QChatServerAcceptApplyParam](../wiki/qchat_def.server_def.QChatServerAcceptApplyParam)
- [QChatServerRejectApplyParam](../wiki/qchat_def.server_def.QChatServerRejectApplyParam)
- [QChatServerKickParam](../wiki/qchat_def.server_def.QChatServerKickParam)
- [QChatServerLeaveParam](../wiki/qchat_def.server_def.QChatServerLeaveParam)
- [QChatServerUpdateMemberInfoParam](../wiki/qchat_def.server_def.QChatServerUpdateMemberInfoParam)
- [QChatServerAccidPair](../wiki/qchat_def.server_def.QChatServerAccidPair)
- [QChatServerGetMembersParam](../wiki/qchat_def.server_def.QChatServerGetMembersParam)
- [QChatServerGetMembersPageParam](../wiki/qchat_def.server_def.QChatServerGetMembersPageParam)
- [QChatServerSubscribeParam](../wiki/qchat_def.server_def.QChatServerSubscribeParam)
- [QChatServerBanMemberParam](../wiki/qchat_def.server_def.QChatServerBanMemberParam)
- [QChatServerUnbanMemberParam](../wiki/qchat_def.server_def.QChatServerUnbanMemberParam)
- [QChatServerGetBannedMembersPageParam](../wiki/qchat_def.server_def.QChatServerGetBannedMembersPageParam)
- [QChatServerSearchPageParam](../wiki/qchat_def.server_def.QChatServerSearchPageParam)
- [QChatServerMemberSearchParam](../wiki/qchat_def.server_def.QChatServerMemberSearchParam)
- [QChatServerGenerateInviteCodeParam](../wiki/qchat_def.server_def.QChatServerGenerateInviteCodeParam)
- [QChatServerJoinByInviteCodeParam](../wiki/qchat_def.server_def.QChatServerJoinByInviteCodeParam)
- [QChatServerGetInviteApplyRecordOfServerParam](../wiki/qchat_def.server_def.QChatServerGetInviteApplyRecordOfServerParam)
- [QChatServerGetInviteApplyRecordOfSelfParam](../wiki/qchat_def.server_def.QChatServerGetInviteApplyRecordOfSelfParam)

### Type Aliases

- [QChatServerDeleteResp](../wiki/qchat_def.server_def#qchatserverdeleteresp)
- [QChatServerUpdateResp](../wiki/qchat_def.server_def#qchatserverupdateresp)
- [QChatServerAcceptInviteResp](../wiki/qchat_def.server_def#qchatserveracceptinviteresp)
- [QChatServerRejectInviteResp](../wiki/qchat_def.server_def#qchatserverrejectinviteresp)
- [QChatServerAcceptApplyResp](../wiki/qchat_def.server_def#qchatserveracceptapplyresp)
- [QChatServerRejectApplyResp](../wiki/qchat_def.server_def#qchatserverrejectapplyresp)
- [QChatServerKickResp](../wiki/qchat_def.server_def#qchatserverkickresp)
- [QChatServerLeaveResp](../wiki/qchat_def.server_def#qchatserverleaveresp)
- [QChatServerUpdateMemberInfoResp](../wiki/qchat_def.server_def#qchatserverupdatememberinforesp)
- [QChatServerBanMemberResp](../wiki/qchat_def.server_def#qchatserverbanmemberresp)
- [QChatServerUnbanMemberResp](../wiki/qchat_def.server_def#qchatserverunbanmemberresp)
- [QChatServerSearchPageResp](../wiki/qchat_def.server_def#qchatserversearchpageresp)
- [QChatServerMemberSearchResp](../wiki/qchat_def.server_def#qchatservermembersearchresp)
- [QChatServerJoinByInviteCodeResp](../wiki/qchat_def.server_def#qchatserverjoinbyinvitecoderesp)
- [QChatServerGetInviteApplyRecordOfSelfResp](../wiki/qchat_def.server_def#qchatservergetinviteapplyrecordofselfresp)
- [ServerUnreadCallback](../wiki/qchat_def.server_def#serverunreadcallback)
- [ServerCreateCallback](../wiki/qchat_def.server_def#servercreatecallback)
- [ServerRemoveCallback](../wiki/qchat_def.server_def#serverremovecallback)
- [ServerUpdateCallback](../wiki/qchat_def.server_def#serverupdatecallback)
- [GetServersCallback](../wiki/qchat_def.server_def#getserverscallback)
- [GetServersPageCallback](../wiki/qchat_def.server_def#getserverspagecallback)
- [ServerInviteCallback](../wiki/qchat_def.server_def#serverinvitecallback)
- [ServerAcceptInviteCallback](../wiki/qchat_def.server_def#serveracceptinvitecallback)
- [ServerRejectInviteCallback](../wiki/qchat_def.server_def#serverrejectinvitecallback)
- [ServerApplyCallback](../wiki/qchat_def.server_def#serverapplycallback)
- [ServerAcceptApplyCallback](../wiki/qchat_def.server_def#serveracceptapplycallback)
- [ServerRejectApplyCallback](../wiki/qchat_def.server_def#serverrejectapplycallback)
- [ServerKickCallback](../wiki/qchat_def.server_def#serverkickcallback)
- [ServerLeaveCallback](../wiki/qchat_def.server_def#serverleavecallback)
- [ServerUpdateMemberInfoCallback](../wiki/qchat_def.server_def#serverupdatememberinfocallback)
- [ServerGetMembersCallback](../wiki/qchat_def.server_def#servergetmemberscallback)
- [ServerGetMembersPageCallback](../wiki/qchat_def.server_def#servergetmemberspagecallback)
- [ServerSubscribeCallback](../wiki/qchat_def.server_def#serversubscribecallback)
- [ServerBanMemberCallback](../wiki/qchat_def.server_def#serverbanmembercallback)
- [ServerUnbanMemberCallback](../wiki/qchat_def.server_def#serverunbanmembercallback)
- [ServerGetBannedMembersPageCallback](../wiki/qchat_def.server_def#servergetbannedmemberspagecallback)
- [ServerSearchPageCallback](../wiki/qchat_def.server_def#serversearchpagecallback)
- [ServerMemberSearchCallback](../wiki/qchat_def.server_def#servermembersearchcallback)
- [ServerGenerateInviteCodeCallback](../wiki/qchat_def.server_def#servergenerateinvitecodecallback)
- [ServerJoinByInviteCodeCallback](../wiki/qchat_def.server_def#serverjoinbyinvitecodecallback)
- [ServerGetInviteApplyRecordOfServerCallback](../wiki/qchat_def.server_def#servergetinviteapplyrecordofservercallback)
- [ServerGetInviteApplyRecordOfSelfCallback](../wiki/qchat_def.server_def#servergetinviteapplyrecordofselfcallback)

## Type Aliases

### QChatServerDeleteResp

Ƭ **QChatServerDeleteResp**: [`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)

**`Interface`**

QChatServerDeleteResp

#### Defined in

[ts/qchat_def/server_def.ts:24](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/server_def.ts#L24)

___

### QChatServerUpdateResp

Ƭ **QChatServerUpdateResp**: [`QChatServerCreateResp`](../wiki/qchat_def.server_def.QChatServerCreateResp)

**`Interface`**

QChatServerUpdateResp

#### Defined in

[ts/qchat_def/server_def.ts:27](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/server_def.ts#L27)

___

### QChatServerAcceptInviteResp

Ƭ **QChatServerAcceptInviteResp**: [`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)

**`Interface`**

QChatServerAcceptInviteResp

#### Defined in

[ts/qchat_def/server_def.ts:60](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/server_def.ts#L60)

___

### QChatServerRejectInviteResp

Ƭ **QChatServerRejectInviteResp**: [`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)

**`Interface`**

QChatServerRejectInviteResp

#### Defined in

[ts/qchat_def/server_def.ts:63](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/server_def.ts#L63)

___

### QChatServerAcceptApplyResp

Ƭ **QChatServerAcceptApplyResp**: [`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)

**`Interface`**

QChatServerAcceptApplyResp

#### Defined in

[ts/qchat_def/server_def.ts:76](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/server_def.ts#L76)

___

### QChatServerRejectApplyResp

Ƭ **QChatServerRejectApplyResp**: [`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)

**`Interface`**

QChatServerRejectApplyResp

#### Defined in

[ts/qchat_def/server_def.ts:79](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/server_def.ts#L79)

___

### QChatServerKickResp

Ƭ **QChatServerKickResp**: [`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)

**`Interface`**

QChatServerKickResp

#### Defined in

[ts/qchat_def/server_def.ts:82](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/server_def.ts#L82)

___

### QChatServerLeaveResp

Ƭ **QChatServerLeaveResp**: [`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)

**`Interface`**

QChatServerLeaveResp

#### Defined in

[ts/qchat_def/server_def.ts:85](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/server_def.ts#L85)

___

### QChatServerUpdateMemberInfoResp

Ƭ **QChatServerUpdateMemberInfoResp**: [`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)

**`Interface`**

QChatServerUpdateMemberInfoResp

#### Defined in

[ts/qchat_def/server_def.ts:88](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/server_def.ts#L88)

___

### QChatServerBanMemberResp

Ƭ **QChatServerBanMemberResp**: [`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)

**`Interface`**

QChatServerBanMemberResp

#### Defined in

[ts/qchat_def/server_def.ts:116](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/server_def.ts#L116)

___

### QChatServerUnbanMemberResp

Ƭ **QChatServerUnbanMemberResp**: [`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)

**`Interface`**

QChatServerUnbanMemberResp

#### Defined in

[ts/qchat_def/server_def.ts:119](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/server_def.ts#L119)

___

### QChatServerSearchPageResp

Ƭ **QChatServerSearchPageResp**: [`QChatServerGetServersPageResp`](../wiki/qchat_def.server_def.QChatServerGetServersPageResp)

**`Interface`**

QChatServerSearchPageResp

#### Defined in

[ts/qchat_def/server_def.ts:150](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/server_def.ts#L150)

___

### QChatServerMemberSearchResp

Ƭ **QChatServerMemberSearchResp**: [`QChatServerGetMembersResp`](../wiki/qchat_def.server_def.QChatServerGetMembersResp)

**`Interface`**

QChatServerMemberSearchResp

#### Defined in

[ts/qchat_def/server_def.ts:153](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/server_def.ts#L153)

___

### QChatServerJoinByInviteCodeResp

Ƭ **QChatServerJoinByInviteCodeResp**: [`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)

**`Interface`**

QChatServerJoinByInviteCodeResp

#### Defined in

[ts/qchat_def/server_def.ts:188](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/server_def.ts#L188)

___

### QChatServerGetInviteApplyRecordOfSelfResp

Ƭ **QChatServerGetInviteApplyRecordOfSelfResp**: [`QChatServerGetInviteApplyRecordOfServerResp`](../wiki/qchat_def.server_def.QChatServerGetInviteApplyRecordOfServerResp)

**`Interface`**

QChatServerGetInviteApplyRecordOfSelfResp

#### Defined in

[ts/qchat_def/server_def.ts:199](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/server_def.ts#L199)

___

### ServerUnreadCallback

Ƭ **ServerUnreadCallback**: (`resp`: [`QChatServerUnreadResp`](../wiki/qchat_def.server_def.QChatServerUnreadResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

未读数回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatServerUnreadResp`](../wiki/qchat_def.server_def.QChatServerUnreadResp) |

##### Returns

`void`

#### Defined in

[ts/qchat_def/server_def.ts:202](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/server_def.ts#L202)

___

### ServerCreateCallback

Ƭ **ServerCreateCallback**: (`resp`: [`QChatServerCreateResp`](../wiki/qchat_def.server_def.QChatServerCreateResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

创建服务器回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatServerCreateResp`](../wiki/qchat_def.server_def.QChatServerCreateResp) |

##### Returns

`void`

#### Defined in

[ts/qchat_def/server_def.ts:204](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/server_def.ts#L204)

___

### ServerRemoveCallback

Ƭ **ServerRemoveCallback**: (`resp`: [`QChatServerDeleteResp`](../wiki/qchat_def.server_def#qchatserverdeleteresp)) => `void`

#### Type declaration

▸ (`resp`): `void`

删除服务器回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatServerDeleteResp`](../wiki/qchat_def.server_def#qchatserverdeleteresp) |

##### Returns

`void`

#### Defined in

[ts/qchat_def/server_def.ts:206](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/server_def.ts#L206)

___

### ServerUpdateCallback

Ƭ **ServerUpdateCallback**: (`resp`: [`QChatServerUpdateResp`](../wiki/qchat_def.server_def#qchatserverupdateresp)) => `void`

#### Type declaration

▸ (`resp`): `void`

更新服务器回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatServerUpdateResp`](../wiki/qchat_def.server_def#qchatserverupdateresp) |

##### Returns

`void`

#### Defined in

[ts/qchat_def/server_def.ts:208](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/server_def.ts#L208)

___

### GetServersCallback

Ƭ **GetServersCallback**: (`resp`: [`QChatServerGetServersResp`](../wiki/qchat_def.server_def.QChatServerGetServersResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

查询服务器列表回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatServerGetServersResp`](../wiki/qchat_def.server_def.QChatServerGetServersResp) |

##### Returns

`void`

#### Defined in

[ts/qchat_def/server_def.ts:210](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/server_def.ts#L210)

___

### GetServersPageCallback

Ƭ **GetServersPageCallback**: (`resp`: [`QChatServerGetServersPageResp`](../wiki/qchat_def.server_def.QChatServerGetServersPageResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

查询服务器列表分页回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatServerGetServersPageResp`](../wiki/qchat_def.server_def.QChatServerGetServersPageResp) |

##### Returns

`void`

#### Defined in

[ts/qchat_def/server_def.ts:212](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/server_def.ts#L212)

___

### ServerInviteCallback

Ƭ **ServerInviteCallback**: (`resp`: [`QChatServerInviteResp`](../wiki/qchat_def.server_def.QChatServerInviteResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

邀请用户加入服务器回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatServerInviteResp`](../wiki/qchat_def.server_def.QChatServerInviteResp) |

##### Returns

`void`

#### Defined in

[ts/qchat_def/server_def.ts:214](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/server_def.ts#L214)

___

### ServerAcceptInviteCallback

Ƭ **ServerAcceptInviteCallback**: (`resp`: [`QChatServerAcceptInviteResp`](../wiki/qchat_def.server_def#qchatserveracceptinviteresp)) => `void`

#### Type declaration

▸ (`resp`): `void`

接受邀请加入服务器回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatServerAcceptInviteResp`](../wiki/qchat_def.server_def#qchatserveracceptinviteresp) |

##### Returns

`void`

#### Defined in

[ts/qchat_def/server_def.ts:216](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/server_def.ts#L216)

___

### ServerRejectInviteCallback

Ƭ **ServerRejectInviteCallback**: (`resp`: [`QChatServerRejectInviteResp`](../wiki/qchat_def.server_def#qchatserverrejectinviteresp)) => `void`

#### Type declaration

▸ (`resp`): `void`

拒绝邀请加入服务器回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatServerRejectInviteResp`](../wiki/qchat_def.server_def#qchatserverrejectinviteresp) |

##### Returns

`void`

#### Defined in

[ts/qchat_def/server_def.ts:218](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/server_def.ts#L218)

___

### ServerApplyCallback

Ƭ **ServerApplyCallback**: (`resp`: [`QChatServerApplyResp`](../wiki/qchat_def.server_def.QChatServerApplyResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

申请加入服务器回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatServerApplyResp`](../wiki/qchat_def.server_def.QChatServerApplyResp) |

##### Returns

`void`

#### Defined in

[ts/qchat_def/server_def.ts:220](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/server_def.ts#L220)

___

### ServerAcceptApplyCallback

Ƭ **ServerAcceptApplyCallback**: (`resp`: [`QChatServerAcceptApplyResp`](../wiki/qchat_def.server_def#qchatserveracceptapplyresp)) => `void`

#### Type declaration

▸ (`resp`): `void`

接受申请加入服务器回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatServerAcceptApplyResp`](../wiki/qchat_def.server_def#qchatserveracceptapplyresp) |

##### Returns

`void`

#### Defined in

[ts/qchat_def/server_def.ts:222](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/server_def.ts#L222)

___

### ServerRejectApplyCallback

Ƭ **ServerRejectApplyCallback**: (`resp`: [`QChatServerRejectApplyResp`](../wiki/qchat_def.server_def#qchatserverrejectapplyresp)) => `void`

#### Type declaration

▸ (`resp`): `void`

拒绝申请加入服务器回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatServerRejectApplyResp`](../wiki/qchat_def.server_def#qchatserverrejectapplyresp) |

##### Returns

`void`

#### Defined in

[ts/qchat_def/server_def.ts:224](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/server_def.ts#L224)

___

### ServerKickCallback

Ƭ **ServerKickCallback**: (`resp`: [`QChatServerKickResp`](../wiki/qchat_def.server_def#qchatserverkickresp)) => `void`

#### Type declaration

▸ (`resp`): `void`

踢出服务器回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatServerKickResp`](../wiki/qchat_def.server_def#qchatserverkickresp) |

##### Returns

`void`

#### Defined in

[ts/qchat_def/server_def.ts:226](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/server_def.ts#L226)

___

### ServerLeaveCallback

Ƭ **ServerLeaveCallback**: (`resp`: [`QChatServerLeaveResp`](../wiki/qchat_def.server_def#qchatserverleaveresp)) => `void`

#### Type declaration

▸ (`resp`): `void`

离开服务器回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatServerLeaveResp`](../wiki/qchat_def.server_def#qchatserverleaveresp) |

##### Returns

`void`

#### Defined in

[ts/qchat_def/server_def.ts:228](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/server_def.ts#L228)

___

### ServerUpdateMemberInfoCallback

Ƭ **ServerUpdateMemberInfoCallback**: (`resp`: [`QChatServerUpdateMemberInfoResp`](../wiki/qchat_def.server_def#qchatserverupdatememberinforesp)) => `void`

#### Type declaration

▸ (`resp`): `void`

更新服务器成员信息回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatServerUpdateMemberInfoResp`](../wiki/qchat_def.server_def#qchatserverupdatememberinforesp) |

##### Returns

`void`

#### Defined in

[ts/qchat_def/server_def.ts:230](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/server_def.ts#L230)

___

### ServerGetMembersCallback

Ƭ **ServerGetMembersCallback**: (`resp`: [`QChatServerGetMembersResp`](../wiki/qchat_def.server_def.QChatServerGetMembersResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

查询服务器成员列表回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatServerGetMembersResp`](../wiki/qchat_def.server_def.QChatServerGetMembersResp) |

##### Returns

`void`

#### Defined in

[ts/qchat_def/server_def.ts:232](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/server_def.ts#L232)

___

### ServerGetMembersPageCallback

Ƭ **ServerGetMembersPageCallback**: (`resp`: [`QChatServerGetMembersPageResp`](../wiki/qchat_def.server_def.QChatServerGetMembersPageResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

查询服务器成员列表分页回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatServerGetMembersPageResp`](../wiki/qchat_def.server_def.QChatServerGetMembersPageResp) |

##### Returns

`void`

#### Defined in

[ts/qchat_def/server_def.ts:234](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/server_def.ts#L234)

___

### ServerSubscribeCallback

Ƭ **ServerSubscribeCallback**: (`resp`: [`QChatServerSubscribeResp`](../wiki/qchat_def.server_def.QChatServerSubscribeResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

订阅回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatServerSubscribeResp`](../wiki/qchat_def.server_def.QChatServerSubscribeResp) |

##### Returns

`void`

#### Defined in

[ts/qchat_def/server_def.ts:236](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/server_def.ts#L236)

___

### ServerBanMemberCallback

Ƭ **ServerBanMemberCallback**: (`resp`: [`QChatServerBanMemberResp`](../wiki/qchat_def.server_def#qchatserverbanmemberresp)) => `void`

#### Type declaration

▸ (`resp`): `void`

封禁成员回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatServerBanMemberResp`](../wiki/qchat_def.server_def#qchatserverbanmemberresp) |

##### Returns

`void`

#### Defined in

[ts/qchat_def/server_def.ts:238](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/server_def.ts#L238)

___

### ServerUnbanMemberCallback

Ƭ **ServerUnbanMemberCallback**: (`resp`: [`QChatServerUnbanMemberResp`](../wiki/qchat_def.server_def#qchatserverunbanmemberresp)) => `void`

#### Type declaration

▸ (`resp`): `void`

解封成员回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatServerUnbanMemberResp`](../wiki/qchat_def.server_def#qchatserverunbanmemberresp) |

##### Returns

`void`

#### Defined in

[ts/qchat_def/server_def.ts:240](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/server_def.ts#L240)

___

### ServerGetBannedMembersPageCallback

Ƭ **ServerGetBannedMembersPageCallback**: (`resp`: [`QChatServerGetBannedMembersPageResp`](../wiki/qchat_def.server_def.QChatServerGetBannedMembersPageResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

查询服务器成员封禁列表分页回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatServerGetBannedMembersPageResp`](../wiki/qchat_def.server_def.QChatServerGetBannedMembersPageResp) |

##### Returns

`void`

#### Defined in

[ts/qchat_def/server_def.ts:242](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/server_def.ts#L242)

___

### ServerSearchPageCallback

Ƭ **ServerSearchPageCallback**: [`GetServersPageCallback`](../wiki/qchat_def.server_def#getserverspagecallback)

搜索服务器分页回调

#### Defined in

[ts/qchat_def/server_def.ts:244](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/server_def.ts#L244)

___

### ServerMemberSearchCallback

Ƭ **ServerMemberSearchCallback**: [`ServerGetMembersCallback`](../wiki/qchat_def.server_def#servergetmemberscallback)

搜索服务器成员分页回调

#### Defined in

[ts/qchat_def/server_def.ts:246](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/server_def.ts#L246)

___

### ServerGenerateInviteCodeCallback

Ƭ **ServerGenerateInviteCodeCallback**: (`resp`: [`QChatServerGenerateInviteCodeResp`](../wiki/qchat_def.server_def.QChatServerGenerateInviteCodeResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

生成邀请码回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatServerGenerateInviteCodeResp`](../wiki/qchat_def.server_def.QChatServerGenerateInviteCodeResp) |

##### Returns

`void`

#### Defined in

[ts/qchat_def/server_def.ts:248](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/server_def.ts#L248)

___

### ServerJoinByInviteCodeCallback

Ƭ **ServerJoinByInviteCodeCallback**: (`resp`: [`QChatServerJoinByInviteCodeResp`](../wiki/qchat_def.server_def#qchatserverjoinbyinvitecoderesp)) => `void`

#### Type declaration

▸ (`resp`): `void`

通过邀请码加入回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatServerJoinByInviteCodeResp`](../wiki/qchat_def.server_def#qchatserverjoinbyinvitecoderesp) |

##### Returns

`void`

#### Defined in

[ts/qchat_def/server_def.ts:250](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/server_def.ts#L250)

___

### ServerGetInviteApplyRecordOfServerCallback

Ƭ **ServerGetInviteApplyRecordOfServerCallback**: (`resp`: [`QChatServerGetInviteApplyRecordOfServerResp`](../wiki/qchat_def.server_def.QChatServerGetInviteApplyRecordOfServerResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

查询服务器下的申请邀请记录回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatServerGetInviteApplyRecordOfServerResp`](../wiki/qchat_def.server_def.QChatServerGetInviteApplyRecordOfServerResp) |

##### Returns

`void`

#### Defined in

[ts/qchat_def/server_def.ts:252](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/server_def.ts#L252)

___

### ServerGetInviteApplyRecordOfSelfCallback

Ƭ **ServerGetInviteApplyRecordOfSelfCallback**: (`resp`: [`QChatServerGetInviteApplyRecordOfSelfResp`](../wiki/qchat_def.server_def#qchatservergetinviteapplyrecordofselfresp)) => `void`

#### Type declaration

▸ (`resp`): `void`

查询自己的申请邀请记录回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatServerGetInviteApplyRecordOfSelfResp`](../wiki/qchat_def.server_def#qchatservergetinviteapplyrecordofselfresp) |

##### Returns

`void`

#### Defined in

[ts/qchat_def/server_def.ts:254](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/server_def.ts#L254)
