[node-nim](../README.md) / [Exports](../modules.md) / [rescode\_def](../modules/rescode_def.md) / NIMResCode

# Enumeration: NIMResCode

[rescode_def](../modules/rescode_def.md).NIMResCode

## Table of contents

### Enumeration members

- [kNIMLocalRes](rescode_def.NIMResCode.md#knimlocalres)
- [kNIMLocalResAPIErrorChatroomMixError](rescode_def.NIMResCode.md#knimlocalresapierrorchatroommixerror)
- [kNIMLocalResAPIErrorInitUndone](rescode_def.NIMResCode.md#knimlocalresapierrorinitundone)
- [kNIMLocalResAPIErrorLoginUndone](rescode_def.NIMResCode.md#knimlocalresapierrorloginundone)
- [kNIMLocalResAPIErrorLogined](rescode_def.NIMResCode.md#knimlocalresapierrorlogined)
- [kNIMLocalResAPIErrorVersionError](rescode_def.NIMResCode.md#knimlocalresapierrorversionerror)
- [kNIMLocalResCheckMsgDBFailed](rescode_def.NIMResCode.md#knimlocalrescheckmsgdbfailed)
- [kNIMLocalResExceedLimit](rescode_def.NIMResCode.md#knimlocalresexceedlimit)
- [kNIMLocalResExist](rescode_def.NIMResCode.md#knimlocalresexist)
- [kNIMLocalResImportMsgDBFailed](rescode_def.NIMResCode.md#knimlocalresimportmsgdbfailed)
- [kNIMLocalResMsgFileNotExist](rescode_def.NIMResCode.md#knimlocalresmsgfilenotexist)
- [kNIMLocalResMsgNosDownloadCancel](rescode_def.NIMResCode.md#knimlocalresmsgnosdownloadcancel)
- [kNIMLocalResMsgNosDownloadCheckError](rescode_def.NIMResCode.md#knimlocalresmsgnosdownloadcheckerror)
- [kNIMLocalResMsgNosUploadCancel](rescode_def.NIMResCode.md#knimlocalresmsgnosuploadcancel)
- [kNIMLocalResMsgSendNosError](rescode_def.NIMResCode.md#knimlocalresmsgsendnoserror)
- [kNIMLocalResNetworkError](rescode_def.NIMResCode.md#knimlocalresnetworkerror)
- [kNIMLocalResParaError](rescode_def.NIMResCode.md#knimlocalresparaerror)
- [kNIMLocalResParameterError](rescode_def.NIMResCode.md#knimlocalresparametererror)
- [kNIMLocalResRtsChannelNotExist](rescode_def.NIMResCode.md#knimlocalresrtschannelnotexist)
- [kNIMLocalResRtsError](rescode_def.NIMResCode.md#knimlocalresrtserror)
- [kNIMLocalResRtsIdNotExist](rescode_def.NIMResCode.md#knimlocalresrtsidnotexist)
- [kNIMLocalResRtsStatusError](rescode_def.NIMResCode.md#knimlocalresrtsstatuserror)
- [kNIMLocalResRtsVChatExist](rescode_def.NIMResCode.md#knimlocalresrtsvchatexist)
- [kNIMLocalResTMembersSyncUndone](rescode_def.NIMResCode.md#knimlocalrestmemberssyncundone)
- [kNIMResAccountBlock](rescode_def.NIMResCode.md#knimresaccountblock)
- [kNIMResConnectionError](rescode_def.NIMResCode.md#knimresconnectionerror)
- [kNIMResEPacket](rescode_def.NIMResCode.md#knimresepacket)
- [kNIMResEUnpacket](rescode_def.NIMResCode.md#knimreseunpacket)
- [kNIMResError](rescode_def.NIMResCode.md#knimreserror)
- [kNIMResExceedLimit](rescode_def.NIMResCode.md#knimresexceedlimit)
- [kNIMResExist](rescode_def.NIMResCode.md#knimresexist)
- [kNIMResForbidden](rescode_def.NIMResCode.md#knimresforbidden)
- [kNIMResForcePushCountLimit](rescode_def.NIMResCode.md#knimresforcepushcountlimit)
- [kNIMResFrequently](rescode_def.NIMResCode.md#knimresfrequently)
- [kNIMResInBlack](rescode_def.NIMResCode.md#knimresinblack)
- [kNIMResInvalid](rescode_def.NIMResCode.md#knimresinvalid)
- [kNIMResInvalidProtocol](rescode_def.NIMResCode.md#knimresinvalidprotocol)
- [kNIMResNoModify](rescode_def.NIMResCode.md#knimresnomodify)
- [kNIMResNotExist](rescode_def.NIMResCode.md#knimresnotexist)
- [kNIMResOverrun](rescode_def.NIMResCode.md#knimresoverrun)
- [kNIMResParameterError](rescode_def.NIMResCode.md#knimresparametererror)
- [kNIMResPeerNimOffline](rescode_def.NIMResCode.md#knimrespeernimoffline)
- [kNIMResPeerPushOffline](rescode_def.NIMResCode.md#knimrespeerpushoffline)
- [kNIMResRoomAllMuted](rescode_def.NIMResCode.md#knimresroomallmuted)
- [kNIMResRoomBeMuted](rescode_def.NIMResCode.md#knimresroombemuted)
- [kNIMResRoomBlackBeOut](rescode_def.NIMResCode.md#knimresroomblackbeout)
- [kNIMResRoomError](rescode_def.NIMResCode.md#knimresroomerror)
- [kNIMResRoomHasExists](rescode_def.NIMResCode.md#knimresroomhasexists)
- [kNIMResRoomInviteHasAccept](rescode_def.NIMResCode.md#knimresroominvitehasaccept)
- [kNIMResRoomInviteHasReject](rescode_def.NIMResCode.md#knimresroominvitehasreject)
- [kNIMResRoomInviteNotExists](rescode_def.NIMResCode.md#knimresroominvitenotexists)
- [kNIMResRoomLinkError](rescode_def.NIMResCode.md#knimresroomlinkerror)
- [kNIMResRoomLocalNeedRequestAgain](rescode_def.NIMResCode.md#knimresroomlocalneedrequestagain)
- [kNIMResRoomMemberExceed](rescode_def.NIMResCode.md#knimresroommemberexceed)
- [kNIMResRoomMemberHasExists](rescode_def.NIMResCode.md#knimresroommemberhasexists)
- [kNIMResRoomMemberHasExistsOtherClient](rescode_def.NIMResCode.md#knimresroommemberhasexistsotherclient)
- [kNIMResRoomMemberNotExists](rescode_def.NIMResCode.md#knimresroommembernotexists)
- [kNIMResRoomNotExists](rescode_def.NIMResCode.md#knimresroomnotexists)
- [kNIMResRoomUidConflict](rescode_def.NIMResCode.md#knimresroomuidconflict)
- [kNIMResServerDataError](rescode_def.NIMResCode.md#knimresserverdataerror)
- [kNIMResSuccess](rescode_def.NIMResCode.md#knimressuccess)
- [kNIMResTeamAlreadyIn](rescode_def.NIMResCode.md#knimresteamalreadyin)
- [kNIMResTeamApplySuccess](rescode_def.NIMResCode.md#knimresteamapplysuccess)
- [kNIMResTeamECountLimit](rescode_def.NIMResCode.md#knimresteamecountlimit)
- [kNIMResTeamEMemberNotExist](rescode_def.NIMResCode.md#knimresteamemembernotexist)
- [kNIMResTeamENAccess](rescode_def.NIMResCode.md#knimresteamenaccess)
- [kNIMResTeamENotExist](rescode_def.NIMResCode.md#knimresteamenotexist)
- [kNIMResTeamErrType](rescode_def.NIMResCode.md#knimresteamerrtype)
- [kNIMResTeamInviteSuccess](rescode_def.NIMResCode.md#knimresteaminvitesuccess)
- [kNIMResTeamLimit](rescode_def.NIMResCode.md#knimresteamlimit)
- [kNIMResTeamMemberLimit](rescode_def.NIMResCode.md#knimresteammemberlimit)
- [kNIMResTeamUserStatusErr](rescode_def.NIMResCode.md#knimresteamuserstatuserr)
- [kNIMResTimeoutError](rescode_def.NIMResCode.md#knimrestimeouterror)
- [kNIMResTooBuzy](rescode_def.NIMResCode.md#knimrestoobuzy)
- [kNIMResUidPassError](rescode_def.NIMResCode.md#knimresuidpasserror)
- [kNIMResUnknownError](rescode_def.NIMResCode.md#knimresunknownerror)
- [kNIMResVersionError](rescode_def.NIMResCode.md#knimresversionerror)

## Enumeration members

### kNIMLocalRes

• **kNIMLocalRes** = `10000`

#### Defined in

[ts/api/rescode_def.ts:59](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L59)

___

### kNIMLocalResAPIErrorChatroomMixError

• **kNIMLocalResAPIErrorChatroomMixError** = `20004`

#### Defined in

[ts/api/rescode_def.ts:94](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L94)

___

### kNIMLocalResAPIErrorInitUndone

• **kNIMLocalResAPIErrorInitUndone** = `20000`

#### Defined in

[ts/api/rescode_def.ts:90](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L90)

___

### kNIMLocalResAPIErrorLoginUndone

• **kNIMLocalResAPIErrorLoginUndone** = `20001`

#### Defined in

[ts/api/rescode_def.ts:91](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L91)

___

### kNIMLocalResAPIErrorLogined

• **kNIMLocalResAPIErrorLogined** = `20002`

#### Defined in

[ts/api/rescode_def.ts:92](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L92)

___

### kNIMLocalResAPIErrorVersionError

• **kNIMLocalResAPIErrorVersionError** = `20003`

#### Defined in

[ts/api/rescode_def.ts:93](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L93)

___

### kNIMLocalResCheckMsgDBFailed

• **kNIMLocalResCheckMsgDBFailed** = `10600`

#### Defined in

[ts/api/rescode_def.ts:73](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L73)

___

### kNIMLocalResExceedLimit

• **kNIMLocalResExceedLimit** = `10508`

#### Defined in

[ts/api/rescode_def.ts:72](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L72)

___

### kNIMLocalResExist

• **kNIMLocalResExist** = `10417`

#### Defined in

[ts/api/rescode_def.ts:69](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L69)

___

### kNIMLocalResImportMsgDBFailed

• **kNIMLocalResImportMsgDBFailed** = `10601`

#### Defined in

[ts/api/rescode_def.ts:74](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L74)

___

### kNIMLocalResMsgFileNotExist

• **kNIMLocalResMsgFileNotExist** = `10404`

#### Defined in

[ts/api/rescode_def.ts:67](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L67)

___

### kNIMLocalResMsgNosDownloadCancel

• **kNIMLocalResMsgNosDownloadCancel** = `10206`

#### Defined in

[ts/api/rescode_def.ts:65](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L65)

___

### kNIMLocalResMsgNosDownloadCheckError

• **kNIMLocalResMsgNosDownloadCheckError** = `10207`

#### Defined in

[ts/api/rescode_def.ts:66](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L66)

___

### kNIMLocalResMsgNosUploadCancel

• **kNIMLocalResMsgNosUploadCancel** = `10200`

#### Defined in

[ts/api/rescode_def.ts:64](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L64)

___

### kNIMLocalResMsgSendNosError

• **kNIMLocalResMsgSendNosError** = `10502`

#### Defined in

[ts/api/rescode_def.ts:71](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L71)

___

### kNIMLocalResNetworkError

• **kNIMLocalResNetworkError** = `10010`

#### Defined in

[ts/api/rescode_def.ts:61](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L61)

___

### kNIMLocalResParaError

• **kNIMLocalResParaError** = `10450`

#### Defined in

[ts/api/rescode_def.ts:70](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L70)

___

### kNIMLocalResParameterError

• **kNIMLocalResParameterError** = `10414`

#### Defined in

[ts/api/rescode_def.ts:68](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L68)

___

### kNIMLocalResRtsChannelNotExist

• **kNIMLocalResRtsChannelNotExist** = `11510`

#### Defined in

[ts/api/rescode_def.ts:81](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L81)

___

### kNIMLocalResRtsError

• **kNIMLocalResRtsError** = `11100`

#### Defined in

[ts/api/rescode_def.ts:77](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L77)

___

### kNIMLocalResRtsIdNotExist

• **kNIMLocalResRtsIdNotExist** = `11101`

#### Defined in

[ts/api/rescode_def.ts:78](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L78)

___

### kNIMLocalResRtsStatusError

• **kNIMLocalResRtsStatusError** = `11501`

#### Defined in

[ts/api/rescode_def.ts:80](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L80)

___

### kNIMLocalResRtsVChatExist

• **kNIMLocalResRtsVChatExist** = `11417`

#### Defined in

[ts/api/rescode_def.ts:79](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L79)

___

### kNIMLocalResTMembersSyncUndone

• **kNIMLocalResTMembersSyncUndone** = `10602`

#### Defined in

[ts/api/rescode_def.ts:75](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L75)

___

### kNIMResAccountBlock

• **kNIMResAccountBlock** = `422`

#### Defined in

[ts/api/rescode_def.ts:18](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L18)

___

### kNIMResConnectionError

• **kNIMResConnectionError** = `415`

#### Defined in

[ts/api/rescode_def.ts:14](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L14)

___

### kNIMResEPacket

• **kNIMResEPacket** = `999`

#### Defined in

[ts/api/rescode_def.ts:40](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L40)

___

### kNIMResEUnpacket

• **kNIMResEUnpacket** = `998`

#### Defined in

[ts/api/rescode_def.ts:39](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L39)

___

### kNIMResError

• **kNIMResError** = `0`

#### Defined in

[ts/api/rescode_def.ts:5](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L5)

___

### kNIMResExceedLimit

• **kNIMResExceedLimit** = `508`

#### Defined in

[ts/api/rescode_def.ts:22](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L22)

___

### kNIMResExist

• **kNIMResExist** = `417`

#### Defined in

[ts/api/rescode_def.ts:16](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L16)

___

### kNIMResForbidden

• **kNIMResForbidden** = `403`

#### Defined in

[ts/api/rescode_def.ts:9](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L9)

___

### kNIMResForcePushCountLimit

• **kNIMResForcePushCountLimit** = `811`

#### Defined in

[ts/api/rescode_def.ts:35](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L35)

___

### kNIMResFrequently

• **kNIMResFrequently** = `416`

#### Defined in

[ts/api/rescode_def.ts:15](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L15)

___

### kNIMResInBlack

• **kNIMResInBlack** = `7101`

#### Defined in

[ts/api/rescode_def.ts:42](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L42)

___

### kNIMResInvalid

• **kNIMResInvalid** = `509`

#### Defined in

[ts/api/rescode_def.ts:23](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L23)

___

### kNIMResInvalidProtocol

• **kNIMResInvalidProtocol** = `997`

#### Defined in

[ts/api/rescode_def.ts:38](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L38)

___

### kNIMResNoModify

• **kNIMResNoModify** = `406`

#### Defined in

[ts/api/rescode_def.ts:11](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L11)

___

### kNIMResNotExist

• **kNIMResNotExist** = `404`

#### Defined in

[ts/api/rescode_def.ts:10](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L10)

___

### kNIMResOverrun

• **kNIMResOverrun** = `419`

#### Defined in

[ts/api/rescode_def.ts:17](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L17)

___

### kNIMResParameterError

• **kNIMResParameterError** = `414`

#### Defined in

[ts/api/rescode_def.ts:13](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L13)

___

### kNIMResPeerNimOffline

• **kNIMResPeerNimOffline** = `10201`

#### Defined in

[ts/api/rescode_def.ts:52](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L52)

___

### kNIMResPeerPushOffline

• **kNIMResPeerPushOffline** = `10202`

#### Defined in

[ts/api/rescode_def.ts:53](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L53)

___

### kNIMResRoomAllMuted

• **kNIMResRoomAllMuted** = `13006`

#### Defined in

[ts/api/rescode_def.ts:87](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L87)

___

### kNIMResRoomBeMuted

• **kNIMResRoomBeMuted** = `13004`

#### Defined in

[ts/api/rescode_def.ts:86](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L86)

___

### kNIMResRoomBlackBeOut

• **kNIMResRoomBlackBeOut** = `13003`

#### Defined in

[ts/api/rescode_def.ts:85](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L85)

___

### kNIMResRoomError

• **kNIMResRoomError** = `13002`

#### Defined in

[ts/api/rescode_def.ts:84](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L84)

___

### kNIMResRoomHasExists

• **kNIMResRoomHasExists** = `10405`

#### Defined in

[ts/api/rescode_def.ts:46](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L46)

___

### kNIMResRoomInviteHasAccept

• **kNIMResRoomInviteHasAccept** = `10410`

#### Defined in

[ts/api/rescode_def.ts:51](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L51)

___

### kNIMResRoomInviteHasReject

• **kNIMResRoomInviteHasReject** = `10409`

#### Defined in

[ts/api/rescode_def.ts:50](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L50)

___

### kNIMResRoomInviteNotExists

• **kNIMResRoomInviteNotExists** = `10408`

#### Defined in

[ts/api/rescode_def.ts:49](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L49)

___

### kNIMResRoomLinkError

• **kNIMResRoomLinkError** = `13001`

#### Defined in

[ts/api/rescode_def.ts:83](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L83)

___

### kNIMResRoomLocalNeedRequestAgain

• **kNIMResRoomLocalNeedRequestAgain** = `10001`

#### Defined in

[ts/api/rescode_def.ts:60](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L60)

___

### kNIMResRoomMemberExceed

• **kNIMResRoomMemberExceed** = `10419`

#### Defined in

[ts/api/rescode_def.ts:55](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L55)

___

### kNIMResRoomMemberHasExists

• **kNIMResRoomMemberHasExists** = `10407`

#### Defined in

[ts/api/rescode_def.ts:48](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L48)

___

### kNIMResRoomMemberHasExistsOtherClient

• **kNIMResRoomMemberHasExistsOtherClient** = `10420`

#### Defined in

[ts/api/rescode_def.ts:56](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L56)

___

### kNIMResRoomMemberNotExists

• **kNIMResRoomMemberNotExists** = `10406`

#### Defined in

[ts/api/rescode_def.ts:47](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L47)

___

### kNIMResRoomNotExists

• **kNIMResRoomNotExists** = `10404`

#### Defined in

[ts/api/rescode_def.ts:45](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L45)

___

### kNIMResRoomUidConflict

• **kNIMResRoomUidConflict** = `10417`

#### Defined in

[ts/api/rescode_def.ts:54](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L54)

___

### kNIMResServerDataError

• **kNIMResServerDataError** = `501`

#### Defined in

[ts/api/rescode_def.ts:20](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L20)

___

### kNIMResSuccess

• **kNIMResSuccess** = `200`

#### Defined in

[ts/api/rescode_def.ts:6](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L6)

___

### kNIMResTeamAlreadyIn

• **kNIMResTeamAlreadyIn** = `809`

#### Defined in

[ts/api/rescode_def.ts:33](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L33)

___

### kNIMResTeamApplySuccess

• **kNIMResTeamApplySuccess** = `808`

#### Defined in

[ts/api/rescode_def.ts:32](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L32)

___

### kNIMResTeamECountLimit

• **kNIMResTeamECountLimit** = `801`

#### Defined in

[ts/api/rescode_def.ts:25](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L25)

___

### kNIMResTeamEMemberNotExist

• **kNIMResTeamEMemberNotExist** = `804`

#### Defined in

[ts/api/rescode_def.ts:28](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L28)

___

### kNIMResTeamENAccess

• **kNIMResTeamENAccess** = `802`

#### Defined in

[ts/api/rescode_def.ts:26](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L26)

___

### kNIMResTeamENotExist

• **kNIMResTeamENotExist** = `803`

#### Defined in

[ts/api/rescode_def.ts:27](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L27)

___

### kNIMResTeamErrType

• **kNIMResTeamErrType** = `805`

#### Defined in

[ts/api/rescode_def.ts:29](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L29)

___

### kNIMResTeamInviteSuccess

• **kNIMResTeamInviteSuccess** = `810`

#### Defined in

[ts/api/rescode_def.ts:34](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L34)

___

### kNIMResTeamLimit

• **kNIMResTeamLimit** = `806`

#### Defined in

[ts/api/rescode_def.ts:30](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L30)

___

### kNIMResTeamMemberLimit

• **kNIMResTeamMemberLimit** = `813`

#### Defined in

[ts/api/rescode_def.ts:36](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L36)

___

### kNIMResTeamUserStatusErr

• **kNIMResTeamUserStatusErr** = `807`

#### Defined in

[ts/api/rescode_def.ts:31](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L31)

___

### kNIMResTimeoutError

• **kNIMResTimeoutError** = `408`

#### Defined in

[ts/api/rescode_def.ts:12](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L12)

___

### kNIMResTooBuzy

• **kNIMResTooBuzy** = `503`

#### Defined in

[ts/api/rescode_def.ts:21](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L21)

___

### kNIMResUidPassError

• **kNIMResUidPassError** = `302`

#### Defined in

[ts/api/rescode_def.ts:8](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L8)

___

### kNIMResUnknownError

• **kNIMResUnknownError** = `500`

#### Defined in

[ts/api/rescode_def.ts:19](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L19)

___

### kNIMResVersionError

• **kNIMResVersionError** = `201`

#### Defined in

[ts/api/rescode_def.ts:7](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/rescode_def.ts#L7)
