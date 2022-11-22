# Interface: NIMPassThroughProxyAPI

[nim_def/pass_through_proxy_def](../wiki/nim_def.pass_through_proxy_def).NIMPassThroughProxyAPI

## Table of contents

### Methods

- [InitEventHandlers](../wiki/nim_def.pass_through_proxy_def.NIMPassThroughProxyAPI#initeventhandlers)
- [SendHttpRequest](../wiki/nim_def.pass_through_proxy_def.NIMPassThroughProxyAPI#sendhttprequest)

## Methods

### InitEventHandlers

▸ **InitEventHandlers**(): `void`

#### Returns

`void`

#### Defined in

ts/nim_def/pass_through_proxy_def.ts:14

___

### SendHttpRequest

▸ **SendHttpRequest**(`host`, `path`, `method`, `headers`, `body`, `jsonExtension`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `host` | `string` |
| `path` | `string` |
| `method` | [`NIMSendHttpRequestMethods`](../wiki/nim_def.pass_through_proxy_def.NIMSendHttpRequestMethods) |
| `headers` | `string` |
| `body` | `string` |
| `jsonExtension` | `string` |
| `cb` | ``null`` \| [`SendHttpRequestCallback`](../wiki/nim_def.pass_through_proxy_def#sendhttprequestcallback) |

#### Returns

`void`

#### Defined in

ts/nim_def/pass_through_proxy_def.ts:16
