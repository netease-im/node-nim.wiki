# Interface: QChatMessageAntiSpamInfo

[qchat_def/message_def](../wiki/qchat_def.message_def).QChatMessageAntiSpamInfo

**`Interface`**

QChatMessageAntiSpamInfo

## Table of contents

### Properties

- [use\_custom\_content](../wiki/qchat_def.message_def.QChatMessageAntiSpamInfo#use_custom_content)
- [anti\_spam\_using\_yidun](../wiki/qchat_def.message_def.QChatMessageAntiSpamInfo#anti_spam_using_yidun)
- [anti\_spam\_content](../wiki/qchat_def.message_def.QChatMessageAntiSpamInfo#anti_spam_content)
- [anti\_spam\_bussiness\_id](../wiki/qchat_def.message_def.QChatMessageAntiSpamInfo#anti_spam_bussiness_id)
- [yidun\_callback\_url](../wiki/qchat_def.message_def.QChatMessageAntiSpamInfo#yidun_callback_url)
- [yidun\_anti\_cheating](../wiki/qchat_def.message_def.QChatMessageAntiSpamInfo#yidun_anti_cheating)
- [yidun\_anti\_spam\_ext](../wiki/qchat_def.message_def.QChatMessageAntiSpamInfo#yidun_anti_spam_ext)

## Properties

### use\_custom\_content

• `Optional` **use\_custom\_content**: `boolean`

是否需要使用自定义反垃圾字段(即antiSpamContent), false:不需要, true:需要, 一般使用的情况是通用反垃圾转易盾

#### Defined in

ts/qchat_def/message_def.ts:38

___

### anti\_spam\_using\_yidun

• `Optional` **anti\_spam\_using\_yidun**: `boolean`

单条消息是否使用易盾反垃圾, false:(在开通易盾的情况下)不过易盾反垃圾, 其他都是按照原来的规则

#### Defined in

ts/qchat_def/message_def.ts:40

___

### anti\_spam\_content

• `Optional` **anti\_spam\_content**: `string`

反垃圾内容, 开发者自定义的反垃圾字段, 如果提供了这个字段, 在过反垃圾时不会再使用body或者attach

#### Defined in

ts/qchat_def/message_def.ts:42

___

### anti\_spam\_bussiness\_id

• `Optional` **anti\_spam\_bussiness\_id**: `string`

反垃圾业务ID, 对某些单条消息另外的反垃圾的业务ID

#### Defined in

ts/qchat_def/message_def.ts:44

___

### yidun\_callback\_url

• `Optional` **yidun\_callback\_url**: `string`

易盾check的回调URL

#### Defined in

ts/qchat_def/message_def.ts:46

___

### yidun\_anti\_cheating

• `Optional` **yidun\_anti\_cheating**: `string`

易盾反垃圾增强反作弊专属字段, 限制json, 长度限制1024

#### Defined in

ts/qchat_def/message_def.ts:48

___

### yidun\_anti\_spam\_ext

• `Optional` **yidun\_anti\_spam\_ext**: `string`

易盾反垃圾扩展字段, 限制json, 长度限制1024

#### Defined in

ts/qchat_def/message_def.ts:50
