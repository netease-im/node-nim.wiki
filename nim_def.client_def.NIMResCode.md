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
- [kNIMLocalResMsgAccessDenied](../wiki/nim_def.client_def.NIMResCode#knimlocalresmsgaccessdenied)
- [kNIMLocalResMsgFileNotExist](../wiki/nim_def.client_def.NIMResCode#knimlocalresmsgfilenotexist)
- [kNIMLocalResParameterError](../wiki/nim_def.client_def.NIMResCode#knimlocalresparametererror)
- [kNIMLocalResFrequently](../wiki/nim_def.client_def.NIMResCode#knimlocalresfrequently)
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
- [kNIMLocalResAPIErrorLoginExceedRetryCount](../wiki/nim_def.client_def.NIMResCode#knimlocalresapierrorloginexceedretrycount)
- [kNIMLocalResAPIErrorRunOutOfLinkAddress](../wiki/nim_def.client_def.NIMResCode#knimlocalresapierrorrunoutoflinkaddress)

## Enumeration Members

### kNIMResError

• **kNIMResError** = ``0``

#### Defined in

ts/nim_def/client_def.ts:38

___

### kNIMResSuccess

• **kNIMResSuccess** = ``200``

#### Defined in

ts/nim_def/client_def.ts:40

___

### kNIMResVersionError

• **kNIMResVersionError** = ``201``

#### Defined in

ts/nim_def/client_def.ts:42

___

### kNIMResUidPassError

• **kNIMResUidPassError** = ``302``

#### Defined in

ts/nim_def/client_def.ts:44

___

### kNIMResForbidden

• **kNIMResForbidden** = ``403``

#### Defined in

ts/nim_def/client_def.ts:46

___

### kNIMResNotExist

• **kNIMResNotExist** = ``404``

#### Defined in

ts/nim_def/client_def.ts:48

___

### kNIMResNoModify

• **kNIMResNoModify** = ``406``

#### Defined in

ts/nim_def/client_def.ts:50

___

### kNIMResTimeoutError

• **kNIMResTimeoutError** = ``408``

#### Defined in

ts/nim_def/client_def.ts:52

___

### kNIMResParameterError

• **kNIMResParameterError** = ``414``

#### Defined in

ts/nim_def/client_def.ts:54

___

### kNIMResConnectionError

• **kNIMResConnectionError** = ``415``

#### Defined in

ts/nim_def/client_def.ts:56

___

### kNIMResFrequently

• **kNIMResFrequently** = ``416``

#### Defined in

ts/nim_def/client_def.ts:58

___

### kNIMResExist

• **kNIMResExist** = ``417``

#### Defined in

ts/nim_def/client_def.ts:60

___

### kNIMResOverrun

• **kNIMResOverrun** = ``419``

#### Defined in

ts/nim_def/client_def.ts:62

___

### kNIMResAccountBlock

• **kNIMResAccountBlock** = ``422``

#### Defined in

ts/nim_def/client_def.ts:64

___

### kNIMResUnknownError

• **kNIMResUnknownError** = ``500``

#### Defined in

ts/nim_def/client_def.ts:66

___

### kNIMResServerDataError

• **kNIMResServerDataError** = ``501``

#### Defined in

ts/nim_def/client_def.ts:68

___

### kNIMResTooBuzy

• **kNIMResTooBuzy** = ``503``

#### Defined in

ts/nim_def/client_def.ts:70

___

### kNIMResExceedLimit

• **kNIMResExceedLimit** = ``508``

#### Defined in

ts/nim_def/client_def.ts:72

___

### kNIMResInvalid

• **kNIMResInvalid** = ``509``

#### Defined in

ts/nim_def/client_def.ts:74

___

### kNIMResTeamECountLimit

• **kNIMResTeamECountLimit** = ``801``

#### Defined in

ts/nim_def/client_def.ts:77

___

### kNIMResTeamENAccess

• **kNIMResTeamENAccess** = ``802``

#### Defined in

ts/nim_def/client_def.ts:79

___

### kNIMResTeamENotExist

• **kNIMResTeamENotExist** = ``803``

#### Defined in

ts/nim_def/client_def.ts:81

___

### kNIMResTeamEMemberNotExist

• **kNIMResTeamEMemberNotExist** = ``804``

#### Defined in

ts/nim_def/client_def.ts:83

___

### kNIMResTeamErrType

• **kNIMResTeamErrType** = ``805``

#### Defined in

ts/nim_def/client_def.ts:85

___

### kNIMResTeamLimit

• **kNIMResTeamLimit** = ``806``

#### Defined in

ts/nim_def/client_def.ts:87

___

### kNIMResTeamUserStatusErr

• **kNIMResTeamUserStatusErr** = ``807``

#### Defined in

ts/nim_def/client_def.ts:89

___

### kNIMResTeamApplySuccess

• **kNIMResTeamApplySuccess** = ``808``

#### Defined in

ts/nim_def/client_def.ts:91

___

### kNIMResTeamAlreadyIn

• **kNIMResTeamAlreadyIn** = ``809``

#### Defined in

ts/nim_def/client_def.ts:93

___

### kNIMResTeamInviteSuccess

• **kNIMResTeamInviteSuccess** = ``810``

#### Defined in

ts/nim_def/client_def.ts:95

___

### kNIMResForcePushCountLimit

• **kNIMResForcePushCountLimit** = ``811``

#### Defined in

ts/nim_def/client_def.ts:97

___

### kNIMResTeamMemberLimit

• **kNIMResTeamMemberLimit** = ``813``

#### Defined in

ts/nim_def/client_def.ts:99

___

### kNIMResTeamGetInfoListPartSuccess

• **kNIMResTeamGetInfoListPartSuccess** = ``816``

#### Defined in

ts/nim_def/client_def.ts:101

___

### kNIMResInvalidProtocol

• **kNIMResInvalidProtocol** = ``997``

#### Defined in

ts/nim_def/client_def.ts:104

___

### kNIMResEUnpacket

• **kNIMResEUnpacket** = ``998``

#### Defined in

ts/nim_def/client_def.ts:106

___

### kNIMResEPacket

• **kNIMResEPacket** = ``999``

#### Defined in

ts/nim_def/client_def.ts:108

___

### kNIMResInBlack

• **kNIMResInBlack** = ``7101``

#### Defined in

ts/nim_def/client_def.ts:110

___

### kNIMResRoomNotExists

• **kNIMResRoomNotExists** = ``10404``

#### Defined in

ts/nim_def/client_def.ts:113

___

### kNIMResRoomHasExists

• **kNIMResRoomHasExists** = ``10405``

#### Defined in

ts/nim_def/client_def.ts:115

___

### kNIMResRoomMemberNotExists

• **kNIMResRoomMemberNotExists** = ``10406``

#### Defined in

ts/nim_def/client_def.ts:117

___

### kNIMResRoomMemberHasExists

• **kNIMResRoomMemberHasExists** = ``10407``

#### Defined in

ts/nim_def/client_def.ts:119

___

### kNIMResRoomInviteNotExists

• **kNIMResRoomInviteNotExists** = ``10408``

#### Defined in

ts/nim_def/client_def.ts:121

___

### kNIMResRoomInviteHasReject

• **kNIMResRoomInviteHasReject** = ``10409``

#### Defined in

ts/nim_def/client_def.ts:123

___

### kNIMResRoomInviteHasAccept

• **kNIMResRoomInviteHasAccept** = ``10410``

#### Defined in

ts/nim_def/client_def.ts:125

___

### kNIMResPeerNimOffline

• **kNIMResPeerNimOffline** = ``10201``

#### Defined in

ts/nim_def/client_def.ts:127

___

### kNIMResPeerPushOffline

• **kNIMResPeerPushOffline** = ``10202``

#### Defined in

ts/nim_def/client_def.ts:129

___

### kNIMResRoomUidConflict

• **kNIMResRoomUidConflict** = ``10417``

#### Defined in

ts/nim_def/client_def.ts:131

___

### kNIMResRoomMemberExceed

• **kNIMResRoomMemberExceed** = ``10419``

#### Defined in

ts/nim_def/client_def.ts:133

___

### kNIMResRoomMemberHasExistsOtherClient

• **kNIMResRoomMemberHasExistsOtherClient** = ``10420``

#### Defined in

ts/nim_def/client_def.ts:135

___

### kNIMLocalRes

• **kNIMLocalRes** = ``10000``

#### Defined in

ts/nim_def/client_def.ts:139

___

### kNIMResRoomLocalNeedRequestAgain

• **kNIMResRoomLocalNeedRequestAgain** = ``10001``

#### Defined in

ts/nim_def/client_def.ts:141

___

### kNIMLocalResNetworkError

• **kNIMLocalResNetworkError** = ``10010``

#### Defined in

ts/nim_def/client_def.ts:143

___

### kNIMLocalResMsgNosUploadCancel

• **kNIMLocalResMsgNosUploadCancel** = ``10200``

#### Defined in

ts/nim_def/client_def.ts:147

___

### kNIMLocalResMsgNosDownloadCancel

• **kNIMLocalResMsgNosDownloadCancel** = ``10206``

#### Defined in

ts/nim_def/client_def.ts:149

___

### kNIMLocalResMsgNosDownloadCheckError

• **kNIMLocalResMsgNosDownloadCheckError** = ``10207``

#### Defined in

ts/nim_def/client_def.ts:151

___

### kNIMLocalResMsgAccessDenied

• **kNIMLocalResMsgAccessDenied** = ``10403``

#### Defined in

ts/nim_def/client_def.ts:153

___

### kNIMLocalResMsgFileNotExist

• **kNIMLocalResMsgFileNotExist** = ``10404``

#### Defined in

ts/nim_def/client_def.ts:155

___

### kNIMLocalResParameterError

• **kNIMLocalResParameterError** = ``10414``

#### Defined in

ts/nim_def/client_def.ts:157

___

### kNIMLocalResFrequently

• **kNIMLocalResFrequently** = ``10416``

#### Defined in

ts/nim_def/client_def.ts:159

___

### kNIMLocalResExist

• **kNIMLocalResExist** = ``10417``

#### Defined in

ts/nim_def/client_def.ts:161

___

### kNIMLocalResParaError

• **kNIMLocalResParaError** = ``10450``

#### Defined in

ts/nim_def/client_def.ts:163

___

### kNIMLocalResMsgSendNosError

• **kNIMLocalResMsgSendNosError** = ``10502``

#### Defined in

ts/nim_def/client_def.ts:165

___

### kNIMLocalResExceedLimit

• **kNIMLocalResExceedLimit** = ``10508``

#### Defined in

ts/nim_def/client_def.ts:167

___

### kNIMLocalResCheckMsgDBFailed

• **kNIMLocalResCheckMsgDBFailed** = ``10600``

#### Defined in

ts/nim_def/client_def.ts:169

___

### kNIMLocalResImportMsgDBFailed

• **kNIMLocalResImportMsgDBFailed** = ``10601``

#### Defined in

ts/nim_def/client_def.ts:171

___

### kNIMLocalResTMembersSyncUndone

• **kNIMLocalResTMembersSyncUndone** = ``10602``

#### Defined in

ts/nim_def/client_def.ts:173

___

### kNIMLocalResRtsError

• **kNIMLocalResRtsError** = ``11100``

#### Defined in

ts/nim_def/client_def.ts:176

___

### kNIMLocalResRtsIdNotExist

• **kNIMLocalResRtsIdNotExist** = ``11101``

#### Defined in

ts/nim_def/client_def.ts:178

___

### kNIMLocalResRtsVChatExist

• **kNIMLocalResRtsVChatExist** = ``11417``

#### Defined in

ts/nim_def/client_def.ts:180

___

### kNIMLocalResRtsStatusError

• **kNIMLocalResRtsStatusError** = ``11501``

#### Defined in

ts/nim_def/client_def.ts:182

___

### kNIMLocalResRtsChannelNotExist

• **kNIMLocalResRtsChannelNotExist** = ``11510``

#### Defined in

ts/nim_def/client_def.ts:184

___

### kNIMResRoomLinkError

• **kNIMResRoomLinkError** = ``13001``

#### Defined in

ts/nim_def/client_def.ts:186

___

### kNIMResRoomError

• **kNIMResRoomError** = ``13002``

#### Defined in

ts/nim_def/client_def.ts:188

___

### kNIMResRoomBlackBeOut

• **kNIMResRoomBlackBeOut** = ``13003``

#### Defined in

ts/nim_def/client_def.ts:190

___

### kNIMResRoomBeMuted

• **kNIMResRoomBeMuted** = ``13004``

#### Defined in

ts/nim_def/client_def.ts:192

___

### kNIMResRoomAllMuted

• **kNIMResRoomAllMuted** = ``13006``

#### Defined in

ts/nim_def/client_def.ts:194

___

### kNIMLocalResAPIErrorInitUndone

• **kNIMLocalResAPIErrorInitUndone** = ``20000``

#### Defined in

ts/nim_def/client_def.ts:197

___

### kNIMLocalResAPIErrorLoginUndone

• **kNIMLocalResAPIErrorLoginUndone** = ``20001``

#### Defined in

ts/nim_def/client_def.ts:199

___

### kNIMLocalResAPIErrorLogined

• **kNIMLocalResAPIErrorLogined** = ``20002``

#### Defined in

ts/nim_def/client_def.ts:201

___

### kNIMLocalResAPIErrorVersionError

• **kNIMLocalResAPIErrorVersionError** = ``20003``

#### Defined in

ts/nim_def/client_def.ts:203

___

### kNIMLocalResAPIErrorChatroomMixError

• **kNIMLocalResAPIErrorChatroomMixError** = ``20005``

#### Defined in

ts/nim_def/client_def.ts:205

___

### kNIMLocalResAPIErrorLoginExceedRetryCount

• **kNIMLocalResAPIErrorLoginExceedRetryCount** = ``20006``

#### Defined in

ts/nim_def/client_def.ts:207

___

### kNIMLocalResAPIErrorRunOutOfLinkAddress

• **kNIMLocalResAPIErrorRunOutOfLinkAddress** = ``20007``

#### Defined in

ts/nim_def/client_def.ts:209
