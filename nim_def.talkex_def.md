# Module: nim\_def/talkex\_def

## Table of contents

### Interfaces

- [CollectInfo](../wiki/nim_def.talkex_def.CollectInfo)
- [CollectInfoList](../wiki/nim_def.talkex_def.CollectInfoList)
- [RemoveCollectsParm](../wiki/nim_def.talkex_def.RemoveCollectsParm)
- [MatchCollectParm](../wiki/nim_def.talkex_def.MatchCollectParm)
- [QueryCollectsParm](../wiki/nim_def.talkex_def.QueryCollectsParm)
- [QuickCommentInfo](../wiki/nim_def.talkex_def.QuickCommentInfo)
- [RemoveQuickCommentParam](../wiki/nim_def.talkex_def.RemoveQuickCommentParam)
- [QueryQuickCommentsParam](../wiki/nim_def.talkex_def.QueryQuickCommentsParam)
- [QueryQuickCommentsResponseItem](../wiki/nim_def.talkex_def.QueryQuickCommentsResponseItem)
- [QueryQuickCommentsResponse](../wiki/nim_def.talkex_def.QueryQuickCommentsResponse)
- [PinMessageInfo](../wiki/nim_def.talkex_def.PinMessageInfo)
- [ModifyPinMessageParam](../wiki/nim_def.talkex_def.ModifyPinMessageParam)
- [QueryAllPinMessageResponse](../wiki/nim_def.talkex_def.QueryAllPinMessageResponse)
- [NIMTalkExAPI](../wiki/nim_def.talkex_def.NIMTalkExAPI)

### Type Aliases

