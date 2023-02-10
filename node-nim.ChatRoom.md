# Class: ChatRoom

[node-nim](../wiki/node-nim).ChatRoom

## Hierarchy

- [`ChatRoomModule`](../wiki/chatroom.chatroom.ChatRoomModule)

  ↳ **`ChatRoom`**

## Table of contents

### Methods

- [eventNames](../wiki/node-nim.ChatRoom#eventnames)
- [listeners](../wiki/node-nim.ChatRoom#listeners)
- [listenerCount](../wiki/node-nim.ChatRoom#listenercount)
- [emit](../wiki/node-nim.ChatRoom#emit)
- [on](../wiki/node-nim.ChatRoom#on)
- [addListener](../wiki/node-nim.ChatRoom#addlistener)
- [once](../wiki/node-nim.ChatRoom#once)
- [removeListener](../wiki/node-nim.ChatRoom#removelistener)
- [off](../wiki/node-nim.ChatRoom#off)
- [removeAllListeners](../wiki/node-nim.ChatRoom#removealllisteners)
- [initEventHandlers](../wiki/node-nim.ChatRoom#initeventhandlers)
- [init](../wiki/node-nim.ChatRoom#init)
- [cleanup](../wiki/node-nim.ChatRoom#cleanup)
- [independentEnter](../wiki/node-nim.ChatRoom#independententer)
- [anonymousEnter](../wiki/node-nim.ChatRoom#anonymousenter)
- [enter](../wiki/node-nim.ChatRoom#enter)
- [exit](../wiki/node-nim.ChatRoom#exit)
- [getLoginState](../wiki/node-nim.ChatRoom#getloginstate)
- [setMsgsBatchReport](../wiki/node-nim.ChatRoom#setmsgsbatchreport)
- [sendMsg](../wiki/node-nim.ChatRoom#sendmsg)
- [getMembersOnlineAsync](../wiki/node-nim.ChatRoom#getmembersonlineasync)
- [getMembersByTagOnlineAsync](../wiki/node-nim.ChatRoom#getmembersbytagonlineasync)
- [getMembersCountByTagOnlineAsync](../wiki/node-nim.ChatRoom#getmemberscountbytagonlineasync)
- [getMessageHistoryOnlineAsync](../wiki/node-nim.ChatRoom#getmessagehistoryonlineasync)
- [getMessageHistoryByTagsOnlineAsync](../wiki/node-nim.ChatRoom#getmessagehistorybytagsonlineasync)
- [setMemberAttributeOnlineAsync](../wiki/node-nim.ChatRoom#setmemberattributeonlineasync)
- [getInfoAsync](../wiki/node-nim.ChatRoom#getinfoasync)
- [getMemberInfoByIDsAsync](../wiki/node-nim.ChatRoom#getmemberinfobyidsasync)
- [kickMemberAsync](../wiki/node-nim.ChatRoom#kickmemberasync)
- [setProxy](../wiki/node-nim.ChatRoom#setproxy)
- [tempMuteMemberAsync](../wiki/node-nim.ChatRoom#tempmutememberasync)
- [tempMuteMemberByTagAsync](../wiki/node-nim.ChatRoom#tempmutememberbytagasync)
- [updateRoomInfoAsync](../wiki/node-nim.ChatRoom#updateroominfoasync)
- [updateMyRoomRoleAsync](../wiki/node-nim.ChatRoom#updatemyroomroleasync)
- [queueOfferAsync](../wiki/node-nim.ChatRoom#queueofferasync)
- [queuePollAsync](../wiki/node-nim.ChatRoom#queuepollasync)
- [queueListAsync](../wiki/node-nim.ChatRoom#queuelistasync)
- [queueHeaderAsync](../wiki/node-nim.ChatRoom#queueheaderasync)
- [queueDropAsync](../wiki/node-nim.ChatRoom#queuedropasync)
- [queueBatchUpdateAsync](../wiki/node-nim.ChatRoom#queuebatchupdateasync)
- [updateLocation](../wiki/node-nim.ChatRoom#updatelocation)
- [updateTags](../wiki/node-nim.ChatRoom#updatetags)

### Properties

- [chatroom](../wiki/node-nim.ChatRoom#chatroom)

### Constructors

- [constructor](../wiki/node-nim.ChatRoom#constructor)

## Methods

### eventNames

▸ **eventNames**(): keyof [`ChatRoomEvents`](../wiki/chatroom.chatroom.ChatRoomEvents)[]

Return an array listing the events for which the emitter has registered
listeners.

#### Returns

keyof [`ChatRoomEvents`](../wiki/chatroom.chatroom.ChatRoomEvents)[]

#### Inherited from

[ChatRoomModule](../wiki/chatroom.chatroom.ChatRoomModule).[eventNames](../wiki/chatroom.chatroom.ChatRoomModule#eventnames)

#### Defined in

node_modules/eventemitter3/index.d.ts:15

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

[ChatRoomModule](../wiki/chatroom.chatroom.ChatRoomModule).[listeners](../wiki/chatroom.chatroom.ChatRoomModule#listeners)

#### Defined in

node_modules/eventemitter3/index.d.ts:20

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

[ChatRoomModule](../wiki/chatroom.chatroom.ChatRoomModule).[listenerCount](../wiki/chatroom.chatroom.ChatRoomModule#listenercount)

#### Defined in

node_modules/eventemitter3/index.d.ts:27

___

### emit

▸ **emit**<`T`\>(`event`, `...args`): `boolean`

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

[ChatRoomModule](../wiki/chatroom.chatroom.ChatRoomModule).[emit](../wiki/chatroom.chatroom.ChatRoomModule#emit)

#### Defined in

node_modules/eventemitter3/index.d.ts:32

___

### on

▸ **on**<`T`\>(`event`, `fn`, `context?`): [`ChatRoom`](../wiki/node-nim.ChatRoom)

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

[`ChatRoom`](../wiki/node-nim.ChatRoom)

#### Inherited from

[ChatRoomModule](../wiki/chatroom.chatroom.ChatRoomModule).[on](../wiki/chatroom.chatroom.ChatRoomModule#on)

#### Defined in

node_modules/eventemitter3/index.d.ts:40

___

### addListener

▸ **addListener**<`T`\>(`event`, `fn`, `context?`): [`ChatRoom`](../wiki/node-nim.ChatRoom)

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

[`ChatRoom`](../wiki/node-nim.ChatRoom)

#### Inherited from

[ChatRoomModule](../wiki/chatroom.chatroom.ChatRoomModule).[addListener](../wiki/chatroom.chatroom.ChatRoomModule#addlistener)

#### Defined in

node_modules/eventemitter3/index.d.ts:45

___

### once

▸ **once**<`T`\>(`event`, `fn`, `context?`): [`ChatRoom`](../wiki/node-nim.ChatRoom)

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

[`ChatRoom`](../wiki/node-nim.ChatRoom)

#### Inherited from

[ChatRoomModule](../wiki/chatroom.chatroom.ChatRoomModule).[once](../wiki/chatroom.chatroom.ChatRoomModule#once)

#### Defined in

node_modules/eventemitter3/index.d.ts:54

___

### removeListener

▸ **removeListener**<`T`\>(`event`, `fn?`, `context?`, `once?`): [`ChatRoom`](../wiki/node-nim.ChatRoom)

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

[`ChatRoom`](../wiki/node-nim.ChatRoom)

#### Inherited from

[ChatRoomModule](../wiki/chatroom.chatroom.ChatRoomModule).[removeListener](../wiki/chatroom.chatroom.ChatRoomModule#removelistener)

#### Defined in

node_modules/eventemitter3/index.d.ts:63

___

### off

▸ **off**<`T`\>(`event`, `fn?`, `context?`, `once?`): [`ChatRoom`](../wiki/node-nim.ChatRoom)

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

[`ChatRoom`](../wiki/node-nim.ChatRoom)

#### Inherited from

[ChatRoomModule](../wiki/chatroom.chatroom.ChatRoomModule).[off](../wiki/chatroom.chatroom.ChatRoomModule#off)

#### Defined in

node_modules/eventemitter3/index.d.ts:69

___

### removeAllListeners

▸ **removeAllListeners**(`event?`): [`ChatRoom`](../wiki/node-nim.ChatRoom)

Remove all listeners, or those of the specified event.

#### Parameters

| Name | Type |
| :------ | :------ |
| `event?` | keyof [`ChatRoomEvents`](../wiki/chatroom.chatroom.ChatRoomEvents) |

#### Returns

[`ChatRoom`](../wiki/node-nim.ChatRoom)

#### Inherited from

[ChatRoomModule](../wiki/chatroom.chatroom.ChatRoomModule).[removeAllListeners](../wiki/chatroom.chatroom.ChatRoomModule#removealllisteners)

#### Defined in

node_modules/eventemitter3/index.d.ts:79

___

### initEventHandlers

▸ **initEventHandlers**(): `void`

#### Returns

`void`

#### Inherited from

[ChatRoomModule](../wiki/chatroom.chatroom.ChatRoomModule).[initEventHandlers](../wiki/chatroom.chatroom.ChatRoomModule#initeventhandlers)

#### Defined in

ts/chatroom/chatroom.ts:70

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

#### Inherited from

[ChatRoomModule](../wiki/chatroom.chatroom.ChatRoomModule).[init](../wiki/chatroom.chatroom.ChatRoomModule#init)

#### Defined in

ts/chatroom/chatroom.ts:74

___

### cleanup

▸ **cleanup**(`json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `json_extension` | `string` |

#### Returns

`void`

#### Inherited from

[ChatRoomModule](../wiki/chatroom.chatroom.ChatRoomModule).[cleanup](../wiki/chatroom.chatroom.ChatRoomModule#cleanup)

#### Defined in

ts/chatroom/chatroom.ts:78

___

### independentEnter

▸ **independentEnter**(`room_id`, `info`, `config`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `info` | [`ChatRoomIndependentEnterInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomIndependentEnterInfo) |
| `config` | [`ChatRoomConfig`](../wiki/chatroom_def.chatroom_def.ChatRoomConfig) |

#### Returns

`boolean`

#### Inherited from

[ChatRoomModule](../wiki/chatroom.chatroom.ChatRoomModule).[independentEnter](../wiki/chatroom.chatroom.ChatRoomModule#independententer)

#### Defined in

ts/chatroom/chatroom.ts:82

___

### anonymousEnter

▸ **anonymousEnter**(`room_id`, `anonymity_info`, `info`, `config`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `anonymity_info` | [`ChatRoomAnoymityEnterInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomAnoymityEnterInfo) |
| `info` | [`ChatRoomEnterInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomEnterInfo) |
| `config` | [`ChatRoomConfig`](../wiki/chatroom_def.chatroom_def.ChatRoomConfig) |

#### Returns

`boolean`

#### Inherited from

[ChatRoomModule](../wiki/chatroom.chatroom.ChatRoomModule).[anonymousEnter](../wiki/chatroom.chatroom.ChatRoomModule#anonymousenter)

#### Defined in

ts/chatroom/chatroom.ts:86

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

#### Inherited from

[ChatRoomModule](../wiki/chatroom.chatroom.ChatRoomModule).[enter](../wiki/chatroom.chatroom.ChatRoomModule#enter)

#### Defined in

ts/chatroom/chatroom.ts:90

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

#### Inherited from

[ChatRoomModule](../wiki/chatroom.chatroom.ChatRoomModule).[exit](../wiki/chatroom.chatroom.ChatRoomModule#exit)

#### Defined in

ts/chatroom/chatroom.ts:94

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

#### Inherited from

[ChatRoomModule](../wiki/chatroom.chatroom.ChatRoomModule).[getLoginState](../wiki/chatroom.chatroom.ChatRoomModule#getloginstate)

#### Defined in

ts/chatroom/chatroom.ts:98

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

#### Inherited from

[ChatRoomModule](../wiki/chatroom.chatroom.ChatRoomModule).[setMsgsBatchReport](../wiki/chatroom.chatroom.ChatRoomModule#setmsgsbatchreport)

#### Defined in

ts/chatroom/chatroom.ts:102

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

#### Inherited from

[ChatRoomModule](../wiki/chatroom.chatroom.ChatRoomModule).[sendMsg](../wiki/chatroom.chatroom.ChatRoomModule#sendmsg)

#### Defined in

ts/chatroom/chatroom.ts:106

___

### getMembersOnlineAsync

▸ **getMembersOnlineAsync**(`room_id`, `parameters`, `cb`, `json_extension`): `Promise`<[`number`, `number`, [`ChatRoomMemberInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomMemberInfo)[]]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `parameters` | [`ChatRoomGetMembersParameters`](../wiki/chatroom_def.chatroom_def.ChatRoomGetMembersParameters) |
| `cb` | ``null`` \| [`GetMembersCallback`](../wiki/chatroom_def.chatroom_def#getmemberscallback) |
| `json_extension` | `string` |

#### Returns

`Promise`<[`number`, `number`, [`ChatRoomMemberInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomMemberInfo)[]]\>

#### Inherited from

[ChatRoomModule](../wiki/chatroom.chatroom.ChatRoomModule).[getMembersOnlineAsync](../wiki/chatroom.chatroom.ChatRoomModule#getmembersonlineasync)

#### Defined in

ts/chatroom/chatroom.ts:110

___

### getMembersByTagOnlineAsync

▸ **getMembersByTagOnlineAsync**(`room_id`, `parameters`, `cb`, `json_extension`): `Promise`<[`number`, `number`, [`ChatRoomMemberInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomMemberInfo)[]]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `parameters` | [`ChatRoomGetMembersByTagParameters`](../wiki/chatroom_def.chatroom_def.ChatRoomGetMembersByTagParameters) |
| `cb` | ``null`` \| [`GetMembersCallback`](../wiki/chatroom_def.chatroom_def#getmemberscallback) |
| `json_extension` | `string` |

#### Returns

`Promise`<[`number`, `number`, [`ChatRoomMemberInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomMemberInfo)[]]\>

#### Inherited from

[ChatRoomModule](../wiki/chatroom.chatroom.ChatRoomModule).[getMembersByTagOnlineAsync](../wiki/chatroom.chatroom.ChatRoomModule#getmembersbytagonlineasync)

#### Defined in

ts/chatroom/chatroom.ts:131

___

### getMembersCountByTagOnlineAsync

▸ **getMembersCountByTagOnlineAsync**(`room_id`, `parameters`, `cb`, `json_extension`): `Promise`<[`number`, [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `number`]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `parameters` | [`ChatRoomGetMembersParameters`](../wiki/chatroom_def.chatroom_def.ChatRoomGetMembersParameters) |
| `cb` | ``null`` \| [`GetMembersCountByTagCallback`](../wiki/chatroom_def.chatroom_def#getmemberscountbytagcallback) |
| `json_extension` | `string` |

#### Returns

`Promise`<[`number`, [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `number`]\>

#### Inherited from

[ChatRoomModule](../wiki/chatroom.chatroom.ChatRoomModule).[getMembersCountByTagOnlineAsync](../wiki/chatroom.chatroom.ChatRoomModule#getmemberscountbytagonlineasync)

#### Defined in

ts/chatroom/chatroom.ts:152

___

### getMessageHistoryOnlineAsync

▸ **getMessageHistoryOnlineAsync**(`room_id`, `parameters`, `cb`, `json_extension`): `Promise`<[`number`, `number`, [`ChatRoomMessage`](../wiki/chatroom_def.chatroom_def.ChatRoomMessage)[]]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `parameters` | [`ChatRoomGetMsgHistoryParameters`](../wiki/chatroom_def.chatroom_def.ChatRoomGetMsgHistoryParameters) |
| `cb` | ``null`` \| [`GetMsgHistoryCallback`](../wiki/chatroom_def.chatroom_def#getmsghistorycallback) |
| `json_extension` | `string` |

#### Returns

`Promise`<[`number`, `number`, [`ChatRoomMessage`](../wiki/chatroom_def.chatroom_def.ChatRoomMessage)[]]\>

#### Inherited from

[ChatRoomModule](../wiki/chatroom.chatroom.ChatRoomModule).[getMessageHistoryOnlineAsync](../wiki/chatroom.chatroom.ChatRoomModule#getmessagehistoryonlineasync)

#### Defined in

ts/chatroom/chatroom.ts:173

___

### getMessageHistoryByTagsOnlineAsync

▸ **getMessageHistoryByTagsOnlineAsync**(`room_id`, `parameters`, `cb`, `json_extension`): `Promise`<[`number`, `number`, [`ChatRoomMessage`](../wiki/chatroom_def.chatroom_def.ChatRoomMessage)[]]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `parameters` | [`ChatRoomGetMsgHistoryByTagsParameters`](../wiki/chatroom_def.chatroom_def.ChatRoomGetMsgHistoryByTagsParameters) |
| `cb` | ``null`` \| [`GetMsgHistoryCallback`](../wiki/chatroom_def.chatroom_def#getmsghistorycallback) |
| `json_extension` | `string` |

#### Returns

`Promise`<[`number`, `number`, [`ChatRoomMessage`](../wiki/chatroom_def.chatroom_def.ChatRoomMessage)[]]\>

#### Inherited from

[ChatRoomModule](../wiki/chatroom.chatroom.ChatRoomModule).[getMessageHistoryByTagsOnlineAsync](../wiki/chatroom.chatroom.ChatRoomModule#getmessagehistorybytagsonlineasync)

#### Defined in

ts/chatroom/chatroom.ts:194

___

### setMemberAttributeOnlineAsync

▸ **setMemberAttributeOnlineAsync**(`room_id`, `parameters`, `cb`, `json_extension`): `Promise`<[`number`, [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`ChatRoomMemberInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomMemberInfo)]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `parameters` | [`ChatRoomSetMemberAttributeParameters`](../wiki/chatroom_def.chatroom_def.ChatRoomSetMemberAttributeParameters) |
| `cb` | ``null`` \| [`SetMemberAttributeCallback`](../wiki/chatroom_def.chatroom_def#setmemberattributecallback) |
| `json_extension` | `string` |

#### Returns

`Promise`<[`number`, [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`ChatRoomMemberInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomMemberInfo)]\>

#### Inherited from

[ChatRoomModule](../wiki/chatroom.chatroom.ChatRoomModule).[setMemberAttributeOnlineAsync](../wiki/chatroom.chatroom.ChatRoomModule#setmemberattributeonlineasync)

#### Defined in

ts/chatroom/chatroom.ts:215

___

### getInfoAsync

▸ **getInfoAsync**(`room_id`, `cb`, `json_extension`): `Promise`<[`number`, [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`ChatRoomInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomInfo)]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `cb` | ``null`` \| [`GetChatRoomInfoCallback`](../wiki/chatroom_def.chatroom_def#getchatroominfocallback) |
| `json_extension` | `string` |

#### Returns

`Promise`<[`number`, [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`ChatRoomInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomInfo)]\>

#### Inherited from

[ChatRoomModule](../wiki/chatroom.chatroom.ChatRoomModule).[getInfoAsync](../wiki/chatroom.chatroom.ChatRoomModule#getinfoasync)

#### Defined in

ts/chatroom/chatroom.ts:236

___

### getMemberInfoByIDsAsync

▸ **getMemberInfoByIDsAsync**(`room_id`, `ids`, `cb`, `json_extension`): `Promise`<[`number`, [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`ChatRoomMemberInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomMemberInfo)[]]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `ids` | `string`[] |
| `cb` | ``null`` \| [`GetMembersCallback`](../wiki/chatroom_def.chatroom_def#getmemberscallback) |
| `json_extension` | `string` |

#### Returns

`Promise`<[`number`, [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`ChatRoomMemberInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomMemberInfo)[]]\>

#### Inherited from

[ChatRoomModule](../wiki/chatroom.chatroom.ChatRoomModule).[getMemberInfoByIDsAsync](../wiki/chatroom.chatroom.ChatRoomModule#getmemberinfobyidsasync)

#### Defined in

ts/chatroom/chatroom.ts:251

___

### kickMemberAsync

▸ **kickMemberAsync**(`room_id`, `id`, `notify_ext`, `cb`, `json_extension`): `Promise`<[`number`, [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `id` | `string` |
| `notify_ext` | `string` |
| `cb` | ``null`` \| [`KickMemberCallback`](../wiki/chatroom_def.chatroom_def#kickmembercallback) |
| `json_extension` | `string` |

#### Returns

`Promise`<[`number`, [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)]\>

#### Inherited from

[ChatRoomModule](../wiki/chatroom.chatroom.ChatRoomModule).[kickMemberAsync](../wiki/chatroom.chatroom.ChatRoomModule#kickmemberasync)

#### Defined in

ts/chatroom/chatroom.ts:272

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

#### Inherited from

[ChatRoomModule](../wiki/chatroom.chatroom.ChatRoomModule).[setProxy](../wiki/chatroom.chatroom.ChatRoomModule#setproxy)

#### Defined in

ts/chatroom/chatroom.ts:289

___

### tempMuteMemberAsync

▸ **tempMuteMemberAsync**(`room_id`, `accid`, `duration`, `need_notify`, `notify_ext`, `cb`, `json_extension`): `Promise`<[`number`, [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`ChatRoomMemberInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomMemberInfo)]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `accid` | `string` |
| `duration` | `number` |
| `need_notify` | `boolean` |
| `notify_ext` | `string` |
| `cb` | ``null`` \| [`TempMuteMemberCallback`](../wiki/chatroom_def.chatroom_def#tempmutemembercallback) |
| `json_extension` | `string` |

#### Returns

`Promise`<[`number`, [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`ChatRoomMemberInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomMemberInfo)]\>

#### Inherited from

[ChatRoomModule](../wiki/chatroom.chatroom.ChatRoomModule).[tempMuteMemberAsync](../wiki/chatroom.chatroom.ChatRoomModule#tempmutememberasync)

#### Defined in

ts/chatroom/chatroom.ts:293

___

### tempMuteMemberByTagAsync

▸ **tempMuteMemberByTagAsync**(`room_id`, `target_tag`, `duration`, `need_notify`, `notify_ext`, `cb`, `notify_tags`, `json_extension`): `Promise`<[`number`, [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`ChatRoomMemberInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomMemberInfo)]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `target_tag` | `string` |
| `duration` | `number` |
| `need_notify` | `boolean` |
| `notify_ext` | `string` |
| `cb` | ``null`` \| [`TempMuteMemberCallback`](../wiki/chatroom_def.chatroom_def#tempmutemembercallback) |
| `notify_tags` | `string` |
| `json_extension` | `string` |

#### Returns

`Promise`<[`number`, [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`ChatRoomMemberInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomMemberInfo)]\>

#### Inherited from

[ChatRoomModule](../wiki/chatroom.chatroom.ChatRoomModule).[tempMuteMemberByTagAsync](../wiki/chatroom.chatroom.ChatRoomModule#tempmutememberbytagasync)

#### Defined in

ts/chatroom/chatroom.ts:320

___

### updateRoomInfoAsync

▸ **updateRoomInfoAsync**(`room_id`, `room_info`, `need_notify`, `notify_ext`, `cb`, `json_extension`): `Promise`<[`number`, [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `room_info` | [`ChatRoomInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomInfo) |
| `need_notify` | `boolean` |
| `notify_ext` | `string` |
| `cb` | ``null`` \| [`UpdateRoomInfoCallback`](../wiki/chatroom_def.chatroom_def#updateroominfocallback) |
| `json_extension` | `string` |

#### Returns

`Promise`<[`number`, [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)]\>

#### Inherited from

[ChatRoomModule](../wiki/chatroom.chatroom.ChatRoomModule).[updateRoomInfoAsync](../wiki/chatroom.chatroom.ChatRoomModule#updateroominfoasync)

#### Defined in

ts/chatroom/chatroom.ts:349

___

### updateMyRoomRoleAsync

▸ **updateMyRoomRoleAsync**(`room_id`, `info`, `need_notify`, `notify_ext`, `cb`, `json_extension`): `Promise`<[`number`, [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `info` | [`ChatRoomMemberInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomMemberInfo) |
| `need_notify` | `boolean` |
| `notify_ext` | `string` |
| `cb` | ``null`` \| [`UpdateMyRoomRoleCallback`](../wiki/chatroom_def.chatroom_def#updatemyroomrolecallback) |
| `json_extension` | `string` |

#### Returns

`Promise`<[`number`, [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)]\>

#### Inherited from

[ChatRoomModule](../wiki/chatroom.chatroom.ChatRoomModule).[updateMyRoomRoleAsync](../wiki/chatroom.chatroom.ChatRoomModule#updatemyroomroleasync)

#### Defined in

ts/chatroom/chatroom.ts:374

___

### queueOfferAsync

▸ **queueOfferAsync**(`room_id`, `element`, `option`, `cb`, `json_extension`): `Promise`<[`number`, [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`ChatRoomQueueElement`](../wiki/chatroom_def.chatroom_def.ChatRoomQueueElement)]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `element` | [`ChatRoomQueueElement`](../wiki/chatroom_def.chatroom_def.ChatRoomQueueElement) |
| `option` | [`ChatRoomQueueOfferOption`](../wiki/chatroom_def.chatroom_def.ChatRoomQueueOfferOption) |
| `cb` | ``null`` \| [`QueueOfferCallback`](../wiki/chatroom_def.chatroom_def#queueoffercallback) |
| `json_extension` | `string` |

#### Returns

`Promise`<[`number`, [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`ChatRoomQueueElement`](../wiki/chatroom_def.chatroom_def.ChatRoomQueueElement)]\>

#### Inherited from

[ChatRoomModule](../wiki/chatroom.chatroom.ChatRoomModule).[queueOfferAsync](../wiki/chatroom.chatroom.ChatRoomModule#queueofferasync)

#### Defined in

ts/chatroom/chatroom.ts:399

___

### queuePollAsync

▸ **queuePollAsync**(`room_id`, `element_key`, `cb`, `json_extension`): `Promise`<[`number`, [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`ChatRoomQueueElement`](../wiki/chatroom_def.chatroom_def.ChatRoomQueueElement)]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `element_key` | `string` |
| `cb` | ``null`` \| [`QueuePollCallback`](../wiki/chatroom_def.chatroom_def#queuepollcallback) |
| `json_extension` | `string` |

#### Returns

`Promise`<[`number`, [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`ChatRoomQueueElement`](../wiki/chatroom_def.chatroom_def.ChatRoomQueueElement)]\>

#### Inherited from

[ChatRoomModule](../wiki/chatroom.chatroom.ChatRoomModule).[queuePollAsync](../wiki/chatroom.chatroom.ChatRoomModule#queuepollasync)

#### Defined in

ts/chatroom/chatroom.ts:422

___

### queueListAsync

▸ **queueListAsync**(`room_id`, `cb`, `json_extension`): `Promise`<[`number`, [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`ChatRoomQueueElement`](../wiki/chatroom_def.chatroom_def.ChatRoomQueueElement)[]]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `cb` | ``null`` \| [`QueueListCallback`](../wiki/chatroom_def.chatroom_def#queuelistcallback) |
| `json_extension` | `string` |

#### Returns

`Promise`<[`number`, [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`ChatRoomQueueElement`](../wiki/chatroom_def.chatroom_def.ChatRoomQueueElement)[]]\>

#### Inherited from

[ChatRoomModule](../wiki/chatroom.chatroom.ChatRoomModule).[queueListAsync](../wiki/chatroom.chatroom.ChatRoomModule#queuelistasync)

#### Defined in

ts/chatroom/chatroom.ts:443

___

### queueHeaderAsync

▸ **queueHeaderAsync**(`room_id`, `cb`, `json_extension`): `Promise`<[`number`, [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`ChatRoomQueueElement`](../wiki/chatroom_def.chatroom_def.ChatRoomQueueElement)]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `cb` | ``null`` \| [`QueueHeaderCallback`](../wiki/chatroom_def.chatroom_def#queueheadercallback) |
| `json_extension` | `string` |

#### Returns

`Promise`<[`number`, [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`ChatRoomQueueElement`](../wiki/chatroom_def.chatroom_def.ChatRoomQueueElement)]\>

#### Inherited from

[ChatRoomModule](../wiki/chatroom.chatroom.ChatRoomModule).[queueHeaderAsync](../wiki/chatroom.chatroom.ChatRoomModule#queueheaderasync)

#### Defined in

ts/chatroom/chatroom.ts:458

___

### queueDropAsync

▸ **queueDropAsync**(`room_id`, `cb`, `json_extension`): `Promise`<[`number`, [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `cb` | ``null`` \| [`QueueDropCallback`](../wiki/chatroom_def.chatroom_def#queuedropcallback) |
| `json_extension` | `string` |

#### Returns

`Promise`<[`number`, [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)]\>

#### Inherited from

[ChatRoomModule](../wiki/chatroom.chatroom.ChatRoomModule).[queueDropAsync](../wiki/chatroom.chatroom.ChatRoomModule#queuedropasync)

#### Defined in

ts/chatroom/chatroom.ts:473

___

### queueBatchUpdateAsync

▸ **queueBatchUpdateAsync**(`room_id`, `batch_elements`, `need_notify`, `notify_ext`, `cb`, `json_extension`): `Promise`<[`number`, [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`[]]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `batch_elements` | [`ChatRoomQueueElement`](../wiki/chatroom_def.chatroom_def.ChatRoomQueueElement)[] |
| `need_notify` | `boolean` |
| `notify_ext` | `string` |
| `cb` | ``null`` \| [`QueueBatchUpdateCallback`](../wiki/chatroom_def.chatroom_def#queuebatchupdatecallback) |
| `json_extension` | `string` |

#### Returns

`Promise`<[`number`, [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`[]]\>

#### Inherited from

[ChatRoomModule](../wiki/chatroom.chatroom.ChatRoomModule).[queueBatchUpdateAsync](../wiki/chatroom.chatroom.ChatRoomModule#queuebatchupdateasync)

#### Defined in

ts/chatroom/chatroom.ts:488

___

### updateLocation

▸ **updateLocation**(`room_id`, `location`, `cb`, `json_extension`): `Promise`<``null`` \| [`number`, [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `location` | [`NIMChatRoomLocation`](../wiki/chatroom_def.chatroom_def.NIMChatRoomLocation) |
| `cb` | ``null`` \| [`UpdateLocationCallback`](../wiki/chatroom_def.chatroom_def#updatelocationcallback) |
| `json_extension` | `string` |

#### Returns

`Promise`<``null`` \| [`number`, [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)]\>

#### Inherited from

[ChatRoomModule](../wiki/chatroom.chatroom.ChatRoomModule).[updateLocation](../wiki/chatroom.chatroom.ChatRoomModule#updatelocation)

#### Defined in

ts/chatroom/chatroom.ts:513

___

### updateTags

▸ **updateTags**(`room_id`, `tags_info`, `cb`, `json_extension`): `Promise`<``null`` \| [`number`, [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `tags_info` | [`ChatRoomUpdateTagsInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomUpdateTagsInfo) |
| `cb` | ``null`` \| [`UpdateTagsCallback`](../wiki/chatroom_def.chatroom_def#updatetagscallback) |
| `json_extension` | `string` |

#### Returns

`Promise`<``null`` \| [`number`, [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)]\>

#### Inherited from

[ChatRoomModule](../wiki/chatroom.chatroom.ChatRoomModule).[updateTags](../wiki/chatroom.chatroom.ChatRoomModule#updatetags)

#### Defined in

ts/chatroom/chatroom.ts:538

## Properties

### chatroom

• **chatroom**: `any`

#### Inherited from

[ChatRoomModule](../wiki/chatroom.chatroom.ChatRoomModule).[chatroom](../wiki/chatroom.chatroom.ChatRoomModule#chatroom)

#### Defined in

ts/chatroom/chatroom.ts:64

## Constructors

### constructor

• **new ChatRoom**()

#### Inherited from

[ChatRoomModule](../wiki/chatroom.chatroom.ChatRoomModule).[constructor](../wiki/chatroom.chatroom.ChatRoomModule#constructor)

#### Defined in

ts/chatroom/chatroom.ts:65
