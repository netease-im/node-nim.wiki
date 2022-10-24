# Interface: QChatGetMembersFromServerRoleParam

[qchat_def/role_def](../wiki/qchat_def.role_def).QChatGetMembersFromServerRoleParam

**`Interface`**

QChatGetMembersFromServerRoleParam

## Table of contents

### Properties

- [cb](../wiki/qchat_def.role_def.QChatGetMembersFromServerRoleParam#cb)
- [server\_id](../wiki/qchat_def.role_def.QChatGetMembersFromServerRoleParam#server_id)
- [role\_id](../wiki/qchat_def.role_def.QChatGetMembersFromServerRoleParam#role_id)
- [timestamp](../wiki/qchat_def.role_def.QChatGetMembersFromServerRoleParam#timestamp)
- [limit](../wiki/qchat_def.role_def.QChatGetMembersFromServerRoleParam#limit)
- [begin\_accid](../wiki/qchat_def.role_def.QChatGetMembersFromServerRoleParam#begin_accid)

## Properties

### cb

• `Optional` **cb**: [`QChatGetMembersFromServerRoleCallback`](../wiki/qchat_def.role_def#qchatgetmembersfromserverrolecallback)

#### Defined in

ts/qchat_def/role_def.ts:284

___

### server\_id

• `Optional` **server\_id**: `number`

服务器 ID

#### Defined in

ts/qchat_def/role_def.ts:286

___

### role\_id

• `Optional` **role\_id**: `number`

身份组 ID

#### Defined in

ts/qchat_def/role_def.ts:288

___

### timestamp

• `Optional` **timestamp**: `number`

时间戳，从最新起查使用 0

#### Defined in

ts/qchat_def/role_def.ts:290

___

### limit

• `Optional` **limit**: `number`

限制返回数量

#### Defined in

ts/qchat_def/role_def.ts:292

___

### begin\_accid

• `Optional` **begin\_accid**: `string`

起查 accid，成员可能在同一个时间点被添加到某个身份组中

#### Defined in

ts/qchat_def/role_def.ts:294
