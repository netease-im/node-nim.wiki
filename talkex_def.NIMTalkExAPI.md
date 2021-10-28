# Interface: NIMTalkExAPI

[talkex_def](../wiki/talkex_def).NIMTalkExAPI

## Table of contents

### Methods

- [AddCollect](../wiki/talkex_def.NIMTalkExAPI#addcollect)
- [AddPinMessage](../wiki/talkex_def.NIMTalkExAPI#addpinmessage)
- [AddQuickComment](../wiki/talkex_def.NIMTalkExAPI#addquickcomment)
- [QueryAllPinMessage](../wiki/talkex_def.NIMTalkExAPI#queryallpinmessage)
- [QueryCollectList](../wiki/talkex_def.NIMTalkExAPI#querycollectlist)
- [QueryQuickCommentList](../wiki/talkex_def.NIMTalkExAPI#queryquickcommentlist)
- [RegAddPinMessage](../wiki/talkex_def.NIMTalkExAPI#regaddpinmessage)
- [RegAddQuickCommentNotify](../wiki/talkex_def.NIMTalkExAPI#regaddquickcommentnotify)
- [RegRemoveQuickCommentNotify](../wiki/talkex_def.NIMTalkExAPI#regremovequickcommentnotify)
- [RegUnPinMessage](../wiki/talkex_def.NIMTalkExAPI#regunpinmessage)
- [RegUpdatePinMessage](../wiki/talkex_def.NIMTalkExAPI#regupdatepinmessage)
- [RemoveCollects](../wiki/talkex_def.NIMTalkExAPI#removecollects)
- [RemoveQuickComment](../wiki/talkex_def.NIMTalkExAPI#removequickcomment)
- [UnPinMessage](../wiki/talkex_def.NIMTalkExAPI#unpinmessage)
- [UpdateCollectExt](../wiki/talkex_def.NIMTalkExAPI#updatecollectext)
- [UpdatePinMessage](../wiki/talkex_def.NIMTalkExAPI#updatepinmessage)

## Methods

### AddCollect

▸ **AddCollect**(`collect_info`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `collect_info` | [`CollectInfo`](../wiki/talkex_def.CollectInfo) |
| `cb` | [`AddCollectCallback`](../wiki/talkex_def.AddCollectCallback) |

#### Returns

`void`

#### Defined in

[ts/api/talkex_def.ts:133](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/talkex_def.ts#L133)

___

### AddPinMessage

▸ **AddPinMessage**(`msg`, `info`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`NIMMessage`](../wiki/talk_def.NIMMessage) |
| `info` | [`PinMessageInfo`](../wiki/talkex_def.PinMessageInfo) |
| `cb` | [`PinMessageCallback`](../wiki/talkex_def.PinMessageCallback) |

#### Returns

`void`

#### Defined in

[ts/api/talkex_def.ts:152](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/talkex_def.ts#L152)

___

### AddQuickComment

▸ **AddQuickComment**(`msg`, `info`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`NIMMessage`](../wiki/talk_def.NIMMessage) |
| `info` | [`QuickCommentInfo`](../wiki/talkex_def.QuickCommentInfo) |
| `cb` | [`AddQuickCommentCallback`](../wiki/talkex_def.AddQuickCommentCallback) |

#### Returns

`void`

#### Defined in

[ts/api/talkex_def.ts:146](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/talkex_def.ts#L146)

___

### QueryAllPinMessage

▸ **QueryAllPinMessage**(`session`, `to_type`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `session` | `string` |
| `to_type` | `number` |
| `cb` | [`QueryPinMessageCallback`](../wiki/talkex_def.QueryPinMessageCallback) |

#### Returns

`void`

#### Defined in

[ts/api/talkex_def.ts:158](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/talkex_def.ts#L158)

___

### QueryCollectList

▸ **QueryCollectList**(`query_collect_list_param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `query_collect_list_param` | [`QueryCollectsParm`](../wiki/talkex_def.QueryCollectsParm) |
| `cb` | [`QueryCollectsCallback`](../wiki/talkex_def.QueryCollectsCallback) |

#### Returns

`void`

#### Defined in

[ts/api/talkex_def.ts:139](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/talkex_def.ts#L139)

___

### QueryQuickCommentList

▸ **QueryQuickCommentList**(`query_param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `query_param` | [`QueryQuickCommentsParam`](../wiki/talkex_def.QueryQuickCommentsParam) |
| `cb` | [`QueryQuickCommentCallback`](../wiki/talkex_def.QueryQuickCommentCallback) |

#### Returns

`void`

#### Defined in

[ts/api/talkex_def.ts:150](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/talkex_def.ts#L150)

___

### RegAddPinMessage

▸ **RegAddPinMessage**(`cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`AddPinMessageNotifyCallback`](../wiki/talkex_def.AddPinMessageNotifyCallback) |

#### Returns

`void`

#### Defined in

[ts/api/talkex_def.ts:160](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/talkex_def.ts#L160)

___

### RegAddQuickCommentNotify

▸ **RegAddQuickCommentNotify**(`cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`AddQuickCommentNotifyCallback`](../wiki/talkex_def.AddQuickCommentNotifyCallback) |

#### Returns

`void`

#### Defined in

[ts/api/talkex_def.ts:142](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/talkex_def.ts#L142)

___

### RegRemoveQuickCommentNotify

▸ **RegRemoveQuickCommentNotify**(`cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`RemoveQuickCommentNotifyCallback`](../wiki/talkex_def.RemoveQuickCommentNotifyCallback) |

#### Returns

`void`

#### Defined in

[ts/api/talkex_def.ts:144](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/talkex_def.ts#L144)

___

### RegUnPinMessage

▸ **RegUnPinMessage**(`cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`UnPinMessageNotifyCallback`](../wiki/talkex_def.UnPinMessageNotifyCallback) |

#### Returns

`void`

#### Defined in

[ts/api/talkex_def.ts:162](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/talkex_def.ts#L162)

___

### RegUpdatePinMessage

▸ **RegUpdatePinMessage**(`cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`UpdatePinMessageNotifyCallback`](../wiki/talkex_def.UpdatePinMessageNotifyCallback) |

#### Returns

`void`

#### Defined in

[ts/api/talkex_def.ts:164](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/talkex_def.ts#L164)

___

### RemoveCollects

▸ **RemoveCollects**(`collect_list`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `collect_list` | [`RemoveCollectsParm`](../wiki/talkex_def.RemoveCollectsParm) |
| `cb` | [`RemoveCollectsCallback`](../wiki/talkex_def.RemoveCollectsCallback) |

#### Returns

`void`

#### Defined in

[ts/api/talkex_def.ts:135](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/talkex_def.ts#L135)

___

### RemoveQuickComment

▸ **RemoveQuickComment**(`msg`, `param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`NIMMessage`](../wiki/talk_def.NIMMessage) |
| `param` | [`RemoveQuickCommentParam`](../wiki/talkex_def.RemoveQuickCommentParam) |
| `cb` | [`RemoveQuickCommentCallback`](../wiki/talkex_def.RemoveQuickCommentCallback) |

#### Returns

`void`

#### Defined in

[ts/api/talkex_def.ts:148](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/talkex_def.ts#L148)

___

### UnPinMessage

▸ **UnPinMessage**(`modify_param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `modify_param` | [`ModifyPinMessageParam`](../wiki/talkex_def.ModifyPinMessageParam) |
| `cb` | [`UnPinMessageCallback`](../wiki/talkex_def.UnPinMessageCallback) |

#### Returns

`void`

#### Defined in

[ts/api/talkex_def.ts:154](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/talkex_def.ts#L154)

___

### UpdateCollectExt

▸ **UpdateCollectExt**(`collect_match_param`, `ext`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `collect_match_param` | [`MatchCollectParm`](../wiki/talkex_def.MatchCollectParm) |
| `ext` | `string` |
| `cb` | [`UpdateCollectCallback`](../wiki/talkex_def.UpdateCollectCallback) |

#### Returns

`void`

#### Defined in

[ts/api/talkex_def.ts:137](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/talkex_def.ts#L137)

___

### UpdatePinMessage

▸ **UpdatePinMessage**(`modify_param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `modify_param` | [`ModifyPinMessageParam`](../wiki/talkex_def.ModifyPinMessageParam) |
| `cb` | [`UpdatePinMessageCallback`](../wiki/talkex_def.UpdatePinMessageCallback) |

#### Returns

`void`

#### Defined in

[ts/api/talkex_def.ts:156](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/talkex_def.ts#L156)
