# Interface: NIMTalkAPI

[def/talk_def](../wiki/def.talk_def).NIMTalkAPI

## Table of contents

### Methods

- [GetAttachmentPathFromMsg](../wiki/def.talk_def.NIMTalkAPI#getattachmentpathfrommsg)
- [RecallMsg](../wiki/def.talk_def.NIMTalkAPI#recallmsg)
- [RegMessageFilter](../wiki/def.talk_def.NIMTalkAPI#regmessagefilter)
- [RegRecallMsgsCb](../wiki/def.talk_def.NIMTalkAPI#regrecallmsgscb)
- [RegReceiveBroadcastMsgCb](../wiki/def.talk_def.NIMTalkAPI#regreceivebroadcastmsgcb)
- [RegReceiveBroadcastMsgsCb](../wiki/def.talk_def.NIMTalkAPI#regreceivebroadcastmsgscb)
- [RegReceiveCb](../wiki/def.talk_def.NIMTalkAPI#regreceivecb)
- [RegReceiveMessagesCb](../wiki/def.talk_def.NIMTalkAPI#regreceivemessagescb)
- [RegSendMsgCb](../wiki/def.talk_def.NIMTalkAPI#regsendmsgcb)
- [RegTeamNotificationFilter](../wiki/def.talk_def.NIMTalkAPI#regteamnotificationfilter)
- [ReplyMessage](../wiki/def.talk_def.NIMTalkAPI#replymessage)
- [SendMsg](../wiki/def.talk_def.NIMTalkAPI#sendmsg)
- [StopSendMsg](../wiki/def.talk_def.NIMTalkAPI#stopsendmsg)

## Methods

### GetAttachmentPathFromMsg

▸ **GetAttachmentPathFromMsg**(`msg`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`NIMMessage`](../wiki/def.talk_def.NIMMessage) |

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
| `msg` | [`NIMMessage`](../wiki/def.talk_def.NIMMessage) |
| `notify_msg` | `string` |
| `cb` | [`NIMRecallMsgsCallback`](../wiki/def.talk_def.NIMRecallMsgsCallback) |
| `param` | [`NIMRecallMsgParam`](../wiki/def.talk_def.NIMRecallMsgParam) |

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
| `cb` | [`NIMMessageFilterCallback`](../wiki/def.talk_def.NIMMessageFilterCallback) |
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
| `cb` | [`NIMRecallMsgsCallback`](../wiki/def.talk_def.NIMRecallMsgsCallback) |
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
| `cb` | [`NIMReceiveBroadcastMsgCallback`](../wiki/def.talk_def.NIMReceiveBroadcastMsgCallback) |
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
| `cb` | [`NIMReceiveBroadcastMsgsCallback`](../wiki/def.talk_def.NIMReceiveBroadcastMsgsCallback) |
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
| `cb` | [`NIMReceiveMsgCallback`](../wiki/def.talk_def.NIMReceiveMsgCallback) |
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
| `cb` | [`NIMReceiveMsgsCallback`](../wiki/def.talk_def.NIMReceiveMsgsCallback) |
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
| `cb` | [`NIMSendMsgAckCallback`](../wiki/def.talk_def.NIMSendMsgAckCallback) |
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
| `cb` | [`NIMTeamNotificationFilterCallback`](../wiki/def.talk_def.NIMTeamNotificationFilterCallback) |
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
| `msg` | [`NIMMessage`](../wiki/def.talk_def.NIMMessage) |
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
| `msg` | [`NIMMessage`](../wiki/def.talk_def.NIMMessage) |
| `json_extension` | `string` |
| `fileUploadProgressCb` | [`NIMFileUpPrgCallback`](../wiki/def.talk_def.NIMFileUpPrgCallback) |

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
| `type` | [`NIMMessageType`](../wiki/def.msglog_def.NIMMessageType) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/talk_def.ts:139
