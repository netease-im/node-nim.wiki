# Interface: NIMPassThroughProxyAPI

## Table of contents

### Methods

- [RegReceivedHttpMsgCb](../wiki/NIMPassThroughProxyAPI#regreceivedhttpmsgcb)
- [SendHttpRequest](../wiki/NIMPassThroughProxyAPI#sendhttprequest)

## Methods

### RegReceivedHttpMsgCb

▸ **RegReceivedHttpMsgCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMReceivedHttpMsgCallback`](../wiki/NIMReceivedHttpMsgCallback) |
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
| `method` | [`NIMSendHttpRequestMethods`](../wiki/NIMSendHttpRequestMethods) |
| `headers` | `string` |
| `body` | `string` |
| `json_extension` | `string` |
| `cb` | [`NIMSendHttpRequestCallback`](../wiki/NIMSendHttpRequestCallback) |

#### Returns

`void`

#### Defined in

ts/def/pass_through_proxy_def.ts:20
