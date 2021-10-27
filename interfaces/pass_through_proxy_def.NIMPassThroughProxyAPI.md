[node-nim](../README.md) / [Exports](../modules.md) / [pass\_through\_proxy\_def](../modules/pass_through_proxy_def.md) / NIMPassThroughProxyAPI

# Interface: NIMPassThroughProxyAPI

[pass_through_proxy_def](../modules/pass_through_proxy_def.md).NIMPassThroughProxyAPI

## Table of contents

### Methods

- [RegReceivedHttpMsgCb](pass_through_proxy_def.NIMPassThroughProxyAPI.md#regreceivedhttpmsgcb)
- [SendHttpRequest](pass_through_proxy_def.NIMPassThroughProxyAPI.md#sendhttprequest)

## Methods

### RegReceivedHttpMsgCb

▸ **RegReceivedHttpMsgCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMReceivedHttpMsgCallback`](pass_through_proxy_def.NIMReceivedHttpMsgCallback.md) |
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
| `method` | [`NIMSendHttpRequestMethods`](../enums/pass_through_proxy_def.NIMSendHttpRequestMethods.md) |
| `headers` | `string` |
| `body` | `string` |
| `json_extension` | `string` |
| `cb` | [`NIMSendHttpRequestCallback`](pass_through_proxy_def.NIMSendHttpRequestCallback.md) |

#### Returns

`void`

#### Defined in

[ts/api/pass_through_proxy_def.ts:20](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/pass_through_proxy_def.ts#L20)
