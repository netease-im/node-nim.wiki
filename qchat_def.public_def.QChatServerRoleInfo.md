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

• **server\_id**: `number`

服务器ID

#### Defined in

[ts/qchat_def/public_def.ts:639](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/public_def.ts#L639)

___

### role\_id

• **role\_id**: `number`

身份组id

#### Defined in

[ts/qchat_def/public_def.ts:641](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/public_def.ts#L641)

___

### role\_name

• **role\_name**: `string`

身份组名称

#### Defined in

[ts/qchat_def/public_def.ts:643](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/public_def.ts#L643)

___

### role\_icon

• **role\_icon**: `string`

身份组图片 URL

#### Defined in

[ts/qchat_def/public_def.ts:645](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/public_def.ts#L645)

___

### extension

• **extension**: `string`

身份组扩展字段

#### Defined in

[ts/qchat_def/public_def.ts:647](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/public_def.ts#L647)

___

### permissions

• **permissions**: [`QChatPermission`](../wiki/qchat_def.public_def#qchatpermission)

身份组权限设定

#### Defined in

[ts/qchat_def/public_def.ts:649](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/public_def.ts#L649)

___

### role\_type

• **role\_type**: [`NIMQChatRoleType`](../wiki/qchat_def.public_def.NIMQChatRoleType)

身份组类型 1 表示 Everyone，2 表示定制身份组

#### Defined in

[ts/qchat_def/public_def.ts:651](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/public_def.ts#L651)

___

### create\_time

• **create\_time**: `number`

身份组创建时间

#### Defined in

[ts/qchat_def/public_def.ts:653](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/public_def.ts#L653)

___

### update\_time

• **update\_time**: `number`

身份组修改时间

#### Defined in

[ts/qchat_def/public_def.ts:655](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/public_def.ts#L655)

___

### member\_count

• **member\_count**: `number`

该身份组的成员数量，Everyone 身份组数量为 -1

#### Defined in

[ts/qchat_def/public_def.ts:657](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/public_def.ts#L657)

___

### priority

• **priority**: `number`

身份组优先级，Everyone 最高为 0，数字越大优先级越低，自定义优先级区间 1~9007199254740991

#### Defined in

[ts/qchat_def/public_def.ts:659](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/public_def.ts#L659)
