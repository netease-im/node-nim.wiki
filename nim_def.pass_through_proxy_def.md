# Module: nim\_def/pass\_through\_proxy\_def

## Table of contents

### Enumerations

- [NIMSendHttpRequestMethods](../wiki/nim_def.pass_through_proxy_def.NIMSendHttpRequestMethods)

### Type Aliases

- [ReceivedHttpMsgCallback](../wiki/nim_def.pass_through_proxy_def#receivedhttpmsgcallback)
- [SendHttpRequestCallback](../wiki/nim_def.pass_through_proxy_def#sendhttprequestcallback)

### Interfaces

- [NIMPassThroughProxyAPI](../wiki/nim_def.pass_through_proxy_def.NIMPassThroughProxyAPI)

## Type Aliases

### ReceivedHttpMsgCallback

Ƭ **ReceivedHttpMsgCallback**: (`from_accid`: `string`, `body`: `string`, `timestamp`: `number`) => `void`

#### Type declaration

▸ (`from_accid`, `body`, `timestamp`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `from_accid` | `string` |
| `body` | `string` |
| `timestamp` | `number` |

##### Returns

`void`

#### Defined in

[ts/nim_def/pass_through_proxy_def.ts:10](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/nim_def/pass_through_proxy_def.ts#L10)

___

### SendHttpRequestCallback

Ƭ **SendHttpRequestCallback**: (`res_code`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `header`: `string`, `body`: `string`, `jsonExtension`: `string`) => `void`

#### Type declaration

▸ (`res_code`, `header`, `body`, `jsonExtension`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `res_code` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `header` | `string` |
| `body` | `string` |
| `jsonExtension` | `string` |

##### Returns

`void`

#### Defined in

[ts/nim_def/pass_through_proxy_def.ts:11](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/nim_def/pass_through_proxy_def.ts#L11)
