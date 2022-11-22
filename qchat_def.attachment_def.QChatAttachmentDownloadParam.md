# Interface: QChatAttachmentDownloadParam

[qchat_def/attachment_def](../wiki/qchat_def.attachment_def).QChatAttachmentDownloadParam

## Table of contents

### Properties

- [progress\_cb](../wiki/qchat_def.attachment_def.QChatAttachmentDownloadParam#progress_cb)
- [res\_type](../wiki/qchat_def.attachment_def.QChatAttachmentDownloadParam#res_type)
- [task\_id](../wiki/qchat_def.attachment_def.QChatAttachmentDownloadParam#task_id)
- [url](../wiki/qchat_def.attachment_def.QChatAttachmentDownloadParam#url)
- [file\_path](../wiki/qchat_def.attachment_def.QChatAttachmentDownloadParam#file_path)

## Properties

### progress\_cb

• `Optional` **progress\_cb**: [`AttachmentProgressCallback`](../wiki/qchat_def.attachment_def#attachmentprogresscallback)

进度回调

#### Defined in

ts/qchat_def/attachment_def.ts:70

___

### res\_type

• `Optional` **res\_type**: [`NIMQChatDownloadResType`](../wiki/qchat_def.public_def.NIMQChatDownloadResType)

下载资源类型

#### Defined in

ts/qchat_def/attachment_def.ts:72

___

### task\_id

• `Optional` **task\_id**: `string`

任务id, 为空时自动生成

#### Defined in

ts/qchat_def/attachment_def.ts:74

___

### url

• `Optional` **url**: `string`

下载地址

#### Defined in

ts/qchat_def/attachment_def.ts:76

___

### file\_path

• `Optional` **file\_path**: `string`

文件路径

#### Defined in

ts/qchat_def/attachment_def.ts:78
