# Module: def/pass\_through\_proxy\_def

## Table of contents

### Enumerations

- [NIMSendHttpRequestMethods](../wiki/def.pass_through_proxy_def.NIMSendHttpRequestMethods)

### Type aliases

- [ReceivedHttpMsgCallback](../wiki/def.pass_through_proxy_def#receivedhttpmsgcallback)
- [SendHttpRequestCallback](../wiki/def.pass_through_proxy_def#sendhttprequestcallback)

### Interfaces

- [NIMPassThroughProxyAPI](../wiki/def.pass_through_proxy_def.NIMPassThroughProxyAPI)

## Type aliases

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

[ts/def/pass_through_proxy_def.ts:8](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/pass_through_proxy_def.ts#L8)

___

### SendHttpRequestCallback

Ƭ **SendHttpRequestCallback**: (`res_code`: `number`, `header`: `string`, `body`: `string`, `jsonExtension`: `string`) => `void`

#### Type declaration

▸ (`res_code`, `header`, `body`, `jsonExtension`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `res_code` | `number` |
| `header` | `string` |
| `body` | `string` |
| `jsonExtension` | `string` |

##### Returns

`void`

#### Defined in

[ts/def/pass_through_proxy_def.ts:9](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/pass_through_proxy_def.ts#L9)
