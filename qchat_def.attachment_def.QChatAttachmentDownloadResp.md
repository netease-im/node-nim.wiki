# Interface: QChatAttachmentDownloadResp

[qchat_def/attachment_def](../wiki/qchat_def.attachment_def).QChatAttachmentDownloadResp

## Table of contents

### Properties

- [res\_code](../wiki/qchat_def.attachment_def.QChatAttachmentDownloadResp#res_code)
- [res\_type](../wiki/qchat_def.attachment_def.QChatAttachmentDownloadResp#res_type)
- [task\_id](../wiki/qchat_def.attachment_def.QChatAttachmentDownloadResp#task_id)
- [file\_path](../wiki/qchat_def.attachment_def.QChatAttachmentDownloadResp#file_path)

## Properties

### res\_code

• `Optional` **res\_code**: [`NIMResCode`](../wiki/qchat_def.public_def.NIMResCode)

操作结果, 参考NIMResCode

#### Defined in

ts/qchat_def/attachment_def.ts:21

___

### res\_type

• `Optional` **res\_type**: [`NIMQChatDownloadResType`](../wiki/qchat_def.public_def.NIMQChatDownloadResType)

下载资源类型

#### Defined in

ts/qchat_def/attachment_def.ts:23

___

### task\_id

• `Optional` **task\_id**: `string`

任务id, 自动下载的任务则为消息id

#### Defined in

ts/qchat_def/attachment_def.ts:25

___

### file\_path

• `Optional` **file\_path**: `string`

下载后的文件路径

#### Defined in

ts/qchat_def/attachment_def.ts:27
