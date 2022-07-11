# Class: ChatRoomModule

[chatroom/chatroom](../wiki/chatroom.chatroom).ChatRoomModule

## Hierarchy

- `EventEmitter`<[`ChatRoomEvents`](../wiki/chatroom.chatroom.ChatRoomEvents)\>

  ↳ **`ChatRoomModule`**

## Table of contents

### Methods

- [eventNames](../wiki/chatroom.chatroom.ChatRoomModule#eventnames)
- [listeners](../wiki/chatroom.chatroom.ChatRoomModule#listeners)
- [listenerCount](../wiki/chatroom.chatroom.ChatRoomModule#listenercount)
- [emit](../wiki/chatroom.chatroom.ChatRoomModule#emit)
- [on](../wiki/chatroom.chatroom.ChatRoomModule#on)
- [addListener](../wiki/chatroom.chatroom.ChatRoomModule#addlistener)
- [once](../wiki/chatroom.chatroom.ChatRoomModule#once)
- [removeListener](../wiki/chatroom.chatroom.ChatRoomModule#removelistener)
- [off](../wiki/chatroom.chatroom.ChatRoomModule#off)
- [removeAllListeners](../wiki/chatroom.chatroom.ChatRoomModule#removealllisteners)
- [initEventHandlers](../wiki/chatroom.chatroom.ChatRoomModule#initeventhandlers)
- [init](../wiki/chatroom.chatroom.ChatRoomModule#init)
- [cleanup](../wiki/chatroom.chatroom.ChatRoomModule#cleanup)
- [independentEnter](../wiki/chatroom.chatroom.ChatRoomModule#independententer)
- [anonymousEnter](../wiki/chatroom.chatroom.ChatRoomModule#anonymousenter)
- [enter](../wiki/chatroom.chatroom.ChatRoomModule#enter)
- [exit](../wiki/chatroom.chatroom.ChatRoomModule#exit)
- [getLoginState](../wiki/chatroom.chatroom.ChatRoomModule#getloginstate)
- [setMsgsBatchReport](../wiki/chatroom.chatroom.ChatRoomModule#setmsgsbatchreport)
- [sendMsg](../wiki/chatroom.chatroom.ChatRoomModule#sendmsg)
- [getMembersOnlineAsync](../wiki/chatroom.chatroom.ChatRoomModule#getmembersonlineasync)
- [getMembersByTagOnlineAsync](../wiki/chatroom.chatroom.ChatRoomModule#getmembersbytagonlineasync)
- [getMembersCountByTagOnlineAsync](../wiki/chatroom.chatroom.ChatRoomModule#getmemberscountbytagonlineasync)
- [getMessageHistoryOnlineAsync](../wiki/chatroom.chatroom.ChatRoomModule#getmessagehistoryonlineasync)
- [setMemberAttributeOnlineAsync](../wiki/chatroom.chatroom.ChatRoomModule#setmemberattributeonlineasync)
- [getInfoAsync](../wiki/chatroom.chatroom.ChatRoomModule#getinfoasync)
- [getMemberInfoByIDsAsync](../wiki/chatroom.chatroom.ChatRoomModule#getmemberinfobyidsasync)
- [kickMemberAsync](../wiki/chatroom.chatroom.ChatRoomModule#kickmemberasync)
- [setProxy](../wiki/chatroom.chatroom.ChatRoomModule#setproxy)
- [tempMuteMemberAsync](../wiki/chatroom.chatroom.ChatRoomModule#tempmutememberasync)
- [tempMuteMemberByTagAsync](../wiki/chatroom.chatroom.ChatRoomModule#tempmutememberbytagasync)
- [updateRoomInfoAsync](../wiki/chatroom.chatroom.ChatRoomModule#updateroominfoasync)
- [updateMyRoomRoleAsync](../wiki/chatroom.chatroom.ChatRoomModule#updatemyroomroleasync)
- [queueOfferAsync](../wiki/chatroom.chatroom.ChatRoomModule#queueofferasync)
- [queuePollAsync](../wiki/chatroom.chatroom.ChatRoomModule#queuepollasync)
- [queueListAsync](../wiki/chatroom.chatroom.ChatRoomModule#queuelistasync)
- [queueHeaderAsync](../wiki/chatroom.chatroom.ChatRoomModule#queueheaderasync)
- [queueDropAsync](../wiki/chatroom.chatroom.ChatRoomModule#queuedropasync)
- [queueBatchUpdateAsync](../wiki/chatroom.chatroom.ChatRoomModule#queuebatchupdateasync)
- [updateLocation](../wiki/chatroom.chatroom.ChatRoomModule#updatelocation)
- [updateTags](../wiki/chatroom.chatroom.ChatRoomModule#updatetags)

### Properties

- [chatroom](../wiki/chatroom.chatroom.ChatRoomModule#chatroom)

### Constructors

- [constructor](../wiki/chatroom.chatroom.ChatRoomModule#constructor)

## Methods

### eventNames

▸ **eventNames**(): keyof [`ChatRoomEvents`](../wiki/chatroom.chatroom.ChatRoomEvents)[]

Return an array listing the events for which the emitter has registered
listeners.

#### Returns

keyof [`ChatRoomEvents`](../wiki/chatroom.chatroom.ChatRoomEvents)[]

#### Inherited from

EventEmitter.eventNames

___

### listeners

▸ **listeners**<`T`\>(`event`): (...`args`: `ArgumentMap`<[`ChatRoomEvents`](../wiki/chatroom.chatroom.ChatRoomEvents)\>[`Extract`<`T`, keyof [`ChatRoomEvents`](../wiki/chatroom.chatroom.ChatRoomEvents)\>]) => `void`[]

Return the listeners registered for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`ChatRoomEvents`](../wiki/chatroom.chatroom.ChatRoomEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |

#### Returns

(...`args`: `ArgumentMap`<[`ChatRoomEvents`](../wiki/chatroom.chatroom.ChatRoomEvents)\>[`Extract`<`T`, keyof [`ChatRoomEvents`](../wiki/chatroom.chatroom.ChatRoomEvents)\>]) => `void`[]

#### Inherited from

EventEmitter.listeners

___

### listenerCount

▸ **listenerCount**(`event`): `number`

Return the number of listeners listening to a given event.

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | keyof [`ChatRoomEvents`](../wiki/chatroom.chatroom.ChatRoomEvents) |

#### Returns

`number`

#### Inherited from

EventEmitter.listenerCount

___

### emit

▸ **emit**<`T`\>(`event`, ...`args`): `boolean`

Calls each of the listeners registered for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`ChatRoomEvents`](../wiki/chatroom.chatroom.ChatRoomEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `...args` | `ArgumentMap`<[`ChatRoomEvents`](../wiki/chatroom.chatroom.ChatRoomEvents)\>[`Extract`<`T`, keyof [`ChatRoomEvents`](../wiki/chatroom.chatroom.ChatRoomEvents)\>] |

#### Returns

`boolean`

#### Inherited from

EventEmitter.emit

___

### on

▸ **on**<`T`\>(`event`, `fn`, `context?`): [`ChatRoomModule`](../wiki/chatroom.chatroom.ChatRoomModule)

Add a listener for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`ChatRoomEvents`](../wiki/chatroom.chatroom.ChatRoomEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`ChatRoomEvents`](../wiki/chatroom.chatroom.ChatRoomEvents)\>[`Extract`<`T`, keyof [`ChatRoomEvents`](../wiki/chatroom.chatroom.ChatRoomEvents)\>]) => `void` |
| `context?` | `any` |

#### Returns

[`ChatRoomModule`](../wiki/chatroom.chatroom.ChatRoomModule)

#### Inherited from

EventEmitter.on

___

### addListener

▸ **addListener**<`T`\>(`event`, `fn`, `context?`): [`ChatRoomModule`](../wiki/chatroom.chatroom.ChatRoomModule)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`ChatRoomEvents`](../wiki/chatroom.chatroom.ChatRoomEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`ChatRoomEvents`](../wiki/chatroom.chatroom.ChatRoomEvents)\>[`Extract`<`T`, keyof [`ChatRoomEvents`](../wiki/chatroom.chatroom.ChatRoomEvents)\>]) => `void` |
| `context?` | `any` |

#### Returns

[`ChatRoomModule`](../wiki/chatroom.chatroom.ChatRoomModule)

#### Inherited from

EventEmitter.addListener

___

### once

▸ **once**<`T`\>(`event`, `fn`, `context?`): [`ChatRoomModule`](../wiki/chatroom.chatroom.ChatRoomModule)

Add a one-time listener for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`ChatRoomEvents`](../wiki/chatroom.chatroom.ChatRoomEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`ChatRoomEvents`](../wiki/chatroom.chatroom.ChatRoomEvents)\>[`Extract`<`T`, keyof [`ChatRoomEvents`](../wiki/chatroom.chatroom.ChatRoomEvents)\>]) => `void` |
| `context?` | `any` |

#### Returns

[`ChatRoomModule`](../wiki/chatroom.chatroom.ChatRoomModule)

#### Inherited from

EventEmitter.once

___

### removeListener

▸ **removeListener**<`T`\>(`event`, `fn?`, `context?`, `once?`): [`ChatRoomModule`](../wiki/chatroom.chatroom.ChatRoomModule)

Remove the listeners of a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`ChatRoomEvents`](../wiki/chatroom.chatroom.ChatRoomEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn?` | (...`args`: `ArgumentMap`<[`ChatRoomEvents`](../wiki/chatroom.chatroom.ChatRoomEvents)\>[`Extract`<`T`, keyof [`ChatRoomEvents`](../wiki/chatroom.chatroom.ChatRoomEvents)\>]) => `void` |
| `context?` | `any` |
| `once?` | `boolean` |

#### Returns

[`ChatRoomModule`](../wiki/chatroom.chatroom.ChatRoomModule)

#### Inherited from

EventEmitter.removeListener

___

### off

▸ **off**<`T`\>(`event`, `fn?`, `context?`, `once?`): [`ChatRoomModule`](../wiki/chatroom.chatroom.ChatRoomModule)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`ChatRoomEvents`](../wiki/chatroom.chatroom.ChatRoomEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn?` | (...`args`: `ArgumentMap`<[`ChatRoomEvents`](../wiki/chatroom.chatroom.ChatRoomEvents)\>[`Extract`<`T`, keyof [`ChatRoomEvents`](../wiki/chatroom.chatroom.ChatRoomEvents)\>]) => `void` |
| `context?` | `any` |
| `once?` | `boolean` |

#### Returns

[`ChatRoomModule`](../wiki/chatroom.chatroom.ChatRoomModule)

#### Inherited from

EventEmitter.off

___

### removeAllListeners

▸ **removeAllListeners**(`event?`): [`ChatRoomModule`](../wiki/chatroom.chatroom.ChatRoomModule)

Remove all listeners, or those of the specified event.

#### Parameters

| Name | Type |
| :------ | :------ |
| `event?` | keyof [`ChatRoomEvents`](../wiki/chatroom.chatroom.ChatRoomEvents) |

#### Returns

[`ChatRoomModule`](../wiki/chatroom.chatroom.ChatRoomModule)

#### Inherited from

EventEmitter.removeAllListeners

___

### initEventHandlers

▸ **initEventHandlers**(): `void`

#### Returns

`void`

___

### init

▸ **init**(`app_install_dir`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `app_install_dir` | `string` |
| `json_extension` | `string` |

#### Returns

`boolean`

___

### cleanup

▸ **cleanup**(`json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `json_extension` | `string` |

#### Returns

`void`

___

### independentEnter

▸ **independentEnter**(`room_id`, `info`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `info` | [`ChatRoomIndependentEnterInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomIndependentEnterInfo) |

#### Returns

`boolean`

___

### anonymousEnter

▸ **anonymousEnter**(`room_id`, `anonymity_info`, `info`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `anonymity_info` | [`ChatRoomAnoymityEnterInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomAnoymityEnterInfo) |
| `info` | [`ChatRoomEnterInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomEnterInfo) |
| `json_extension` | `string` |

#### Returns

`boolean`

___

### enter

▸ **enter**(`room_id`, `request_login_data`, `info`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `request_login_data` | `string` |
| `info` | [`ChatRoomEnterInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomEnterInfo) |
| `json_extension` | `string` |

#### Returns

`boolean`

___

### exit

▸ **exit**(`room_id`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `json_extension` | `string` |

#### Returns

`void`

___

### getLoginState

▸ **getLoginState**(`room_id`, `json_extension`): [`NIMChatRoomLoginState`](../wiki/chatroom_def.chatroom_def.NIMChatRoomLoginState)

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `json_extension` | `string` |

#### Returns

[`NIMChatRoomLoginState`](../wiki/chatroom_def.chatroom_def.NIMChatRoomLoginState)

___

### setMsgsBatchReport

▸ **setMsgsBatchReport**(`set_batch`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `set_batch` | `boolean` |
| `json_extension` | `string` |

#### Returns

`void`

___

### sendMsg

▸ **sendMsg**(`room_id`, `msg`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `msg` | [`ChatRoomMessage`](../wiki/chatroom_def.chatroom_def.ChatRoomMessage) |
| `json_extension` | `string` |

#### Returns

`boolean`

___

### getMembersOnlineAsync

▸ **getMembersOnlineAsync**(`room_id`, `parameters`, `callback`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `parameters` | [`ChatRoomGetMembersParameters`](../wiki/chatroom_def.chatroom_def.ChatRoomGetMembersParameters) |
| `callback` | [`GetMembersCallback`](../wiki/chatroom_def.chatroom_def#getmemberscallback) |
| `json_extension` | `string` |

#### Returns

`void`

___

### getMembersByTagOnlineAsync

▸ **getMembersByTagOnlineAsync**(`room_id`, `parameters`, `callback`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `parameters` | [`ChatRoomGetMembersParameters`](../wiki/chatroom_def.chatroom_def.ChatRoomGetMembersParameters) |
| `callback` | [`GetMembersCallback`](../wiki/chatroom_def.chatroom_def#getmemberscallback) |
| `json_extension` | `string` |

#### Returns

`void`

___

### getMembersCountByTagOnlineAsync

▸ **getMembersCountByTagOnlineAsync**(`room_id`, `parameters`, `callback`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `parameters` | [`ChatRoomGetMembersParameters`](../wiki/chatroom_def.chatroom_def.ChatRoomGetMembersParameters) |
| `callback` | [`GetMembersCountByTagCallback`](../wiki/chatroom_def.chatroom_def#getmemberscountbytagcallback) |
| `json_extension` | `string` |

#### Returns

`void`

___

### getMessageHistoryOnlineAsync

▸ **getMessageHistoryOnlineAsync**(`room_id`, `parameters`, `callback`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `parameters` | [`ChatRoomGetMsgHistoryParameters`](../wiki/chatroom_def.chatroom_def.ChatRoomGetMsgHistoryParameters) |
| `callback` | [`GetMsgHistoryCallback`](../wiki/chatroom_def.chatroom_def#getmsghistorycallback) |
| `json_extension` | `string` |

#### Returns

`void`

___

### setMemberAttributeOnlineAsync

▸ **setMemberAttributeOnlineAsync**(`room_id`, `parameters`, `callback`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `parameters` | [`ChatRoomSetMemberAttributeParameters`](../wiki/chatroom_def.chatroom_def.ChatRoomSetMemberAttributeParameters) |
| `callback` | [`SetMemberAttributeCallback`](../wiki/chatroom_def.chatroom_def#setmemberattributecallback) |
| `json_extension` | `string` |

#### Returns

`void`

___

### getInfoAsync

▸ **getInfoAsync**(`room_id`, `callback`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `callback` | [`GetChatRoomInfoCallback`](../wiki/chatroom_def.chatroom_def#getchatroominfocallback) |
| `json_extension` | `string` |

#### Returns

`void`

___

### getMemberInfoByIDsAsync

▸ **getMemberInfoByIDsAsync**(`room_id`, `ids`, `callback`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `ids` | `string`[] |
| `callback` | [`GetMembersCallback`](../wiki/chatroom_def.chatroom_def#getmemberscallback) |
| `json_extension` | `string` |

#### Returns

`void`

___

### kickMemberAsync

▸ **kickMemberAsync**(`room_id`, `id`, `notify_ext`, `callback`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `id` | `string` |
| `notify_ext` | `string` |
| `callback` | [`KickMemberCallback`](../wiki/chatroom_def.chatroom_def#kickmembercallback) |
| `json_extension` | `string` |

#### Returns

`void`

___

### setProxy

▸ **setProxy**(`type`, `host`, `port`, `user`, `password`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | [`NIMChatRoomProxyType`](../wiki/chatroom_def.chatroom_def.NIMChatRoomProxyType) |
| `host` | `string` |
| `port` | `number` |
| `user` | `string` |
| `password` | `string` |

#### Returns

`void`

___

### tempMuteMemberAsync

▸ **tempMuteMemberAsync**(`room_id`, `accid`, `duration`, `need_notify`, `notify_ext`, `callback`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `accid` | `string` |
| `duration` | `number` |
| `need_notify` | `boolean` |
| `notify_ext` | `string` |
| `callback` | [`TempMuteMemberCallback`](../wiki/chatroom_def.chatroom_def#tempmutemembercallback) |
| `json_extension` | `string` |

#### Returns

`void`

___

### tempMuteMemberByTagAsync

▸ **tempMuteMemberByTagAsync**(`room_id`, `target_tag`, `duration`, `need_notify`, `notify_ext`, `callback`, `notify_tags`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `target_tag` | `string` |
| `duration` | `number` |
| `need_notify` | `boolean` |
| `notify_ext` | `string` |
| `callback` | [`TempMuteMemberCallback`](../wiki/chatroom_def.chatroom_def#tempmutemembercallback) |
| `notify_tags` | `string` |
| `json_extension` | `string` |

#### Returns

`void`

___

### updateRoomInfoAsync

▸ **updateRoomInfoAsync**(`room_id`, `room_info`, `need_notify`, `notify_ext`, `callback`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `room_info` | [`ChatRoomInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomInfo) |
| `need_notify` | `boolean` |
| `notify_ext` | `string` |
| `callback` | [`UpdateRoomInfoCallback`](../wiki/chatroom_def.chatroom_def#updateroominfocallback) |
| `json_extension` | `string` |

#### Returns

`void`

___

### updateMyRoomRoleAsync

▸ **updateMyRoomRoleAsync**(`room_id`, `info`, `need_notify`, `notify_ext`, `callback`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `info` | [`ChatRoomMemberInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomMemberInfo) |
| `need_notify` | `boolean` |
| `notify_ext` | `string` |
| `callback` | [`UpdateMyRoomRoleCallback`](../wiki/chatroom_def.chatroom_def#updatemyroomrolecallback) |
| `json_extension` | `string` |

#### Returns

`void`

___

### queueOfferAsync

▸ **queueOfferAsync**(`room_id`, `element`, `option`, `callback`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `element` | [`ChatRoomQueueElement`](../wiki/chatroom_def.chatroom_def.ChatRoomQueueElement) |
| `option` | [`ChatRoomQueueOfferOption`](../wiki/chatroom_def.chatroom_def.ChatRoomQueueOfferOption) |
| `callback` | [`QueueOfferCallback`](../wiki/chatroom_def.chatroom_def#queueoffercallback) |
| `json_extension` | `string` |

#### Returns

`void`

___

### queuePollAsync

▸ **queuePollAsync**(`room_id`, `element_key`, `callback`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `element_key` | `string` |
| `callback` | [`QueuePollCallback`](../wiki/chatroom_def.chatroom_def#queuepollcallback) |
| `json_extension` | `string` |

#### Returns

`void`

___

### queueListAsync

▸ **queueListAsync**(`room_id`, `callback`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `callback` | [`QueueListCallback`](../wiki/chatroom_def.chatroom_def#queuelistcallback) |
| `json_extension` | `string` |

#### Returns

`void`

___

### queueHeaderAsync

▸ **queueHeaderAsync**(`room_id`, `callback`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `callback` | [`QueueHeaderCallback`](../wiki/chatroom_def.chatroom_def#queueheadercallback) |
| `json_extension` | `string` |

#### Returns

`void`

___

### queueDropAsync

▸ **queueDropAsync**(`room_id`, `callback`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `callback` | [`QueueDropCallback`](../wiki/chatroom_def.chatroom_def#queuedropcallback) |
| `json_extension` | `string` |

#### Returns

`void`

___

### queueBatchUpdateAsync

▸ **queueBatchUpdateAsync**(`room_id`, `batch_elements`, `need_notify`, `notify_ext`, `callback`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `batch_elements` | [`ChatRoomQueueElement`](../wiki/chatroom_def.chatroom_def.ChatRoomQueueElement)[] |
| `need_notify` | `boolean` |
| `notify_ext` | `string` |
| `callback` | [`QueueBatchUpdateCallback`](../wiki/chatroom_def.chatroom_def#queuebatchupdatecallback) |
| `json_extension` | `string` |

#### Returns

`void`

___

### updateLocation

▸ **updateLocation**(`room_id`, `location`, `callback`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `location` | [`NIMChatRoomLocation`](../wiki/chatroom_def.chatroom_def.NIMChatRoomLocation) |
| `callback` | [`UpdateLocationCallback`](../wiki/chatroom_def.chatroom_def#updatelocationcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

___

### updateTags

▸ **updateTags**(`room_id`, `tags_info`, `callback`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `tags_info` | [`ChatRoomUpdateTagsInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomUpdateTagsInfo) |
| `callback` | [`UpdateTagsCallback`](../wiki/chatroom_def.chatroom_def#updatetagscallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

## Properties

### chatroom

• **chatroom**: `any`

#### Defined in

[ts/chatroom/chatroom.ts:60](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom/chatroom.ts#L60)

## Constructors

### constructor

• **new ChatRoomModule**()

#### Overrides

EventEmitter&lt;ChatRoomEvents\&gt;.constructor
