# Module: qchat\_def/attachment\_def

## Table of contents

### Interfaces

- [QChatAttachmentCustomTokenResp](../wiki/qchat_def.attachment_def.QChatAttachmentCustomTokenResp)
- [QChatAttachmentUploadResp](../wiki/qchat_def.attachment_def.QChatAttachmentUploadResp)
- [QChatAttachmentDownloadResp](../wiki/qchat_def.attachment_def.QChatAttachmentDownloadResp)
- [QChatAttachmentProgressResp](../wiki/qchat_def.attachment_def.QChatAttachmentProgressResp)
- [QChatAttachmentUploadParam](../wiki/qchat_def.attachment_def.QChatAttachmentUploadParam)
- [QChatAttachmentStopUploadParam](../wiki/qchat_def.attachment_def.QChatAttachmentStopUploadParam)
- [QChatAttachmentDownloadParam](../wiki/qchat_def.attachment_def.QChatAttachmentDownloadParam)
- [QChatAttachmentStopDownloadParam](../wiki/qchat_def.attachment_def.QChatAttachmentStopDownloadParam)

### Type Aliases

- [AttachmentCustomTokenCallback](../wiki/qchat_def.attachment_def#attachmentcustomtokencallback)
- [AttachmentUploadCallback](../wiki/qchat_def.attachment_def#attachmentuploadcallback)
- [AttachmentDownloadCallback](../wiki/qchat_def.attachment_def#attachmentdownloadcallback)
- [AttachmentProgressCallback](../wiki/qchat_def.attachment_def#attachmentprogresscallback)

## Type Aliases

### AttachmentCustomTokenCallback

Ƭ **AttachmentCustomTokenCallback**: (`resp`: [`QChatAttachmentCustomTokenResp`](../wiki/qchat_def.attachment_def.QChatAttachmentCustomTokenResp)) => [`QChatAttachmentCustomTokenResp`](../wiki/qchat_def.attachment_def.QChatAttachmentCustomTokenResp)

#### Type declaration

▸ (`resp`): [`QChatAttachmentCustomTokenResp`](../wiki/qchat_def.attachment_def.QChatAttachmentCustomTokenResp)

获取附件自定义token回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatAttachmentCustomTokenResp`](../wiki/qchat_def.attachment_def.QChatAttachmentCustomTokenResp) |

##### Returns

[`QChatAttachmentCustomTokenResp`](../wiki/qchat_def.attachment_def.QChatAttachmentCustomTokenResp)

#### Defined in

[ts/qchat_def/attachment_def.ts:42](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/attachment_def.ts#L42)

___

### AttachmentUploadCallback

Ƭ **AttachmentUploadCallback**: (`resp`: [`QChatAttachmentUploadResp`](../wiki/qchat_def.attachment_def.QChatAttachmentUploadResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

上传附件回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatAttachmentUploadResp`](../wiki/qchat_def.attachment_def.QChatAttachmentUploadResp) |

##### Returns

`void`

#### Defined in

[ts/qchat_def/attachment_def.ts:44](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/attachment_def.ts#L44)

___

### AttachmentDownloadCallback

Ƭ **AttachmentDownloadCallback**: (`resp`: [`QChatAttachmentDownloadResp`](../wiki/qchat_def.attachment_def.QChatAttachmentDownloadResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

下载附件回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatAttachmentDownloadResp`](../wiki/qchat_def.attachment_def.QChatAttachmentDownloadResp) |

##### Returns

`void`

#### Defined in

[ts/qchat_def/attachment_def.ts:46](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/attachment_def.ts#L46)

___

### AttachmentProgressCallback

Ƭ **AttachmentProgressCallback**: (`resp`: [`QChatAttachmentProgressResp`](../wiki/qchat_def.attachment_def.QChatAttachmentProgressResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

上传/下载附件进度回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatAttachmentProgressResp`](../wiki/qchat_def.attachment_def.QChatAttachmentProgressResp) |

##### Returns

`void`

#### Defined in

[ts/qchat_def/attachment_def.ts:48](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/attachment_def.ts#L48)
