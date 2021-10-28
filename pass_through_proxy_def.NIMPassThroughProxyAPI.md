# Interface: NIMPassThroughProxyAPI

[pass_through_proxy_def](../wiki/pass_through_proxy_def).NIMPassThroughProxyAPI

## Table of contents

### Methods

- [RegReceivedHttpMsgCb](../wiki/pass_through_proxy_def.NIMPassThroughProxyAPI#regreceivedhttpmsgcb)
- [SendHttpRequest](../wiki/pass_through_proxy_def.NIMPassThroughProxyAPI#sendhttprequest)

## Methods

### RegReceivedHttpMsgCb

▸ **RegReceivedHttpMsgCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMReceivedHttpMsgCallback`](../wiki/pass_through_proxy_def.NIMReceivedHttpMsgCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/pass_through_proxy_def.ts:18](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/pass_through_proxy_def.ts#L18)

___

### SendHttpRequest

▸ **SendHttpRequest**(`host`, `path`, `method`, `headers`, `body`, `json_extension`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `host` | `string` |
| `path` | `string` |
| `method` | [`NIMSendHttpRequestMethods`](../wiki/pass_through_proxy_def.NIMSendHttpRequestMethods) |
| `headers` | `string` |
| `body` | `string` |
| `json_extension` | `string` |
| `cb` | [`NIMSendHttpRequestCallback`](../wiki/pass_through_proxy_def.NIMSendHttpRequestCallback) |

#### Returns

`void`

#### Defined in

[ts/api/pass_through_proxy_def.ts:20](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/pass_through_proxy_def.ts#L20)
