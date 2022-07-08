# Interface: NIMTalkAPI

[nim_def/talk_def](../wiki/nim_def.talk_def).NIMTalkAPI

## Table of contents

### Methods

- [InitEventHandlers](../wiki/nim_def.talk_def.NIMTalkAPI#initeventhandlers)
- [SendMsg](../wiki/nim_def.talk_def.NIMTalkAPI#sendmsg)
- [StopSendMsg](../wiki/nim_def.talk_def.NIMTalkAPI#stopsendmsg)
- [RecallMsg](../wiki/nim_def.talk_def.NIMTalkAPI#recallmsg)
- [GetAttachmentPathFromMsg](../wiki/nim_def.talk_def.NIMTalkAPI#getattachmentpathfrommsg)
- [ReplyMessage](../wiki/nim_def.talk_def.NIMTalkAPI#replymessage)
- [RegMessageFilter](../wiki/nim_def.talk_def.NIMTalkAPI#regmessagefilter)
- [RegTeamNotificationFilter](../wiki/nim_def.talk_def.NIMTalkAPI#regteamnotificationfilter)

## Methods

### InitEventHandlers

▸ **InitEventHandlers**(): `void`

#### Returns

`void`

___

### SendMsg

▸ **SendMsg**(`msg`, `jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage) |
| `jsonExtension` | `string` |

#### Returns

`void`

___

### StopSendMsg

▸ **StopSendMsg**(`clientMsgId`, `type`, `jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `clientMsgId` | `string` |
| `type` | [`NIMMessageType`](../wiki/nim_def.msglog_def.NIMMessageType) |
| `jsonExtension` | `string` |

#### Returns

`void`

___

### RecallMsg

▸ **RecallMsg**(`msg`, `notify_msg`, `cb`, `apnstext`, `pushpayloadconst`, `jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage) |
| `notify_msg` | `string` |
| `cb` | [`RecallMsgsCallback`](../wiki/nim_def.talk_def#recallmsgscallback) |
| `apnstext` | `string` |
| `pushpayloadconst` | `string` |
| `jsonExtension` | `string` |

#### Returns

`void`

___

### GetAttachmentPathFromMsg

▸ **GetAttachmentPathFromMsg**(`msg`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage) |

#### Returns

`string`

___

### ReplyMessage

▸ **ReplyMessage**(`msg`, `json_reply_msg`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage) |
| `json_reply_msg` | `string` |

#### Returns

`void`

___

### RegMessageFilter

▸ **RegMessageFilter**(`cb`, `jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`MessageFilterCallback`](../wiki/nim_def.talk_def#messagefiltercallback) |
| `jsonExtension` | `string` |

#### Returns

`void`

___

### RegTeamNotificationFilter

▸ **RegTeamNotificationFilter**(`cb`, `jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`TeamNotificationFilterCallback`](../wiki/nim_def.talk_def#teamnotificationfiltercallback) |
| `jsonExtension` | `string` |

#### Returns

`void`
