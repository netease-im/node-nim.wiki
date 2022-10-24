# Class: V2Client

[nim/v2client](../wiki/nim.v2client).V2Client

## Hierarchy

- `EventEmitter`<[`V2ClientEvents`](../wiki/nim.v2client.V2ClientEvents)\>

  ↳ **`V2Client`**

## Table of contents

### Methods

- [eventNames](../wiki/nim.v2client.V2Client#eventnames)
- [listeners](../wiki/nim.v2client.V2Client#listeners)
- [listenerCount](../wiki/nim.v2client.V2Client#listenercount)
- [emit](../wiki/nim.v2client.V2Client#emit)
- [on](../wiki/nim.v2client.V2Client#on)
- [addListener](../wiki/nim.v2client.V2Client#addlistener)
- [once](../wiki/nim.v2client.V2Client#once)
- [removeListener](../wiki/nim.v2client.V2Client#removelistener)
- [off](../wiki/nim.v2client.V2Client#off)
- [removeAllListeners](../wiki/nim.v2client.V2Client#removealllisteners)
- [initEventHandlers](../wiki/nim.v2client.V2Client#initeventhandlers)
- [init](../wiki/nim.v2client.V2Client#init)
- [regReconnectDelayProvider](../wiki/nim.v2client.V2Client#regreconnectdelayprovider)
- [cleanup](../wiki/nim.v2client.V2Client#cleanup)
- [login](../wiki/nim.v2client.V2Client#login)
- [logout](../wiki/nim.v2client.V2Client#logout)
- [kickOffline](../wiki/nim.v2client.V2Client#kickoffline)
- [getLoginUser](../wiki/nim.v2client.V2Client#getloginuser)
- [getLoginStatus](../wiki/nim.v2client.V2Client#getloginstatus)
- [getLoginClients](../wiki/nim.v2client.V2Client#getloginclients)
- [getKickedOfflineDetail](../wiki/nim.v2client.V2Client#getkickedofflinedetail)
- [getConnectStatus](../wiki/nim.v2client.V2Client#getconnectstatus)
- [getDataSync](../wiki/nim.v2client.V2Client#getdatasync)

### Properties

- [instance](../wiki/nim.v2client.V2Client#instance)

### Constructors

- [constructor](../wiki/nim.v2client.V2Client#constructor)

## Methods

### eventNames

▸ **eventNames**(): keyof [`V2ClientEvents`](../wiki/nim.v2client.V2ClientEvents)[]

Return an array listing the events for which the emitter has registered
listeners.

#### Returns

keyof [`V2ClientEvents`](../wiki/nim.v2client.V2ClientEvents)[]

#### Inherited from

EventEmitter.eventNames

#### Defined in

node_modules/eventemitter3/index.d.ts:15

___

### listeners

▸ **listeners**<`T`\>(`event`): (...`args`: `ArgumentMap`<[`V2ClientEvents`](../wiki/nim.v2client.V2ClientEvents)\>[`Extract`<`T`, keyof [`V2ClientEvents`](../wiki/nim.v2client.V2ClientEvents)\>]) => `void`[]

Return the listeners registered for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`V2ClientEvents`](../wiki/nim.v2client.V2ClientEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |

#### Returns

(...`args`: `ArgumentMap`<[`V2ClientEvents`](../wiki/nim.v2client.V2ClientEvents)\>[`Extract`<`T`, keyof [`V2ClientEvents`](../wiki/nim.v2client.V2ClientEvents)\>]) => `void`[]

#### Inherited from

EventEmitter.listeners

#### Defined in

node_modules/eventemitter3/index.d.ts:20

___

### listenerCount

▸ **listenerCount**(`event`): `number`

Return the number of listeners listening to a given event.

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | keyof [`V2ClientEvents`](../wiki/nim.v2client.V2ClientEvents) |

#### Returns

`number`

#### Inherited from

EventEmitter.listenerCount

#### Defined in

node_modules/eventemitter3/index.d.ts:27

___

### emit

▸ **emit**<`T`\>(`event`, ...`args`): `boolean`

Calls each of the listeners registered for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`V2ClientEvents`](../wiki/nim.v2client.V2ClientEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `...args` | `ArgumentMap`<[`V2ClientEvents`](../wiki/nim.v2client.V2ClientEvents)\>[`Extract`<`T`, keyof [`V2ClientEvents`](../wiki/nim.v2client.V2ClientEvents)\>] |

#### Returns

`boolean`

#### Inherited from

EventEmitter.emit

#### Defined in

node_modules/eventemitter3/index.d.ts:32

___

### on

▸ **on**<`T`\>(`event`, `fn`, `context?`): [`V2Client`](../wiki/nim.v2client.V2Client)

Add a listener for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`V2ClientEvents`](../wiki/nim.v2client.V2ClientEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`V2ClientEvents`](../wiki/nim.v2client.V2ClientEvents)\>[`Extract`<`T`, keyof [`V2ClientEvents`](../wiki/nim.v2client.V2ClientEvents)\>]) => `void` |
| `context?` | `any` |

#### Returns

[`V2Client`](../wiki/nim.v2client.V2Client)

#### Inherited from

EventEmitter.on

#### Defined in

node_modules/eventemitter3/index.d.ts:40

___

### addListener

▸ **addListener**<`T`\>(`event`, `fn`, `context?`): [`V2Client`](../wiki/nim.v2client.V2Client)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`V2ClientEvents`](../wiki/nim.v2client.V2ClientEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`V2ClientEvents`](../wiki/nim.v2client.V2ClientEvents)\>[`Extract`<`T`, keyof [`V2ClientEvents`](../wiki/nim.v2client.V2ClientEvents)\>]) => `void` |
| `context?` | `any` |

#### Returns

[`V2Client`](../wiki/nim.v2client.V2Client)

#### Inherited from

EventEmitter.addListener

#### Defined in

node_modules/eventemitter3/index.d.ts:45

___

### once

▸ **once**<`T`\>(`event`, `fn`, `context?`): [`V2Client`](../wiki/nim.v2client.V2Client)

Add a one-time listener for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`V2ClientEvents`](../wiki/nim.v2client.V2ClientEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`V2ClientEvents`](../wiki/nim.v2client.V2ClientEvents)\>[`Extract`<`T`, keyof [`V2ClientEvents`](../wiki/nim.v2client.V2ClientEvents)\>]) => `void` |
| `context?` | `any` |

#### Returns

[`V2Client`](../wiki/nim.v2client.V2Client)

#### Inherited from

EventEmitter.once

#### Defined in

node_modules/eventemitter3/index.d.ts:54

___

### removeListener

▸ **removeListener**<`T`\>(`event`, `fn?`, `context?`, `once?`): [`V2Client`](../wiki/nim.v2client.V2Client)

Remove the listeners of a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`V2ClientEvents`](../wiki/nim.v2client.V2ClientEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn?` | (...`args`: `ArgumentMap`<[`V2ClientEvents`](../wiki/nim.v2client.V2ClientEvents)\>[`Extract`<`T`, keyof [`V2ClientEvents`](../wiki/nim.v2client.V2ClientEvents)\>]) => `void` |
| `context?` | `any` |
| `once?` | `boolean` |

#### Returns

[`V2Client`](../wiki/nim.v2client.V2Client)

#### Inherited from

EventEmitter.removeListener

#### Defined in

node_modules/eventemitter3/index.d.ts:63

___

### off

▸ **off**<`T`\>(`event`, `fn?`, `context?`, `once?`): [`V2Client`](../wiki/nim.v2client.V2Client)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`V2ClientEvents`](../wiki/nim.v2client.V2ClientEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn?` | (...`args`: `ArgumentMap`<[`V2ClientEvents`](../wiki/nim.v2client.V2ClientEvents)\>[`Extract`<`T`, keyof [`V2ClientEvents`](../wiki/nim.v2client.V2ClientEvents)\>]) => `void` |
| `context?` | `any` |
| `once?` | `boolean` |

#### Returns

[`V2Client`](../wiki/nim.v2client.V2Client)

#### Inherited from

EventEmitter.off

#### Defined in

node_modules/eventemitter3/index.d.ts:69

___

### removeAllListeners

▸ **removeAllListeners**(`event?`): [`V2Client`](../wiki/nim.v2client.V2Client)

Remove all listeners, or those of the specified event.

#### Parameters

| Name | Type |
| :------ | :------ |
| `event?` | keyof [`V2ClientEvents`](../wiki/nim.v2client.V2ClientEvents) |

#### Returns

[`V2Client`](../wiki/nim.v2client.V2Client)

#### Inherited from

EventEmitter.removeAllListeners

#### Defined in

node_modules/eventemitter3/index.d.ts:79

___

### initEventHandlers

▸ **initEventHandlers**(): `void`

注册全局回调

#### Returns

`void`

#### Defined in

ts/nim/v2client.ts:45

___

### init

▸ **init**(`param`): [`V2Result`](../wiki/nim_def.v2client_def.V2Result)

**`Fn`**

init(param: V2ClientInitParam): V2Result
/*

**`Brief`**

初始化SDK
/*

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`V2ClientInitParam`](../wiki/nim_def.v2client_def.V2ClientInitParam) | 初始化参数 /* |

#### Returns

[`V2Result`](../wiki/nim_def.v2client_def.V2Result)

V2Result

#### Defined in

ts/nim/v2client.ts:54

___

### regReconnectDelayProvider

▸ **regReconnectDelayProvider**(`provider`): `void`

**`Fn`**

void RegReconnectDelayProvider(const V2ReconnectDelayProvider& provider)
/*

**`Brief`**

注册重连延迟提供器
/* @param[in] provider 重连延迟提供器
/*

#### Parameters

| Name | Type |
| :------ | :------ |
| `provider` | [`V2ReconnectDelayProvider`](../wiki/nim_def.v2client_def.V2ReconnectDelayProvider) |

#### Returns

`void`

void

#### Defined in

ts/nim/v2client.ts:63

___

### cleanup

▸ **cleanup**(`param`): [`V2Result`](../wiki/nim_def.v2client_def.V2Result)

**`Fn`**

cleanup(param: V2ClientCleanupParam): V2Result
/*

**`Brief`**

清理SDK
/*

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`V2ClientCleanupParam`](../wiki/nim_def.v2client_def.V2ClientCleanupParam) | 清理参数 /* |

#### Returns

[`V2Result`](../wiki/nim_def.v2client_def.V2Result)

V2Result

#### Defined in

ts/nim/v2client.ts:72

___

### login

▸ **login**(`param`): `Promise`<[`V2ClientLoginResp`](../wiki/nim_def.v2client_def.V2ClientLoginResp)\>

**`Fn`**

void Login(V2ClientLoginParam param)
/*

**`Brief`**

登录
/*

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`V2ClientLoginParam`](../wiki/nim_def.v2client_def.V2ClientLoginParam) | 登录参数 /* |

#### Returns

`Promise`<[`V2ClientLoginResp`](../wiki/nim_def.v2client_def.V2ClientLoginResp)\>

void

#### Defined in

ts/nim/v2client.ts:81

___

### logout

▸ **logout**(`param`): `Promise`<[`V2ClientLogoutResp`](../wiki/nim_def.v2client_def.V2ClientLogoutResp)\>

**`Fn`**

void Logout(V2ClientLogoutParam param)
/*

**`Brief`**

登出
/*

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`V2ClientLogoutParam`](../wiki/nim_def.v2client_def.V2ClientLogoutParam) | 登出参数 /* |

#### Returns

`Promise`<[`V2ClientLogoutResp`](../wiki/nim_def.v2client_def.V2ClientLogoutResp)\>

void

#### Defined in

ts/nim/v2client.ts:100

___

### kickOffline

▸ **kickOffline**(`param`): `Promise`<[`V2ClientKickOfflineResp`](../wiki/nim_def.v2client_def.V2ClientKickOfflineResp)\>

**`Fn`**

void KickOffline(V2ClientKickOfflineParam param)
/*

**`Brief`**

踢其他端下线
/*

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`V2ClientKickOfflineParam`](../wiki/nim_def.v2client_def.V2ClientKickOfflineParam) | 踢其他端下线参数 /* |

#### Returns

`Promise`<[`V2ClientKickOfflineResp`](../wiki/nim_def.v2client_def.V2ClientKickOfflineResp)\>

void

#### Defined in

ts/nim/v2client.ts:119

___

### getLoginUser

▸ **getLoginUser**(): `string`

**`Fn`**

std::string GetLoginUser()
/*

**`Brief`**

获取当前登录的用户
/*

#### Returns

`string`

std::string 当前登录的用户accid

#### Defined in

ts/nim/v2client.ts:137

___

### getLoginStatus

▸ **getLoginStatus**(): [`V2NIMLoginStatus`](../wiki/nim_def.v2client_def.V2NIMLoginStatus)

**`Fn`**

getLoginStatus(): V2NIMLoginStatus
/*

**`Brief`**

获取当前登录状态
/*

#### Returns

[`V2NIMLoginStatus`](../wiki/nim_def.v2client_def.V2NIMLoginStatus)

V2NIMLoginStatus 当前登录状态

#### Defined in

ts/nim/v2client.ts:145

___

### getLoginClients

▸ **getLoginClients**(): [`V2LoginClient`](../wiki/nim_def.v2client_def.V2LoginClient)[]

**`Fn`**

getLoginClients(): Array<V2LoginClient>
/*

**`Brief`**

获取当前登录的客户端列表
/*

#### Returns

[`V2LoginClient`](../wiki/nim_def.v2client_def.V2LoginClient)[]

std::vector<V2LoginClient> 当前登录的客户端列表

#### Defined in

ts/nim/v2client.ts:153

___

### getKickedOfflineDetail

▸ **getKickedOfflineDetail**(): [`V2KickedOfflineDetail`](../wiki/nim_def.v2client_def.V2KickedOfflineDetail)

**`Fn`**

getKickedOfflineDetail(): V2KickedOfflineDetail
/*

**`Brief`**

获取被踢下线的详情
/*

#### Returns

[`V2KickedOfflineDetail`](../wiki/nim_def.v2client_def.V2KickedOfflineDetail)

V2KickedOfflineDetail 被踢下线的详情

#### Defined in

ts/nim/v2client.ts:161

___

### getConnectStatus

▸ **getConnectStatus**(): [`V2NIMConnectStatus`](../wiki/nim_def.v2client_def.V2NIMConnectStatus)

**`Fn`**

getConnectStatus(): V2NIMConnectStatus
/*

**`Brief`**

获取当前连接状态
/*

#### Returns

[`V2NIMConnectStatus`](../wiki/nim_def.v2client_def.V2NIMConnectStatus)

V2NIMConnectStatus 当前连接状态

#### Defined in

ts/nim/v2client.ts:169

___

### getDataSync

▸ **getDataSync**(): [`V2NIMDataSync`](../wiki/nim_def.v2client_def.V2NIMDataSync)

**`Fn`**

getDataSync(): V2NIMDataSync
/*

**`Brief`**

获取当前数据同步状态
/*

#### Returns

[`V2NIMDataSync`](../wiki/nim_def.v2client_def.V2NIMDataSync)

V2NIMDataSync 当前数据同步状态

#### Defined in

ts/nim/v2client.ts:177

## Properties

### instance

• **instance**: `any`

#### Defined in

ts/nim/v2client.ts:38

## Constructors

### constructor

• **new V2Client**()

#### Overrides

EventEmitter&lt;V2ClientEvents\&gt;.constructor

#### Defined in

ts/nim/v2client.ts:39
