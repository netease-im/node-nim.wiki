# Module: qchat\_def/server\_def

## Table of contents

### Interfaces

- [QChatServerCreateResp](../wiki/qchat_def.server_def.QChatServerCreateResp)
- [QChatServerDeleteResp](../wiki/qchat_def.server_def.QChatServerDeleteResp)
- [QChatServerUpdateResp](../wiki/qchat_def.server_def.QChatServerUpdateResp)
- [QChatServerGetServersResp](../wiki/qchat_def.server_def.QChatServerGetServersResp)
- [QChatServerGetServersPageResp](../wiki/qchat_def.server_def.QChatServerGetServersPageResp)
- [QChatServerEnterAsVisitorResp](../wiki/qchat_def.server_def.QChatServerEnterAsVisitorResp)
- [QChatServerLeaveAsVisitorResp](../wiki/qchat_def.server_def.QChatServerLeaveAsVisitorResp)
- [QChatServerInviteResp](../wiki/qchat_def.server_def.QChatServerInviteResp)
- [QChatServerAcceptInviteResp](../wiki/qchat_def.server_def.QChatServerAcceptInviteResp)
- [QChatServerRejectInviteResp](../wiki/qchat_def.server_def.QChatServerRejectInviteResp)
- [QChatServerApplyResp](../wiki/qchat_def.server_def.QChatServerApplyResp)
- [QChatServerAcceptApplyResp](../wiki/qchat_def.server_def.QChatServerAcceptApplyResp)
- [QChatServerRejectApplyResp](../wiki/qchat_def.server_def.QChatServerRejectApplyResp)
- [QChatServerKickResp](../wiki/qchat_def.server_def.QChatServerKickResp)
- [QChatServerLeaveResp](../wiki/qchat_def.server_def.QChatServerLeaveResp)
- [QChatServerUpdateMemberInfoResp](../wiki/qchat_def.server_def.QChatServerUpdateMemberInfoResp)
- [QChatServerGetMembersResp](../wiki/qchat_def.server_def.QChatServerGetMembersResp)
- [QChatServerGetMembersPageResp](../wiki/qchat_def.server_def.QChatServerGetMembersPageResp)
- [QChatServerSubscribeResp](../wiki/qchat_def.server_def.QChatServerSubscribeResp)
- [QChatServerSubscribeAsVisitorResp](../wiki/qchat_def.server_def.QChatServerSubscribeAsVisitorResp)
- [QChatServerSubscribeAllChannelResp](../wiki/qchat_def.server_def.QChatServerSubscribeAllChannelResp)
- [QChatServerMarkReadResp](../wiki/qchat_def.server_def.QChatServerMarkReadResp)
- [QChatServerBanMemberResp](../wiki/qchat_def.server_def.QChatServerBanMemberResp)
- [QChatServerUnbanMemberResp](../wiki/qchat_def.server_def.QChatServerUnbanMemberResp)
- [QChatMemberBanInfo](../wiki/qchat_def.server_def.QChatMemberBanInfo)
- [QChatServerGetBannedMembersPageResp](../wiki/qchat_def.server_def.QChatServerGetBannedMembersPageResp)
- [QChatServerSearchPageResp](../wiki/qchat_def.server_def.QChatServerSearchPageResp)
- [QChatServerMemberSearchResp](../wiki/qchat_def.server_def.QChatServerMemberSearchResp)
- [NIMQChatServerUnreadInfo](../wiki/qchat_def.server_def.NIMQChatServerUnreadInfo)
- [QChatServerUnreadResp](../wiki/qchat_def.server_def.QChatServerUnreadResp)
- [QChatServerGenerateInviteCodeResp](../wiki/qchat_def.server_def.QChatServerGenerateInviteCodeResp)
- [QChatServerJoinByInviteCodeResp](../wiki/qchat_def.server_def.QChatServerJoinByInviteCodeResp)
- [QChatServerGetInviteApplyRecordOfServerResp](../wiki/qchat_def.server_def.QChatServerGetInviteApplyRecordOfServerResp)
- [QChatServerGetInviteApplyRecordOfSelfResp](../wiki/qchat_def.server_def.QChatServerGetInviteApplyRecordOfSelfResp)
- [QChatServerCreateParam](../wiki/qchat_def.server_def.QChatServerCreateParam)
- [QChatServerDeleteParam](../wiki/qchat_def.server_def.QChatServerDeleteParam)
- [QChatServerEnterAsVisitorParam](../wiki/qchat_def.server_def.QChatServerEnterAsVisitorParam)
- [QChatServerLeaveAsVisitorParam](../wiki/qchat_def.server_def.QChatServerLeaveAsVisitorParam)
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
- [QChatServerSubscribeAsVisitorParam](../wiki/qchat_def.server_def.QChatServerSubscribeAsVisitorParam)
- [QChatServerBanMemberParam](../wiki/qchat_def.server_def.QChatServerBanMemberParam)
- [QChatServerUnbanMemberParam](../wiki/qchat_def.server_def.QChatServerUnbanMemberParam)
- [QChatServerGetBannedMembersPageParam](../wiki/qchat_def.server_def.QChatServerGetBannedMembersPageParam)
- [QChatServerSearchPageParam](../wiki/qchat_def.server_def.QChatServerSearchPageParam)
- [QChatServerMemberSearchParam](../wiki/qchat_def.server_def.QChatServerMemberSearchParam)
- [QChatServerGenerateInviteCodeParam](../wiki/qchat_def.server_def.QChatServerGenerateInviteCodeParam)
- [QChatServerJoinByInviteCodeParam](../wiki/qchat_def.server_def.QChatServerJoinByInviteCodeParam)
- [QChatServerGetInviteApplyRecordOfServerParam](../wiki/qchat_def.server_def.QChatServerGetInviteApplyRecordOfServerParam)
- [QChatServerGetInviteApplyRecordOfSelfParam](../wiki/qchat_def.server_def.QChatServerGetInviteApplyRecordOfSelfParam)
- [QChatServerMarkReadParam](../wiki/qchat_def.server_def.QChatServerMarkReadParam)
- [QChatServerSubscribeAllChannelParam](../wiki/qchat_def.server_def.QChatServerSubscribeAllChannelParam)

