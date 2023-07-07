# Interface: QChatInitParam

[qchat_def/instance_def](../wiki/qchat_def.instance_def).QChatInitParam

QChatInitParam

## Table of contents

### Properties

- [appkey](../wiki/qchat_def.instance_def.QChatInitParam#appkey)
- [app\_data\_path](../wiki/qchat_def.instance_def.QChatInitParam#app_data_path)
- [custom\_timeout](../wiki/qchat_def.instance_def.QChatInitParam#custom_timeout)
- [auth\_timeout](../wiki/qchat_def.instance_def.QChatInitParam#auth_timeout)
- [database\_encrypt\_key](../wiki/qchat_def.instance_def.QChatInitParam#database_encrypt_key)
- [auto\_subscribe](../wiki/qchat_def.instance_def.QChatInitParam#auto_subscribe)
- [encryption\_configuration](../wiki/qchat_def.instance_def.QChatInitParam#encryption_configuration)
- [fcs\_configuration](../wiki/qchat_def.instance_def.QChatInitParam#fcs_configuration)
- [message\_cache\_configuration](../wiki/qchat_def.instance_def.QChatInitParam#message_cache_configuration)

## Properties

### appkey

• `Optional` **appkey**: `string`

云信appkey

#### Defined in

ts/qchat_def/instance_def.ts:188

___

### app\_data\_path

• `Optional` **app\_data\_path**: `string`

APP数据存储路径，如果为空，则使用系统默认路径

#### Defined in

ts/qchat_def/instance_def.ts:190

___

### custom\_timeout

• `Optional` **custom\_timeout**: `number`

自定义通信超时时间，单位秒, 为0使用默认值

#### Defined in

ts/qchat_def/instance_def.ts:192

___

### auth\_timeout

• `Optional` **auth\_timeout**: `number`

自定义鉴权超时时间，单位秒, 为0使用默认值

#### Defined in

ts/qchat_def/instance_def.ts:194

___

### database\_encrypt\_key

• `Optional` **database\_encrypt\_key**: `string`

数据库加密密钥，如果为空，则使用默认值

#### Defined in

ts/qchat_def/instance_def.ts:196

___

### auto\_subscribe

• `Optional` **auto\_subscribe**: `boolean`

自动订阅

#### Defined in

ts/qchat_def/instance_def.ts:198

___

### encryption\_configuration

• `Optional` **encryption\_configuration**: [`QChatEncryptionConfiguration`](../wiki/qchat_def.instance_def.QChatEncryptionConfiguration)

加密配置

#### Defined in

ts/qchat_def/instance_def.ts:200

___

### fcs\_configuration

• `Optional` **fcs\_configuration**: [`QChatFCSConfiguration`](../wiki/qchat_def.instance_def.QChatFCSConfiguration)

FCS配置

#### Defined in

ts/qchat_def/instance_def.ts:202

___

### message\_cache\_configuration

• `Optional` **message\_cache\_configuration**: [`QChatMessageCacheConfiguration`](../wiki/qchat_def.instance_def.QChatMessageCacheConfiguration)

消息缓存配置

#### Defined in

ts/qchat_def/instance_def.ts:204
