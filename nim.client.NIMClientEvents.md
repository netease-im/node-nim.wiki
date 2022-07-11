# Interface: NIMClientEvents

[nim/client](../wiki/nim.client).NIMClientEvents

## Table of contents

### Properties

- [disconnect](../wiki/nim.client.NIMClientEvents#disconnect)
- [multispotLogin](../wiki/nim.client.NIMClientEvents#multispotlogin)
- [syncMultiportPushConfig](../wiki/nim.client.NIMClientEvents#syncmultiportpushconfig)
- [kickOtherClient](../wiki/nim.client.NIMClientEvents#kickotherclient)
- [kickout](../wiki/nim.client.NIMClientEvents#kickout)
- [relogin](../wiki/nim.client.NIMClientEvents#relogin)

## Properties

### disconnect

• **disconnect**: []

NIM客户端掉线

#### Defined in

[ts/nim/client.ts:22](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim/client.ts#L22)

___

### multispotLogin

• **multispotLogin**: [[`MultiSpotLoginRes`](../wiki/nim_def.client_def.MultiSpotLoginRes)]

NIM客户端多点登录通知

#### Defined in

[ts/nim/client.ts:24](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim/client.ts#L24)

___

### syncMultiportPushConfig

• **syncMultiportPushConfig**: [`number`, `boolean`]

多端推送开关同步

#### Defined in

[ts/nim/client.ts:26](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim/client.ts#L26)

___

### kickOtherClient

• **kickOtherClient**: [[`KickOtherRes`](../wiki/nim_def.client_def.KickOtherRes)]

NIM客户端被踢

#### Defined in

[ts/nim/client.ts:28](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim/client.ts#L28)

___

### kickout

• **kickout**: [[`KickoutRes`](../wiki/nim_def.client_def.KickoutRes)]

NIM客户端将本帐号的其他端踢下线结果

#### Defined in

[ts/nim/client.ts:30](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim/client.ts#L30)

___

### relogin

• **relogin**: [[`LoginRes`](../wiki/nim_def.client_def.LoginRes)]

NIM客户端自动重连

#### Defined in

[ts/nim/client.ts:32](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim/client.ts#L32)