### Type Aliases

- [ServerUnreadCallback](../wiki/qchat_def.server_def#serverunreadcallback)
- [ServerCreateCallback](../wiki/qchat_def.server_def#servercreatecallback)
- [ServerRemoveCallback](../wiki/qchat_def.server_def#serverremovecallback)
- [ServerUpdateCallback](../wiki/qchat_def.server_def#serverupdatecallback)
- [EnterAsVisitorCallback](../wiki/qchat_def.server_def#enterasvisitorcallback)
- [LeaveAsVisitorCallback](../wiki/qchat_def.server_def#leaveasvisitorcallback)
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
- [ServerSubscribeAsVisitorCallback](../wiki/qchat_def.server_def#serversubscribeasvisitorcallback)
- [ServerBanMemberCallback](../wiki/qchat_def.server_def#serverbanmembercallback)
- [ServerUnbanMemberCallback](../wiki/qchat_def.server_def#serverunbanmembercallback)
- [ServerGetBannedMembersPageCallback](../wiki/qchat_def.server_def#servergetbannedmemberspagecallback)
- [ServerSearchPageCallback](../wiki/qchat_def.server_def#serversearchpagecallback)
- [ServerMemberSearchCallback](../wiki/qchat_def.server_def#servermembersearchcallback)
- [ServerGenerateInviteCodeCallback](../wiki/qchat_def.server_def#servergenerateinvitecodecallback)
- [ServerJoinByInviteCodeCallback](../wiki/qchat_def.server_def#serverjoinbyinvitecodecallback)
- [ServerGetInviteApplyRecordOfServerCallback](../wiki/qchat_def.server_def#servergetinviteapplyrecordofservercallback)
- [ServerGetInviteApplyRecordOfSelfCallback](../wiki/qchat_def.server_def#servergetinviteapplyrecordofselfcallback)
- [ServerMarkReadCallback](../wiki/qchat_def.server_def#servermarkreadcallback)
- [ServerSubscribeAllChannelCallback](../wiki/qchat_def.server_def#serversubscribeallchannelcallback)

## Type Aliases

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

ts/qchat_def/server_def.ts:246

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

ts/qchat_def/server_def.ts:248

___

### ServerRemoveCallback

Ƭ **ServerRemoveCallback**: (`resp`: [`QChatServerDeleteResp`](../wiki/qchat_def.server_def.QChatServerDeleteResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

删除服务器回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatServerDeleteResp`](../wiki/qchat_def.server_def.QChatServerDeleteResp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/server_def.ts:250

___

### ServerUpdateCallback

Ƭ **ServerUpdateCallback**: (`resp`: [`QChatServerUpdateResp`](../wiki/qchat_def.server_def.QChatServerUpdateResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

更新服务器回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatServerUpdateResp`](../wiki/qchat_def.server_def.QChatServerUpdateResp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/server_def.ts:252

___

### EnterAsVisitorCallback

Ƭ **EnterAsVisitorCallback**: (`resp`: [`QChatServerEnterAsVisitorResp`](../wiki/qchat_def.server_def.QChatServerEnterAsVisitorResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

以游客身份加入服务器回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatServerEnterAsVisitorResp`](../wiki/qchat_def.server_def.QChatServerEnterAsVisitorResp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/server_def.ts:254

___

### LeaveAsVisitorCallback

Ƭ **LeaveAsVisitorCallback**: (`resp`: [`QChatServerLeaveAsVisitorResp`](../wiki/qchat_def.server_def.QChatServerLeaveAsVisitorResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

以游客身份离开服务器回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatServerLeaveAsVisitorResp`](../wiki/qchat_def.server_def.QChatServerLeaveAsVisitorResp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/server_def.ts:256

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

ts/qchat_def/server_def.ts:258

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

ts/qchat_def/server_def.ts:260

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

ts/qchat_def/server_def.ts:262

___

### ServerAcceptInviteCallback

Ƭ **ServerAcceptInviteCallback**: (`resp`: [`QChatServerAcceptInviteResp`](../wiki/qchat_def.server_def.QChatServerAcceptInviteResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

接受邀请加入服务器回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatServerAcceptInviteResp`](../wiki/qchat_def.server_def.QChatServerAcceptInviteResp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/server_def.ts:264

___

### ServerRejectInviteCallback

Ƭ **ServerRejectInviteCallback**: (`resp`: [`QChatServerRejectInviteResp`](../wiki/qchat_def.server_def.QChatServerRejectInviteResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

拒绝邀请加入服务器回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatServerRejectInviteResp`](../wiki/qchat_def.server_def.QChatServerRejectInviteResp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/server_def.ts:266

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

ts/qchat_def/server_def.ts:268

___

### ServerAcceptApplyCallback

Ƭ **ServerAcceptApplyCallback**: (`resp`: [`QChatServerAcceptApplyResp`](../wiki/qchat_def.server_def.QChatServerAcceptApplyResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

接受申请加入服务器回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatServerAcceptApplyResp`](../wiki/qchat_def.server_def.QChatServerAcceptApplyResp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/server_def.ts:270

___

### ServerRejectApplyCallback

Ƭ **ServerRejectApplyCallback**: (`resp`: [`QChatServerRejectApplyResp`](../wiki/qchat_def.server_def.QChatServerRejectApplyResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

拒绝申请加入服务器回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatServerRejectApplyResp`](../wiki/qchat_def.server_def.QChatServerRejectApplyResp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/server_def.ts:272

___

### ServerKickCallback

Ƭ **ServerKickCallback**: (`resp`: [`QChatServerKickResp`](../wiki/qchat_def.server_def.QChatServerKickResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

踢出服务器回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatServerKickResp`](../wiki/qchat_def.server_def.QChatServerKickResp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/server_def.ts:274

___

### ServerLeaveCallback

Ƭ **ServerLeaveCallback**: (`resp`: [`QChatServerLeaveResp`](../wiki/qchat_def.server_def.QChatServerLeaveResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

离开服务器回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatServerLeaveResp`](../wiki/qchat_def.server_def.QChatServerLeaveResp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/server_def.ts:276

___

### ServerUpdateMemberInfoCallback

Ƭ **ServerUpdateMemberInfoCallback**: (`resp`: [`QChatServerUpdateMemberInfoResp`](../wiki/qchat_def.server_def.QChatServerUpdateMemberInfoResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

更新服务器成员信息回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatServerUpdateMemberInfoResp`](../wiki/qchat_def.server_def.QChatServerUpdateMemberInfoResp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/server_def.ts:278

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

ts/qchat_def/server_def.ts:280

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

ts/qchat_def/server_def.ts:282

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

ts/qchat_def/server_def.ts:284

___

### ServerSubscribeAsVisitorCallback

Ƭ **ServerSubscribeAsVisitorCallback**: (`resp`: [`QChatServerSubscribeResp`](../wiki/qchat_def.server_def.QChatServerSubscribeResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

以游客身份订阅回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatServerSubscribeResp`](../wiki/qchat_def.server_def.QChatServerSubscribeResp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/server_def.ts:286

___

### ServerBanMemberCallback

Ƭ **ServerBanMemberCallback**: (`resp`: [`QChatServerBanMemberResp`](../wiki/qchat_def.server_def.QChatServerBanMemberResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

封禁成员回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatServerBanMemberResp`](../wiki/qchat_def.server_def.QChatServerBanMemberResp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/server_def.ts:288

___

### ServerUnbanMemberCallback

Ƭ **ServerUnbanMemberCallback**: (`resp`: [`QChatServerUnbanMemberResp`](../wiki/qchat_def.server_def.QChatServerUnbanMemberResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

解封成员回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatServerUnbanMemberResp`](../wiki/qchat_def.server_def.QChatServerUnbanMemberResp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/server_def.ts:290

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

ts/qchat_def/server_def.ts:292

___

### ServerSearchPageCallback

Ƭ **ServerSearchPageCallback**: [`GetServersPageCallback`](../wiki/qchat_def.server_def#getserverspagecallback)

搜索服务器分页回调

#### Defined in

ts/qchat_def/server_def.ts:294

___

### ServerMemberSearchCallback

Ƭ **ServerMemberSearchCallback**: [`ServerGetMembersCallback`](../wiki/qchat_def.server_def#servergetmemberscallback)

搜索服务器成员分页回调

#### Defined in

ts/qchat_def/server_def.ts:296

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

ts/qchat_def/server_def.ts:298

___

### ServerJoinByInviteCodeCallback

Ƭ **ServerJoinByInviteCodeCallback**: (`resp`: [`QChatServerJoinByInviteCodeResp`](../wiki/qchat_def.server_def.QChatServerJoinByInviteCodeResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

通过邀请码加入回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatServerJoinByInviteCodeResp`](../wiki/qchat_def.server_def.QChatServerJoinByInviteCodeResp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/server_def.ts:300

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

ts/qchat_def/server_def.ts:302

___

### ServerGetInviteApplyRecordOfSelfCallback

Ƭ **ServerGetInviteApplyRecordOfSelfCallback**: (`resp`: [`QChatServerGetInviteApplyRecordOfSelfResp`](../wiki/qchat_def.server_def.QChatServerGetInviteApplyRecordOfSelfResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

查询自己的申请邀请记录回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatServerGetInviteApplyRecordOfSelfResp`](../wiki/qchat_def.server_def.QChatServerGetInviteApplyRecordOfSelfResp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/server_def.ts:304

___

### ServerMarkReadCallback

Ƭ **ServerMarkReadCallback**: (`resp`: [`QChatServerMarkReadResp`](../wiki/qchat_def.server_def.QChatServerMarkReadResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

服务器标记已读

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatServerMarkReadResp`](../wiki/qchat_def.server_def.QChatServerMarkReadResp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/server_def.ts:306

___

### ServerSubscribeAllChannelCallback

Ƭ **ServerSubscribeAllChannelCallback**: (`resp`: [`QChatServerSubscribeAllChannelResp`](../wiki/qchat_def.server_def.QChatServerSubscribeAllChannelResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

订阅所有频道

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatServerSubscribeAllChannelResp`](../wiki/qchat_def.server_def.QChatServerSubscribeAllChannelResp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/server_def.ts:308
