# Interface: NIMTalkExAPI

## Table of contents

### Methods

- [AddCollect](../wiki/NIMTalkExAPI#addcollect)
- [AddPinMessage](../wiki/NIMTalkExAPI#addpinmessage)
- [AddQuickComment](../wiki/NIMTalkExAPI#addquickcomment)
- [QueryAllPinMessage](../wiki/NIMTalkExAPI#queryallpinmessage)
- [QueryCollectList](../wiki/NIMTalkExAPI#querycollectlist)
- [QueryQuickCommentList](../wiki/NIMTalkExAPI#queryquickcommentlist)
- [RegAddPinMessage](../wiki/NIMTalkExAPI#regaddpinmessage)
- [RegAddQuickCommentNotify](../wiki/NIMTalkExAPI#regaddquickcommentnotify)
- [RegRemoveQuickCommentNotify](../wiki/NIMTalkExAPI#regremovequickcommentnotify)
- [RegUnPinMessage](../wiki/NIMTalkExAPI#regunpinmessage)
- [RegUpdatePinMessage](../wiki/NIMTalkExAPI#regupdatepinmessage)
- [RemoveCollects](../wiki/NIMTalkExAPI#removecollects)
- [RemoveQuickComment](../wiki/NIMTalkExAPI#removequickcomment)
- [UnPinMessage](../wiki/NIMTalkExAPI#unpinmessage)
- [UpdateCollectExt](../wiki/NIMTalkExAPI#updatecollectext)
- [UpdatePinMessage](../wiki/NIMTalkExAPI#updatepinmessage)

## Methods

### AddCollect

▸ **AddCollect**(`collect_info`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `collect_info` | [`CollectInfo`](../wiki/CollectInfo) |
| `cb` | [`AddCollectCallback`](../wiki/AddCollectCallback) |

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
| `msg` | [`NIMMessage`](../wiki/NIMMessage) |
| `info` | [`PinMessageInfo`](../wiki/PinMessageInfo) |
| `cb` | [`PinMessageCallback`](../wiki/PinMessageCallback) |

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
| `msg` | [`NIMMessage`](../wiki/NIMMessage) |
| `info` | [`QuickCommentInfo`](../wiki/QuickCommentInfo) |
| `cb` | [`AddQuickCommentCallback`](../wiki/AddQuickCommentCallback) |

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
| `cb` | [`QueryPinMessageCallback`](../wiki/QueryPinMessageCallback) |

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
| `query_collect_list_param` | [`QueryCollectsParm`](../wiki/QueryCollectsParm) |
| `cb` | [`QueryCollectsCallback`](../wiki/QueryCollectsCallback) |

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
| `query_param` | [`QueryQuickCommentsParam`](../wiki/QueryQuickCommentsParam) |
| `cb` | [`QueryQuickCommentCallback`](../wiki/QueryQuickCommentCallback) |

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
| `cb` | [`AddPinMessageNotifyCallback`](../wiki/AddPinMessageNotifyCallback) |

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
| `cb` | [`AddQuickCommentNotifyCallback`](../wiki/AddQuickCommentNotifyCallback) |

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
| `cb` | [`RemoveQuickCommentNotifyCallback`](../wiki/RemoveQuickCommentNotifyCallback) |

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
| `cb` | [`UnPinMessageNotifyCallback`](../wiki/UnPinMessageNotifyCallback) |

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
| `cb` | [`UpdatePinMessageNotifyCallback`](../wiki/UpdatePinMessageNotifyCallback) |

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
| `collect_list` | [`RemoveCollectsParm`](../wiki/RemoveCollectsParm) |
| `cb` | [`RemoveCollectsCallback`](../wiki/RemoveCollectsCallback) |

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
| `msg` | [`NIMMessage`](../wiki/NIMMessage) |
| `param` | [`RemoveQuickCommentParam`](../wiki/RemoveQuickCommentParam) |
| `cb` | [`RemoveQuickCommentCallback`](../wiki/RemoveQuickCommentCallback) |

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
| `modify_param` | [`ModifyPinMessageParam`](../wiki/ModifyPinMessageParam) |
| `cb` | [`UnPinMessageCallback`](../wiki/UnPinMessageCallback) |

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
| `collect_match_param` | [`MatchCollectParm`](../wiki/MatchCollectParm) |
| `ext` | `string` |
| `cb` | [`UpdateCollectCallback`](../wiki/UpdateCollectCallback) |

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
| `modify_param` | [`ModifyPinMessageParam`](../wiki/ModifyPinMessageParam) |
| `cb` | [`UpdatePinMessageCallback`](../wiki/UpdatePinMessageCallback) |

#### Returns

`void`

#### Defined in

ts/def/talkex_def.ts:156
