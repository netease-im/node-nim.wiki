# Interface: NIMTalkExAPI

[def/talkex_def](../wiki/def.talkex_def).NIMTalkExAPI

## Table of contents

### Methods

- [InitEventHandlers](../wiki/def.talkex_def.NIMTalkExAPI#initeventhandlers)
- [AddCollect](../wiki/def.talkex_def.NIMTalkExAPI#addcollect)
- [RemoveCollects](../wiki/def.talkex_def.NIMTalkExAPI#removecollects)
- [UpdateCollectExt](../wiki/def.talkex_def.NIMTalkExAPI#updatecollectext)
- [QueryCollectList](../wiki/def.talkex_def.NIMTalkExAPI#querycollectlist)
- [AddQuickComment](../wiki/def.talkex_def.NIMTalkExAPI#addquickcomment)
- [RemoveQuickComment](../wiki/def.talkex_def.NIMTalkExAPI#removequickcomment)
- [QueryQuickCommentList](../wiki/def.talkex_def.NIMTalkExAPI#queryquickcommentlist)
- [AddPinMessage](../wiki/def.talkex_def.NIMTalkExAPI#addpinmessage)
- [UnPinMessage](../wiki/def.talkex_def.NIMTalkExAPI#unpinmessage)
- [UpdatePinMessage](../wiki/def.talkex_def.NIMTalkExAPI#updatepinmessage)
- [QueryAllPinMessage](../wiki/def.talkex_def.NIMTalkExAPI#queryallpinmessage)

## Methods

### InitEventHandlers

▸ **InitEventHandlers**(): `void`

#### Returns

`void`

#### Defined in

[ts/def/talkex_def.ts:114](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/talkex_def.ts#L114)

___

### AddCollect

▸ **AddCollect**(`collect_info`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `collect_info` | [`CollectInfo`](../wiki/def.talkex_def.CollectInfo) |
| `cb` | [`AddCollectCallback`](../wiki/def.talkex_def#addcollectcallback) |

#### Returns

`void`

#### Defined in

[ts/def/talkex_def.ts:116](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/talkex_def.ts#L116)

___

### RemoveCollects

▸ **RemoveCollects**(`collect_list`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `collect_list` | [`RemoveCollectsParm`](../wiki/def.talkex_def.RemoveCollectsParm) |
| `cb` | [`RemoveCollectsCallback`](../wiki/def.talkex_def#removecollectscallback) |

#### Returns

`void`

#### Defined in

[ts/def/talkex_def.ts:118](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/talkex_def.ts#L118)

___

### UpdateCollectExt

▸ **UpdateCollectExt**(`collect_match_param`, `ext`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `collect_match_param` | [`MatchCollectParm`](../wiki/def.talkex_def.MatchCollectParm) |
| `ext` | `string` |
| `cb` | [`UpdateCollectCallback`](../wiki/def.talkex_def#updatecollectcallback) |

#### Returns

`void`

#### Defined in

[ts/def/talkex_def.ts:120](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/talkex_def.ts#L120)

___

### QueryCollectList

▸ **QueryCollectList**(`query_collect_list_param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `query_collect_list_param` | [`QueryCollectsParm`](../wiki/def.talkex_def.QueryCollectsParm) |
| `cb` | [`QueryCollectsCallback`](../wiki/def.talkex_def#querycollectscallback) |

#### Returns

`void`

#### Defined in

[ts/def/talkex_def.ts:122](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/talkex_def.ts#L122)

___

### AddQuickComment

▸ **AddQuickComment**(`msg`, `info`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`IMMessage`](../wiki/def.msglog_def.IMMessage) |
| `info` | [`QuickCommentInfo`](../wiki/def.talkex_def.QuickCommentInfo) |
| `cb` | [`AddQuickCommentCallback`](../wiki/def.talkex_def#addquickcommentcallback) |

#### Returns

`void`

#### Defined in

[ts/def/talkex_def.ts:125](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/talkex_def.ts#L125)

___

### RemoveQuickComment

▸ **RemoveQuickComment**(`msg`, `param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`IMMessage`](../wiki/def.msglog_def.IMMessage) |
| `param` | [`RemoveQuickCommentParam`](../wiki/def.talkex_def.RemoveQuickCommentParam) |
| `cb` | [`RemoveQuickCommentCallback`](../wiki/def.talkex_def#removequickcommentcallback) |

#### Returns

`void`

#### Defined in

[ts/def/talkex_def.ts:127](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/talkex_def.ts#L127)

___

### QueryQuickCommentList

▸ **QueryQuickCommentList**(`query_param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `query_param` | [`QueryQuickCommentsParam`](../wiki/def.talkex_def.QueryQuickCommentsParam) |
| `cb` | [`QueryQuickCommentCallback`](../wiki/def.talkex_def#queryquickcommentcallback) |

#### Returns

`void`

#### Defined in

[ts/def/talkex_def.ts:129](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/talkex_def.ts#L129)

___

### AddPinMessage

▸ **AddPinMessage**(`msg`, `info`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`IMMessage`](../wiki/def.msglog_def.IMMessage) |
| `info` | [`PinMessageInfo`](../wiki/def.talkex_def.PinMessageInfo) |
| `cb` | [`PinMessageCallback`](../wiki/def.talkex_def#pinmessagecallback) |

#### Returns

`void`

#### Defined in

[ts/def/talkex_def.ts:132](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/talkex_def.ts#L132)

___

### UnPinMessage

▸ **UnPinMessage**(`modify_param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `modify_param` | [`ModifyPinMessageParam`](../wiki/def.talkex_def.ModifyPinMessageParam) |
| `cb` | [`UnPinMessageCallback`](../wiki/def.talkex_def#unpinmessagecallback) |

#### Returns

`void`

#### Defined in

[ts/def/talkex_def.ts:134](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/talkex_def.ts#L134)

___

### UpdatePinMessage

▸ **UpdatePinMessage**(`modify_param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `modify_param` | [`ModifyPinMessageParam`](../wiki/def.talkex_def.ModifyPinMessageParam) |
| `cb` | [`UpdatePinMessageCallback`](../wiki/def.talkex_def#updatepinmessagecallback) |

#### Returns

`void`

#### Defined in

[ts/def/talkex_def.ts:136](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/talkex_def.ts#L136)

___

### QueryAllPinMessage

▸ **QueryAllPinMessage**(`session`, `to_type`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `session` | `string` |
| `to_type` | `number` |
| `cb` | [`QueryPinMessageCallback`](../wiki/def.talkex_def#querypinmessagecallback) |

#### Returns

`void`

#### Defined in

[ts/def/talkex_def.ts:138](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/talkex_def.ts#L138)
