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

• **cb**: [`QChatGetMembersFromServerRoleCallback`](../wiki/qchat_def.role_def#qchatgetmembersfromserverrolecallback)

#### Defined in

[ts/qchat_def/role_def.ts:277](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/role_def.ts#L277)

___

### server\_id

• **server\_id**: `number`

服务器 ID

#### Defined in

[ts/qchat_def/role_def.ts:279](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/role_def.ts#L279)

___

### role\_id

• **role\_id**: `number`

身份组 ID

#### Defined in

[ts/qchat_def/role_def.ts:281](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/role_def.ts#L281)

___

### timestamp

• **timestamp**: `number`

时间戳，从最新起查使用 0

#### Defined in

[ts/qchat_def/role_def.ts:283](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/role_def.ts#L283)

___

### limit

• **limit**: `number`

限制返回数量

#### Defined in

[ts/qchat_def/role_def.ts:285](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/role_def.ts#L285)

___

### begin\_accid

• **begin\_accid**: `string`

起查 accid，成员可能在同一个时间点被添加到某个身份组中

#### Defined in

[ts/qchat_def/role_def.ts:287](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/role_def.ts#L287)
