# Interface: QChatServerRoleInfo

[qchat_def/public_def](../wiki/qchat_def.public_def).QChatServerRoleInfo

## Table of contents

### Properties

- [server\_id](../wiki/qchat_def.public_def.QChatServerRoleInfo#server_id)
- [role\_id](../wiki/qchat_def.public_def.QChatServerRoleInfo#role_id)
- [role\_name](../wiki/qchat_def.public_def.QChatServerRoleInfo#role_name)
- [role\_icon](../wiki/qchat_def.public_def.QChatServerRoleInfo#role_icon)
- [extension](../wiki/qchat_def.public_def.QChatServerRoleInfo#extension)
- [permissions](../wiki/qchat_def.public_def.QChatServerRoleInfo#permissions)
- [role\_type](../wiki/qchat_def.public_def.QChatServerRoleInfo#role_type)
- [create\_time](../wiki/qchat_def.public_def.QChatServerRoleInfo#create_time)
- [update\_time](../wiki/qchat_def.public_def.QChatServerRoleInfo#update_time)
- [member\_count](../wiki/qchat_def.public_def.QChatServerRoleInfo#member_count)
- [priority](../wiki/qchat_def.public_def.QChatServerRoleInfo#priority)

## Properties

### server\_id

• `Optional` **server\_id**: `number`

服务器ID

#### Defined in

ts/qchat_def/public_def.ts:707

___

### role\_id

• `Optional` **role\_id**: `number`

身份组id

#### Defined in

ts/qchat_def/public_def.ts:709

___

### role\_name

• `Optional` **role\_name**: `string`

身份组名称

#### Defined in

ts/qchat_def/public_def.ts:711

___

### role\_icon

• `Optional` **role\_icon**: `string`

身份组图片 URL

#### Defined in

ts/qchat_def/public_def.ts:713

___

### extension

• `Optional` **extension**: `string`

身份组扩展字段

#### Defined in

ts/qchat_def/public_def.ts:715

___

### permissions

• `Optional` **permissions**: [`QChatPermission`](../wiki/qchat_def.public_def#qchatpermission)

身份组权限设定

#### Defined in

ts/qchat_def/public_def.ts:717

___

### role\_type

• `Optional` **role\_type**: [`NIMQChatRoleType`](../wiki/qchat_def.public_def.NIMQChatRoleType)

身份组类型 1 表示 Everyone，2 表示定制身份组

#### Defined in

ts/qchat_def/public_def.ts:719

___

### create\_time

• `Optional` **create\_time**: `number`

身份组创建时间

#### Defined in

ts/qchat_def/public_def.ts:721

___

### update\_time

• `Optional` **update\_time**: `number`

身份组修改时间

#### Defined in

ts/qchat_def/public_def.ts:723

___

### member\_count

• `Optional` **member\_count**: `number`

该身份组的成员数量，Everyone 身份组数量为 -1

#### Defined in

ts/qchat_def/public_def.ts:725

___

### priority

• `Optional` **priority**: `number`

身份组优先级，Everyone 最高为 0，数字越大优先级越低，自定义优先级区间 1~9007199254740991

#### Defined in

ts/qchat_def/public_def.ts:727
