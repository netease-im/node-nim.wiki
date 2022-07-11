# Interface: QChatInitParam

[qchat_def/instance_def](../wiki/qchat_def.instance_def).QChatInitParam

**`Interface`**

QChatInitParam

## Table of contents

### Properties

- [app\_data\_path](../wiki/qchat_def.instance_def.QChatInitParam#app_data_path)
- [app\_install\_path](../wiki/qchat_def.instance_def.QChatInitParam#app_install_path)
- [custom\_timeout](../wiki/qchat_def.instance_def.QChatInitParam#custom_timeout)
- [auth\_timeout](../wiki/qchat_def.instance_def.QChatInitParam#auth_timeout)
- [database\_encrypt\_key](../wiki/qchat_def.instance_def.QChatInitParam#database_encrypt_key)
- [encryption\_configuration](../wiki/qchat_def.instance_def.QChatInitParam#encryption_configuration)
- [fcs\_configuration](../wiki/qchat_def.instance_def.QChatInitParam#fcs_configuration)
- [message\_cache\_configuration](../wiki/qchat_def.instance_def.QChatInitParam#message_cache_configuration)

## Properties

### app\_data\_path

• **app\_data\_path**: `string`

APP数据存储路径，如果为空，则使用系统默认路径

#### Defined in

[ts/qchat_def/instance_def.ts:188](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/instance_def.ts#L188)

___

### app\_install\_path

• **app\_install\_path**: `string`

APP安装路径，用于加载依赖库，如果为空，则使用当前路径

#### Defined in

[ts/qchat_def/instance_def.ts:190](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/instance_def.ts#L190)

___

### custom\_timeout

• **custom\_timeout**: `number`

自定义通信超时时间，单位秒, 为0使用默认值

#### Defined in

[ts/qchat_def/instance_def.ts:192](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/instance_def.ts#L192)

___

### auth\_timeout

• **auth\_timeout**: `number`

自定义鉴权超时时间，单位秒, 为0使用默认值

#### Defined in

[ts/qchat_def/instance_def.ts:194](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/instance_def.ts#L194)

___

### database\_encrypt\_key

• **database\_encrypt\_key**: `string`

数据库加密密钥，如果为空，则使用默认值

#### Defined in

[ts/qchat_def/instance_def.ts:196](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/instance_def.ts#L196)

___

### encryption\_configuration

• **encryption\_configuration**: [`QChatEncryptionConfiguration`](../wiki/qchat_def.instance_def.QChatEncryptionConfiguration)

加密配置

#### Defined in

[ts/qchat_def/instance_def.ts:198](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/instance_def.ts#L198)

___

### fcs\_configuration

• **fcs\_configuration**: [`QChatFCSConfiguration`](../wiki/qchat_def.instance_def.QChatFCSConfiguration)

FCS配置

#### Defined in

[ts/qchat_def/instance_def.ts:200](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/instance_def.ts#L200)

___

### message\_cache\_configuration

• **message\_cache\_configuration**: [`QChatMessageCacheConfiguration`](../wiki/qchat_def.instance_def.QChatMessageCacheConfiguration)

消息缓存配置

#### Defined in

[ts/qchat_def/instance_def.ts:202](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/instance_def.ts#L202)
