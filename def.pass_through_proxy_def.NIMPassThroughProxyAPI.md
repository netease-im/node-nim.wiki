# Interface: NIMPassThroughProxyAPI

[def/pass_through_proxy_def](../wiki/def.pass_through_proxy_def).NIMPassThroughProxyAPI

## Table of contents

### Methods

- [RegReceivedHttpMsgCb](../wiki/def.pass_through_proxy_def.NIMPassThroughProxyAPI#regreceivedhttpmsgcb)
- [SendHttpRequest](../wiki/def.pass_through_proxy_def.NIMPassThroughProxyAPI#sendhttprequest)

## Methods

### RegReceivedHttpMsgCb

▸ **RegReceivedHttpMsgCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMReceivedHttpMsgCallback`](../wiki/def.pass_through_proxy_def.NIMReceivedHttpMsgCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/pass_through_proxy_def.ts:18

___

### SendHttpRequest

▸ **SendHttpRequest**(`host`, `path`, `method`, `headers`, `body`, `json_extension`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `host` | `string` |
| `path` | `string` |
| `method` | [`NIMSendHttpRequestMethods`](../wiki/def.pass_through_proxy_def.NIMSendHttpRequestMethods) |
| `headers` | `string` |
| `body` | `string` |
| `json_extension` | `string` |
| `cb` | [`NIMSendHttpRequestCallback`](../wiki/def.pass_through_proxy_def.NIMSendHttpRequestCallback) |

#### Returns

`void`

#### Defined in

ts/def/pass_through_proxy_def.ts:20
