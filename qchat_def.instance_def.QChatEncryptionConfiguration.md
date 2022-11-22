# Interface: QChatEncryptionConfiguration

[qchat_def/instance_def](../wiki/qchat_def.instance_def).QChatEncryptionConfiguration

**`Struct`**

NIMQChatEncryptionConfiguration

**`Brief`**

圈组协议加密配置

## Table of contents

### Properties

- [nego\_key\_neca](../wiki/qchat_def.instance_def.QChatEncryptionConfiguration#nego_key_neca)
- [comm\_neca](../wiki/qchat_def.instance_def.QChatEncryptionConfiguration#comm_neca)
- [hand\_shake\_type](../wiki/qchat_def.instance_def.QChatEncryptionConfiguration#hand_shake_type)
- [nego\_key\_neca\_key\_parta](../wiki/qchat_def.instance_def.QChatEncryptionConfiguration#nego_key_neca_key_parta)
- [nego\_key\_neca\_key\_partb](../wiki/qchat_def.instance_def.QChatEncryptionConfiguration#nego_key_neca_key_partb)
- [nego\_key\_neca\_key\_version](../wiki/qchat_def.instance_def.QChatEncryptionConfiguration#nego_key_neca_key_version)

## Properties

### nego\_key\_neca

• `Optional` **nego\_key\_neca**: [`NIMQChatExchangeKeyEncryptionAlgorithm`](../wiki/qchat_def.public_def.NIMQChatExchangeKeyEncryptionAlgorithm)

"交换密钥"协议加密算法 1(RSA),2(SM2) 非对称加密

#### Defined in

ts/qchat_def/instance_def.ts:136

___

### comm\_neca

• `Optional` **comm\_neca**: [`NIMQChatCommEncryptionAlgorithm`](../wiki/qchat_def.public_def.NIMQChatCommEncryptionAlgorithm)

通信加密算法 1(RC4),2(AES128),4(SM4) 对称加密

#### Defined in

ts/qchat_def/instance_def.ts:138

___

### hand\_shake\_type

• `Optional` **hand\_shake\_type**: [`NIMQChatHandShakeType`](../wiki/qchat_def.public_def.NIMQChatHandShakeType)

握手协议类型 0:支持配置多种对称与非对称加密算法,1:只支持RAS + RC4

#### Defined in

ts/qchat_def/instance_def.ts:140

___

### nego\_key\_neca\_key\_parta

• `Optional` **nego\_key\_neca\_key\_parta**: `string`

"交换密钥"协议加密算法密钥, 为空使用默认值

#### Defined in

ts/qchat_def/instance_def.ts:142

___

### nego\_key\_neca\_key\_partb

• `Optional` **nego\_key\_neca\_key\_partb**: `string`

非对称加密算法 key

#### Defined in

ts/qchat_def/instance_def.ts:144

___

### nego\_key\_neca\_key\_version

• `Optional` **nego\_key\_neca\_key\_version**: `number`

非对称加密算法的 key version

#### Defined in

ts/qchat_def/instance_def.ts:146
