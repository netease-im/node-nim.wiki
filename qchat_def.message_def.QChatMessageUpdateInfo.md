# Interface: QChatMessageUpdateInfo

[qchat_def/message_def](../wiki/qchat_def.message_def).QChatMessageUpdateInfo

**`Interface`**

QChatMessageUpdateInfo 更新消息时需要指定的参数

## Table of contents

### Properties

- [postscript](../wiki/qchat_def.message_def.QChatMessageUpdateInfo#postscript)
- [extension](../wiki/qchat_def.message_def.QChatMessageUpdateInfo#extension)
- [push\_content](../wiki/qchat_def.message_def.QChatMessageUpdateInfo#push_content)
- [push\_payload](../wiki/qchat_def.message_def.QChatMessageUpdateInfo#push_payload)
- [env](../wiki/qchat_def.message_def.QChatMessageUpdateInfo#env)
- [route\_enable](../wiki/qchat_def.message_def.QChatMessageUpdateInfo#route_enable)
- [operator\_id](../wiki/qchat_def.message_def.QChatMessageUpdateInfo#operator_id)
- [operator\_client\_type](../wiki/qchat_def.message_def.QChatMessageUpdateInfo#operator_client_type)

## Properties

### postscript

• `Optional` **postscript**: `string`

操作附言

#### Defined in

ts/qchat_def/message_def.ts:19

___

### extension

• `Optional` **extension**: `string`

操作扩展字段

#### Defined in

ts/qchat_def/message_def.ts:21

___

### push\_content

• `Optional` **push\_content**: `string`

推送文案

#### Defined in

ts/qchat_def/message_def.ts:23

___

### push\_payload

• `Optional` **push\_payload**: `string`

推送payload

#### Defined in

ts/qchat_def/message_def.ts:25

___

### env

• `Optional` **env**: `string`

环境变量，用于指向不同的抄送、第三方回调等配置

#### Defined in

ts/qchat_def/message_def.ts:27

___

### route\_enable

• `Optional` **route\_enable**: `boolean`

是否需要抄送

#### Defined in

ts/qchat_def/message_def.ts:29

___

### operator\_id

• `Optional` **operator\_id**: `string`

#### Defined in

ts/qchat_def/message_def.ts:31

___

### operator\_client\_type

• `Optional` **operator\_client\_type**: `number`

#### Defined in

ts/qchat_def/message_def.ts:32
