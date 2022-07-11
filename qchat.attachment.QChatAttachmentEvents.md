# Interface: QChatAttachmentEvents

[qchat/attachment](../wiki/qchat.attachment).QChatAttachmentEvents

## Table of contents

### Properties

- [upload](../wiki/qchat.attachment.QChatAttachmentEvents#upload)
- [download](../wiki/qchat.attachment.QChatAttachmentEvents#download)
- [progress](../wiki/qchat.attachment.QChatAttachmentEvents#progress)

## Properties

### upload

• **upload**: [[`QChatAttachmentUploadResp`](../wiki/qchat_def.attachment_def.QChatAttachmentUploadResp)]

上传全局回调，例如发送多媒体消息自动上传时会触发此回调

#### Defined in

[ts/qchat/attachment.ts:19](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat/attachment.ts#L19)

___

### download

• **download**: [[`QChatAttachmentDownloadResp`](../wiki/qchat_def.attachment_def.QChatAttachmentDownloadResp)]

下载全局回调，例如接收多媒体消息自动下载时会触发此回调

#### Defined in

[ts/qchat/attachment.ts:21](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat/attachment.ts#L21)

___

### progress

• **progress**: [[`QChatAttachmentDownloadResp`](../wiki/qchat_def.attachment_def.QChatAttachmentDownloadResp)]

上传/下载全局进度回调，例如多媒体消息自动上传/下载时会触发此回调

#### Defined in

[ts/qchat/attachment.ts:23](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat/attachment.ts#L23)
