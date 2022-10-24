# Interface: QChatGetServerRolesResp

[qchat_def/role_def](../wiki/qchat_def.role_def).QChatGetServerRolesResp

**`Interface`**

QChatGetServerRolesResp

## Table of contents

### Properties

- [res\_code](../wiki/qchat_def.role_def.QChatGetServerRolesResp#res_code)
- [role\_infos](../wiki/qchat_def.role_def.QChatGetServerRolesResp#role_infos)
- [joined\_roles](../wiki/qchat_def.role_def.QChatGetServerRolesResp#joined_roles)

## Properties

### res\_code

• `Optional` **res\_code**: [`NIMResCode`](../wiki/qchat_def.public_def.NIMResCode)

操作结果，@see NIMResCode

#### Defined in

ts/qchat_def/role_def.ts:37

___

### role\_infos

• `Optional` **role\_infos**: [`QChatServerRoleInfo`](../wiki/qchat_def.public_def.QChatServerRoleInfo)[]

返回查询的所有身份组信息

#### Defined in

ts/qchat_def/role_def.ts:39

___

### joined\_roles

• `Optional` **joined\_roles**: [`QChatServerRoleInfo`](../wiki/qchat_def.public_def.QChatServerRoleInfo)[]

自己已经加入的身份组列表

#### Defined in

ts/qchat_def/role_def.ts:41
