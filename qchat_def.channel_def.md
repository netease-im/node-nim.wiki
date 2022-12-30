# Module: qchat\_def/channel\_def

## Table of contents

### Interfaces

- [QChatChannelInfo](../wiki/qchat_def.channel_def.QChatChannelInfo)
- [QChatChannelRTCAudioInfo](../wiki/qchat_def.channel_def.QChatChannelRTCAudioInfo)
- [QChatChannelRTCVideoInfo](../wiki/qchat_def.channel_def.QChatChannelRTCVideoInfo)
- [QChatChannelRTCInfo](../wiki/qchat_def.channel_def.QChatChannelRTCInfo)
- [QChatChannelCategoryInfo](../wiki/qchat_def.channel_def.QChatChannelCategoryInfo)
- [QChatChannelSubscribeResp](../wiki/qchat_def.channel_def.QChatChannelSubscribeResp)
- [QChatChannelSubscribeAsVisitorResp](../wiki/qchat_def.channel_def.QChatChannelSubscribeAsVisitorResp)
- [QChatChannelQueryUnreadInfoResp](../wiki/qchat_def.channel_def.QChatChannelQueryUnreadInfoResp)
- [QChatChannelCreateResp](../wiki/qchat_def.channel_def.QChatChannelCreateResp)
- [QChatChannelGetChannelsResp](../wiki/qchat_def.channel_def.QChatChannelGetChannelsResp)
- [QChatChannelGetChannelsPageResp](../wiki/qchat_def.channel_def.QChatChannelGetChannelsPageResp)
- [QChatChannelUnreadResp](../wiki/qchat_def.channel_def.QChatChannelUnreadResp)
- [QChatChannelGetWhiteBlackRolesPageResp](../wiki/qchat_def.channel_def.QChatChannelGetWhiteBlackRolesPageResp)
- [QChatChannelGetWhiteBlackMembersPageResp](../wiki/qchat_def.channel_def.QChatChannelGetWhiteBlackMembersPageResp)
- [QChatChannelGetExistingWhiteBlackRolesResp](../wiki/qchat_def.channel_def.QChatChannelGetExistingWhiteBlackRolesResp)
- [QChatChannelGetExistingWhiteBlackMembersResp](../wiki/qchat_def.channel_def.QChatChannelGetExistingWhiteBlackMembersResp)
- [QChatChannelCategoryCreateResp](../wiki/qchat_def.channel_def.QChatChannelCategoryCreateResp)
- [QChatChannelGetCategoriesByIDResp](../wiki/qchat_def.channel_def.QChatChannelGetCategoriesByIDResp)
- [QChatChannelGetCategoriesPageResp](../wiki/qchat_def.channel_def.QChatChannelGetCategoriesPageResp)
- [QChatChannelCategoryGetWhiteBlackRolesPageResp](../wiki/qchat_def.channel_def.QChatChannelCategoryGetWhiteBlackRolesPageResp)
- [QChatChannelCategoryGetExistingWhiteBlackRolesResp](../wiki/qchat_def.channel_def.QChatChannelCategoryGetExistingWhiteBlackRolesResp)
- [QChatChannelCategoryGetWhiteBlackMembersPageResp](../wiki/qchat_def.channel_def.QChatChannelCategoryGetWhiteBlackMembersPageResp)
- [QChatChannelCategoryGetExistingWhiteBlackMembersResp](../wiki/qchat_def.channel_def.QChatChannelCategoryGetExistingWhiteBlackMembersResp)
- [QChatChannelGetRTCInfoResp](../wiki/qchat_def.channel_def.QChatChannelGetRTCInfoResp)
- [QChatChannelGetRTCOnlineMembersResp](../wiki/qchat_def.channel_def.QChatChannelGetRTCOnlineMembersResp)
- [QChatChannelSubscribeParam](../wiki/qchat_def.channel_def.QChatChannelSubscribeParam)
- [QChatChannelSubscribeAsVisitorParam](../wiki/qchat_def.channel_def.QChatChannelSubscribeAsVisitorParam)
- [QChatChannelQueryUnreadInfoParam](../wiki/qchat_def.channel_def.QChatChannelQueryUnreadInfoParam)
- [QChatChannelCreateParam](../wiki/qchat_def.channel_def.QChatChannelCreateParam)
- [QChatChannelDeleteParam](../wiki/qchat_def.channel_def.QChatChannelDeleteParam)
- [QChatChannelUpdateParam](../wiki/qchat_def.channel_def.QChatChannelUpdateParam)
- [QChatChannelUpdateCategoryInfoParam](../wiki/qchat_def.channel_def.QChatChannelUpdateCategoryInfoParam)
- [QChatChannelGetChannelsParam](../wiki/qchat_def.channel_def.QChatChannelGetChannelsParam)
- [QChatChannelGetChannelsPageParam](../wiki/qchat_def.channel_def.QChatChannelGetChannelsPageParam)
- [QChatChannelGetMembersPageParam](../wiki/qchat_def.channel_def.QChatChannelGetMembersPageParam)
- [QChatChannelUpdateWhiteBlackRoleParam](../wiki/qchat_def.channel_def.QChatChannelUpdateWhiteBlackRoleParam)
- [QChatChannelUpdateWhiteBlackMembersParam](../wiki/qchat_def.channel_def.QChatChannelUpdateWhiteBlackMembersParam)
- [QChatChannelGetWhiteBlackRolesPageParam](../wiki/qchat_def.channel_def.QChatChannelGetWhiteBlackRolesPageParam)
- [QChatChannelGetWhiteBlackMembersPageParam](../wiki/qchat_def.channel_def.QChatChannelGetWhiteBlackMembersPageParam)
- [QChatChannelGetExistingWhiteBlackRolesParam](../wiki/qchat_def.channel_def.QChatChannelGetExistingWhiteBlackRolesParam)
- [QChatChannelGetExistingWhiteBlackMembersParam](../wiki/qchat_def.channel_def.QChatChannelGetExistingWhiteBlackMembersParam)
- [QChatChannelSearchPageParam](../wiki/qchat_def.channel_def.QChatChannelSearchPageParam)
- [QChatChannelMemberSearchParam](../wiki/qchat_def.channel_def.QChatChannelMemberSearchParam)
- [QChatChannelCategoryCreateParam](../wiki/qchat_def.channel_def.QChatChannelCategoryCreateParam)
- [QChatChannelCategoryRemoveParam](../wiki/qchat_def.channel_def.QChatChannelCategoryRemoveParam)
- [QChatChannelCategoryUpdateParam](../wiki/qchat_def.channel_def.QChatChannelCategoryUpdateParam)
- [QChatChannelGetCategoriesByIDParam](../wiki/qchat_def.channel_def.QChatChannelGetCategoriesByIDParam)
- [QChatChannelGetCategoriesPageParam](../wiki/qchat_def.channel_def.QChatChannelGetCategoriesPageParam)
- [QChatChannelGetCategoryChannelsPageParam](../wiki/qchat_def.channel_def.QChatChannelGetCategoryChannelsPageParam)
- [QChatChannelCategoryUpdateWhiteBlackRoleParam](../wiki/qchat_def.channel_def.QChatChannelCategoryUpdateWhiteBlackRoleParam)
- [QChatChannelCategoryGetWhiteBlackRolesPageParam](../wiki/qchat_def.channel_def.QChatChannelCategoryGetWhiteBlackRolesPageParam)
- [QChatChannelCategoryGetExistingWhiteBlackRolesParam](../wiki/qchat_def.channel_def.QChatChannelCategoryGetExistingWhiteBlackRolesParam)
- [QChatChannelCategoryUpdateWhiteBlackMembersParam](../wiki/qchat_def.channel_def.QChatChannelCategoryUpdateWhiteBlackMembersParam)
- [QChatChannelCategoryGetWhiteBlackMembersPageParam](../wiki/qchat_def.channel_def.QChatChannelCategoryGetWhiteBlackMembersPageParam)
- [QChatChannelCategoryGetExistingWhiteBlackMembersParam](../wiki/qchat_def.channel_def.QChatChannelCategoryGetExistingWhiteBlackMembersParam)
- [QChatChannelUpdateRTCInfoParam](../wiki/qchat_def.channel_def.QChatChannelUpdateRTCInfoParam)
- [QChatChannelGetRTCInfoParam](../wiki/qchat_def.channel_def.QChatChannelGetRTCInfoParam)
- [QChatChannelGetRTCOnlineMembersParam](../wiki/qchat_def.channel_def.QChatChannelGetRTCOnlineMembersParam)