- [AddCollectCallback](../wiki/nim_def.talkex_def#addcollectcallback)
- [RemoveCollectsCallback](../wiki/nim_def.talkex_def#removecollectscallback)
- [UpdateCollectCallback](../wiki/nim_def.talkex_def#updatecollectcallback)
- [QueryCollectsCallback](../wiki/nim_def.talkex_def#querycollectscallback)
- [AddQuickCommentCallback](../wiki/nim_def.talkex_def#addquickcommentcallback)
- [RemoveQuickCommentCallback](../wiki/nim_def.talkex_def#removequickcommentcallback)
- [QueryQuickCommentCallback](../wiki/nim_def.talkex_def#queryquickcommentcallback)
- [AddQuickCommentNotifyCallback](../wiki/nim_def.talkex_def#addquickcommentnotifycallback)
- [RemoveQuickCommentNotifyCallback](../wiki/nim_def.talkex_def#removequickcommentnotifycallback)
- [PinMessageCallback](../wiki/nim_def.talkex_def#pinmessagecallback)
- [UnPinMessageCallback](../wiki/nim_def.talkex_def#unpinmessagecallback)
- [UpdatePinMessageCallback](../wiki/nim_def.talkex_def#updatepinmessagecallback)
- [QueryPinMessageCallback](../wiki/nim_def.talkex_def#querypinmessagecallback)
- [AddPinMessageNotifyCallback](../wiki/nim_def.talkex_def#addpinmessagenotifycallback)
- [UnPinMessageNotifyCallback](../wiki/nim_def.talkex_def#unpinmessagenotifycallback)
- [UpdatePinMessageNotifyCallback](../wiki/nim_def.talkex_def#updatepinmessagenotifycallback)

## Type Aliases

### AddCollectCallback

Ƭ **AddCollectCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `info`: [`CollectInfo`](../wiki/nim_def.talkex_def.CollectInfo)) => `void`

#### Type declaration

▸ (`rescode`, `info`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `info` | [`CollectInfo`](../wiki/nim_def.talkex_def.CollectInfo) |

##### Returns

`void`

#### Defined in

[ts/nim_def/talkex_def.ts:97](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/talkex_def.ts#L97)

___

### RemoveCollectsCallback

Ƭ **RemoveCollectsCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `count`: `number`) => `void`

#### Type declaration

▸ (`rescode`, `count`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `count` | `number` |

##### Returns

`void`

#### Defined in

[ts/nim_def/talkex_def.ts:98](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/talkex_def.ts#L98)

___

### UpdateCollectCallback

Ƭ **UpdateCollectCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `info`: [`CollectInfo`](../wiki/nim_def.talkex_def.CollectInfo)) => `void`

#### Type declaration

▸ (`rescode`, `info`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `info` | [`CollectInfo`](../wiki/nim_def.talkex_def.CollectInfo) |

##### Returns

`void`

#### Defined in

[ts/nim_def/talkex_def.ts:99](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/talkex_def.ts#L99)

___

### QueryCollectsCallback

Ƭ **QueryCollectsCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `count`: `number`, `info`: [`CollectInfoList`](../wiki/nim_def.talkex_def.CollectInfoList)) => `void`

#### Type declaration

▸ (`rescode`, `count`, `info`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `count` | `number` |
| `info` | [`CollectInfoList`](../wiki/nim_def.talkex_def.CollectInfoList) |

##### Returns

`void`

#### Defined in

[ts/nim_def/talkex_def.ts:100](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/talkex_def.ts#L100)

___

### AddQuickCommentCallback

Ƭ **AddQuickCommentCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `info`: [`QuickCommentInfo`](../wiki/nim_def.talkex_def.QuickCommentInfo)) => `void`

#### Type declaration

▸ (`rescode`, `info`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `info` | [`QuickCommentInfo`](../wiki/nim_def.talkex_def.QuickCommentInfo) |

##### Returns

`void`

#### Defined in

[ts/nim_def/talkex_def.ts:101](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/talkex_def.ts#L101)

___

### RemoveQuickCommentCallback

Ƭ **RemoveQuickCommentCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `id`: `string`) => `void`

#### Type declaration

▸ (`rescode`, `id`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `id` | `string` |

##### Returns

`void`

#### Defined in

[ts/nim_def/talkex_def.ts:102](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/talkex_def.ts#L102)

___

### QueryQuickCommentCallback

Ƭ **QueryQuickCommentCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `res`: [`QueryQuickCommentsResponse`](../wiki/nim_def.talkex_def.QueryQuickCommentsResponse)) => `void`

#### Type declaration

▸ (`rescode`, `res`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `res` | [`QueryQuickCommentsResponse`](../wiki/nim_def.talkex_def.QueryQuickCommentsResponse) |

##### Returns

`void`

#### Defined in

[ts/nim_def/talkex_def.ts:103](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/talkex_def.ts#L103)

___

### AddQuickCommentNotifyCallback

Ƭ **AddQuickCommentNotifyCallback**: (`session`: `string`, `to_type`: [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType), `msg_client_id`: `string`, `qc_info`: [`QuickCommentInfo`](../wiki/nim_def.talkex_def.QuickCommentInfo)) => `void`

#### Type declaration

▸ (`session`, `to_type`, `msg_client_id`, `qc_info`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `session` | `string` |
| `to_type` | [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType) |
| `msg_client_id` | `string` |
| `qc_info` | [`QuickCommentInfo`](../wiki/nim_def.talkex_def.QuickCommentInfo) |

##### Returns

`void`

#### Defined in

[ts/nim_def/talkex_def.ts:104](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/talkex_def.ts#L104)

___

### RemoveQuickCommentNotifyCallback

Ƭ **RemoveQuickCommentNotifyCallback**: (`session`: `string`, `to_type`: [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType), `msg_client_id`: `string`, `quick_comment_id`: `string`, `ext`: `string`) => `void`

#### Type declaration

▸ (`session`, `to_type`, `msg_client_id`, `quick_comment_id`, `ext`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `session` | `string` |
| `to_type` | [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType) |
| `msg_client_id` | `string` |
| `quick_comment_id` | `string` |
| `ext` | `string` |

##### Returns

`void`

#### Defined in

[ts/nim_def/talkex_def.ts:105](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/talkex_def.ts#L105)

___

### PinMessageCallback

Ƭ **PinMessageCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `session`: `string`, `to_type`: `number`, `info`: [`PinMessageInfo`](../wiki/nim_def.talkex_def.PinMessageInfo)) => `void`

#### Type declaration

▸ (`rescode`, `session`, `to_type`, `info`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `session` | `string` |
| `to_type` | `number` |
| `info` | [`PinMessageInfo`](../wiki/nim_def.talkex_def.PinMessageInfo) |

##### Returns

`void`

#### Defined in

[ts/nim_def/talkex_def.ts:106](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/talkex_def.ts#L106)

___

### UnPinMessageCallback

Ƭ **UnPinMessageCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `session`: `string`, `to_type`: `number`, `id`: `string`) => `void`

#### Type declaration

▸ (`rescode`, `session`, `to_type`, `id`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `session` | `string` |
| `to_type` | `number` |
| `id` | `string` |

##### Returns

`void`

#### Defined in

[ts/nim_def/talkex_def.ts:107](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/talkex_def.ts#L107)

___

### UpdatePinMessageCallback

Ƭ **UpdatePinMessageCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `session`: `string`, `to_type`: `number`, `info`: [`PinMessageInfo`](../wiki/nim_def.talkex_def.PinMessageInfo)) => `void`

#### Type declaration

▸ (`rescode`, `session`, `to_type`, `info`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `session` | `string` |
| `to_type` | `number` |
| `info` | [`PinMessageInfo`](../wiki/nim_def.talkex_def.PinMessageInfo) |

##### Returns

`void`

#### Defined in

[ts/nim_def/talkex_def.ts:108](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/talkex_def.ts#L108)

___

### QueryPinMessageCallback

Ƭ **QueryPinMessageCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `session`: `string`, `to_type`: `number`, `res`: [`QueryAllPinMessageResponse`](../wiki/nim_def.talkex_def.QueryAllPinMessageResponse)) => `void`

#### Type declaration

▸ (`rescode`, `session`, `to_type`, `res`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `session` | `string` |
| `to_type` | `number` |
| `res` | [`QueryAllPinMessageResponse`](../wiki/nim_def.talkex_def.QueryAllPinMessageResponse) |

##### Returns

`void`

#### Defined in

[ts/nim_def/talkex_def.ts:109](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/talkex_def.ts#L109)

___

### AddPinMessageNotifyCallback

Ƭ **AddPinMessageNotifyCallback**: (`session`: `string`, `to_type`: `number`, `info`: [`PinMessageInfo`](../wiki/nim_def.talkex_def.PinMessageInfo)) => `void`

#### Type declaration

▸ (`session`, `to_type`, `info`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `session` | `string` |
| `to_type` | `number` |
| `info` | [`PinMessageInfo`](../wiki/nim_def.talkex_def.PinMessageInfo) |

##### Returns

`void`

#### Defined in

[ts/nim_def/talkex_def.ts:110](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/talkex_def.ts#L110)

___

### UnPinMessageNotifyCallback

Ƭ **UnPinMessageNotifyCallback**: (`session`: `string`, `to_type`: `number`, `id`: `string`) => `void`

#### Type declaration

▸ (`session`, `to_type`, `id`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `session` | `string` |
| `to_type` | `number` |
| `id` | `string` |

##### Returns

`void`

#### Defined in

[ts/nim_def/talkex_def.ts:111](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/talkex_def.ts#L111)

___

### UpdatePinMessageNotifyCallback

Ƭ **UpdatePinMessageNotifyCallback**: (`session`: `string`, `to_type`: `number`, `info`: [`PinMessageInfo`](../wiki/nim_def.talkex_def.PinMessageInfo)) => `void`

#### Type declaration

▸ (`session`, `to_type`, `info`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `session` | `string` |
| `to_type` | `number` |
| `info` | [`PinMessageInfo`](../wiki/nim_def.talkex_def.PinMessageInfo) |

##### Returns

`void`

#### Defined in

[ts/nim_def/talkex_def.ts:112](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/talkex_def.ts#L112)
