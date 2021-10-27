[node-nim](../README.md) / [Exports](../modules.md) / [talkex\_def](../modules/talkex_def.md) / NIMTalkExAPI

# Interface: NIMTalkExAPI

[talkex_def](../modules/talkex_def.md).NIMTalkExAPI

## Table of contents

### Methods

- [AddCollect](talkex_def.NIMTalkExAPI.md#addcollect)
- [AddPinMessage](talkex_def.NIMTalkExAPI.md#addpinmessage)
- [AddQuickComment](talkex_def.NIMTalkExAPI.md#addquickcomment)
- [QueryAllPinMessage](talkex_def.NIMTalkExAPI.md#queryallpinmessage)
- [QueryCollectList](talkex_def.NIMTalkExAPI.md#querycollectlist)
- [QueryQuickCommentList](talkex_def.NIMTalkExAPI.md#queryquickcommentlist)
- [RegAddPinMessage](talkex_def.NIMTalkExAPI.md#regaddpinmessage)
- [RegAddQuickCommentNotify](talkex_def.NIMTalkExAPI.md#regaddquickcommentnotify)
- [RegRemoveQuickCommentNotify](talkex_def.NIMTalkExAPI.md#regremovequickcommentnotify)
- [RegUnPinMessage](talkex_def.NIMTalkExAPI.md#regunpinmessage)
- [RegUpdatePinMessage](talkex_def.NIMTalkExAPI.md#regupdatepinmessage)
- [RemoveCollects](talkex_def.NIMTalkExAPI.md#removecollects)
- [RemoveQuickComment](talkex_def.NIMTalkExAPI.md#removequickcomment)
- [UnPinMessage](talkex_def.NIMTalkExAPI.md#unpinmessage)
- [UpdateCollectExt](talkex_def.NIMTalkExAPI.md#updatecollectext)
- [UpdatePinMessage](talkex_def.NIMTalkExAPI.md#updatepinmessage)

## Methods

### AddCollect

▸ **AddCollect**(`collect_info`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `collect_info` | [`CollectInfo`](talkex_def.CollectInfo.md) |
| `cb` | [`AddCollectCallback`](talkex_def.AddCollectCallback.md) |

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
| `msg` | [`NIMMessage`](talk_def.NIMMessage.md) |
| `info` | [`PinMessageInfo`](talkex_def.PinMessageInfo.md) |
| `cb` | [`PinMessageCallback`](talkex_def.PinMessageCallback.md) |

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
| `msg` | [`NIMMessage`](talk_def.NIMMessage.md) |
| `info` | [`QuickCommentInfo`](talkex_def.QuickCommentInfo.md) |
| `cb` | [`AddQuickCommentCallback`](talkex_def.AddQuickCommentCallback.md) |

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
| `cb` | [`QueryPinMessageCallback`](talkex_def.QueryPinMessageCallback.md) |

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
| `query_collect_list_param` | [`QueryCollectsParm`](talkex_def.QueryCollectsParm.md) |
| `cb` | [`QueryCollectsCallback`](talkex_def.QueryCollectsCallback.md) |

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
| `query_param` | [`QueryQuickCommentsParam`](talkex_def.QueryQuickCommentsParam.md) |
| `cb` | [`QueryQuickCommentCallback`](talkex_def.QueryQuickCommentCallback.md) |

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
| `cb` | [`AddPinMessageNotifyCallback`](talkex_def.AddPinMessageNotifyCallback.md) |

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
| `cb` | [`AddQuickCommentNotifyCallback`](talkex_def.AddQuickCommentNotifyCallback.md) |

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
| `cb` | [`RemoveQuickCommentNotifyCallback`](talkex_def.RemoveQuickCommentNotifyCallback.md) |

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
| `cb` | [`UnPinMessageNotifyCallback`](talkex_def.UnPinMessageNotifyCallback.md) |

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
| `cb` | [`UpdatePinMessageNotifyCallback`](talkex_def.UpdatePinMessageNotifyCallback.md) |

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
| `collect_list` | [`RemoveCollectsParm`](talkex_def.RemoveCollectsParm.md) |
| `cb` | [`RemoveCollectsCallback`](talkex_def.RemoveCollectsCallback.md) |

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
| `msg` | [`NIMMessage`](talk_def.NIMMessage.md) |
| `param` | [`RemoveQuickCommentParam`](talkex_def.RemoveQuickCommentParam.md) |
| `cb` | [`RemoveQuickCommentCallback`](talkex_def.RemoveQuickCommentCallback.md) |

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
| `modify_param` | [`ModifyPinMessageParam`](talkex_def.ModifyPinMessageParam.md) |
| `cb` | [`UnPinMessageCallback`](talkex_def.UnPinMessageCallback.md) |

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
| `collect_match_param` | [`MatchCollectParm`](talkex_def.MatchCollectParm.md) |
| `ext` | `string` |
| `cb` | [`UpdateCollectCallback`](talkex_def.UpdateCollectCallback.md) |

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
| `modify_param` | [`ModifyPinMessageParam`](talkex_def.ModifyPinMessageParam.md) |
| `cb` | [`UpdatePinMessageCallback`](talkex_def.UpdatePinMessageCallback.md) |

#### Returns

`void`

#### Defined in

[ts/api/talkex_def.ts:156](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/talkex_def.ts#L156)
