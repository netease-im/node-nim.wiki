# Interface: NIMTalkAPI

## Table of contents

### Methods

- [GetAttachmentPathFromMsg](../wiki/NIMTalkAPI#getattachmentpathfrommsg)
- [RecallMsg](../wiki/NIMTalkAPI#recallmsg)
- [RegMessageFilter](../wiki/NIMTalkAPI#regmessagefilter)
- [RegRecallMsgsCb](../wiki/NIMTalkAPI#regrecallmsgscb)
- [RegReceiveBroadcastMsgCb](../wiki/NIMTalkAPI#regreceivebroadcastmsgcb)
- [RegReceiveBroadcastMsgsCb](../wiki/NIMTalkAPI#regreceivebroadcastmsgscb)
- [RegReceiveCb](../wiki/NIMTalkAPI#regreceivecb)
- [RegReceiveMessagesCb](../wiki/NIMTalkAPI#regreceivemessagescb)
- [RegSendMsgCb](../wiki/NIMTalkAPI#regsendmsgcb)
- [RegTeamNotificationFilter](../wiki/NIMTalkAPI#regteamnotificationfilter)
- [ReplyMessage](../wiki/NIMTalkAPI#replymessage)
- [SendMsg](../wiki/NIMTalkAPI#sendmsg)
- [StopSendMsg](../wiki/NIMTalkAPI#stopsendmsg)

## Methods

### GetAttachmentPathFromMsg

▸ **GetAttachmentPathFromMsg**(`msg`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`NIMMessage`](../wiki/NIMMessage) |

#### Returns

`string`

#### Defined in

ts/def/talk_def.ts:162

___

### RecallMsg

▸ **RecallMsg**(`msg`, `notify_msg`, `cb`, `param`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`NIMMessage`](../wiki/NIMMessage) |
| `notify_msg` | `string` |
| `cb` | [`NIMRecallMsgsCallback`](../wiki/NIMRecallMsgsCallback) |
| `param` | [`NIMRecallMsgParam`](../wiki/NIMRecallMsgParam) |

#### Returns

`void`

#### Defined in

ts/def/talk_def.ts:157

___

### RegMessageFilter

▸ **RegMessageFilter**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMMessageFilterCallback`](../wiki/NIMMessageFilterCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/talk_def.ts:149

___

### RegRecallMsgsCb

▸ **RegRecallMsgsCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMRecallMsgsCallback`](../wiki/NIMRecallMsgsCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/talk_def.ts:155

___

### RegReceiveBroadcastMsgCb

▸ **RegReceiveBroadcastMsgCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMReceiveBroadcastMsgCallback`](../wiki/NIMReceiveBroadcastMsgCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/talk_def.ts:151

___

### RegReceiveBroadcastMsgsCb

▸ **RegReceiveBroadcastMsgsCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMReceiveBroadcastMsgsCallback`](../wiki/NIMReceiveBroadcastMsgsCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/talk_def.ts:153

___

### RegReceiveCb

▸ **RegReceiveCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMReceiveMsgCallback`](../wiki/NIMReceiveMsgCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/talk_def.ts:143

___

### RegReceiveMessagesCb

▸ **RegReceiveMessagesCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMReceiveMsgsCallback`](../wiki/NIMReceiveMsgsCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/talk_def.ts:145

___

### RegSendMsgCb

▸ **RegSendMsgCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMSendMsgAckCallback`](../wiki/NIMSendMsgAckCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/talk_def.ts:132

___

### RegTeamNotificationFilter

▸ **RegTeamNotificationFilter**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMTeamNotificationFilterCallback`](../wiki/NIMTeamNotificationFilterCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/talk_def.ts:147

___

### ReplyMessage

▸ **ReplyMessage**(`msg`, `jason_obj`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`NIMMessage`](../wiki/NIMMessage) |
| `jason_obj` | `any` |

#### Returns

`void`

#### Defined in

ts/def/talk_def.ts:164

___

### SendMsg

▸ **SendMsg**(`msg`, `json_extension`, `fileUploadProgressCb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`NIMMessage`](../wiki/NIMMessage) |
| `json_extension` | `string` |
| `fileUploadProgressCb` | [`NIMFileUpPrgCallback`](../wiki/NIMFileUpPrgCallback) |

#### Returns

`void`

#### Defined in

ts/def/talk_def.ts:135

___

### StopSendMsg

▸ **StopSendMsg**(`clientMsgId`, `type`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `clientMsgId` | `string` |
| `type` | [`NIMMessageType`](../wiki/NIMMessageType) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/talk_def.ts:139
