# Interface: NIMPassThroughProxyAPI

[def/pass_through_proxy_def](../wiki/def.pass_through_proxy_def).NIMPassThroughProxyAPI

## Table of contents

### Methods

- [InitEventHandlers](../wiki/def.pass_through_proxy_def.NIMPassThroughProxyAPI#initeventhandlers)
- [SendHttpRequest](../wiki/def.pass_through_proxy_def.NIMPassThroughProxyAPI#sendhttprequest)

## Methods

### InitEventHandlers

▸ **InitEventHandlers**(): `void`

#### Returns

`void`

#### Defined in

[ts/def/pass_through_proxy_def.ts:12](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/pass_through_proxy_def.ts#L12)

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
| `cb` | [`SendHttpRequestCallback`](../wiki/def.pass_through_proxy_def#sendhttprequestcallback) |

#### Returns

`void`

#### Defined in

[ts/def/pass_through_proxy_def.ts:14](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/pass_through_proxy_def.ts#L14)
