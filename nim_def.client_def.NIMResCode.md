# Enumeration: NIMResCode

[nim_def/client_def](../wiki/nim_def.client_def).NIMResCode

NIMResCode 返回的错误号（只定义需要客户端处理的）

## Table of contents

### Enumeration Members

- [kNIMResError](../wiki/nim_def.client_def.NIMResCode#knimreserror)
- [kNIMResSuccess](../wiki/nim_def.client_def.NIMResCode#knimressuccess)
- [kNIMResVersionError](../wiki/nim_def.client_def.NIMResCode#knimresversionerror)
- [kNIMResUidPassError](../wiki/nim_def.client_def.NIMResCode#knimresuidpasserror)
- [kNIMResForbidden](../wiki/nim_def.client_def.NIMResCode#knimresforbidden)
- [kNIMResNotExist](../wiki/nim_def.client_def.NIMResCode#knimresnotexist)
- [kNIMResNoModify](../wiki/nim_def.client_def.NIMResCode#knimresnomodify)
- [kNIMResTimeoutError](../wiki/nim_def.client_def.NIMResCode#knimrestimeouterror)
- [kNIMResParameterError](../wiki/nim_def.client_def.NIMResCode#knimresparametererror)
- [kNIMResConnectionError](../wiki/nim_def.client_def.NIMResCode#knimresconnectionerror)
- [kNIMResFrequently](../wiki/nim_def.client_def.NIMResCode#knimresfrequently)
- [kNIMResExist](../wiki/nim_def.client_def.NIMResCode#knimresexist)
- [kNIMResOverrun](../wiki/nim_def.client_def.NIMResCode#knimresoverrun)
- [kNIMResAccountBlock](../wiki/nim_def.client_def.NIMResCode#knimresaccountblock)
- [kNIMResUnknownError](../wiki/nim_def.client_def.NIMResCode#knimresunknownerror)
- [kNIMResServerDataError](../wiki/nim_def.client_def.NIMResCode#knimresserverdataerror)
- [kNIMResTooBuzy](../wiki/nim_def.client_def.NIMResCode#knimrestoobuzy)
- [kNIMResExceedLimit](../wiki/nim_def.client_def.NIMResCode#knimresexceedlimit)
- [kNIMResInvalid](../wiki/nim_def.client_def.NIMResCode#knimresinvalid)
- [kNIMResTeamECountLimit](../wiki/nim_def.client_def.NIMResCode#knimresteamecountlimit)
- [kNIMResTeamENAccess](../wiki/nim_def.client_def.NIMResCode#knimresteamenaccess)
- [kNIMResTeamENotExist](../wiki/nim_def.client_def.NIMResCode#knimresteamenotexist)
- [kNIMResTeamEMemberNotExist](../wiki/nim_def.client_def.NIMResCode#knimresteamemembernotexist)
- [kNIMResTeamErrType](../wiki/nim_def.client_def.NIMResCode#knimresteamerrtype)
- [kNIMResTeamLimit](../wiki/nim_def.client_def.NIMResCode#knimresteamlimit)
- [kNIMResTeamUserStatusErr](../wiki/nim_def.client_def.NIMResCode#knimresteamuserstatuserr)
- [kNIMResTeamApplySuccess](../wiki/nim_def.client_def.NIMResCode#knimresteamapplysuccess)
- [kNIMResTeamAlreadyIn](../wiki/nim_def.client_def.NIMResCode#knimresteamalreadyin)
- [kNIMResTeamInviteSuccess](../wiki/nim_def.client_def.NIMResCode#knimresteaminvitesuccess)
- [kNIMResForcePushCountLimit](../wiki/nim_def.client_def.NIMResCode#knimresforcepushcountlimit)
- [kNIMResTeamMemberLimit](../wiki/nim_def.client_def.NIMResCode#knimresteammemberlimit)
- [kNIMResTeamGetInfoListPartSuccess](../wiki/nim_def.client_def.NIMResCode#knimresteamgetinfolistpartsuccess)
- [kNIMResInvalidProtocol](../wiki/nim_def.client_def.NIMResCode#knimresinvalidprotocol)
- [kNIMResEUnpacket](../wiki/nim_def.client_def.NIMResCode#knimreseunpacket)
- [kNIMResEPacket](../wiki/nim_def.client_def.NIMResCode#knimresepacket)
- [kNIMResInBlack](../wiki/nim_def.client_def.NIMResCode#knimresinblack)
- [kNIMResRoomNotExists](../wiki/nim_def.client_def.NIMResCode#knimresroomnotexists)
- [kNIMResRoomHasExists](../wiki/nim_def.client_def.NIMResCode#knimresroomhasexists)
- [kNIMResRoomMemberNotExists](../wiki/nim_def.client_def.NIMResCode#knimresroommembernotexists)
- [kNIMResRoomMemberHasExists](../wiki/nim_def.client_def.NIMResCode#knimresroommemberhasexists)
- [kNIMResRoomInviteNotExists](../wiki/nim_def.client_def.NIMResCode#knimresroominvitenotexists)
- [kNIMResRoomInviteHasReject](../wiki/nim_def.client_def.NIMResCode#knimresroominvitehasreject)
- [kNIMResRoomInviteHasAccept](../wiki/nim_def.client_def.NIMResCode#knimresroominvitehasaccept)
- [kNIMResPeerNimOffline](../wiki/nim_def.client_def.NIMResCode#knimrespeernimoffline)
- [kNIMResPeerPushOffline](../wiki/nim_def.client_def.NIMResCode#knimrespeerpushoffline)
- [kNIMResRoomUidConflict](../wiki/nim_def.client_def.NIMResCode#knimresroomuidconflict)
- [kNIMResRoomMemberExceed](../wiki/nim_def.client_def.NIMResCode#knimresroommemberexceed)
- [kNIMResRoomMemberHasExistsOtherClient](../wiki/nim_def.client_def.NIMResCode#knimresroommemberhasexistsotherclient)
- [kNIMLocalRes](../wiki/nim_def.client_def.NIMResCode#knimlocalres)
- [kNIMResRoomLocalNeedRequestAgain](../wiki/nim_def.client_def.NIMResCode#knimresroomlocalneedrequestagain)
- [kNIMLocalResNetworkError](../wiki/nim_def.client_def.NIMResCode#knimlocalresnetworkerror)
- [kNIMLocalResMsgNosUploadCancel](../wiki/nim_def.client_def.NIMResCode#knimlocalresmsgnosuploadcancel)
- [kNIMLocalResMsgNosDownloadCancel](../wiki/nim_def.client_def.NIMResCode#knimlocalresmsgnosdownloadcancel)
- [kNIMLocalResMsgNosDownloadCheckError](../wiki/nim_def.client_def.NIMResCode#knimlocalresmsgnosdownloadcheckerror)
- [kNIMLocalResMsgFileNotAccess](../wiki/nim_def.client_def.NIMResCode#knimlocalresmsgfilenotaccess)
- [kNIMLocalResMsgFileNotExist](../wiki/nim_def.client_def.NIMResCode#knimlocalresmsgfilenotexist)
- [kNIMLocalResParameterError](../wiki/nim_def.client_def.NIMResCode#knimlocalresparametererror)
- [kNIMLocalResExist](../wiki/nim_def.client_def.NIMResCode#knimlocalresexist)
- [kNIMLocalResParaError](../wiki/nim_def.client_def.NIMResCode#knimlocalresparaerror)
- [kNIMLocalResMsgSendNosError](../wiki/nim_def.client_def.NIMResCode#knimlocalresmsgsendnoserror)
- [kNIMLocalResExceedLimit](../wiki/nim_def.client_def.NIMResCode#knimlocalresexceedlimit)
- [kNIMLocalResCheckMsgDBFailed](../wiki/nim_def.client_def.NIMResCode#knimlocalrescheckmsgdbfailed)
- [kNIMLocalResImportMsgDBFailed](../wiki/nim_def.client_def.NIMResCode#knimlocalresimportmsgdbfailed)
- [kNIMLocalResTMembersSyncUndone](../wiki/nim_def.client_def.NIMResCode#knimlocalrestmemberssyncundone)
- [kNIMLocalResRtsError](../wiki/nim_def.client_def.NIMResCode#knimlocalresrtserror)
- [kNIMLocalResRtsIdNotExist](../wiki/nim_def.client_def.NIMResCode#knimlocalresrtsidnotexist)
- [kNIMLocalResRtsVChatExist](../wiki/nim_def.client_def.NIMResCode#knimlocalresrtsvchatexist)
- [kNIMLocalResRtsStatusError](../wiki/nim_def.client_def.NIMResCode#knimlocalresrtsstatuserror)
- [kNIMLocalResRtsChannelNotExist](../wiki/nim_def.client_def.NIMResCode#knimlocalresrtschannelnotexist)
- [kNIMResRoomLinkError](../wiki/nim_def.client_def.NIMResCode#knimresroomlinkerror)
- [kNIMResRoomError](../wiki/nim_def.client_def.NIMResCode#knimresroomerror)
- [kNIMResRoomBlackBeOut](../wiki/nim_def.client_def.NIMResCode#knimresroomblackbeout)
- [kNIMResRoomBeMuted](../wiki/nim_def.client_def.NIMResCode#knimresroombemuted)
- [kNIMResRoomAllMuted](../wiki/nim_def.client_def.NIMResCode#knimresroomallmuted)
- [kNIMLocalResAPIErrorInitUndone](../wiki/nim_def.client_def.NIMResCode#knimlocalresapierrorinitundone)
- [kNIMLocalResAPIErrorLoginUndone](../wiki/nim_def.client_def.NIMResCode#knimlocalresapierrorloginundone)
- [kNIMLocalResAPIErrorLogined](../wiki/nim_def.client_def.NIMResCode#knimlocalresapierrorlogined)
- [kNIMLocalResAPIErrorVersionError](../wiki/nim_def.client_def.NIMResCode#knimlocalresapierrorversionerror)
- [kNIMLocalResAPIErrorChatroomMixError](../wiki/nim_def.client_def.NIMResCode#knimlocalresapierrorchatroommixerror)

## Enumeration Members

### kNIMResError

• **kNIMResError** = ``0``

#### Defined in

[ts/nim_def/client_def.ts:37](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L37)

___

### kNIMResSuccess

• **kNIMResSuccess** = ``200``

#### Defined in

[ts/nim_def/client_def.ts:38](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L38)

___

### kNIMResVersionError

• **kNIMResVersionError** = ``201``

#### Defined in

[ts/nim_def/client_def.ts:39](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L39)

___

### kNIMResUidPassError

• **kNIMResUidPassError** = ``302``

#### Defined in

[ts/nim_def/client_def.ts:40](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L40)

___

### kNIMResForbidden

• **kNIMResForbidden** = ``403``

#### Defined in

[ts/nim_def/client_def.ts:41](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L41)

___

### kNIMResNotExist

• **kNIMResNotExist** = ``404``

#### Defined in

[ts/nim_def/client_def.ts:42](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L42)

___

### kNIMResNoModify

• **kNIMResNoModify** = ``406``

#### Defined in

[ts/nim_def/client_def.ts:43](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L43)

___

### kNIMResTimeoutError

• **kNIMResTimeoutError** = ``408``

#### Defined in

[ts/nim_def/client_def.ts:44](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L44)

___

### kNIMResParameterError

• **kNIMResParameterError** = ``414``

#### Defined in

[ts/nim_def/client_def.ts:45](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L45)

___

### kNIMResConnectionError

• **kNIMResConnectionError** = ``415``

#### Defined in

[ts/nim_def/client_def.ts:46](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L46)

___

### kNIMResFrequently

• **kNIMResFrequently** = ``416``

#### Defined in

[ts/nim_def/client_def.ts:47](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L47)

___

### kNIMResExist

• **kNIMResExist** = ``417``

#### Defined in

[ts/nim_def/client_def.ts:48](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L48)

___

### kNIMResOverrun

• **kNIMResOverrun** = ``419``

#### Defined in

[ts/nim_def/client_def.ts:49](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L49)

___

### kNIMResAccountBlock

• **kNIMResAccountBlock** = ``422``

#### Defined in

[ts/nim_def/client_def.ts:50](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L50)

___

### kNIMResUnknownError

• **kNIMResUnknownError** = ``500``

#### Defined in

[ts/nim_def/client_def.ts:51](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L51)

___

### kNIMResServerDataError

• **kNIMResServerDataError** = ``501``

#### Defined in

[ts/nim_def/client_def.ts:52](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L52)

___

### kNIMResTooBuzy

• **kNIMResTooBuzy** = ``503``

#### Defined in

[ts/nim_def/client_def.ts:53](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L53)

___

### kNIMResExceedLimit

• **kNIMResExceedLimit** = ``508``

#### Defined in

[ts/nim_def/client_def.ts:54](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L54)

___

### kNIMResInvalid

• **kNIMResInvalid** = ``509``

#### Defined in

[ts/nim_def/client_def.ts:55](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L55)

___

### kNIMResTeamECountLimit

• **kNIMResTeamECountLimit** = ``801``

#### Defined in

[ts/nim_def/client_def.ts:57](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L57)

___

### kNIMResTeamENAccess

• **kNIMResTeamENAccess** = ``802``

#### Defined in

[ts/nim_def/client_def.ts:58](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L58)

___

### kNIMResTeamENotExist

• **kNIMResTeamENotExist** = ``803``

#### Defined in

[ts/nim_def/client_def.ts:59](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L59)

___

### kNIMResTeamEMemberNotExist

• **kNIMResTeamEMemberNotExist** = ``804``

#### Defined in

[ts/nim_def/client_def.ts:60](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L60)

___

### kNIMResTeamErrType

• **kNIMResTeamErrType** = ``805``

#### Defined in

[ts/nim_def/client_def.ts:61](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L61)

___

### kNIMResTeamLimit

• **kNIMResTeamLimit** = ``806``

#### Defined in

[ts/nim_def/client_def.ts:62](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L62)

___

### kNIMResTeamUserStatusErr

• **kNIMResTeamUserStatusErr** = ``807``

#### Defined in

[ts/nim_def/client_def.ts:63](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L63)

___

### kNIMResTeamApplySuccess

• **kNIMResTeamApplySuccess** = ``808``

#### Defined in

[ts/nim_def/client_def.ts:64](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L64)

___

### kNIMResTeamAlreadyIn

• **kNIMResTeamAlreadyIn** = ``809``

#### Defined in

[ts/nim_def/client_def.ts:65](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L65)

___

### kNIMResTeamInviteSuccess

• **kNIMResTeamInviteSuccess** = ``810``

#### Defined in

[ts/nim_def/client_def.ts:66](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L66)

___

### kNIMResForcePushCountLimit

• **kNIMResForcePushCountLimit** = ``811``

#### Defined in

[ts/nim_def/client_def.ts:67](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L67)

___

### kNIMResTeamMemberLimit

• **kNIMResTeamMemberLimit** = ``813``

#### Defined in

[ts/nim_def/client_def.ts:68](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L68)

___

### kNIMResTeamGetInfoListPartSuccess

• **kNIMResTeamGetInfoListPartSuccess** = ``816``

#### Defined in

[ts/nim_def/client_def.ts:69](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L69)

___

### kNIMResInvalidProtocol

• **kNIMResInvalidProtocol** = ``997``

#### Defined in

[ts/nim_def/client_def.ts:71](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L71)

___

### kNIMResEUnpacket

• **kNIMResEUnpacket** = ``998``

#### Defined in

[ts/nim_def/client_def.ts:72](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L72)

___

### kNIMResEPacket

• **kNIMResEPacket** = ``999``

#### Defined in

[ts/nim_def/client_def.ts:73](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L73)

___

### kNIMResInBlack

• **kNIMResInBlack** = ``7101``

#### Defined in

[ts/nim_def/client_def.ts:74](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L74)

___

### kNIMResRoomNotExists

• **kNIMResRoomNotExists** = ``10404``

#### Defined in

[ts/nim_def/client_def.ts:76](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L76)

___

### kNIMResRoomHasExists

• **kNIMResRoomHasExists** = ``10405``

#### Defined in

[ts/nim_def/client_def.ts:77](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L77)

___

### kNIMResRoomMemberNotExists

• **kNIMResRoomMemberNotExists** = ``10406``

#### Defined in

[ts/nim_def/client_def.ts:78](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L78)

___

### kNIMResRoomMemberHasExists

• **kNIMResRoomMemberHasExists** = ``10407``

#### Defined in

[ts/nim_def/client_def.ts:79](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L79)

___

### kNIMResRoomInviteNotExists

• **kNIMResRoomInviteNotExists** = ``10408``

#### Defined in

[ts/nim_def/client_def.ts:80](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L80)

___

### kNIMResRoomInviteHasReject

• **kNIMResRoomInviteHasReject** = ``10409``

#### Defined in

[ts/nim_def/client_def.ts:81](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L81)

___

### kNIMResRoomInviteHasAccept

• **kNIMResRoomInviteHasAccept** = ``10410``

#### Defined in

[ts/nim_def/client_def.ts:82](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L82)

___

### kNIMResPeerNimOffline

• **kNIMResPeerNimOffline** = ``10201``

#### Defined in

[ts/nim_def/client_def.ts:83](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L83)

___

### kNIMResPeerPushOffline

• **kNIMResPeerPushOffline** = ``10202``

#### Defined in

[ts/nim_def/client_def.ts:84](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L84)

___

### kNIMResRoomUidConflict

• **kNIMResRoomUidConflict** = ``10417``

#### Defined in

[ts/nim_def/client_def.ts:85](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L85)

___

### kNIMResRoomMemberExceed

• **kNIMResRoomMemberExceed** = ``10419``

#### Defined in

[ts/nim_def/client_def.ts:86](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L86)

___

### kNIMResRoomMemberHasExistsOtherClient

• **kNIMResRoomMemberHasExistsOtherClient** = ``10420``

#### Defined in

[ts/nim_def/client_def.ts:87](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L87)

___

### kNIMLocalRes

• **kNIMLocalRes** = ``10000``

#### Defined in

[ts/nim_def/client_def.ts:90](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L90)

___

### kNIMResRoomLocalNeedRequestAgain

• **kNIMResRoomLocalNeedRequestAgain** = ``10001``

#### Defined in

[ts/nim_def/client_def.ts:91](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L91)

___

### kNIMLocalResNetworkError

• **kNIMLocalResNetworkError** = ``10010``

#### Defined in

[ts/nim_def/client_def.ts:92](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L92)

___

### kNIMLocalResMsgNosUploadCancel

• **kNIMLocalResMsgNosUploadCancel** = ``10200``

#### Defined in

[ts/nim_def/client_def.ts:95](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L95)

___

### kNIMLocalResMsgNosDownloadCancel

• **kNIMLocalResMsgNosDownloadCancel** = ``10206``

#### Defined in

[ts/nim_def/client_def.ts:96](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L96)

___

### kNIMLocalResMsgNosDownloadCheckError

• **kNIMLocalResMsgNosDownloadCheckError** = ``10207``

#### Defined in

[ts/nim_def/client_def.ts:97](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L97)

___

### kNIMLocalResMsgFileNotAccess

• **kNIMLocalResMsgFileNotAccess** = ``10403``

#### Defined in

[ts/nim_def/client_def.ts:98](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L98)

___

### kNIMLocalResMsgFileNotExist

• **kNIMLocalResMsgFileNotExist** = ``10404``

#### Defined in

[ts/nim_def/client_def.ts:99](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L99)

___

### kNIMLocalResParameterError

• **kNIMLocalResParameterError** = ``10414``

#### Defined in

[ts/nim_def/client_def.ts:100](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L100)

___

### kNIMLocalResExist

• **kNIMLocalResExist** = ``10417``

#### Defined in

[ts/nim_def/client_def.ts:101](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L101)

___

### kNIMLocalResParaError

• **kNIMLocalResParaError** = ``10450``

#### Defined in

[ts/nim_def/client_def.ts:102](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L102)

___

### kNIMLocalResMsgSendNosError

• **kNIMLocalResMsgSendNosError** = ``10502``

#### Defined in

[ts/nim_def/client_def.ts:103](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L103)

___

### kNIMLocalResExceedLimit

• **kNIMLocalResExceedLimit** = ``10508``

#### Defined in

[ts/nim_def/client_def.ts:104](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L104)

___

### kNIMLocalResCheckMsgDBFailed

• **kNIMLocalResCheckMsgDBFailed** = ``10600``

#### Defined in

[ts/nim_def/client_def.ts:105](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L105)

___

### kNIMLocalResImportMsgDBFailed

• **kNIMLocalResImportMsgDBFailed** = ``10601``

#### Defined in

[ts/nim_def/client_def.ts:106](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L106)

___

### kNIMLocalResTMembersSyncUndone

• **kNIMLocalResTMembersSyncUndone** = ``10602``

#### Defined in

[ts/nim_def/client_def.ts:107](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L107)

___

### kNIMLocalResRtsError

• **kNIMLocalResRtsError** = ``11100``

#### Defined in

[ts/nim_def/client_def.ts:109](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L109)

___

### kNIMLocalResRtsIdNotExist

• **kNIMLocalResRtsIdNotExist** = ``11101``

#### Defined in

[ts/nim_def/client_def.ts:110](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L110)

___

### kNIMLocalResRtsVChatExist

• **kNIMLocalResRtsVChatExist** = ``11417``

#### Defined in

[ts/nim_def/client_def.ts:111](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L111)

___

### kNIMLocalResRtsStatusError

• **kNIMLocalResRtsStatusError** = ``11501``

#### Defined in

[ts/nim_def/client_def.ts:112](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L112)

___

### kNIMLocalResRtsChannelNotExist

• **kNIMLocalResRtsChannelNotExist** = ``11510``

#### Defined in

[ts/nim_def/client_def.ts:113](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L113)

___

### kNIMResRoomLinkError

• **kNIMResRoomLinkError** = ``13001``

#### Defined in

[ts/nim_def/client_def.ts:114](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L114)

___

### kNIMResRoomError

• **kNIMResRoomError** = ``13002``

#### Defined in

[ts/nim_def/client_def.ts:115](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L115)

___

### kNIMResRoomBlackBeOut

• **kNIMResRoomBlackBeOut** = ``13003``

#### Defined in

[ts/nim_def/client_def.ts:116](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L116)

___

### kNIMResRoomBeMuted

• **kNIMResRoomBeMuted** = ``13004``

#### Defined in

[ts/nim_def/client_def.ts:117](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L117)

___

### kNIMResRoomAllMuted

• **kNIMResRoomAllMuted** = ``13006``

#### Defined in

[ts/nim_def/client_def.ts:118](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L118)

___

### kNIMLocalResAPIErrorInitUndone

• **kNIMLocalResAPIErrorInitUndone** = ``20000``

#### Defined in

[ts/nim_def/client_def.ts:120](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L120)

___

### kNIMLocalResAPIErrorLoginUndone

• **kNIMLocalResAPIErrorLoginUndone** = ``20001``

#### Defined in

[ts/nim_def/client_def.ts:121](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L121)

___

### kNIMLocalResAPIErrorLogined

• **kNIMLocalResAPIErrorLogined** = ``20002``

#### Defined in

[ts/nim_def/client_def.ts:122](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L122)

___

### kNIMLocalResAPIErrorVersionError

• **kNIMLocalResAPIErrorVersionError** = ``20003``

#### Defined in

[ts/nim_def/client_def.ts:123](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L123)

___

### kNIMLocalResAPIErrorChatroomMixError

• **kNIMLocalResAPIErrorChatroomMixError** = ``20004``

#### Defined in

[ts/nim_def/client_def.ts:124](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L124)
