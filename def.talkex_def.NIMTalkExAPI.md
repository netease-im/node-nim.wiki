# Interface: NIMTalkExAPI

[def/talkex_def](../wiki/def.talkex_def).NIMTalkExAPI

## Table of contents

### Methods

- [AddCollect](../wiki/def.talkex_def.NIMTalkExAPI#addcollect)
- [AddPinMessage](../wiki/def.talkex_def.NIMTalkExAPI#addpinmessage)
- [AddQuickComment](../wiki/def.talkex_def.NIMTalkExAPI#addquickcomment)
- [QueryAllPinMessage](../wiki/def.talkex_def.NIMTalkExAPI#queryallpinmessage)
- [QueryCollectList](../wiki/def.talkex_def.NIMTalkExAPI#querycollectlist)
- [QueryQuickCommentList](../wiki/def.talkex_def.NIMTalkExAPI#queryquickcommentlist)
- [RegAddPinMessage](../wiki/def.talkex_def.NIMTalkExAPI#regaddpinmessage)
- [RegAddQuickCommentNotify](../wiki/def.talkex_def.NIMTalkExAPI#regaddquickcommentnotify)
- [RegRemoveQuickCommentNotify](../wiki/def.talkex_def.NIMTalkExAPI#regremovequickcommentnotify)
- [RegUnPinMessage](../wiki/def.talkex_def.NIMTalkExAPI#regunpinmessage)
- [RegUpdatePinMessage](../wiki/def.talkex_def.NIMTalkExAPI#regupdatepinmessage)
- [RemoveCollects](../wiki/def.talkex_def.NIMTalkExAPI#removecollects)
- [RemoveQuickComment](../wiki/def.talkex_def.NIMTalkExAPI#removequickcomment)
- [UnPinMessage](../wiki/def.talkex_def.NIMTalkExAPI#unpinmessage)
- [UpdateCollectExt](../wiki/def.talkex_def.NIMTalkExAPI#updatecollectext)
- [UpdatePinMessage](../wiki/def.talkex_def.NIMTalkExAPI#updatepinmessage)

## Methods

### AddCollect

▸ **AddCollect**(`collect_info`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `collect_info` | [`CollectInfo`](../wiki/def.talkex_def.CollectInfo) |
| `cb` | [`AddCollectCallback`](../wiki/def.talkex_def.AddCollectCallback) |

#### Returns

`void`

#### Defined in

ts/def/talkex_def.ts:133

___

### AddPinMessage

▸ **AddPinMessage**(`msg`, `info`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`NIMMessage`](../wiki/def.talk_def.NIMMessage) |
| `info` | [`PinMessageInfo`](../wiki/def.talkex_def.PinMessageInfo) |
| `cb` | [`PinMessageCallback`](../wiki/def.talkex_def.PinMessageCallback) |

#### Returns

`void`

#### Defined in

ts/def/talkex_def.ts:152

___

### AddQuickComment

▸ **AddQuickComment**(`msg`, `info`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`NIMMessage`](../wiki/def.talk_def.NIMMessage) |
| `info` | [`QuickCommentInfo`](../wiki/def.talkex_def.QuickCommentInfo) |
| `cb` | [`AddQuickCommentCallback`](../wiki/def.talkex_def.AddQuickCommentCallback) |

#### Returns

`void`

#### Defined in

ts/def/talkex_def.ts:146

___

### QueryAllPinMessage

▸ **QueryAllPinMessage**(`session`, `to_type`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `session` | `string` |
| `to_type` | `number` |
| `cb` | [`QueryPinMessageCallback`](../wiki/def.talkex_def.QueryPinMessageCallback) |

#### Returns

`void`

#### Defined in

ts/def/talkex_def.ts:158

___

### QueryCollectList

▸ **QueryCollectList**(`query_collect_list_param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `query_collect_list_param` | [`QueryCollectsParm`](../wiki/def.talkex_def.QueryCollectsParm) |
| `cb` | [`QueryCollectsCallback`](../wiki/def.talkex_def.QueryCollectsCallback) |

#### Returns

`void`

#### Defined in

ts/def/talkex_def.ts:139

___

### QueryQuickCommentList

▸ **QueryQuickCommentList**(`query_param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `query_param` | [`QueryQuickCommentsParam`](../wiki/def.talkex_def.QueryQuickCommentsParam) |
| `cb` | [`QueryQuickCommentCallback`](../wiki/def.talkex_def.QueryQuickCommentCallback) |

#### Returns

`void`

#### Defined in

ts/def/talkex_def.ts:150

___

### RegAddPinMessage

▸ **RegAddPinMessage**(`cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`AddPinMessageNotifyCallback`](../wiki/def.talkex_def.AddPinMessageNotifyCallback) |

#### Returns

`void`

#### Defined in

ts/def/talkex_def.ts:160

___

### RegAddQuickCommentNotify

▸ **RegAddQuickCommentNotify**(`cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`AddQuickCommentNotifyCallback`](../wiki/def.talkex_def.AddQuickCommentNotifyCallback) |

#### Returns

`void`

#### Defined in

ts/def/talkex_def.ts:142

___

### RegRemoveQuickCommentNotify

▸ **RegRemoveQuickCommentNotify**(`cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`RemoveQuickCommentNotifyCallback`](../wiki/def.talkex_def.RemoveQuickCommentNotifyCallback) |

#### Returns

`void`

#### Defined in

ts/def/talkex_def.ts:144

___

### RegUnPinMessage

▸ **RegUnPinMessage**(`cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`UnPinMessageNotifyCallback`](../wiki/def.talkex_def.UnPinMessageNotifyCallback) |

#### Returns

`void`

#### Defined in

ts/def/talkex_def.ts:162

___

### RegUpdatePinMessage

▸ **RegUpdatePinMessage**(`cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`UpdatePinMessageNotifyCallback`](../wiki/def.talkex_def.UpdatePinMessageNotifyCallback) |

#### Returns

`void`

#### Defined in

ts/def/talkex_def.ts:164

___

### RemoveCollects

▸ **RemoveCollects**(`collect_list`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `collect_list` | [`RemoveCollectsParm`](../wiki/def.talkex_def.RemoveCollectsParm) |
| `cb` | [`RemoveCollectsCallback`](../wiki/def.talkex_def.RemoveCollectsCallback) |

#### Returns

`void`

#### Defined in

ts/def/talkex_def.ts:135

___

### RemoveQuickComment

▸ **RemoveQuickComment**(`msg`, `param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`NIMMessage`](../wiki/def.talk_def.NIMMessage) |
| `param` | [`RemoveQuickCommentParam`](../wiki/def.talkex_def.RemoveQuickCommentParam) |
| `cb` | [`RemoveQuickCommentCallback`](../wiki/def.talkex_def.RemoveQuickCommentCallback) |

#### Returns

`void`

#### Defined in

ts/def/talkex_def.ts:148

___

### UnPinMessage

▸ **UnPinMessage**(`modify_param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `modify_param` | [`ModifyPinMessageParam`](../wiki/def.talkex_def.ModifyPinMessageParam) |
| `cb` | [`UnPinMessageCallback`](../wiki/def.talkex_def.UnPinMessageCallback) |

#### Returns

`void`

#### Defined in

ts/def/talkex_def.ts:154

___

### UpdateCollectExt

▸ **UpdateCollectExt**(`collect_match_param`, `ext`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `collect_match_param` | [`MatchCollectParm`](../wiki/def.talkex_def.MatchCollectParm) |
| `ext` | `string` |
| `cb` | [`UpdateCollectCallback`](../wiki/def.talkex_def.UpdateCollectCallback) |

#### Returns

`void`

#### Defined in

ts/def/talkex_def.ts:137

___

### UpdatePinMessage

▸ **UpdatePinMessage**(`modify_param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `modify_param` | [`ModifyPinMessageParam`](../wiki/def.talkex_def.ModifyPinMessageParam) |
| `cb` | [`UpdatePinMessageCallback`](../wiki/def.talkex_def.UpdatePinMessageCallback) |

#### Returns

`void`

#### Defined in

ts/def/talkex_def.ts:156