### Type Aliases

- [QChatChannelDeleteResp](../wiki/qchat_def.channel_def#qchatchanneldeleteresp)
- [QChatChannelUpdateResp](../wiki/qchat_def.channel_def#qchatchannelupdateresp)
- [QChatChannelUpdateCategoryInfoResp](../wiki/qchat_def.channel_def#qchatchannelupdatecategoryinforesp)
- [QChatChannelUpdateWhiteBlackRoleResp](../wiki/qchat_def.channel_def#qchatchannelupdatewhiteblackroleresp)
- [QChatChannelUpdateWhiteBlackMembersResp](../wiki/qchat_def.channel_def#qchatchannelupdatewhiteblackmembersresp)
- [QChatChannelGetMembersPageResp](../wiki/qchat_def.channel_def#qchatchannelgetmemberspageresp)
- [QChatChannelSearchPageResp](../wiki/qchat_def.channel_def#qchatchannelsearchpageresp)
- [QChatChannelMemberSearchResp](../wiki/qchat_def.channel_def#qchatchannelmembersearchresp)
- [QChatChannelCategoryRemoveResp](../wiki/qchat_def.channel_def#qchatchannelcategoryremoveresp)
- [QChatChannelCategoryUpdateResp](../wiki/qchat_def.channel_def#qchatchannelcategoryupdateresp)
- [QChatChannelGetCategoryChannelsPageResp](../wiki/qchat_def.channel_def#qchatchannelgetcategorychannelspageresp)
- [QChatChannelCategoryUpdateWhiteBlackRoleResp](../wiki/qchat_def.channel_def#qchatchannelcategoryupdatewhiteblackroleresp)
- [QChatChannelCategoryUpdateWhiteBlackMembersResp](../wiki/qchat_def.channel_def#qchatchannelcategoryupdatewhiteblackmembersresp)
- [QChatChannelUpdateRTCInfoResp](../wiki/qchat_def.channel_def#qchatchannelupdatertcinforesp)
- [ChannelUnreadCallback](../wiki/qchat_def.channel_def#channelunreadcallback)
- [ChannelCreateCallback](../wiki/qchat_def.channel_def#channelcreatecallback)
- [ChannelDeleteCallback](../wiki/qchat_def.channel_def#channeldeletecallback)
- [ChannelUpdateCallback](../wiki/qchat_def.channel_def#channelupdatecallback)
- [ChannelUpdateCategoryInfoCallback](../wiki/qchat_def.channel_def#channelupdatecategoryinfocallback)
- [GetChannelsCallback](../wiki/qchat_def.channel_def#getchannelscallback)
- [GetChannelsPageCallback](../wiki/qchat_def.channel_def#getchannelspagecallback)
- [ChannelGetMembersPageCallback](../wiki/qchat_def.channel_def#channelgetmemberspagecallback)
- [ChannelQueryUnreadInfoCallback](../wiki/qchat_def.channel_def#channelqueryunreadinfocallback)
- [ChannelSubscribeCallback](../wiki/qchat_def.channel_def#channelsubscribecallback)
- [ChannelSubscribeAsVisitorCallback](../wiki/qchat_def.channel_def#channelsubscribeasvisitorcallback)
- [UpdateWhiteBlackRoleCallback](../wiki/qchat_def.channel_def#updatewhiteblackrolecallback)
- [UpdateWhiteBlackMembersCallback](../wiki/qchat_def.channel_def#updatewhiteblackmemberscallback)
- [GetWhiteBlackRolesPageCallback](../wiki/qchat_def.channel_def#getwhiteblackrolespagecallback)
- [GetWhiteBlackMembersPageCallback](../wiki/qchat_def.channel_def#getwhiteblackmemberspagecallback)
- [GetExistingWhiteBlackRolesCallback](../wiki/qchat_def.channel_def#getexistingwhiteblackrolescallback)
- [GetExistingWhiteBlackMembersCallback](../wiki/qchat_def.channel_def#getexistingwhiteblackmemberscallback)
- [ChannelSearchPageCallback](../wiki/qchat_def.channel_def#channelsearchpagecallback)
- [ChannelMemberSearchCallback](../wiki/qchat_def.channel_def#channelmembersearchcallback)
- [ChannelCategoryCreateCallback](../wiki/qchat_def.channel_def#channelcategorycreatecallback)
- [ChannelCategoryRemoveCallback](../wiki/qchat_def.channel_def#channelcategoryremovecallback)
- [ChannelCategoryUpdateCallback](../wiki/qchat_def.channel_def#channelcategoryupdatecallback)
- [ChannelGetCategoriesByIDCallback](../wiki/qchat_def.channel_def#channelgetcategoriesbyidcallback)
- [ChannelGetCategoriesPageCallback](../wiki/qchat_def.channel_def#channelgetcategoriespagecallback)
- [ChannelGetCategoryChannelsPageCallback](../wiki/qchat_def.channel_def#channelgetcategorychannelspagecallback)
- [ChannelCategoryUpdateWhiteBlackRoleCallback](../wiki/qchat_def.channel_def#channelcategoryupdatewhiteblackrolecallback)
- [ChannelCategoryGetWhiteBlackRolesPageCallback](../wiki/qchat_def.channel_def#channelcategorygetwhiteblackrolespagecallback)
- [ChannelCategoryGetExistingWhiteBlackRolesCallback](../wiki/qchat_def.channel_def#channelcategorygetexistingwhiteblackrolescallback)
- [ChannelCategoryUpdateWhiteBlackMembersCallback](../wiki/qchat_def.channel_def#channelcategoryupdatewhiteblackmemberscallback)
- [ChannelCategoryGetWhiteBlackMembersPageCallback](../wiki/qchat_def.channel_def#channelcategorygetwhiteblackmemberspagecallback)
- [ChannelCategoryGetExistingWhiteBlackMembersCallback](../wiki/qchat_def.channel_def#channelcategorygetexistingwhiteblackmemberscallback)
- [ChannelUpdateRTCInfoCallback](../wiki/qchat_def.channel_def#channelupdatertcinfocallback)
- [ChannelGetRTCInfoCallback](../wiki/qchat_def.channel_def#channelgetrtcinfocallback)
- [ChannelGetRTCOnlineMembersCallback](../wiki/qchat_def.channel_def#channelgetrtconlinememberscallback)

## Type Aliases

### QChatChannelDeleteResp

Ƭ **QChatChannelDeleteResp**: [`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)

#### Defined in

ts/qchat_def/channel_def.ts:132

___

### QChatChannelUpdateResp

Ƭ **QChatChannelUpdateResp**: [`QChatChannelCreateResp`](../wiki/qchat_def.channel_def.QChatChannelCreateResp)

#### Defined in

ts/qchat_def/channel_def.ts:134

___

### QChatChannelUpdateCategoryInfoResp

Ƭ **QChatChannelUpdateCategoryInfoResp**: [`QChatChannelCreateResp`](../wiki/qchat_def.channel_def.QChatChannelCreateResp)

#### Defined in

ts/qchat_def/channel_def.ts:136

___

### QChatChannelUpdateWhiteBlackRoleResp

Ƭ **QChatChannelUpdateWhiteBlackRoleResp**: [`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)

#### Defined in

ts/qchat_def/channel_def.ts:159

___

### QChatChannelUpdateWhiteBlackMembersResp

Ƭ **QChatChannelUpdateWhiteBlackMembersResp**: [`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)

#### Defined in

ts/qchat_def/channel_def.ts:160

___

### QChatChannelGetMembersPageResp

Ƭ **QChatChannelGetMembersPageResp**: [`QChatServerGetMembersPageResp`](../wiki/qchat_def.server_def.QChatServerGetMembersPageResp)

#### Defined in

ts/qchat_def/channel_def.ts:193

___

### QChatChannelSearchPageResp

Ƭ **QChatChannelSearchPageResp**: [`QChatChannelGetChannelsPageResp`](../wiki/qchat_def.channel_def.QChatChannelGetChannelsPageResp)

#### Defined in

ts/qchat_def/channel_def.ts:194

___

### QChatChannelMemberSearchResp

Ƭ **QChatChannelMemberSearchResp**: [`QChatServerGetMembersResp`](../wiki/qchat_def.server_def.QChatServerGetMembersResp)

#### Defined in

ts/qchat_def/channel_def.ts:195

___

### QChatChannelCategoryRemoveResp

Ƭ **QChatChannelCategoryRemoveResp**: [`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)

#### Defined in

ts/qchat_def/channel_def.ts:204

___

### QChatChannelCategoryUpdateResp

Ƭ **QChatChannelCategoryUpdateResp**: [`QChatChannelCategoryCreateResp`](../wiki/qchat_def.channel_def.QChatChannelCategoryCreateResp)

#### Defined in

ts/qchat_def/channel_def.ts:206

___

### QChatChannelGetCategoryChannelsPageResp

Ƭ **QChatChannelGetCategoryChannelsPageResp**: [`QChatChannelGetChannelsPageResp`](../wiki/qchat_def.channel_def.QChatChannelGetChannelsPageResp)

#### Defined in

ts/qchat_def/channel_def.ts:224

___

### QChatChannelCategoryUpdateWhiteBlackRoleResp

Ƭ **QChatChannelCategoryUpdateWhiteBlackRoleResp**: [`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)

#### Defined in

ts/qchat_def/channel_def.ts:226

___

### QChatChannelCategoryUpdateWhiteBlackMembersResp

Ƭ **QChatChannelCategoryUpdateWhiteBlackMembersResp**: [`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)

#### Defined in

ts/qchat_def/channel_def.ts:244

___

### QChatChannelUpdateRTCInfoResp

Ƭ **QChatChannelUpdateRTCInfoResp**: [`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)

#### Defined in

ts/qchat_def/channel_def.ts:262

___

### ChannelUnreadCallback

Ƭ **ChannelUnreadCallback**: (`resp`: [`QChatChannelUnreadResp`](../wiki/qchat_def.channel_def.QChatChannelUnreadResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

未读信息回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatChannelUnreadResp`](../wiki/qchat_def.channel_def.QChatChannelUnreadResp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/channel_def.ts:279

___

### ChannelCreateCallback

Ƭ **ChannelCreateCallback**: (`resp`: [`QChatChannelCreateResp`](../wiki/qchat_def.channel_def.QChatChannelCreateResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

创建频道回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatChannelCreateResp`](../wiki/qchat_def.channel_def.QChatChannelCreateResp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/channel_def.ts:281

___

### ChannelDeleteCallback

Ƭ **ChannelDeleteCallback**: (`resp`: [`QChatChannelDeleteResp`](../wiki/qchat_def.channel_def#qchatchanneldeleteresp)) => `void`

#### Type declaration

▸ (`resp`): `void`

删除频道回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatChannelDeleteResp`](../wiki/qchat_def.channel_def#qchatchanneldeleteresp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/channel_def.ts:283

___

### ChannelUpdateCallback

Ƭ **ChannelUpdateCallback**: (`resp`: [`QChatChannelUpdateResp`](../wiki/qchat_def.channel_def#qchatchannelupdateresp)) => `void`

#### Type declaration

▸ (`resp`): `void`

更新频道回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatChannelUpdateResp`](../wiki/qchat_def.channel_def#qchatchannelupdateresp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/channel_def.ts:285

___

### ChannelUpdateCategoryInfoCallback

Ƭ **ChannelUpdateCategoryInfoCallback**: (`resp`: [`QChatChannelUpdateCategoryInfoResp`](../wiki/qchat_def.channel_def#qchatchannelupdatecategoryinforesp)) => `void`

#### Type declaration

▸ (`resp`): `void`

更新频道的分组信息回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatChannelUpdateCategoryInfoResp`](../wiki/qchat_def.channel_def#qchatchannelupdatecategoryinforesp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/channel_def.ts:287

___

### GetChannelsCallback

Ƭ **GetChannelsCallback**: (`resp`: [`QChatChannelGetChannelsResp`](../wiki/qchat_def.channel_def.QChatChannelGetChannelsResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

查询频道列表回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatChannelGetChannelsResp`](../wiki/qchat_def.channel_def.QChatChannelGetChannelsResp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/channel_def.ts:289

___

### GetChannelsPageCallback

Ƭ **GetChannelsPageCallback**: (`resp`: [`QChatChannelGetChannelsPageResp`](../wiki/qchat_def.channel_def.QChatChannelGetChannelsPageResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

分页查询频道列表回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatChannelGetChannelsPageResp`](../wiki/qchat_def.channel_def.QChatChannelGetChannelsPageResp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/channel_def.ts:291

___

### ChannelGetMembersPageCallback

Ƭ **ChannelGetMembersPageCallback**: (`resp`: [`QChatChannelGetMembersPageResp`](../wiki/qchat_def.channel_def#qchatchannelgetmemberspageresp)) => `void`

#### Type declaration

▸ (`resp`): `void`

分页查询成员列表回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatChannelGetMembersPageResp`](../wiki/qchat_def.channel_def#qchatchannelgetmemberspageresp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/channel_def.ts:293

___

### ChannelQueryUnreadInfoCallback

Ƭ **ChannelQueryUnreadInfoCallback**: (`resp`: [`QChatChannelQueryUnreadInfoResp`](../wiki/qchat_def.channel_def.QChatChannelQueryUnreadInfoResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

查询未读消息数回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatChannelQueryUnreadInfoResp`](../wiki/qchat_def.channel_def.QChatChannelQueryUnreadInfoResp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/channel_def.ts:295

___

### ChannelSubscribeCallback

Ƭ **ChannelSubscribeCallback**: (`resp`: [`QChatChannelSubscribeResp`](../wiki/qchat_def.channel_def.QChatChannelSubscribeResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

订阅回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatChannelSubscribeResp`](../wiki/qchat_def.channel_def.QChatChannelSubscribeResp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/channel_def.ts:297

___

### ChannelSubscribeAsVisitorCallback

Ƭ **ChannelSubscribeAsVisitorCallback**: (`resp`: [`QChatChannelSubscribeAsVisitorResp`](../wiki/qchat_def.channel_def.QChatChannelSubscribeAsVisitorResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

订阅回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatChannelSubscribeAsVisitorResp`](../wiki/qchat_def.channel_def.QChatChannelSubscribeAsVisitorResp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/channel_def.ts:299

___

### UpdateWhiteBlackRoleCallback

Ƭ **UpdateWhiteBlackRoleCallback**: (`resp`: [`QChatChannelUpdateWhiteBlackRoleResp`](../wiki/qchat_def.channel_def#qchatchannelupdatewhiteblackroleresp)) => `void`

#### Type declaration

▸ (`resp`): `void`

更新白/黑名单身份组回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatChannelUpdateWhiteBlackRoleResp`](../wiki/qchat_def.channel_def#qchatchannelupdatewhiteblackroleresp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/channel_def.ts:301

___

### UpdateWhiteBlackMembersCallback

Ƭ **UpdateWhiteBlackMembersCallback**: (`resp`: [`QChatChannelUpdateWhiteBlackMembersResp`](../wiki/qchat_def.channel_def#qchatchannelupdatewhiteblackmembersresp)) => `void`

#### Type declaration

▸ (`resp`): `void`

更新白/黑名单成员回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatChannelUpdateWhiteBlackMembersResp`](../wiki/qchat_def.channel_def#qchatchannelupdatewhiteblackmembersresp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/channel_def.ts:303

___

### GetWhiteBlackRolesPageCallback

Ƭ **GetWhiteBlackRolesPageCallback**: (`resp`: [`QChatChannelGetWhiteBlackRolesPageResp`](../wiki/qchat_def.channel_def.QChatChannelGetWhiteBlackRolesPageResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

分页查询白/黑名单身份组回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatChannelGetWhiteBlackRolesPageResp`](../wiki/qchat_def.channel_def.QChatChannelGetWhiteBlackRolesPageResp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/channel_def.ts:305

___

### GetWhiteBlackMembersPageCallback

Ƭ **GetWhiteBlackMembersPageCallback**: (`resp`: [`QChatChannelGetWhiteBlackMembersPageResp`](../wiki/qchat_def.channel_def.QChatChannelGetWhiteBlackMembersPageResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

分页查询白/黑名单成员回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatChannelGetWhiteBlackMembersPageResp`](../wiki/qchat_def.channel_def.QChatChannelGetWhiteBlackMembersPageResp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/channel_def.ts:307

___

### GetExistingWhiteBlackRolesCallback

Ƭ **GetExistingWhiteBlackRolesCallback**: (`resp`: [`QChatChannelGetExistingWhiteBlackRolesResp`](../wiki/qchat_def.channel_def.QChatChannelGetExistingWhiteBlackRolesResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

查询已存在白/黑名单身份组回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatChannelGetExistingWhiteBlackRolesResp`](../wiki/qchat_def.channel_def.QChatChannelGetExistingWhiteBlackRolesResp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/channel_def.ts:309

___

### GetExistingWhiteBlackMembersCallback

Ƭ **GetExistingWhiteBlackMembersCallback**: (`resp`: [`QChatChannelGetExistingWhiteBlackMembersResp`](../wiki/qchat_def.channel_def.QChatChannelGetExistingWhiteBlackMembersResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

查询已存在白/黑名单成员回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatChannelGetExistingWhiteBlackMembersResp`](../wiki/qchat_def.channel_def.QChatChannelGetExistingWhiteBlackMembersResp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/channel_def.ts:311

___

### ChannelSearchPageCallback

Ƭ **ChannelSearchPageCallback**: [`GetChannelsPageCallback`](../wiki/qchat_def.channel_def#getchannelspagecallback)

搜索频道分页回调

#### Defined in

ts/qchat_def/channel_def.ts:313

___

### ChannelMemberSearchCallback

Ƭ **ChannelMemberSearchCallback**: [`ServerGetMembersCallback`](../wiki/qchat_def.server_def#servergetmemberscallback)

搜索频道成员回调

#### Defined in

ts/qchat_def/channel_def.ts:315

___

### ChannelCategoryCreateCallback

Ƭ **ChannelCategoryCreateCallback**: (`resp`: [`QChatChannelCategoryCreateResp`](../wiki/qchat_def.channel_def.QChatChannelCategoryCreateResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

创建频道分组回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatChannelCategoryCreateResp`](../wiki/qchat_def.channel_def.QChatChannelCategoryCreateResp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/channel_def.ts:317

___

### ChannelCategoryRemoveCallback

Ƭ **ChannelCategoryRemoveCallback**: (`resp`: [`QChatChannelCategoryRemoveResp`](../wiki/qchat_def.channel_def#qchatchannelcategoryremoveresp)) => `void`

#### Type declaration

▸ (`resp`): `void`

删除频道分组回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatChannelCategoryRemoveResp`](../wiki/qchat_def.channel_def#qchatchannelcategoryremoveresp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/channel_def.ts:319

___

### ChannelCategoryUpdateCallback

Ƭ **ChannelCategoryUpdateCallback**: (`resp`: [`QChatChannelCategoryUpdateResp`](../wiki/qchat_def.channel_def#qchatchannelcategoryupdateresp)) => `void`

#### Type declaration

▸ (`resp`): `void`

更新频道分组回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatChannelCategoryUpdateResp`](../wiki/qchat_def.channel_def#qchatchannelcategoryupdateresp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/channel_def.ts:321

___

### ChannelGetCategoriesByIDCallback

Ƭ **ChannelGetCategoriesByIDCallback**: (`resp`: [`QChatChannelGetCategoriesByIDResp`](../wiki/qchat_def.channel_def.QChatChannelGetCategoriesByIDResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

根据频道分组ID查询频道分组列表回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatChannelGetCategoriesByIDResp`](../wiki/qchat_def.channel_def.QChatChannelGetCategoriesByIDResp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/channel_def.ts:323

___

### ChannelGetCategoriesPageCallback

Ƭ **ChannelGetCategoriesPageCallback**: (`resp`: [`QChatChannelGetCategoriesPageResp`](../wiki/qchat_def.channel_def.QChatChannelGetCategoriesPageResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

分页查询频道分组回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatChannelGetCategoriesPageResp`](../wiki/qchat_def.channel_def.QChatChannelGetCategoriesPageResp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/channel_def.ts:325

___

### ChannelGetCategoryChannelsPageCallback

Ƭ **ChannelGetCategoryChannelsPageCallback**: (`resp`: [`QChatChannelGetCategoryChannelsPageResp`](../wiki/qchat_def.channel_def#qchatchannelgetcategorychannelspageresp)) => `void`

#### Type declaration

▸ (`resp`): `void`

分页查询指定频道分组中的频道

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatChannelGetCategoryChannelsPageResp`](../wiki/qchat_def.channel_def#qchatchannelgetcategorychannelspageresp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/channel_def.ts:327

___

### ChannelCategoryUpdateWhiteBlackRoleCallback

Ƭ **ChannelCategoryUpdateWhiteBlackRoleCallback**: (`resp`: [`QChatChannelCategoryUpdateWhiteBlackRoleResp`](../wiki/qchat_def.channel_def#qchatchannelcategoryupdatewhiteblackroleresp)) => `void`

#### Type declaration

▸ (`resp`): `void`

更新频道分组白/黑名单身份组

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatChannelCategoryUpdateWhiteBlackRoleResp`](../wiki/qchat_def.channel_def#qchatchannelcategoryupdatewhiteblackroleresp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/channel_def.ts:329

___

### ChannelCategoryGetWhiteBlackRolesPageCallback

Ƭ **ChannelCategoryGetWhiteBlackRolesPageCallback**: (`resp`: [`QChatChannelCategoryGetWhiteBlackRolesPageResp`](../wiki/qchat_def.channel_def.QChatChannelCategoryGetWhiteBlackRolesPageResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

分页查询频道分组白/黑名单身份组

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatChannelCategoryGetWhiteBlackRolesPageResp`](../wiki/qchat_def.channel_def.QChatChannelCategoryGetWhiteBlackRolesPageResp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/channel_def.ts:331

___

### ChannelCategoryGetExistingWhiteBlackRolesCallback

Ƭ **ChannelCategoryGetExistingWhiteBlackRolesCallback**: (`resp`: [`QChatChannelCategoryGetExistingWhiteBlackRolesResp`](../wiki/qchat_def.channel_def.QChatChannelCategoryGetExistingWhiteBlackRolesResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

批量查询频道分组白/黑名单身份组

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatChannelCategoryGetExistingWhiteBlackRolesResp`](../wiki/qchat_def.channel_def.QChatChannelCategoryGetExistingWhiteBlackRolesResp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/channel_def.ts:333

___

### ChannelCategoryUpdateWhiteBlackMembersCallback

Ƭ **ChannelCategoryUpdateWhiteBlackMembersCallback**: (`resp`: [`QChatChannelCategoryUpdateWhiteBlackMembersResp`](../wiki/qchat_def.channel_def#qchatchannelcategoryupdatewhiteblackmembersresp)) => `void`

#### Type declaration

▸ (`resp`): `void`

更新频道分组白/黑名单成员

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatChannelCategoryUpdateWhiteBlackMembersResp`](../wiki/qchat_def.channel_def#qchatchannelcategoryupdatewhiteblackmembersresp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/channel_def.ts:335

___

### ChannelCategoryGetWhiteBlackMembersPageCallback

Ƭ **ChannelCategoryGetWhiteBlackMembersPageCallback**: (`resp`: [`QChatChannelCategoryGetWhiteBlackMembersPageResp`](../wiki/qchat_def.channel_def.QChatChannelCategoryGetWhiteBlackMembersPageResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

分页查询频道分组白/黑名单成员

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatChannelCategoryGetWhiteBlackMembersPageResp`](../wiki/qchat_def.channel_def.QChatChannelCategoryGetWhiteBlackMembersPageResp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/channel_def.ts:337

___

### ChannelCategoryGetExistingWhiteBlackMembersCallback

Ƭ **ChannelCategoryGetExistingWhiteBlackMembersCallback**: (`resp`: [`QChatChannelCategoryGetExistingWhiteBlackMembersResp`](../wiki/qchat_def.channel_def.QChatChannelCategoryGetExistingWhiteBlackMembersResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

批量查询频道分组白/黑名单成员

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatChannelCategoryGetExistingWhiteBlackMembersResp`](../wiki/qchat_def.channel_def.QChatChannelCategoryGetExistingWhiteBlackMembersResp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/channel_def.ts:339

___

### ChannelUpdateRTCInfoCallback

Ƭ **ChannelUpdateRTCInfoCallback**: (`resp`: [`QChatChannelUpdateRTCInfoResp`](../wiki/qchat_def.channel_def#qchatchannelupdatertcinforesp)) => `void`

#### Type declaration

▸ (`resp`): `void`

修改RTC频道参数回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatChannelUpdateRTCInfoResp`](../wiki/qchat_def.channel_def#qchatchannelupdatertcinforesp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/channel_def.ts:341

___

### ChannelGetRTCInfoCallback

Ƭ **ChannelGetRTCInfoCallback**: (`resp`: [`QChatChannelGetRTCInfoResp`](../wiki/qchat_def.channel_def.QChatChannelGetRTCInfoResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

查询RTC频道参数回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatChannelGetRTCInfoResp`](../wiki/qchat_def.channel_def.QChatChannelGetRTCInfoResp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/channel_def.ts:343

___

### ChannelGetRTCOnlineMembersCallback

Ƭ **ChannelGetRTCOnlineMembersCallback**: (`resp`: [`QChatChannelGetRTCOnlineMembersResp`](../wiki/qchat_def.channel_def.QChatChannelGetRTCOnlineMembersResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

查询RTC频道在线成员回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatChannelGetRTCOnlineMembersResp`](../wiki/qchat_def.channel_def.QChatChannelGetRTCOnlineMembersResp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/channel_def.ts:345
