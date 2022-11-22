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

#### Defined in

ts/nim_def/talk_def.ts:47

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

#### Defined in

ts/nim_def/talk_def.ts:49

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

#### Defined in

ts/nim_def/talk_def.ts:51

___

### RecallMsg

▸ **RecallMsg**(`msg`, `notify_msg`, `cb`, `apnstext`, `pushpayloadconst`, `jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage) |
| `notify_msg` | `string` |
| `cb` | ``null`` \| [`RecallMsgsCallback`](../wiki/nim_def.talk_def#recallmsgscallback) |
| `apnstext` | `string` |
| `pushpayloadconst` | `string` |
| `jsonExtension` | `string` |

#### Returns

`void`

#### Defined in

ts/nim_def/talk_def.ts:53

___

### GetAttachmentPathFromMsg

▸ **GetAttachmentPathFromMsg**(`msg`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage) |

#### Returns

`string`

#### Defined in

ts/nim_def/talk_def.ts:55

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

#### Defined in

ts/nim_def/talk_def.ts:57

___

### RegMessageFilter

▸ **RegMessageFilter**(`cb`, `jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | ``null`` \| [`MessageFilterCallback`](../wiki/nim_def.talk_def#messagefiltercallback) |
| `jsonExtension` | `string` |

#### Returns

`void`

#### Defined in

ts/nim_def/talk_def.ts:59

___

### RegTeamNotificationFilter

▸ **RegTeamNotificationFilter**(`cb`, `jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | ``null`` \| [`TeamNotificationFilterCallback`](../wiki/nim_def.talk_def#teamnotificationfiltercallback) |
| `jsonExtension` | `string` |

#### Returns

`void`

#### Defined in

ts/nim_def/talk_def.ts:61
