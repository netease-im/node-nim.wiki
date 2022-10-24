# Module: nim\_def/v2client\_def

## Table of contents

### Enumerations

- [V2NIMLoginStatus](../wiki/nim_def.v2client_def.V2NIMLoginStatus)
- [V2NIMConnectStatus](../wiki/nim_def.v2client_def.V2NIMConnectStatus)
- [V2NIMDataSync](../wiki/nim_def.v2client_def.V2NIMDataSync)
- [V2NIMDataSyncState](../wiki/nim_def.v2client_def.V2NIMDataSyncState)
- [V2NIMIPProtocolVersion](../wiki/nim_def.v2client_def.V2NIMIPProtocolVersion)
- [V2NIMFCSAuthType](../wiki/nim_def.v2client_def.V2NIMFCSAuthType)
- [V2NIMKickedOfflineReason](../wiki/nim_def.v2client_def.V2NIMKickedOfflineReason)
- [V2NIMLoginClientChangeEvent](../wiki/nim_def.v2client_def.V2NIMLoginClientChangeEvent)
- [V2NIMLoginAuthType](../wiki/nim_def.v2client_def.V2NIMLoginAuthType)
- [V2NIMLoginClientType](../wiki/nim_def.v2client_def.V2NIMLoginClientType)

### Interfaces

- [V2LoginClient](../wiki/nim_def.v2client_def.V2LoginClient)
- [V2ReconnectDelayProvider](../wiki/nim_def.v2client_def.V2ReconnectDelayProvider)
- [V2Result](../wiki/nim_def.v2client_def.V2Result)
- [V2KickedOfflineDetail](../wiki/nim_def.v2client_def.V2KickedOfflineDetail)
- [V2ClientLinkSetting](../wiki/nim_def.v2client_def.V2ClientLinkSetting)
- [V2ClientAttachmentSetting](../wiki/nim_def.v2client_def.V2ClientAttachmentSetting)
- [V2ClientSessionSetting](../wiki/nim_def.v2client_def.V2ClientSessionSetting)
- [V2ClientQChatSetting](../wiki/nim_def.v2client_def.V2ClientQChatSetting)
- [V2ClientFCSSetting](../wiki/nim_def.v2client_def.V2ClientFCSSetting)
- [V2ClientPrivateSetting](../wiki/nim_def.v2client_def.V2ClientPrivateSetting)
- [V2ClientLoginResp](../wiki/nim_def.v2client_def.V2ClientLoginResp)
- [V2ClientLogoutResp](../wiki/nim_def.v2client_def.V2ClientLogoutResp)
- [V2ClientKickOfflineResp](../wiki/nim_def.v2client_def.V2ClientKickOfflineResp)
- [V2DynamicTokenProvider](../wiki/nim_def.v2client_def.V2DynamicTokenProvider)
- [V2ClientInitParam](../wiki/nim_def.v2client_def.V2ClientInitParam)
- [V2ClientCleanupParam](../wiki/nim_def.v2client_def.V2ClientCleanupParam)
- [V2ClientLoginOption](../wiki/nim_def.v2client_def.V2ClientLoginOption)
- [V2ClientLoginParam](../wiki/nim_def.v2client_def.V2ClientLoginParam)
- [V2ClientLogoutParam](../wiki/nim_def.v2client_def.V2ClientLogoutParam)
- [V2ClientKickOfflineParam](../wiki/nim_def.v2client_def.V2ClientKickOfflineParam)

### Type Aliases

- [V2ClientLoginCallback](../wiki/nim_def.v2client_def#v2clientlogincallback)
- [V2ClientLogoutCallback](../wiki/nim_def.v2client_def#v2clientlogoutcallback)
- [V2ClientKickOfflineCallback](../wiki/nim_def.v2client_def#v2clientkickofflinecallback)

## Type Aliases

### V2ClientLoginCallback

Ƭ **V2ClientLoginCallback**: (`resp`: [`V2ClientLoginResp`](../wiki/nim_def.v2client_def.V2ClientLoginResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

Callback Definition

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`V2ClientLoginResp`](../wiki/nim_def.v2client_def.V2ClientLoginResp) |

##### Returns

`void`

#### Defined in

ts/nim_def/v2client_def.ts:237

___

### V2ClientLogoutCallback

Ƭ **V2ClientLogoutCallback**: (`resp`: [`V2ClientLogoutResp`](../wiki/nim_def.v2client_def.V2ClientLogoutResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`V2ClientLogoutResp`](../wiki/nim_def.v2client_def.V2ClientLogoutResp) |

##### Returns

`void`

#### Defined in

ts/nim_def/v2client_def.ts:238

___

### V2ClientKickOfflineCallback

Ƭ **V2ClientKickOfflineCallback**: (`resp`: [`V2ClientKickOfflineResp`](../wiki/nim_def.v2client_def.V2ClientKickOfflineResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`V2ClientKickOfflineResp`](../wiki/nim_def.v2client_def.V2ClientKickOfflineResp) |

##### Returns

`void`

#### Defined in

ts/nim_def/v2client_def.ts:239
