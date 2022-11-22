# Interface: NIMTalkExAPI

[nim_def/talkex_def](../wiki/nim_def.talkex_def).NIMTalkExAPI

## Table of contents

### Methods

- [InitEventHandlers](../wiki/nim_def.talkex_def.NIMTalkExAPI#initeventhandlers)
- [AddCollect](../wiki/nim_def.talkex_def.NIMTalkExAPI#addcollect)
- [RemoveCollects](../wiki/nim_def.talkex_def.NIMTalkExAPI#removecollects)
- [UpdateCollectExt](../wiki/nim_def.talkex_def.NIMTalkExAPI#updatecollectext)
- [QueryCollectList](../wiki/nim_def.talkex_def.NIMTalkExAPI#querycollectlist)
- [AddQuickComment](../wiki/nim_def.talkex_def.NIMTalkExAPI#addquickcomment)
- [RemoveQuickComment](../wiki/nim_def.talkex_def.NIMTalkExAPI#removequickcomment)
- [QueryQuickCommentList](../wiki/nim_def.talkex_def.NIMTalkExAPI#queryquickcommentlist)
- [AddPinMessage](../wiki/nim_def.talkex_def.NIMTalkExAPI#addpinmessage)
- [UnPinMessage](../wiki/nim_def.talkex_def.NIMTalkExAPI#unpinmessage)
- [UpdatePinMessage](../wiki/nim_def.talkex_def.NIMTalkExAPI#updatepinmessage)
- [QueryAllPinMessage](../wiki/nim_def.talkex_def.NIMTalkExAPI#queryallpinmessage)

## Methods

### InitEventHandlers

▸ **InitEventHandlers**(): `void`

#### Returns

`void`

#### Defined in

ts/nim_def/talkex_def.ts:115

___

### AddCollect

▸ **AddCollect**(`collect_info`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `collect_info` | [`CollectInfo`](../wiki/nim_def.talkex_def.CollectInfo) |
| `cb` | ``null`` \| [`AddCollectCallback`](../wiki/nim_def.talkex_def#addcollectcallback) |

#### Returns

`void`

#### Defined in

ts/nim_def/talkex_def.ts:117

___

### RemoveCollects

▸ **RemoveCollects**(`collect_list`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `collect_list` | [`RemoveCollectsParm`](../wiki/nim_def.talkex_def.RemoveCollectsParm) |
| `cb` | ``null`` \| [`RemoveCollectsCallback`](../wiki/nim_def.talkex_def#removecollectscallback) |

#### Returns

`void`

#### Defined in

ts/nim_def/talkex_def.ts:119

___

### UpdateCollectExt

▸ **UpdateCollectExt**(`collect_match_param`, `ext`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `collect_match_param` | [`MatchCollectParm`](../wiki/nim_def.talkex_def.MatchCollectParm) |
| `ext` | `string` |
| `cb` | ``null`` \| [`UpdateCollectCallback`](../wiki/nim_def.talkex_def#updatecollectcallback) |

#### Returns

`void`

#### Defined in

ts/nim_def/talkex_def.ts:121

___

### QueryCollectList

▸ **QueryCollectList**(`query_collect_list_param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `query_collect_list_param` | [`QueryCollectsParm`](../wiki/nim_def.talkex_def.QueryCollectsParm) |
| `cb` | ``null`` \| [`QueryCollectsCallback`](../wiki/nim_def.talkex_def#querycollectscallback) |

#### Returns

`void`

#### Defined in

ts/nim_def/talkex_def.ts:123

___

### AddQuickComment

▸ **AddQuickComment**(`msg`, `info`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage) |
| `info` | [`QuickCommentInfo`](../wiki/nim_def.talkex_def.QuickCommentInfo) |
| `cb` | ``null`` \| [`AddQuickCommentCallback`](../wiki/nim_def.talkex_def#addquickcommentcallback) |

#### Returns

`void`

#### Defined in

ts/nim_def/talkex_def.ts:126

___

### RemoveQuickComment

▸ **RemoveQuickComment**(`msg`, `param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage) |
| `param` | [`RemoveQuickCommentParam`](../wiki/nim_def.talkex_def.RemoveQuickCommentParam) |
| `cb` | ``null`` \| [`RemoveQuickCommentCallback`](../wiki/nim_def.talkex_def#removequickcommentcallback) |

#### Returns

`void`

#### Defined in

ts/nim_def/talkex_def.ts:128

___

### QueryQuickCommentList

▸ **QueryQuickCommentList**(`query_param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `query_param` | [`QueryQuickCommentsParam`](../wiki/nim_def.talkex_def.QueryQuickCommentsParam) |
| `cb` | ``null`` \| [`QueryQuickCommentCallback`](../wiki/nim_def.talkex_def#queryquickcommentcallback) |

#### Returns

`void`

#### Defined in

ts/nim_def/talkex_def.ts:130

___

### AddPinMessage

▸ **AddPinMessage**(`msg`, `info`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage) |
| `info` | [`PinMessageInfo`](../wiki/nim_def.talkex_def.PinMessageInfo) |
| `cb` | ``null`` \| [`PinMessageCallback`](../wiki/nim_def.talkex_def#pinmessagecallback) |

#### Returns

`void`

#### Defined in

ts/nim_def/talkex_def.ts:133

___

### UnPinMessage

▸ **UnPinMessage**(`modify_param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `modify_param` | [`ModifyPinMessageParam`](../wiki/nim_def.talkex_def.ModifyPinMessageParam) |
| `cb` | ``null`` \| [`UnPinMessageCallback`](../wiki/nim_def.talkex_def#unpinmessagecallback) |

#### Returns

`void`

#### Defined in

ts/nim_def/talkex_def.ts:135

___

### UpdatePinMessage

▸ **UpdatePinMessage**(`modify_param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `modify_param` | [`ModifyPinMessageParam`](../wiki/nim_def.talkex_def.ModifyPinMessageParam) |
| `cb` | ``null`` \| [`UpdatePinMessageCallback`](../wiki/nim_def.talkex_def#updatepinmessagecallback) |

#### Returns

`void`

#### Defined in

ts/nim_def/talkex_def.ts:137

___

### QueryAllPinMessage

▸ **QueryAllPinMessage**(`session`, `to_type`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `session` | `string` |
| `to_type` | `number` |
| `cb` | ``null`` \| [`QueryPinMessageCallback`](../wiki/nim_def.talkex_def#querypinmessagecallback) |

#### Returns

`void`

#### Defined in

ts/nim_def/talkex_def.ts:139
