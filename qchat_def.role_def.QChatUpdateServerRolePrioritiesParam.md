# Interface: QChatUpdateServerRolePrioritiesParam

[qchat_def/role_def](../wiki/qchat_def.role_def).QChatUpdateServerRolePrioritiesParam

**`Interface`**

QChatUpdateServerRolePrioritiesParam

## Table of contents

### Properties

- [cb](../wiki/qchat_def.role_def.QChatUpdateServerRolePrioritiesParam#cb)
- [server\_id](../wiki/qchat_def.role_def.QChatUpdateServerRolePrioritiesParam#server_id)
- [priority\_map](../wiki/qchat_def.role_def.QChatUpdateServerRolePrioritiesParam#priority_map)

## Properties

### cb

• `Optional` **cb**: [`QChatBatchUpdateServerRolePrioritiesCallback`](../wiki/qchat_def.role_def#qchatbatchupdateserverroleprioritiescallback)

#### Defined in

ts/qchat_def/role_def.ts:232

___

### server\_id

• `Optional` **server\_id**: `number`

#### Defined in

ts/qchat_def/role_def.ts:233

___

### priority\_map

• `Optional` **priority\_map**: `Map`<`number`, `number`\>

要批量更新的身份组信息，key: role_id, value: priority

#### Defined in

ts/qchat_def/role_def.ts:235
