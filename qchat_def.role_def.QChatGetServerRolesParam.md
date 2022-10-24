# Interface: QChatGetServerRolesParam

[qchat_def/role_def](../wiki/qchat_def.role_def).QChatGetServerRolesParam

## Table of contents

### Properties

- [cb](../wiki/qchat_def.role_def.QChatGetServerRolesParam#cb)
- [server\_id](../wiki/qchat_def.role_def.QChatGetServerRolesParam#server_id)
- [limit](../wiki/qchat_def.role_def.QChatGetServerRolesParam#limit)
- [priority](../wiki/qchat_def.role_def.QChatGetServerRolesParam#priority)
- [channel\_id](../wiki/qchat_def.role_def.QChatGetServerRolesParam#channel_id)
- [channel\_category\_id](../wiki/qchat_def.role_def.QChatGetServerRolesParam#channel_category_id)

## Properties

### cb

• `Optional` **cb**: [`QChatGetServerRolesCallback`](../wiki/qchat_def.role_def#qchatgetserverrolescallback)

#### Defined in

ts/qchat_def/role_def.ts:247

___

### server\_id

• `Optional` **server\_id**: `number`

服务器 ID

#### Defined in

ts/qchat_def/role_def.ts:249

___

### limit

• `Optional` **limit**: `number`

限制返回数量

#### Defined in

ts/qchat_def/role_def.ts:251

___

### priority

• `Optional` **priority**: `number`

分页的起始优先级，起始页为0，自定义优先级区间 1~9007199254740991

#### Defined in

ts/qchat_def/role_def.ts:253

___

### channel\_id

• `Optional` **channel\_id**: `number`

频道 ID, 如果非空，则只需要有该channel的管理权限即可，否则需要有server的管理权限

#### Defined in

ts/qchat_def/role_def.ts:255

___

### channel\_category\_id

• `Optional` **channel\_category\_id**: `number`

频道分组 ID, 如果非空，则只需要有该channel_category的管理权限即可，否则需要有server的管理权限

#### Defined in

ts/qchat_def/role_def.ts:257
