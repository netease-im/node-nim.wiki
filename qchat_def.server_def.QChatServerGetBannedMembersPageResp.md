# Interface: QChatServerGetBannedMembersPageResp

[qchat_def/server_def](../wiki/qchat_def.server_def).QChatServerGetBannedMembersPageResp

**`Interface`**

QChatServerGetBannedMembersPageResp

## Table of contents

### Properties

- [res\_code](../wiki/qchat_def.server_def.QChatServerGetBannedMembersPageResp#res_code)
- [page\_info](../wiki/qchat_def.server_def.QChatServerGetBannedMembersPageResp#page_info)
- [ban\_list](../wiki/qchat_def.server_def.QChatServerGetBannedMembersPageResp#ban_list)

## Properties

### res\_code

• `Optional` **res\_code**: `number`

操作结果, 参考NIMResCode

#### Defined in

ts/qchat_def/server_def.ts:162

___

### page\_info

• `Optional` **page\_info**: [`QChatPageInfo`](../wiki/qchat_def.public_def.QChatPageInfo)

分页信息

#### Defined in

ts/qchat_def/server_def.ts:164

___

### ban\_list

• `Optional` **ban\_list**: [`QChatMemberBanInfo`](../wiki/qchat_def.server_def.QChatMemberBanInfo)[]

成员封禁列表

#### Defined in

ts/qchat_def/server_def.ts:166
