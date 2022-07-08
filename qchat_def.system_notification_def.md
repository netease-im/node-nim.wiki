# Module: qchat\_def/system\_notification\_def

## Table of contents

### Interfaces

- [QChatSystemNotification](../wiki/qchat_def.system_notification_def.QChatSystemNotification)
- [QChatTypingEvent](../wiki/qchat_def.system_notification_def.QChatTypingEvent)
- [QChatRecvSystemNotificationResp](../wiki/qchat_def.system_notification_def.QChatRecvSystemNotificationResp)
- [QChatSystemNotificationUpdatedResp](../wiki/qchat_def.system_notification_def.QChatSystemNotificationUpdatedResp)
- [QChatSendSystemNotificationResp](../wiki/qchat_def.system_notification_def.QChatSendSystemNotificationResp)
- [QChatUpdateSystemNotificationResp](../wiki/qchat_def.system_notification_def.QChatUpdateSystemNotificationResp)
- [QChatRecvTypingEventResp](../wiki/qchat_def.system_notification_def.QChatRecvTypingEventResp)
- [QChatSendTypingEventResp](../wiki/qchat_def.system_notification_def.QChatSendTypingEventResp)
- [QChatSendSystemNotificationParam](../wiki/qchat_def.system_notification_def.QChatSendSystemNotificationParam)
- [QChatUpdateSystemNotificationParam](../wiki/qchat_def.system_notification_def.QChatUpdateSystemNotificationParam)
- [NIMQChatSystemNotificationMarkReadInfo](../wiki/qchat_def.system_notification_def.NIMQChatSystemNotificationMarkReadInfo)
- [QChatMarkSystemNotificationsReadParam](../wiki/qchat_def.system_notification_def.QChatMarkSystemNotificationsReadParam)
- [QChatRegRecvTypingEventCbParam](../wiki/qchat_def.system_notification_def.QChatRegRecvTypingEventCbParam)
- [QChatSendTypingEventParam](../wiki/qchat_def.system_notification_def.QChatSendTypingEventParam)

### Type Aliases

- [QChatMarkReadSystemNotificationResp](../wiki/qchat_def.system_notification_def#qchatmarkreadsystemnotificationresp)
- [QChatMarkSystemNotificationsReadResp](../wiki/qchat_def.system_notification_def#qchatmarksystemnotificationsreadresp)
- [RecvSystemNotificationCallback](../wiki/qchat_def.system_notification_def#recvsystemnotificationcallback)
- [SendSystemNotificationCallback](../wiki/qchat_def.system_notification_def#sendsystemnotificationcallback)
- [SystemNotificationUpdatedCallback](../wiki/qchat_def.system_notification_def#systemnotificationupdatedcallback)
- [UpdateSystemNotificationCallback](../wiki/qchat_def.system_notification_def#updatesystemnotificationcallback)
- [MarkReadSystemNotificationCallback](../wiki/qchat_def.system_notification_def#markreadsystemnotificationcallback)
- [RecvTypingEventCallback](../wiki/qchat_def.system_notification_def#recvtypingeventcallback)
- [SendTypingEventCallback](../wiki/qchat_def.system_notification_def#sendtypingeventcallback)

## Type Aliases

### QChatMarkReadSystemNotificationResp

Ƭ **QChatMarkReadSystemNotificationResp**: [`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)

**`Interface`**

QChatMarkReadSystemNotificationResp

#### Defined in

[ts/qchat_def/system_notification_def.ts:111](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/system_notification_def.ts#L111)

___

### QChatMarkSystemNotificationsReadResp

Ƭ **QChatMarkSystemNotificationsReadResp**: [`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)

**`Interface`**

QChatMarkSystemNotificationsReadResp

#### Defined in

[ts/qchat_def/system_notification_def.ts:114](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/system_notification_def.ts#L114)

___

### RecvSystemNotificationCallback

Ƭ **RecvSystemNotificationCallback**: (`resp`: [`QChatRecvSystemNotificationResp`](../wiki/qchat_def.system_notification_def.QChatRecvSystemNotificationResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

接收系统消息回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatRecvSystemNotificationResp`](../wiki/qchat_def.system_notification_def.QChatRecvSystemNotificationResp) |

##### Returns

`void`

#### Defined in

[ts/qchat_def/system_notification_def.ts:131](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/system_notification_def.ts#L131)

___

### SendSystemNotificationCallback

Ƭ **SendSystemNotificationCallback**: (`resp`: [`QChatSendSystemNotificationResp`](../wiki/qchat_def.system_notification_def.QChatSendSystemNotificationResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

发送系统消息回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatSendSystemNotificationResp`](../wiki/qchat_def.system_notification_def.QChatSendSystemNotificationResp) |

##### Returns

`void`

#### Defined in

[ts/qchat_def/system_notification_def.ts:133](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/system_notification_def.ts#L133)

___

### SystemNotificationUpdatedCallback

Ƭ **SystemNotificationUpdatedCallback**: (`resp`: [`QChatSystemNotificationUpdatedResp`](../wiki/qchat_def.system_notification_def.QChatSystemNotificationUpdatedResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

消息更新回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatSystemNotificationUpdatedResp`](../wiki/qchat_def.system_notification_def.QChatSystemNotificationUpdatedResp) |

##### Returns

`void`

#### Defined in

[ts/qchat_def/system_notification_def.ts:135](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/system_notification_def.ts#L135)

___

### UpdateSystemNotificationCallback

Ƭ **UpdateSystemNotificationCallback**: (`resp`: [`QChatUpdateSystemNotificationResp`](../wiki/qchat_def.system_notification_def.QChatUpdateSystemNotificationResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

更新系统通知回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatUpdateSystemNotificationResp`](../wiki/qchat_def.system_notification_def.QChatUpdateSystemNotificationResp) |

##### Returns

`void`

#### Defined in

[ts/qchat_def/system_notification_def.ts:137](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/system_notification_def.ts#L137)

___

### MarkReadSystemNotificationCallback

Ƭ **MarkReadSystemNotificationCallback**: (`resp`: [`QChatMarkSystemNotificationsReadResp`](../wiki/qchat_def.system_notification_def#qchatmarksystemnotificationsreadresp)) => `void`

#### Type declaration

▸ (`resp`): `void`

标记系统通知消息已读回调函数

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatMarkSystemNotificationsReadResp`](../wiki/qchat_def.system_notification_def#qchatmarksystemnotificationsreadresp) |

##### Returns

`void`

#### Defined in

[ts/qchat_def/system_notification_def.ts:139](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/system_notification_def.ts#L139)

___

### RecvTypingEventCallback

Ƭ **RecvTypingEventCallback**: (`resp`: [`QChatRecvTypingEventResp`](../wiki/qchat_def.system_notification_def.QChatRecvTypingEventResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

接收圈组正在输入事件回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatRecvTypingEventResp`](../wiki/qchat_def.system_notification_def.QChatRecvTypingEventResp) |

##### Returns

`void`

#### Defined in

[ts/qchat_def/system_notification_def.ts:141](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/system_notification_def.ts#L141)

___

### SendTypingEventCallback

Ƭ **SendTypingEventCallback**: (`resp`: [`QChatSendTypingEventResp`](../wiki/qchat_def.system_notification_def.QChatSendTypingEventResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

发送圈组正在输入事件回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatSendTypingEventResp`](../wiki/qchat_def.system_notification_def.QChatSendTypingEventResp) |

##### Returns

`void`

#### Defined in

[ts/qchat_def/system_notification_def.ts:143](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/system_notification_def.ts#L143)
