# Module: node-nim

## Table of contents

### References

- [NIMChatRoomLoginState](../wiki/node-nim#nimchatroomloginstate)
- [NIMChatRoomEnterStep](../wiki/node-nim#nimchatroomenterstep)
- [NIMChatRoomExitReason](../wiki/node-nim#nimchatroomexitreason)
- [NIMChatRoomLinkCondition](../wiki/node-nim#nimchatroomlinkcondition)
- [NIMChatRoomMsgType](../wiki/node-nim#nimchatroommsgtype)
- [NIMChatRoomClientType](../wiki/node-nim#nimchatroomclienttype)
- [NIMChatRoomProxyType](../wiki/node-nim#nimchatroomproxytype)
- [NIMChatRoomGetMemberType](../wiki/node-nim#nimchatroomgetmembertype)
- [NIMChatRoomMemberAttribute](../wiki/node-nim#nimchatroommemberattribute)
- [NIMChatRoomOnlineState](../wiki/node-nim#nimchatroomonlinestate)
- [NIMChatRoomGuestFlag](../wiki/node-nim#nimchatroomguestflag)
- [NIMChatRoomNotificationId](../wiki/node-nim#nimchatroomnotificationid)
- [NIMChatRoomLocation](../wiki/node-nim#nimchatroomlocation)
- [ChatRoomIndependentEnterInfo](../wiki/node-nim#chatroomindependententerinfo)
- [ChatRoomAnoymityEnterInfo](../wiki/node-nim#chatroomanoymityenterinfo)
- [ChatRoomConfig](../wiki/node-nim#chatroomconfig)
- [ChatRoomEnterInfoValue](../wiki/node-nim#chatroomenterinfovalue)
- [ChatRoomEnterInfo](../wiki/node-nim#chatroomenterinfo)
- [ChatRoomMessageSetting](../wiki/node-nim#chatroommessagesetting)
- [ChatRoomMessage](../wiki/node-nim#chatroommessage)
- [ChatRoomNotification](../wiki/node-nim#chatroomnotification)
- [ChatRoomGetMembersParameters](../wiki/node-nim#chatroomgetmembersparameters)
- [ChatRoomGetMembersByTagParameters](../wiki/node-nim#chatroomgetmembersbytagparameters)
- [ChatRoomGetMsgHistoryParameters](../wiki/node-nim#chatroomgetmsghistoryparameters)
- [ChatRoomGetMsgHistoryByTagsParameters](../wiki/node-nim#chatroomgetmsghistorybytagsparameters)
- [ChatRoomSetMemberAttributeParameters](../wiki/node-nim#chatroomsetmemberattributeparameters)
- [ChatRoomMemberInfo](../wiki/node-nim#chatroommemberinfo)
- [ChatRoomQueueElement](../wiki/node-nim#chatroomqueueelement)
- [ChatRoomBatchMembers](../wiki/node-nim#chatroombatchmembers)
- [ChatRoomQueueOfferOption](../wiki/node-nim#chatroomqueueofferoption)
- [ChatRoomUpdateTagsInfo](../wiki/node-nim#chatroomupdatetagsinfo)
- [ChatRoomInfo](../wiki/node-nim#chatroominfo)
- [GetMembersCallback](../wiki/node-nim#getmemberscallback)
- [GetMembersCountByTagCallback](../wiki/node-nim#getmemberscountbytagcallback)
- [GetMsgHistoryCallback](../wiki/node-nim#getmsghistorycallback)
- [SetMemberAttributeCallback](../wiki/node-nim#setmemberattributecallback)
- [GetChatRoomInfoCallback](../wiki/node-nim#getchatroominfocallback)
- [KickMemberCallback](../wiki/node-nim#kickmembercallback)
- [TempMuteMemberCallback](../wiki/node-nim#tempmutemembercallback)
- [UpdateRoomInfoCallback](../wiki/node-nim#updateroominfocallback)
- [UpdateMyRoomRoleCallback](../wiki/node-nim#updatemyroomrolecallback)
- [UpdateLocationCallback](../wiki/node-nim#updatelocationcallback)
- [UpdateTagsCallback](../wiki/node-nim#updatetagscallback)
- [QueueOfferCallback](../wiki/node-nim#queueoffercallback)
- [QueuePollCallback](../wiki/node-nim#queuepollcallback)
- [QueueListCallback](../wiki/node-nim#queuelistcallback)
- [QueueDropCallback](../wiki/node-nim#queuedropcallback)
- [QueueHeaderCallback](../wiki/node-nim#queueheadercallback)
- [QueueBatchUpdateCallback](../wiki/node-nim#queuebatchupdatecallback)
- [NIMSDKLogLevel](../wiki/node-nim#nimsdkloglevel)
- [NIMLogoutType](../wiki/node-nim#nimlogouttype)
- [NIMLoginState](../wiki/node-nim#nimloginstate)
- [NIMClientType](../wiki/node-nim#nimclienttype)
- [NIMResCode](../wiki/node-nim#nimrescode)
- [NIMLoginStep](../wiki/node-nim#nimloginstep)
- [NIMKickReason](../wiki/node-nim#nimkickreason)
- [NIMMultiSpotNotifyType](../wiki/node-nim#nimmultispotnotifytype)
- [NIMSDKType](../wiki/node-nim#nimsdktype)
- [SDKConfig](../wiki/node-nim#sdkconfig)
- [LoginRes](../wiki/node-nim#loginres)
- [OtherClientPres](../wiki/node-nim#otherclientpres)
- [KickoutRes](../wiki/node-nim#kickoutres)
- [MultiSpotLoginRes](../wiki/node-nim#multispotloginres)
- [KickOtherRes](../wiki/node-nim#kickotherres)
- [LoginCallback](../wiki/node-nim#logincallback)
- [LogoutCallback](../wiki/node-nim#logoutcallback)
- [KickoutCallback](../wiki/node-nim#kickoutcallback)
- [DisconnectCallback](../wiki/node-nim#disconnectcallback)
- [MultiSpotLoginCallback](../wiki/node-nim#multispotlogincallback)
- [KickOtherCallback](../wiki/node-nim#kickothercallback)
- [MultiportPushConfigCallback](../wiki/node-nim#multiportpushconfigcallback)
- [GetCurrentServerTimeCallback](../wiki/node-nim#getcurrentservertimecallback)
- [NIMClientAPI](../wiki/node-nim#nimclientapi)
- [NIMDataSyncType](../wiki/node-nim#nimdatasynctype)
- [NIMDataSyncStatus](../wiki/node-nim#nimdatasyncstatus)
- [DataSyncCallback](../wiki/node-nim#datasynccallback)
- [NIMDataSyncAPI](../wiki/node-nim#nimdatasyncapi)
- [NIMFriendFlag](../wiki/node-nim#nimfriendflag)
- [NIMFriendSource](../wiki/node-nim#nimfriendsource)
- [NIMVerifyType](../wiki/node-nim#nimverifytype)
- [NIMFriendQueryType](../wiki/node-nim#nimfriendquerytype)
- [NIMFriendChangeType](../wiki/node-nim#nimfriendchangetype)
- [DeleteFriendOption](../wiki/node-nim#deletefriendoption)
- [FriendProfile](../wiki/node-nim#friendprofile)
- [FriendChangeEvent](../wiki/node-nim#friendchangeevent)
- [FriendChangeCallback](../wiki/node-nim#friendchangecallback)
- [FriendOptCallback](../wiki/node-nim#friendoptcallback)
- [GetFriendsListCallback](../wiki/node-nim#getfriendslistcallback)
- [GetFriendProfileCallback](../wiki/node-nim#getfriendprofilecallback)
- [NIMFriendAPI](../wiki/node-nim#nimfriendapi)
- [NIMSDKException](../wiki/node-nim#nimsdkexception)
- [NIMProxyDetectStep](../wiki/node-nim#nimproxydetectstep)
- [NIMProxyType](../wiki/node-nim#nimproxytype)
- [NIMCachedFileType](../wiki/node-nim#nimcachedfiletype)
- [NIMDBOperation](../wiki/node-nim#nimdboperation)
- [CachedFileInfo](../wiki/node-nim#cachedfileinfo)
- [SDKDBErrorInfo](../wiki/node-nim#sdkdberrorinfo)
- [ExceptionCallback](../wiki/node-nim#exceptioncallback)
- [SDKFeedbackCallback](../wiki/node-nim#sdkfeedbackcallback)
- [DetectProxyCallback](../wiki/node-nim#detectproxycallback)
- [GetCachedFileInfoCallback](../wiki/node-nim#getcachedfileinfocallback)
- [DeleteCachedFileCallback](../wiki/node-nim#deletecachedfilecallback)
- [SDKDBErrorCallback](../wiki/node-nim#sdkdberrorcallback)
- [UploadSDKLogCallback](../wiki/node-nim#uploadsdklogcallback)
- [NIMGlobalAPI](../wiki/node-nim#nimglobalapi)
- [NIMNotificationId](../wiki/node-nim#nimnotificationid)
- [NIMMessageType](../wiki/node-nim#nimmessagetype)
- [NIMMessageFeature](../wiki/node-nim#nimmessagefeature)
- [NIMMsgLogStatus](../wiki/node-nim#nimmsglogstatus)
- [NIMMsgLogSubStatus](../wiki/node-nim#nimmsglogsubstatus)
- [NIMMsgLogQueryRange](../wiki/node-nim#nimmsglogqueryrange)
- [NIMMsglogSearchDirection](../wiki/node-nim#nimmsglogsearchdirection)
- [NIMMsglogQuerySource](../wiki/node-nim#nimmsglogquerysource)
- [BoolStatus](../wiki/node-nim#boolstatus)
- [QueryMsgOnlineAsyncParam](../wiki/node-nim#querymsgonlineasyncparam)
- [QueryMsgByKeywordOnlineParam](../wiki/node-nim#querymsgbykeywordonlineparam)
- [MessageSetting](../wiki/node-nim#messagesetting)
- [IMMessageThreadInfo](../wiki/node-nim#immessagethreadinfo)
- [IMMessageRobotInfo](../wiki/node-nim#immessagerobotinfo)
- [IMMessage](../wiki/node-nim#immessage)
- [QueryMsgAsyncParam](../wiki/node-nim#querymsgasyncparam)
- [QueryThreadHistoryMsgAsyncParam](../wiki/node-nim#querythreadhistorymsgasyncparam)
- [NIMFullTextSearchRule](../wiki/node-nim#nimfulltextsearchrule)
- [FullTextSearchOnlineAsyncParam](../wiki/node-nim#fulltextsearchonlineasyncparam)
- [QueryMsglogResult](../wiki/node-nim#querymsglogresult)
- [DeleteMsglogSelfNotifyParam](../wiki/node-nim#deletemsglogselfnotifyparam)
- [MessageStatusChangedResult](../wiki/node-nim#messagestatuschangedresult)
- [MessageStatusChanged](../wiki/node-nim#messagestatuschanged)
- [LogsBackupExportInfo](../wiki/node-nim#logsbackupexportinfo)
- [LogsBackupImportInfo](../wiki/node-nim#logsbackupimportinfo)
- [DeleteMsglogSelfNotifyItemInfo](../wiki/node-nim#deletemsglogselfnotifyiteminfo)
- [QueryMsgByOptionsAsyncParam](../wiki/node-nim#querymsgbyoptionsasyncparam)
- [GetMessagesResult](../wiki/node-nim#getmessagesresult)
- [QueryMsgCallback](../wiki/node-nim#querymsgcallback)
- [GetMessagesDynamicallyCallback](../wiki/node-nim#getmessagesdynamicallycallback)
- [QuerySingleMsgCallback](../wiki/node-nim#querysinglemsgcallback)
- [ModifyMultipleMsglogCallback](../wiki/node-nim#modifymultiplemsglogcallback)
- [ModifySingleMsglogCallback](../wiki/node-nim#modifysinglemsglogcallback)
- [DBFunctionCallback](../wiki/node-nim#dbfunctioncallback)
- [DeleteMsglogSelfNotifyCallback](../wiki/node-nim#deletemsglogselfnotifycallback)
- [DeleteHistoryMessagesNotifyCallback](../wiki/node-nim#deletehistorymessagesnotifycallback)
- [DeleteMessageSelfAsyncCallback](../wiki/node-nim#deletemessageselfasynccallback)
- [MessageStatusChangedCallback](../wiki/node-nim#messagestatuschangedcallback)
- [ImportDbPrgCallback](../wiki/node-nim#importdbprgcallback)
- [DeleteHistoryOnLineAsyncCallback](../wiki/node-nim#deletehistoryonlineasynccallback)
- [DeleteHistoryOnLineAsyncExCallback](../wiki/node-nim#deletehistoryonlineasyncexcallback)
- [QueryMessageIsThreadRootCallback](../wiki/node-nim#querymessageisthreadrootcallback)
- [QueryMessageOnlineCallback](../wiki/node-nim#querymessageonlinecallback)
- [QueryThreadHistoryMsgCallback](../wiki/node-nim#querythreadhistorymsgcallback)
- [FullTextSearchOnlineAsyncCallback](../wiki/node-nim#fulltextsearchonlineasynccallback)
- [NIMMsgLogAPI](../wiki/node-nim#nimmsglogapi)
- [NIMNosInitConfigResultType](../wiki/node-nim#nimnosinitconfigresulttype)
- [NIMNosUploadType](../wiki/node-nim#nimnosuploadtype)
- [NOSParams](../wiki/node-nim#nosparams)
- [InitNosConfigParam](../wiki/node-nim#initnosconfigparam)
- [InitNosResult](../wiki/node-nim#initnosresult)
- [DownloadMediaResult](../wiki/node-nim#downloadmediaresult)
- [UploadMediaResult](../wiki/node-nim#uploadmediaresult)
- [ProgressData](../wiki/node-nim#progressdata)
- [InitNosResultCallback](../wiki/node-nim#initnosresultcallback)
- [DownloadMediaCallback](../wiki/node-nim#downloadmediacallback)
- [UploadMediaExCallback](../wiki/node-nim#uploadmediaexcallback)
- [ProgressCallback](../wiki/node-nim#progresscallback)
- [TransferInfoCallback](../wiki/node-nim#transferinfocallback)
- [ProgressExCallback](../wiki/node-nim#progressexcallback)
- [DownloadMediaExCallback](../wiki/node-nim#downloadmediaexcallback)
- [SafeURLToOriginURLCallback](../wiki/node-nim#safeurltooriginurlcallback)
- [SpeedCallback](../wiki/node-nim#speedcallback)
- [NIMNOSAPI](../wiki/node-nim#nimnosapi)
- [SessionInfo](../wiki/node-nim#sessioninfo)
- [QuerySessionListResult](../wiki/node-nim#querysessionlistresult)
- [DeleteSessionItem](../wiki/node-nim#deletesessionitem)
- [DeleteSessionParam](../wiki/node-nim#deletesessionparam)
- [QueryOnlineSessionInfoCallback](../wiki/node-nim#queryonlinesessioninfocallback)
- [QueryOnlineSessionListCallback](../wiki/node-nim#queryonlinesessionlistcallback)
- [UpdateOnlineSessionInfoCallback](../wiki/node-nim#updateonlinesessioninfocallback)
- [DeleteOnlineSessionInfoCallback](../wiki/node-nim#deleteonlinesessioninfocallback)
- [OnlineSessionChangedCallback](../wiki/node-nim#onlinesessionchangedcallback)
- [NIMOnlineSessionAPI](../wiki/node-nim#nimonlinesessionapi)
- [NIMSendHttpRequestMethods](../wiki/node-nim#nimsendhttprequestmethods)
- [ReceivedHttpMsgCallback](../wiki/node-nim#receivedhttpmsgcallback)
- [SendHttpRequestCallback](../wiki/node-nim#sendhttprequestcallback)
- [NIMPassThroughProxyAPI](../wiki/node-nim#nimpassthroughproxyapi)
- [ChatRoomRequestEnterCallback](../wiki/node-nim#chatroomrequestentercallback)
- [QChatRequestLinkAddressCallback](../wiki/node-nim#qchatrequestlinkaddresscallback)
- [NIMPluginAPI](../wiki/node-nim#nimpluginapi)
- [NIMSessionType](../wiki/node-nim#nimsessiontype)
- [NIMSessionCommand](../wiki/node-nim#nimsessioncommand)
- [SessionData](../wiki/node-nim#sessiondata)
- [StickTopSessionInfo](../wiki/node-nim#sticktopsessioninfo)
- [SessionDataList](../wiki/node-nim#sessiondatalist)
- [StickTopSession](../wiki/node-nim#sticktopsession)
- [MultiUnreadCountZeroInfo](../wiki/node-nim#multiunreadcountzeroinfo)
- [StickTopSessionList](../wiki/node-nim#sticktopsessionlist)
- [SessionMainTagInfo](../wiki/node-nim#sessionmaintaginfo)
- [SessionRoamMsgHasMoreTagInfo](../wiki/node-nim#sessionroammsghasmoretaginfo)
- [SessionChangeCallback](../wiki/node-nim#sessionchangecallback)
- [DeleteSessionRoamingMessageCallback](../wiki/node-nim#deletesessionroamingmessagecallback)
- [BadgeCountCallback](../wiki/node-nim#badgecountcallback)
- [QuerySessionListCallback](../wiki/node-nim#querysessionlistcallback)
- [QuerySessionDataCallback](../wiki/node-nim#querysessiondatacallback)
- [SetToStickTopSessionNotifyCallback](../wiki/node-nim#settosticktopsessionnotifycallback)
- [CancelStickTopSessionNotifyCallback](../wiki/node-nim#cancelsticktopsessionnotifycallback)
- [UpdateStickTopSessionNotifyCallback](../wiki/node-nim#updatesticktopsessionnotifycallback)
- [QueryStickTopSessionListCallback](../wiki/node-nim#querysticktopsessionlistcallback)
- [SetToStickTopSessionCallback](../wiki/node-nim#settosticktopsessioncallback)
- [UpdateStickTopSessionCallback](../wiki/node-nim#updatesticktopsessioncallback)
- [CancelToStickTopSessionCallback](../wiki/node-nim#canceltosticktopsessioncallback)
- [QueryHasmoreRoammsgCallback](../wiki/node-nim#queryhasmoreroammsgcallback)
- [QueryAllHasmoreRoammsgCallback](../wiki/node-nim#queryallhasmoreroammsgcallback)
- [UpdateHasmoreRoammsgCallback](../wiki/node-nim#updatehasmoreroammsgcallback)
- [DeleteHasmoreRoammsgCallback](../wiki/node-nim#deletehasmoreroammsgcallback)
- [SetMultiUnreadCountZeroAsyncCallback](../wiki/node-nim#setmultiunreadcountzeroasynccallback)
- [NIMSessionAPI](../wiki/node-nim#nimsessionapi)
- [NIMEventBroadcastType](../wiki/node-nim#nimeventbroadcasttype)
- [NIMEventSyncType](../wiki/node-nim#nimeventsynctype)
- [NIMEventSubscribeSyncEventType](../wiki/node-nim#nimeventsubscribesynceventtype)
- [NIMEventType](../wiki/node-nim#nimeventtype)
- [NIMEventOnlineStateValue](../wiki/node-nim#nimeventonlinestatevalue)
- [NIMOnlineState](../wiki/node-nim#nimonlinestate)
- [NIMNetState](../wiki/node-nim#nimnetstate)
- [EventData](../wiki/node-nim#eventdata)
- [EventSubscribeData](../wiki/node-nim#eventsubscribedata)
- [PushEventCallback](../wiki/node-nim#pusheventcallback)
- [BatchPushEventCallback](../wiki/node-nim#batchpusheventcallback)
- [PublishEventCallback](../wiki/node-nim#publisheventcallback)
- [SubscribeEventCallback](../wiki/node-nim#subscribeeventcallback)
- [UnSubscribeEventCallback](../wiki/node-nim#unsubscribeeventcallback)
- [BatchUnSubscribeEventCallback](../wiki/node-nim#batchunsubscribeeventcallback)
- [QuerySubscribeEventCallback](../wiki/node-nim#querysubscribeeventcallback)
- [NIMSubscribeEventAPI](../wiki/node-nim#nimsubscribeeventapi)
- [NIMSuperTeamBitsConfigMask](../wiki/node-nim#nimsuperteambitsconfigmask)
- [NIMSuperTeamUserType](../wiki/node-nim#nimsuperteamusertype)
- [NIMSuperTeamBeInviteMode](../wiki/node-nim#nimsuperteambeinvitemode)
- [NIMSuperTeamInviteMode](../wiki/node-nim#nimsuperteaminvitemode)
- [NIMSuperTeamUpdateInfoMode](../wiki/node-nim#nimsuperteamupdateinfomode)
- [NIMSuperTeamUpdateCustomMode](../wiki/node-nim#nimsuperteamupdatecustommode)
- [NIMSuperTeamJoinMode](../wiki/node-nim#nimsuperteamjoinmode)
- [NIMSuperTeamQueryType](../wiki/node-nim#nimsuperteamquerytype)
- [NIMSuperTeamMuteType](../wiki/node-nim#nimsuperteammutetype)
- [SuperTeamEvent](../wiki/node-nim#superteamevent)
- [SuperTeamInfoJsonValue](../wiki/node-nim#superteaminfojsonvalue)
- [SuperTeamInfo](../wiki/node-nim#superteaminfo)
- [SuperTeamMemberPropertyJsonValue](../wiki/node-nim#superteammemberpropertyjsonvalue)
- [SuperTeamMemberProperty](../wiki/node-nim#superteammemberproperty)
- [SuperTeamEventCallback](../wiki/node-nim#superteameventcallback)
- [QueryAllMySuperTeamsCallback](../wiki/node-nim#queryallmysuperteamscallback)
- [QueryAllMySuperTeamsInfoCallback](../wiki/node-nim#queryallmysuperteamsinfocallback)
- [QuerySuperTeamMyAllMemberInfosCallback](../wiki/node-nim#querysuperteammyallmemberinfoscallback)
- [QuerySuperTeamMembersCallback](../wiki/node-nim#querysuperteammemberscallback)
- [QuerySuperTeamMemberCallback](../wiki/node-nim#querysuperteammembercallback)
- [QuerySuperTeamInfoCallback](../wiki/node-nim#querysuperteaminfocallback)
- [QuerySuperTeamMembersOnlineCallback](../wiki/node-nim#querysuperteammembersonlinecallback)
- [NIMSuperTeamAPI](../wiki/node-nim#nimsuperteamapi)
- [NIMSysMsgStatus](../wiki/node-nim#nimsysmsgstatus)
- [NIMSysMsgType](../wiki/node-nim#nimsysmsgtype)
- [SysMessage](../wiki/node-nim#sysmessage)
- [SysMessageSetting](../wiki/node-nim#sysmessagesetting)
- [SysmsgCallback](../wiki/node-nim#sysmsgcallback)
- [SendCustomSysmsgCallback](../wiki/node-nim#sendcustomsysmsgcallback)
- [NotifySingleSysmsgCallback](../wiki/node-nim#notifysinglesysmsgcallback)
- [NotifySysmsgResCallback](../wiki/node-nim#notifysysmsgrescallback)
- [QuerySysmsgCallback](../wiki/node-nim#querysysmsgcallback)
- [NIMSysMsgAPI](../wiki/node-nim#nimsysmsgapi)
- [SendMessageArc](../wiki/node-nim#sendmessagearc)
- [BroadcastMessage](../wiki/node-nim#broadcastmessage)
- [RecallMsgNotify](../wiki/node-nim#recallmsgnotify)
- [SendMsgAckCallback](../wiki/node-nim#sendmsgackcallback)
- [ReceiveMsgCallback](../wiki/node-nim#receivemsgcallback)
- [ReceiveMsgsCallback](../wiki/node-nim#receivemsgscallback)
- [RecallMsgsCallback](../wiki/node-nim#recallmsgscallback)
- [ReceiveBroadcastMsgCallback](../wiki/node-nim#receivebroadcastmsgcallback)
- [ReceiveBroadcastMsgsCallback](../wiki/node-nim#receivebroadcastmsgscallback)
- [TeamNotificationFilterCallback](../wiki/node-nim#teamnotificationfiltercallback)
- [MessageFilterCallback](../wiki/node-nim#messagefiltercallback)
- [NIMTalkAPI](../wiki/node-nim#nimtalkapi)
- [CollectInfo](../wiki/node-nim#collectinfo)
- [CollectInfoList](../wiki/node-nim#collectinfolist)
- [RemoveCollectsParm](../wiki/node-nim#removecollectsparm)
- [MatchCollectParm](../wiki/node-nim#matchcollectparm)
- [QueryCollectsParm](../wiki/node-nim#querycollectsparm)
- [QuickCommentInfo](../wiki/node-nim#quickcommentinfo)
- [RemoveQuickCommentParam](../wiki/node-nim#removequickcommentparam)
- [QueryQuickCommentsParam](../wiki/node-nim#queryquickcommentsparam)
- [QueryQuickCommentsResponseItem](../wiki/node-nim#queryquickcommentsresponseitem)
- [QueryQuickCommentsResponse](../wiki/node-nim#queryquickcommentsresponse)
- [PinMessageInfo](../wiki/node-nim#pinmessageinfo)
- [ModifyPinMessageParam](../wiki/node-nim#modifypinmessageparam)
- [QueryAllPinMessageResponse](../wiki/node-nim#queryallpinmessageresponse)
- [AddCollectCallback](../wiki/node-nim#addcollectcallback)
- [RemoveCollectsCallback](../wiki/node-nim#removecollectscallback)
- [UpdateCollectCallback](../wiki/node-nim#updatecollectcallback)
- [QueryCollectsCallback](../wiki/node-nim#querycollectscallback)
- [AddQuickCommentCallback](../wiki/node-nim#addquickcommentcallback)
- [RemoveQuickCommentCallback](../wiki/node-nim#removequickcommentcallback)
- [QueryQuickCommentCallback](../wiki/node-nim#queryquickcommentcallback)
- [AddQuickCommentNotifyCallback](../wiki/node-nim#addquickcommentnotifycallback)
- [RemoveQuickCommentNotifyCallback](../wiki/node-nim#removequickcommentnotifycallback)
- [PinMessageCallback](../wiki/node-nim#pinmessagecallback)
- [UnPinMessageCallback](../wiki/node-nim#unpinmessagecallback)
- [UpdatePinMessageCallback](../wiki/node-nim#updatepinmessagecallback)
- [QueryPinMessageCallback](../wiki/node-nim#querypinmessagecallback)
- [AddPinMessageNotifyCallback](../wiki/node-nim#addpinmessagenotifycallback)
- [UnPinMessageNotifyCallback](../wiki/node-nim#unpinmessagenotifycallback)
- [UpdatePinMessageNotifyCallback](../wiki/node-nim#updatepinmessagenotifycallback)
- [NIMTalkExAPI](../wiki/node-nim#nimtalkexapi)
- [NIMTeamBeInviteMode](../wiki/node-nim#nimteambeinvitemode)
- [NIMTeamInviteMode](../wiki/node-nim#nimteaminvitemode)
- [NIMTeamUpdateInfoMode](../wiki/node-nim#nimteamupdateinfomode)
- [NIMTeamUpdateCustomMode](../wiki/node-nim#nimteamupdatecustommode)
- [NIMTeamMuteType](../wiki/node-nim#nimteammutetype)
- [NIMTeamBitsConfigMask](../wiki/node-nim#nimteambitsconfigmask)
- [NIMTeamType](../wiki/node-nim#nimteamtype)
- [NIMTeamUserType](../wiki/node-nim#nimteamusertype)
- [NIMTeamJoinMode](../wiki/node-nim#nimteamjoinmode)
- [NIMTeamQueryType](../wiki/node-nim#nimteamquerytype)
- [TeamEvent](../wiki/node-nim#teamevent)
- [TeamInfoJsonValue](../wiki/node-nim#teaminfojsonvalue)
- [TeamInfo](../wiki/node-nim#teaminfo)
- [TeamMemberPropertyJsonValue](../wiki/node-nim#teammemberpropertyjsonvalue)
- [TeamMemberProperty](../wiki/node-nim#teammemberproperty)
- [TeamEventCallback](../wiki/node-nim#teameventcallback)
- [QueryAllMyTeamsCallback](../wiki/node-nim#queryallmyteamscallback)
- [QueryAllMyTeamsInfoCallback](../wiki/node-nim#queryallmyteamsinfocallback)
- [QueryTeamMyAllMemberInfosCallback](../wiki/node-nim#queryteammyallmemberinfoscallback)
- [QueryTeamMembersCallback](../wiki/node-nim#queryteammemberscallback)
- [QueryTeamMemberCallback](../wiki/node-nim#queryteammembercallback)
- [QueryTeamInfoCallback](../wiki/node-nim#queryteaminfocallback)
- [QueryTeamMembersOnlineCallback](../wiki/node-nim#queryteammembersonlinecallback)
- [QueryTeamMembersInvitorCallback](../wiki/node-nim#queryteammembersinvitorcallback)
- [QueryTeamsInfoCallback](../wiki/node-nim#queryteamsinfocallback)
- [TeamMsgAckReadCallback](../wiki/node-nim#teammsgackreadcallback)
- [UpdateTInfoLocalCallback](../wiki/node-nim#updatetinfolocalcallback)
- [GetTeamInfoBatchSFTransCallback](../wiki/node-nim#getteaminfobatchsftranscallback)
- [GetTeamInfoListCallback](../wiki/node-nim#getteaminfolistcallback)
- [NIMTeamAPI](../wiki/node-nim#nimteamapi)
- [NIMAppDataType](../wiki/node-nim#nimappdatatype)
- [AudioInfo](../wiki/node-nim#audioinfo)
- [GetAudioTextCallback](../wiki/node-nim#getaudiotextcallback)
- [FilterClientAntispamCallback](../wiki/node-nim#filterclientantispamcallback)
- [NIMToolAPI](../wiki/node-nim#nimtoolapi)
- [NIMUserSpecialRelationshipChangeType](../wiki/node-nim#nimuserspecialrelationshipchangetype)
- [NIMUserQueryType](../wiki/node-nim#nimuserquerytype)
- [NINPushType](../wiki/node-nim#ninpushtype)
- [BlackMuteListInfo](../wiki/node-nim#blackmutelistinfo)
- [UserNameCard](../wiki/node-nim#usernamecard)
- [SpecialRelationshipChangeEvent](../wiki/node-nim#specialrelationshipchangeevent)
- [SpecialRelationshipChangedCallback](../wiki/node-nim#specialrelationshipchangedcallback)
- [UserNameCardChangedCallback](../wiki/node-nim#usernamecardchangedcallback)
- [SetRelationCallback](../wiki/node-nim#setrelationcallback)
- [GetSpecialListCallback](../wiki/node-nim#getspeciallistcallback)
- [GetUserNameCardCallback](../wiki/node-nim#getusernamecardcallback)
- [UpdateMyUserNameCardCallback](../wiki/node-nim#updatemyusernamecardcallback)
- [NIMUserAPI](../wiki/node-nim#nimuserapi)
- [NIMClient](../wiki/node-nim#nimclient)
- [NIMDataSync](../wiki/node-nim#nimdatasync)
- [NIMFriend](../wiki/node-nim#nimfriend)
- [NIMGlobal](../wiki/node-nim#nimglobal)
- [NIMMsgLog](../wiki/node-nim#nimmsglog)
- [NIMNOS](../wiki/node-nim#nimnos)
- [NIMOnlineSession](../wiki/node-nim#nimonlinesession)
- [NIMPassThroughProxy](../wiki/node-nim#nimpassthroughproxy)
- [NIMSession](../wiki/node-nim#nimsession)
- [NIMSubscribeEvent](../wiki/node-nim#nimsubscribeevent)
- [NIMSuperTeam](../wiki/node-nim#nimsuperteam)
- [NIMSysMsg](../wiki/node-nim#nimsysmsg)
- [NIMTalk](../wiki/node-nim#nimtalk)
- [NIMTeam](../wiki/node-nim#nimteam)
- [NIMTool](../wiki/node-nim#nimtool)
- [NIMUser](../wiki/node-nim#nimuser)
- [NIMPlugin](../wiki/node-nim#nimplugin)
- [NIMTalkEx](../wiki/node-nim#nimtalkex)
- [ChatRoomModule](../wiki/node-nim#chatroommodule)
- [QChatInstanceModule](../wiki/node-nim#qchatinstancemodule)
- [QChatServerModule](../wiki/node-nim#qchatservermodule)
- [QChatChannelModule](../wiki/node-nim#qchatchannelmodule)
- [QChatChannelCategoryModule](../wiki/node-nim#qchatchannelcategorymodule)
- [QChatMessageModule](../wiki/node-nim#qchatmessagemodule)
- [QChatSystemNotificationModule](../wiki/node-nim#qchatsystemnotificationmodule)
- [QChatAttachmentModule](../wiki/node-nim#qchatattachmentmodule)
- [QChatRoleModule](../wiki/node-nim#qchatrolemodule)
- [QChatAttachmentCustomTokenResp](../wiki/node-nim#qchatattachmentcustomtokenresp)
- [QChatAttachmentUploadResp](../wiki/node-nim#qchatattachmentuploadresp)
- [QChatAttachmentDownloadResp](../wiki/node-nim#qchatattachmentdownloadresp)
- [QChatAttachmentProgressResp](../wiki/node-nim#qchatattachmentprogressresp)
- [AttachmentCustomTokenCallback](../wiki/node-nim#attachmentcustomtokencallback)
- [AttachmentUploadCallback](../wiki/node-nim#attachmentuploadcallback)
- [AttachmentDownloadCallback](../wiki/node-nim#attachmentdownloadcallback)
- [AttachmentProgressCallback](../wiki/node-nim#attachmentprogresscallback)
- [QChatAttachmentUploadParam](../wiki/node-nim#qchatattachmentuploadparam)
- [QChatAttachmentStopUploadParam](../wiki/node-nim#qchatattachmentstopuploadparam)
- [QChatAttachmentDownloadParam](../wiki/node-nim#qchatattachmentdownloadparam)
- [QChatAttachmentStopDownloadParam](../wiki/node-nim#qchatattachmentstopdownloadparam)
- [QChatChannelInfo](../wiki/node-nim#qchatchannelinfo)
- [QChatChannelRTCAudioInfo](../wiki/node-nim#qchatchannelrtcaudioinfo)
- [QChatChannelRTCVideoInfo](../wiki/node-nim#qchatchannelrtcvideoinfo)
- [QChatChannelRTCInfo](../wiki/node-nim#qchatchannelrtcinfo)
- [QChatChannelCategoryInfo](../wiki/node-nim#qchatchannelcategoryinfo)
- [QChatChannelSubscribeResp](../wiki/node-nim#qchatchannelsubscriberesp)
- [QChatChannelSubscribeAsVisitorResp](../wiki/node-nim#qchatchannelsubscribeasvisitorresp)
- [QChatChannelQueryUnreadInfoResp](../wiki/node-nim#qchatchannelqueryunreadinforesp)
- [QChatChannelCreateResp](../wiki/node-nim#qchatchannelcreateresp)
- [QChatChannelDeleteResp](../wiki/node-nim#qchatchanneldeleteresp)
- [QChatChannelUpdateResp](../wiki/node-nim#qchatchannelupdateresp)
- [QChatChannelUpdateCategoryInfoResp](../wiki/node-nim#qchatchannelupdatecategoryinforesp)
- [QChatChannelGetChannelsResp](../wiki/node-nim#qchatchannelgetchannelsresp)
- [QChatChannelGetChannelsPageResp](../wiki/node-nim#qchatchannelgetchannelspageresp)
- [QChatChannelUnreadResp](../wiki/node-nim#qchatchannelunreadresp)
- [QChatChannelUpdateWhiteBlackRoleResp](../wiki/node-nim#qchatchannelupdatewhiteblackroleresp)
- [QChatChannelUpdateWhiteBlackMembersResp](../wiki/node-nim#qchatchannelupdatewhiteblackmembersresp)
- [QChatChannelGetWhiteBlackRolesPageResp](../wiki/node-nim#qchatchannelgetwhiteblackrolespageresp)
- [QChatChannelGetWhiteBlackMembersPageResp](../wiki/node-nim#qchatchannelgetwhiteblackmemberspageresp)
- [QChatChannelGetExistingWhiteBlackRolesResp](../wiki/node-nim#qchatchannelgetexistingwhiteblackrolesresp)
- [QChatChannelGetExistingWhiteBlackMembersResp](../wiki/node-nim#qchatchannelgetexistingwhiteblackmembersresp)
- [QChatChannelGetMembersPageResp](../wiki/node-nim#qchatchannelgetmemberspageresp)
- [QChatChannelSearchPageResp](../wiki/node-nim#qchatchannelsearchpageresp)
- [QChatChannelMemberSearchResp](../wiki/node-nim#qchatchannelmembersearchresp)
- [QChatChannelCategoryCreateResp](../wiki/node-nim#qchatchannelcategorycreateresp)
- [QChatChannelCategoryRemoveResp](../wiki/node-nim#qchatchannelcategoryremoveresp)
- [QChatChannelCategoryUpdateResp](../wiki/node-nim#qchatchannelcategoryupdateresp)
- [QChatChannelGetCategoriesByIDResp](../wiki/node-nim#qchatchannelgetcategoriesbyidresp)
- [QChatChannelGetCategoriesPageResp](../wiki/node-nim#qchatchannelgetcategoriespageresp)
- [QChatChannelGetCategoryChannelsPageResp](../wiki/node-nim#qchatchannelgetcategorychannelspageresp)
- [QChatChannelCategoryUpdateWhiteBlackRoleResp](../wiki/node-nim#qchatchannelcategoryupdatewhiteblackroleresp)
- [QChatChannelCategoryGetWhiteBlackRolesPageResp](../wiki/node-nim#qchatchannelcategorygetwhiteblackrolespageresp)
- [QChatChannelCategoryGetExistingWhiteBlackRolesResp](../wiki/node-nim#qchatchannelcategorygetexistingwhiteblackrolesresp)
- [QChatChannelCategoryUpdateWhiteBlackMembersResp](../wiki/node-nim#qchatchannelcategoryupdatewhiteblackmembersresp)
- [QChatChannelCategoryGetWhiteBlackMembersPageResp](../wiki/node-nim#qchatchannelcategorygetwhiteblackmemberspageresp)
- [QChatChannelCategoryGetExistingWhiteBlackMembersResp](../wiki/node-nim#qchatchannelcategorygetexistingwhiteblackmembersresp)
- [QChatChannelUpdateRTCInfoResp](../wiki/node-nim#qchatchannelupdatertcinforesp)
- [QChatChannelGetRTCInfoResp](../wiki/node-nim#qchatchannelgetrtcinforesp)
- [QChatChannelGetRTCOnlineMembersResp](../wiki/node-nim#qchatchannelgetrtconlinemembersresp)
- [ChannelUnreadCallback](../wiki/node-nim#channelunreadcallback)
- [ChannelCreateCallback](../wiki/node-nim#channelcreatecallback)
- [ChannelDeleteCallback](../wiki/node-nim#channeldeletecallback)
- [ChannelUpdateCallback](../wiki/node-nim#channelupdatecallback)
- [ChannelUpdateCategoryInfoCallback](../wiki/node-nim#channelupdatecategoryinfocallback)
- [GetChannelsCallback](../wiki/node-nim#getchannelscallback)
- [GetChannelsPageCallback](../wiki/node-nim#getchannelspagecallback)
- [ChannelGetMembersPageCallback](../wiki/node-nim#channelgetmemberspagecallback)
- [ChannelQueryUnreadInfoCallback](../wiki/node-nim#channelqueryunreadinfocallback)
- [ChannelSubscribeCallback](../wiki/node-nim#channelsubscribecallback)
- [ChannelSubscribeAsVisitorCallback](../wiki/node-nim#channelsubscribeasvisitorcallback)
- [UpdateWhiteBlackRoleCallback](../wiki/node-nim#updatewhiteblackrolecallback)
- [UpdateWhiteBlackMembersCallback](../wiki/node-nim#updatewhiteblackmemberscallback)
- [GetWhiteBlackRolesPageCallback](../wiki/node-nim#getwhiteblackrolespagecallback)
- [GetWhiteBlackMembersPageCallback](../wiki/node-nim#getwhiteblackmemberspagecallback)
- [GetExistingWhiteBlackRolesCallback](../wiki/node-nim#getexistingwhiteblackrolescallback)
- [GetExistingWhiteBlackMembersCallback](../wiki/node-nim#getexistingwhiteblackmemberscallback)
- [ChannelSearchPageCallback](../wiki/node-nim#channelsearchpagecallback)
- [ChannelMemberSearchCallback](../wiki/node-nim#channelmembersearchcallback)
- [ChannelCategoryCreateCallback](../wiki/node-nim#channelcategorycreatecallback)
- [ChannelCategoryRemoveCallback](../wiki/node-nim#channelcategoryremovecallback)
- [ChannelCategoryUpdateCallback](../wiki/node-nim#channelcategoryupdatecallback)
- [ChannelGetCategoriesByIDCallback](../wiki/node-nim#channelgetcategoriesbyidcallback)
- [ChannelGetCategoriesPageCallback](../wiki/node-nim#channelgetcategoriespagecallback)
- [ChannelGetCategoryChannelsPageCallback](../wiki/node-nim#channelgetcategorychannelspagecallback)
- [ChannelCategoryUpdateWhiteBlackRoleCallback](../wiki/node-nim#channelcategoryupdatewhiteblackrolecallback)
- [ChannelCategoryGetWhiteBlackRolesPageCallback](../wiki/node-nim#channelcategorygetwhiteblackrolespagecallback)
- [ChannelCategoryGetExistingWhiteBlackRolesCallback](../wiki/node-nim#channelcategorygetexistingwhiteblackrolescallback)
- [ChannelCategoryUpdateWhiteBlackMembersCallback](../wiki/node-nim#channelcategoryupdatewhiteblackmemberscallback)
- [ChannelCategoryGetWhiteBlackMembersPageCallback](../wiki/node-nim#channelcategorygetwhiteblackmemberspagecallback)
- [ChannelCategoryGetExistingWhiteBlackMembersCallback](../wiki/node-nim#channelcategorygetexistingwhiteblackmemberscallback)
- [ChannelUpdateRTCInfoCallback](../wiki/node-nim#channelupdatertcinfocallback)
- [ChannelGetRTCInfoCallback](../wiki/node-nim#channelgetrtcinfocallback)
- [ChannelGetRTCOnlineMembersCallback](../wiki/node-nim#channelgetrtconlinememberscallback)
- [QChatChannelSubscribeParam](../wiki/node-nim#qchatchannelsubscribeparam)
- [QChatChannelSubscribeAsVisitorParam](../wiki/node-nim#qchatchannelsubscribeasvisitorparam)
- [QChatChannelQueryUnreadInfoParam](../wiki/node-nim#qchatchannelqueryunreadinfoparam)
- [QChatChannelCreateParam](../wiki/node-nim#qchatchannelcreateparam)
- [QChatChannelDeleteParam](../wiki/node-nim#qchatchanneldeleteparam)
- [QChatChannelUpdateParam](../wiki/node-nim#qchatchannelupdateparam)
- [QChatChannelUpdateCategoryInfoParam](../wiki/node-nim#qchatchannelupdatecategoryinfoparam)
- [QChatChannelGetChannelsParam](../wiki/node-nim#qchatchannelgetchannelsparam)
- [QChatChannelGetChannelsPageParam](../wiki/node-nim#qchatchannelgetchannelspageparam)
- [QChatChannelGetMembersPageParam](../wiki/node-nim#qchatchannelgetmemberspageparam)
- [QChatChannelUpdateWhiteBlackRoleParam](../wiki/node-nim#qchatchannelupdatewhiteblackroleparam)
- [QChatChannelUpdateWhiteBlackMembersParam](../wiki/node-nim#qchatchannelupdatewhiteblackmembersparam)
- [QChatChannelGetWhiteBlackRolesPageParam](../wiki/node-nim#qchatchannelgetwhiteblackrolespageparam)
- [QChatChannelGetWhiteBlackMembersPageParam](../wiki/node-nim#qchatchannelgetwhiteblackmemberspageparam)
- [QChatChannelGetExistingWhiteBlackRolesParam](../wiki/node-nim#qchatchannelgetexistingwhiteblackrolesparam)
- [QChatChannelGetExistingWhiteBlackMembersParam](../wiki/node-nim#qchatchannelgetexistingwhiteblackmembersparam)
- [QChatChannelSearchPageParam](../wiki/node-nim#qchatchannelsearchpageparam)
- [QChatChannelMemberSearchParam](../wiki/node-nim#qchatchannelmembersearchparam)
- [QChatChannelCategoryCreateParam](../wiki/node-nim#qchatchannelcategorycreateparam)
- [QChatChannelCategoryRemoveParam](../wiki/node-nim#qchatchannelcategoryremoveparam)
- [QChatChannelCategoryUpdateParam](../wiki/node-nim#qchatchannelcategoryupdateparam)
- [QChatChannelGetCategoriesByIDParam](../wiki/node-nim#qchatchannelgetcategoriesbyidparam)
- [QChatChannelGetCategoriesPageParam](../wiki/node-nim#qchatchannelgetcategoriespageparam)
- [QChatChannelGetCategoryChannelsPageParam](../wiki/node-nim#qchatchannelgetcategorychannelspageparam)
- [QChatChannelCategoryUpdateWhiteBlackRoleParam](../wiki/node-nim#qchatchannelcategoryupdatewhiteblackroleparam)
- [QChatChannelCategoryGetWhiteBlackRolesPageParam](../wiki/node-nim#qchatchannelcategorygetwhiteblackrolespageparam)
- [QChatChannelCategoryGetExistingWhiteBlackRolesParam](../wiki/node-nim#qchatchannelcategorygetexistingwhiteblackrolesparam)
- [QChatChannelCategoryUpdateWhiteBlackMembersParam](../wiki/node-nim#qchatchannelcategoryupdatewhiteblackmembersparam)
- [QChatChannelCategoryGetWhiteBlackMembersPageParam](../wiki/node-nim#qchatchannelcategorygetwhiteblackmemberspageparam)
- [QChatChannelCategoryGetExistingWhiteBlackMembersParam](../wiki/node-nim#qchatchannelcategorygetexistingwhiteblackmembersparam)
- [QChatChannelUpdateRTCInfoParam](../wiki/node-nim#qchatchannelupdatertcinfoparam)
- [QChatChannelGetRTCInfoParam](../wiki/node-nim#qchatchannelgetrtcinfoparam)
- [QChatChannelGetRTCOnlineMembersParam](../wiki/node-nim#qchatchannelgetrtconlinemembersparam)
- [QChatCustomTokenResp](../wiki/node-nim#qchatcustomtokenresp)
- [QChatLoginClientInfo](../wiki/node-nim#qchatloginclientinfo)
- [QChatKickedResp](../wiki/node-nim#qchatkickedresp)
- [QChatLoginStatusResp](../wiki/node-nim#qchatloginstatusresp)
- [QChatMultispotLoginResp](../wiki/node-nim#qchatmultispotloginresp)
- [QChatLoginResp](../wiki/node-nim#qchatloginresp)
- [QChatLogoutResp](../wiki/node-nim#qchatlogoutresp)
- [QChatKickResp](../wiki/node-nim#qchatkickresp)
- [QChatSDKLogResp](../wiki/node-nim#qchatsdklogresp)
- [QChatGetRTCTokenResp](../wiki/node-nim#qchatgetrtctokenresp)
- [CustomTokenCallback](../wiki/node-nim#customtokencallback)
- [KickedCallback](../wiki/node-nim#kickedcallback)
- [LoginStatusCallback](../wiki/node-nim#loginstatuscallback)
- [MultispotLoginCallback](../wiki/node-nim#multispotlogincallback-1)
- [SDKLogCallback](../wiki/node-nim#sdklogcallback)
- [QChatLoginCallback](../wiki/node-nim#qchatlogincallback)
- [QChatLogoutCallback](../wiki/node-nim#qchatlogoutcallback)
- [KickCallback](../wiki/node-nim#kickcallback)
- [GetRTCTokenCallback](../wiki/node-nim#getrtctokencallback)
- [QChatEncryptionConfiguration](../wiki/node-nim#qchatencryptionconfiguration)
- [QChatFCSConfiguration](../wiki/node-nim#qchatfcsconfiguration)
- [QChatMessageCacheConfiguration](../wiki/node-nim#qchatmessagecacheconfiguration)
- [QChatInitParam](../wiki/node-nim#qchatinitparam)
- [QChatCleanupParam](../wiki/node-nim#qchatcleanupparam)
- [QChatLoginParam](../wiki/node-nim#qchatloginparam)
- [QChatLogoutParam](../wiki/node-nim#qchatlogoutparam)
- [QChatKickParam](../wiki/node-nim#qchatkickparam)
- [QChatGetRTCTokenParam](../wiki/node-nim#qchatgetrtctokenparam)
- [QChatMessageUpdateInfo](../wiki/node-nim#qchatmessageupdateinfo)
- [QChatMessageAntiSpamInfo](../wiki/node-nim#qchatmessageantispaminfo)
- [QChatMessageThreadInfo](../wiki/node-nim#qchatmessagethreadinfo)
- [QChatMessageSend](../wiki/node-nim#qchatmessagesend)
- [QChatMessageUpdateContent](../wiki/node-nim#qchatmessageupdatecontent)
- [QChatMessageUpdateOpeInfo](../wiki/node-nim#qchatmessageupdateopeinfo)
- [QChatMessage](../wiki/node-nim#qchatmessage)
- [QChatRecvMsgResp](../wiki/node-nim#qchatrecvmsgresp)
- [QChatMsgUpdatedResp](../wiki/node-nim#qchatmsgupdatedresp)
- [QChatSendMessageResp](../wiki/node-nim#qchatsendmessageresp)
- [QChatReplyMessageResp](../wiki/node-nim#qchatreplymessageresp)
- [QChatUpdateMessageResp](../wiki/node-nim#qchatupdatemessageresp)
- [QChatGetMessagesResp](../wiki/node-nim#qchatgetmessagesresp)
- [QChatGetLastMessagesResp](../wiki/node-nim#qchatgetlastmessagesresp)
- [QChatGetMessagesCacheResp](../wiki/node-nim#qchatgetmessagescacheresp)
- [QChatGetMessageHistoryByIdsResp](../wiki/node-nim#qchatgetmessagehistorybyidsresp)
- [QChatGetReferMessagesResp](../wiki/node-nim#qchatgetrefermessagesresp)
- [QChatMarkMessageReadResp](../wiki/node-nim#qchatmarkmessagereadresp)
- [NIMQChatThreadMessageMetaInfo](../wiki/node-nim#nimqchatthreadmessagemetainfo)
- [QChatGetThreadMessagesResp](../wiki/node-nim#qchatgetthreadmessagesresp)
- [QChatGetThreadRootMessagesMetaResp](../wiki/node-nim#qchatgetthreadrootmessagesmetaresp)
- [QChatAddQuickCommentResp](../wiki/node-nim#qchataddquickcommentresp)
- [QChatRemoveQuickCommentResp](../wiki/node-nim#qchatremovequickcommentresp)
- [QChatQuickCommentDetail](../wiki/node-nim#qchatquickcommentdetail)
- [QChatQuickCommentInfo](../wiki/node-nim#qchatquickcommentinfo)
- [QChatGetQuickCommentsResp](../wiki/node-nim#qchatgetquickcommentsresp)
- [QChatMessageSearchPageResp](../wiki/node-nim#qchatmessagesearchpageresp)
- [QChatGetMentionedMeMessagesResp](../wiki/node-nim#qchatgetmentionedmemessagesresp)
- [QChatAreMentionedMeMessagesResp](../wiki/node-nim#qchatarementionedmemessagesresp)
- [RecvMsgCallback](../wiki/node-nim#recvmsgcallback)
- [SendMsgCallback](../wiki/node-nim#sendmsgcallback)
- [UpdateMsgCallback](../wiki/node-nim#updatemsgcallback)
- [MsgUpdatedCallback](../wiki/node-nim#msgupdatedcallback)
- [GetMessagesCallback](../wiki/node-nim#getmessagescallback)
- [GetLastMessagesCallback](../wiki/node-nim#getlastmessagescallback)
- [GetMessagesCacheCallback](../wiki/node-nim#getmessagescachecallback)
- [MarkMessageReadCallback](../wiki/node-nim#markmessagereadcallback)
- [ReplyMessageCallback](../wiki/node-nim#replymessagecallback)
- [GetMessageHistoryByIdsCallback](../wiki/node-nim#getmessagehistorybyidscallback)
- [GetReferMessagesCallback](../wiki/node-nim#getrefermessagescallback)
- [GetThreadMessagesCallback](../wiki/node-nim#getthreadmessagescallback)
- [GetThreadRootMessagesMetaCallback](../wiki/node-nim#getthreadrootmessagesmetacallback)
- [QuickCommentCallback](../wiki/node-nim#quickcommentcallback)
- [GetQuickCommentsCallback](../wiki/node-nim#getquickcommentscallback)
- [MessageSearchPageCallback](../wiki/node-nim#messagesearchpagecallback)
- [GetMentionedMeMessagesCallback](../wiki/node-nim#getmentionedmemessagescallback)
- [AreMentionedMeMessagesCallback](../wiki/node-nim#arementionedmemessagescallback)
- [QChatSendMessageParam](../wiki/node-nim#qchatsendmessageparam)
- [QChatUpdateMessageParam](../wiki/node-nim#qchatupdatemessageparam)
- [QChatRevokeMessageParam](../wiki/node-nim#qchatrevokemessageparam)
- [QChatDeleteMessageParam](../wiki/node-nim#qchatdeletemessageparam)
- [QChatGetMessagesParam](../wiki/node-nim#qchatgetmessagesparam)
- [QChatGetLastMessagesParam](../wiki/node-nim#qchatgetlastmessagesparam)
- [QChatGetMessagesCacheParam](../wiki/node-nim#qchatgetmessagescacheparam)
- [QChatMarkMessageReadParam](../wiki/node-nim#qchatmarkmessagereadparam)
- [QChatReplyMessageParam](../wiki/node-nim#qchatreplymessageparam)
- [NIMQChatGetMessageColumns](../wiki/node-nim#nimqchatgetmessagecolumns)
- [QChatGetMessageHistoryByIdsParam](../wiki/node-nim#qchatgetmessagehistorybyidsparam)
- [QChatGetReferMessagesParam](../wiki/node-nim#qchatgetrefermessagesparam)
- [QChatGetThreadMessagesParam](../wiki/node-nim#qchatgetthreadmessagesparam)
- [QChatGetMentionedMeMessagesParam](../wiki/node-nim#qchatgetmentionedmemessagesparam)
- [QChatAreMentionedMeMessagesParam](../wiki/node-nim#qchatarementionedmemessagesparam)
- [QChatAddQuickCommentParam](../wiki/node-nim#qchataddquickcommentparam)
- [QChatRemoveQuickCommentParam](../wiki/node-nim#qchatremovequickcommentparam)
- [QChatGetThreadRootMessagesMetaParam](../wiki/node-nim#qchatgetthreadrootmessagesmetaparam)
- [QChatGetQuickCommentsParam](../wiki/node-nim#qchatgetquickcommentsparam)
- [QChatMessageSearchPageParam](../wiki/node-nim#qchatmessagesearchpageparam)
- [QChatCreateServerRoleResp](../wiki/node-nim#qchatcreateserverroleresp)
- [QChatUpdateServerRoleResp](../wiki/node-nim#qchatupdateserverroleresp)
- [QChatDeleteServerRoleResp](../wiki/node-nim#qchatdeleteserverroleresp)
- [QChatGetServerRolesResp](../wiki/node-nim#qchatgetserverrolesresp)
- [QChatUpdateServerRolePrioritiesResp](../wiki/node-nim#qchatupdateserverroleprioritiesresp)
- [QChatGetMembersFromServerRoleResp](../wiki/node-nim#qchatgetmembersfromserverroleresp)
- [QChatAddMembersToServerRoleResp](../wiki/node-nim#qchataddmemberstoserverroleresp)
- [QChatRemoveMembersFromServerRoleResp](../wiki/node-nim#qchatremovemembersfromserverroleresp)
- [QChatAddChannelRoleResp](../wiki/node-nim#qchataddchannelroleresp)
- [QChatUpdateChannelRoleResp](../wiki/node-nim#qchatupdatechannelroleresp)
- [QChatRemoveChannelRoleResp](../wiki/node-nim#qchatremovechannelroleresp)
- [QChatAddChannelCategoryRoleResp](../wiki/node-nim#qchataddchannelcategoryroleresp)
- [QChatUpdateChannelCategoryRoleResp](../wiki/node-nim#qchatupdatechannelcategoryroleresp)
- [QChatRemoveChannelCategoryRoleResp](../wiki/node-nim#qchatremovechannelcategoryroleresp)
- [QChatGetChannelRolesResp](../wiki/node-nim#qchatgetchannelrolesresp)
- [QChatGetChannelCategoryRolesPageResp](../wiki/node-nim#qchatgetchannelcategoryrolespageresp)
- [QChatAddMemberRoleResp](../wiki/node-nim#qchataddmemberroleresp)
- [QChatUpdateMemberRoleResp](../wiki/node-nim#qchatupdatememberroleresp)
- [QChatRemoveMemberRoleResp](../wiki/node-nim#qchatremovememberroleresp)
- [QChatAddChannelCategoryMemberRoleResp](../wiki/node-nim#qchataddchannelcategorymemberroleresp)
- [QChatUpdateChannelCategoryMemberRoleResp](../wiki/node-nim#qchatupdatechannelcategorymemberroleresp)
- [QChatRemoveChannelCategoryMemberRoleResp](../wiki/node-nim#qchatremovechannelcategorymemberroleresp)
- [QChatGetMemberRolesResp](../wiki/node-nim#qchatgetmemberrolesresp)
- [QChatGetChannelCategoryMemberRolesPageResp](../wiki/node-nim#qchatgetchannelcategorymemberrolespageresp)
- [QChatGetRolesByAccidResp](../wiki/node-nim#qchatgetrolesbyaccidresp)
- [QChatGetExistingServerRolesByAccidsResp](../wiki/node-nim#qchatgetexistingserverrolesbyaccidsresp)
- [QChatGetExistingChannelRolesByServerRoleIdsResp](../wiki/node-nim#qchatgetexistingchannelrolesbyserverroleidsresp)
- [QChatGetExistingAccidsOfMemberRolesResp](../wiki/node-nim#qchatgetexistingaccidsofmemberrolesresp)
- [QChatGetExistingAccidsInServerRoleResp](../wiki/node-nim#qchatgetexistingaccidsinserverroleresp)
- [QChatCheckPermissionResp](../wiki/node-nim#qchatcheckpermissionresp)
- [QChatCheckPermissionsResp](../wiki/node-nim#qchatcheckpermissionsresp)
- [QChatCreateServerRoleCallback](../wiki/node-nim#qchatcreateserverrolecallback)
- [QChatUpdateServerRoleCallback](../wiki/node-nim#qchatupdateserverrolecallback)
- [QChatBatchUpdateServerRolePrioritiesCallback](../wiki/node-nim#qchatbatchupdateserverroleprioritiescallback)
- [QChatDeleteServerRoleCallback](../wiki/node-nim#qchatdeleteserverrolecallback)
- [QChatGetServerRolesCallback](../wiki/node-nim#qchatgetserverrolescallback)
- [QChatAddMembersToServerRoleCallback](../wiki/node-nim#qchataddmemberstoserverrolecallback)
- [QChatRemoveMembersFromServerRoleCallback](../wiki/node-nim#qchatremovemembersfromserverrolecallback)
- [QChatGetMembersFromServerRoleCallback](../wiki/node-nim#qchatgetmembersfromserverrolecallback)
- [QChatAddChannelRoleCallback](../wiki/node-nim#qchataddchannelrolecallback)
- [QChatUpdateChannelRoleCallback](../wiki/node-nim#qchatupdatechannelrolecallback)
- [QChatRemoveChannelRoleCallback](../wiki/node-nim#qchatremovechannelrolecallback)
- [QChatGetChannelRolesCallback](../wiki/node-nim#qchatgetchannelrolescallback)
- [QChatAddMemberRoleCallback](../wiki/node-nim#qchataddmemberrolecallback)
- [QChatUpdateMemberRoleCallback](../wiki/node-nim#qchatupdatememberrolecallback)
- [QChatRemoveMemberRoleCallback](../wiki/node-nim#qchatremovememberrolecallback)
- [QChatGetMemberRoleInChannelCallback](../wiki/node-nim#qchatgetmemberroleinchannelcallback)
- [QChatGetRolesByMemberIdCallback](../wiki/node-nim#qchatgetrolesbymemberidcallback)
- [QChatGetRolesByMemberIdsCallback](../wiki/node-nim#qchatgetrolesbymemberidscallback)
- [QChatGetExistingRolesInChannelCallback](../wiki/node-nim#qchatgetexistingrolesinchannelcallback)
- [QChatGetExistingAccidsOfMemberRolesCallback](../wiki/node-nim#qchatgetexistingaccidsofmemberrolescallback)
- [QChatGetExistingAccidsInServerRoleCallback](../wiki/node-nim#qchatgetexistingaccidsinserverrolecallback)
- [QChatCheckPermissionCallback](../wiki/node-nim#qchatcheckpermissioncallback)
- [QChatCheckPermissionsCallback](../wiki/node-nim#qchatcheckpermissionscallback)
- [QChatAddChannelCategoryRoleCallback](../wiki/node-nim#qchataddchannelcategoryrolecallback)
- [QChatUpdateChannelCategoryRoleCallback](../wiki/node-nim#qchatupdatechannelcategoryrolecallback)
- [QChatRemoveChannelCategoryRoleCallback](../wiki/node-nim#qchatremovechannelcategoryrolecallback)
- [QChatGetChannelCategoryRolesPageCallback](../wiki/node-nim#qchatgetchannelcategoryrolespagecallback)
- [QChatAddChannelCategoryMemberRoleCallback](../wiki/node-nim#qchataddchannelcategorymemberrolecallback)
- [QChatUpdateChannelCategoryMemberRoleCallback](../wiki/node-nim#qchatupdatechannelcategorymemberrolecallback)
- [QChatRemoveChannelCategoryMemberRoleCallback](../wiki/node-nim#qchatremovechannelcategorymemberrolecallback)
- [QChatGetChannelCategoryMemberRolesPageCallback](../wiki/node-nim#qchatgetchannelcategorymemberrolespagecallback)
- [QChatCreateServerRoleParam](../wiki/node-nim#qchatcreateserverroleparam)
- [QChatUpdateServerRoleParam](../wiki/node-nim#qchatupdateserverroleparam)
- [QChatUpdateServerRolePrioritiesParam](../wiki/node-nim#qchatupdateserverroleprioritiesparam)
- [QChatDeleteServerRoleParam](../wiki/node-nim#qchatdeleteserverroleparam)
- [QChatGetServerRolesParam](../wiki/node-nim#qchatgetserverrolesparam)
- [QChatAddMembersToServerRoleParam](../wiki/node-nim#qchataddmemberstoserverroleparam)
- [QChatRemoveMembersFromServerRoleParam](../wiki/node-nim#qchatremovemembersfromserverroleparam)
- [QChatGetMembersFromServerRoleParam](../wiki/node-nim#qchatgetmembersfromserverroleparam)
- [QChatAddChannelRoleParam](../wiki/node-nim#qchataddchannelroleparam)
- [QChatUpdateChannelRoleParam](../wiki/node-nim#qchatupdatechannelroleparam)
- [QChatRemoveChannelRoleParam](../wiki/node-nim#qchatremovechannelroleparam)
- [QChatGetChannelRolesParam](../wiki/node-nim#qchatgetchannelrolesparam)
- [QChatAddMemberRoleParam](../wiki/node-nim#qchataddmemberroleparam)
- [QChatUpdateMemberRoleParam](../wiki/node-nim#qchatupdatememberroleparam)
- [QChatRemoveMemberRoleParam](../wiki/node-nim#qchatremovememberroleparam)
- [QChatGetMemberRolesParam](../wiki/node-nim#qchatgetmemberrolesparam)
- [QChatGetRolesByAccidParam](../wiki/node-nim#qchatgetrolesbyaccidparam)
- [QChatGetExistingServerRolesByAccidsParam](../wiki/node-nim#qchatgetexistingserverrolesbyaccidsparam)
- [QChatGetExistingChannelRolesByServerRoleIdsParam](../wiki/node-nim#qchatgetexistingchannelrolesbyserverroleidsparam)
- [QChatGetExistingAccidsOfMemberRolesParam](../wiki/node-nim#qchatgetexistingaccidsofmemberrolesparam)
- [QChatGetExistingAccidsInServerRoleParam](../wiki/node-nim#qchatgetexistingaccidsinserverroleparam)
- [QChatCheckPermissionParam](../wiki/node-nim#qchatcheckpermissionparam)
- [QChatCheckPermissionsParam](../wiki/node-nim#qchatcheckpermissionsparam)
- [QChatAddChannelCategoryRoleParam](../wiki/node-nim#qchataddchannelcategoryroleparam)
- [QChatUpdateChannelCategoryRoleParam](../wiki/node-nim#qchatupdatechannelcategoryroleparam)
- [QChatRemoveChannelCategoryRoleParam](../wiki/node-nim#qchatremovechannelcategoryroleparam)
- [QChatGetChannelCategoryRolesPageParam](../wiki/node-nim#qchatgetchannelcategoryrolespageparam)
- [QChatAddChannelCategoryMemberRoleParam](../wiki/node-nim#qchataddchannelcategorymemberroleparam)
- [QChatUpdateChannelCategoryMemberRoleParam](../wiki/node-nim#qchatupdatechannelcategorymemberroleparam)
- [QChatRemoveChannelCategoryMemberRoleParam](../wiki/node-nim#qchatremovechannelcategorymemberroleparam)
- [QChatGetChannelCategoryMemberRolesPageParam](../wiki/node-nim#qchatgetchannelcategorymemberrolespageparam)
- [QChatServerCreateResp](../wiki/node-nim#qchatservercreateresp)
- [QChatServerDeleteResp](../wiki/node-nim#qchatserverdeleteresp)
- [QChatServerUpdateResp](../wiki/node-nim#qchatserverupdateresp)
- [QChatServerGetServersResp](../wiki/node-nim#qchatservergetserversresp)
- [QChatServerGetServersPageResp](../wiki/node-nim#qchatservergetserverspageresp)
- [QChatServerEnterAsVisitorResp](../wiki/node-nim#qchatserverenterasvisitorresp)
- [QChatServerLeaveAsVisitorResp](../wiki/node-nim#qchatserverleaveasvisitorresp)
- [QChatServerInviteResp](../wiki/node-nim#qchatserverinviteresp)
- [QChatServerAcceptInviteResp](../wiki/node-nim#qchatserveracceptinviteresp)
- [QChatServerRejectInviteResp](../wiki/node-nim#qchatserverrejectinviteresp)
- [QChatServerApplyResp](../wiki/node-nim#qchatserverapplyresp)
- [QChatServerAcceptApplyResp](../wiki/node-nim#qchatserveracceptapplyresp)
- [QChatServerRejectApplyResp](../wiki/node-nim#qchatserverrejectapplyresp)
- [QChatServerKickResp](../wiki/node-nim#qchatserverkickresp)
- [QChatServerLeaveResp](../wiki/node-nim#qchatserverleaveresp)
- [QChatServerUpdateMemberInfoResp](../wiki/node-nim#qchatserverupdatememberinforesp)
- [QChatServerGetMembersResp](../wiki/node-nim#qchatservergetmembersresp)
- [QChatServerGetMembersPageResp](../wiki/node-nim#qchatservergetmemberspageresp)
- [QChatServerSubscribeResp](../wiki/node-nim#qchatserversubscriberesp)
- [QChatServerSubscribeAsVisitorResp](../wiki/node-nim#qchatserversubscribeasvisitorresp)
- [QChatServerSubscribeAllChannelResp](../wiki/node-nim#qchatserversubscribeallchannelresp)
- [QChatServerMarkReadResp](../wiki/node-nim#qchatservermarkreadresp)
- [QChatServerBanMemberResp](../wiki/node-nim#qchatserverbanmemberresp)
- [QChatServerUnbanMemberResp](../wiki/node-nim#qchatserverunbanmemberresp)
- [QChatMemberBanInfo](../wiki/node-nim#qchatmemberbaninfo)
- [QChatServerGetBannedMembersPageResp](../wiki/node-nim#qchatservergetbannedmemberspageresp)
- [QChatServerSearchPageResp](../wiki/node-nim#qchatserversearchpageresp)
- [QChatServerMemberSearchResp](../wiki/node-nim#qchatservermembersearchresp)
- [NIMQChatServerUnreadInfo](../wiki/node-nim#nimqchatserverunreadinfo)
- [QChatServerUnreadResp](../wiki/node-nim#qchatserverunreadresp)
- [QChatServerGenerateInviteCodeResp](../wiki/node-nim#qchatservergenerateinvitecoderesp)
- [QChatServerJoinByInviteCodeResp](../wiki/node-nim#qchatserverjoinbyinvitecoderesp)
- [QChatServerGetInviteApplyRecordOfServerResp](../wiki/node-nim#qchatservergetinviteapplyrecordofserverresp)
- [QChatServerGetInviteApplyRecordOfSelfResp](../wiki/node-nim#qchatservergetinviteapplyrecordofselfresp)
- [ServerUnreadCallback](../wiki/node-nim#serverunreadcallback)
- [ServerCreateCallback](../wiki/node-nim#servercreatecallback)
- [ServerRemoveCallback](../wiki/node-nim#serverremovecallback)
- [ServerUpdateCallback](../wiki/node-nim#serverupdatecallback)
- [EnterAsVisitorCallback](../wiki/node-nim#enterasvisitorcallback)
- [LeaveAsVisitorCallback](../wiki/node-nim#leaveasvisitorcallback)
- [GetServersCallback](../wiki/node-nim#getserverscallback)
- [GetServersPageCallback](../wiki/node-nim#getserverspagecallback)
- [ServerInviteCallback](../wiki/node-nim#serverinvitecallback)
- [ServerAcceptInviteCallback](../wiki/node-nim#serveracceptinvitecallback)
- [ServerRejectInviteCallback](../wiki/node-nim#serverrejectinvitecallback)
- [ServerApplyCallback](../wiki/node-nim#serverapplycallback)
- [ServerAcceptApplyCallback](../wiki/node-nim#serveracceptapplycallback)
- [ServerRejectApplyCallback](../wiki/node-nim#serverrejectapplycallback)
- [ServerKickCallback](../wiki/node-nim#serverkickcallback)
- [ServerLeaveCallback](../wiki/node-nim#serverleavecallback)
- [ServerUpdateMemberInfoCallback](../wiki/node-nim#serverupdatememberinfocallback)
- [ServerGetMembersCallback](../wiki/node-nim#servergetmemberscallback)
- [ServerGetMembersPageCallback](../wiki/node-nim#servergetmemberspagecallback)
- [ServerSubscribeCallback](../wiki/node-nim#serversubscribecallback)
- [ServerSubscribeAsVisitorCallback](../wiki/node-nim#serversubscribeasvisitorcallback)
- [ServerBanMemberCallback](../wiki/node-nim#serverbanmembercallback)
- [ServerUnbanMemberCallback](../wiki/node-nim#serverunbanmembercallback)
- [ServerGetBannedMembersPageCallback](../wiki/node-nim#servergetbannedmemberspagecallback)
- [ServerSearchPageCallback](../wiki/node-nim#serversearchpagecallback)
- [ServerMemberSearchCallback](../wiki/node-nim#servermembersearchcallback)
- [ServerGenerateInviteCodeCallback](../wiki/node-nim#servergenerateinvitecodecallback)
- [ServerJoinByInviteCodeCallback](../wiki/node-nim#serverjoinbyinvitecodecallback)
- [ServerGetInviteApplyRecordOfServerCallback](../wiki/node-nim#servergetinviteapplyrecordofservercallback)
- [ServerGetInviteApplyRecordOfSelfCallback](../wiki/node-nim#servergetinviteapplyrecordofselfcallback)
- [ServerMarkReadCallback](../wiki/node-nim#servermarkreadcallback)
- [ServerSubscribeAllChannelCallback](../wiki/node-nim#serversubscribeallchannelcallback)
- [QChatServerCreateParam](../wiki/node-nim#qchatservercreateparam)
- [QChatServerDeleteParam](../wiki/node-nim#qchatserverdeleteparam)
- [QChatServerEnterAsVisitorParam](../wiki/node-nim#qchatserverenterasvisitorparam)
- [QChatServerLeaveAsVisitorParam](../wiki/node-nim#qchatserverleaveasvisitorparam)
- [QChatServerUpdateParam](../wiki/node-nim#qchatserverupdateparam)
- [QChatServerGetServersParam](../wiki/node-nim#qchatservergetserversparam)
- [QChatServerGetServersPageParam](../wiki/node-nim#qchatservergetserverspageparam)
- [QChatServerInviteParam](../wiki/node-nim#qchatserverinviteparam)
- [QChatServerAcceptInviteParam](../wiki/node-nim#qchatserveracceptinviteparam)
- [QChatServerRejectInviteParam](../wiki/node-nim#qchatserverrejectinviteparam)
- [QChatServerApplyParam](../wiki/node-nim#qchatserverapplyparam)
- [QChatServerAcceptApplyParam](../wiki/node-nim#qchatserveracceptapplyparam)
- [QChatServerRejectApplyParam](../wiki/node-nim#qchatserverrejectapplyparam)
- [QChatServerKickParam](../wiki/node-nim#qchatserverkickparam)
- [QChatServerLeaveParam](../wiki/node-nim#qchatserverleaveparam)
- [QChatServerUpdateMemberInfoParam](../wiki/node-nim#qchatserverupdatememberinfoparam)
- [QChatServerAccidPair](../wiki/node-nim#qchatserveraccidpair)
- [QChatServerGetMembersParam](../wiki/node-nim#qchatservergetmembersparam)
- [QChatServerGetMembersPageParam](../wiki/node-nim#qchatservergetmemberspageparam)
- [QChatServerSubscribeParam](../wiki/node-nim#qchatserversubscribeparam)
- [QChatServerSubscribeAsVisitorParam](../wiki/node-nim#qchatserversubscribeasvisitorparam)
- [QChatServerBanMemberParam](../wiki/node-nim#qchatserverbanmemberparam)
- [QChatServerUnbanMemberParam](../wiki/node-nim#qchatserverunbanmemberparam)
- [QChatServerGetBannedMembersPageParam](../wiki/node-nim#qchatservergetbannedmemberspageparam)
- [QChatServerSearchPageParam](../wiki/node-nim#qchatserversearchpageparam)
- [QChatServerMemberSearchParam](../wiki/node-nim#qchatservermembersearchparam)
- [QChatServerGenerateInviteCodeParam](../wiki/node-nim#qchatservergenerateinvitecodeparam)
- [QChatServerJoinByInviteCodeParam](../wiki/node-nim#qchatserverjoinbyinvitecodeparam)
- [QChatServerGetInviteApplyRecordOfServerParam](../wiki/node-nim#qchatservergetinviteapplyrecordofserverparam)
- [QChatServerGetInviteApplyRecordOfSelfParam](../wiki/node-nim#qchatservergetinviteapplyrecordofselfparam)
- [QChatServerMarkReadParam](../wiki/node-nim#qchatservermarkreadparam)
- [QChatServerSubscribeAllChannelParam](../wiki/node-nim#qchatserversubscribeallchannelparam)
- [QChatSystemNotification](../wiki/node-nim#qchatsystemnotification)
- [QChatTypingEvent](../wiki/node-nim#qchattypingevent)
- [QChatRecvSystemNotificationResp](../wiki/node-nim#qchatrecvsystemnotificationresp)
- [QChatSystemNotificationUpdatedResp](../wiki/node-nim#qchatsystemnotificationupdatedresp)
- [QChatSendSystemNotificationResp](../wiki/node-nim#qchatsendsystemnotificationresp)
- [QChatUpdateSystemNotificationResp](../wiki/node-nim#qchatupdatesystemnotificationresp)
- [QChatMarkReadSystemNotificationResp](../wiki/node-nim#qchatmarkreadsystemnotificationresp)
- [QChatMarkSystemNotificationsReadResp](../wiki/node-nim#qchatmarksystemnotificationsreadresp)
- [QChatRecvTypingEventResp](../wiki/node-nim#qchatrecvtypingeventresp)
- [QChatSendTypingEventResp](../wiki/node-nim#qchatsendtypingeventresp)
- [RecvSystemNotificationCallback](../wiki/node-nim#recvsystemnotificationcallback)
- [SendSystemNotificationCallback](../wiki/node-nim#sendsystemnotificationcallback)
- [SystemNotificationUpdatedCallback](../wiki/node-nim#systemnotificationupdatedcallback)
- [UpdateSystemNotificationCallback](../wiki/node-nim#updatesystemnotificationcallback)
- [MarkReadSystemNotificationCallback](../wiki/node-nim#markreadsystemnotificationcallback)
- [RecvTypingEventCallback](../wiki/node-nim#recvtypingeventcallback)
- [SendTypingEventCallback](../wiki/node-nim#sendtypingeventcallback)
- [QChatSendSystemNotificationParam](../wiki/node-nim#qchatsendsystemnotificationparam)
- [QChatUpdateSystemNotificationParam](../wiki/node-nim#qchatupdatesystemnotificationparam)
- [NIMQChatSystemNotificationMarkReadInfo](../wiki/node-nim#nimqchatsystemnotificationmarkreadinfo)
- [QChatMarkSystemNotificationsReadParam](../wiki/node-nim#qchatmarksystemnotificationsreadparam)
- [QChatRegRecvTypingEventCbParam](../wiki/node-nim#qchatregrecvtypingeventcbparam)
- [QChatSendTypingEventParam](../wiki/node-nim#qchatsendtypingeventparam)

### Classes

- [NIM](../wiki/node-nim.NIM)
- [ChatRoom](../wiki/node-nim.ChatRoom)
- [QChat](../wiki/node-nim.QChat)

### Variables

- [nim](../wiki/node-nim#nim)
- [chatroom](../wiki/node-nim#chatroom)
- [qchat](../wiki/node-nim#qchat)

## References

### NIMChatRoomLoginState

Re-exports [NIMChatRoomLoginState](../wiki/chatroom_def.chatroom_def.NIMChatRoomLoginState)

___

### NIMChatRoomEnterStep

Re-exports [NIMChatRoomEnterStep](../wiki/chatroom_def.chatroom_def.NIMChatRoomEnterStep)

___

### NIMChatRoomExitReason

Re-exports [NIMChatRoomExitReason](../wiki/chatroom_def.chatroom_def.NIMChatRoomExitReason)

___

### NIMChatRoomLinkCondition

Re-exports [NIMChatRoomLinkCondition](../wiki/chatroom_def.chatroom_def.NIMChatRoomLinkCondition)

___

### NIMChatRoomMsgType

Re-exports [NIMChatRoomMsgType](../wiki/chatroom_def.chatroom_def.NIMChatRoomMsgType)

___

### NIMChatRoomClientType

Re-exports [NIMChatRoomClientType](../wiki/chatroom_def.chatroom_def.NIMChatRoomClientType)

___

### NIMChatRoomProxyType

Re-exports [NIMChatRoomProxyType](../wiki/chatroom_def.chatroom_def.NIMChatRoomProxyType)

___

### NIMChatRoomGetMemberType

Re-exports [NIMChatRoomGetMemberType](../wiki/chatroom_def.chatroom_def.NIMChatRoomGetMemberType)

___

### NIMChatRoomMemberAttribute

Re-exports [NIMChatRoomMemberAttribute](../wiki/chatroom_def.chatroom_def.NIMChatRoomMemberAttribute)

___

### NIMChatRoomOnlineState

Re-exports [NIMChatRoomOnlineState](../wiki/chatroom_def.chatroom_def.NIMChatRoomOnlineState)

___

### NIMChatRoomGuestFlag

Re-exports [NIMChatRoomGuestFlag](../wiki/chatroom_def.chatroom_def.NIMChatRoomGuestFlag)

___

### NIMChatRoomNotificationId

Re-exports [NIMChatRoomNotificationId](../wiki/chatroom_def.chatroom_def.NIMChatRoomNotificationId)

___

### NIMChatRoomLocation

Re-exports [NIMChatRoomLocation](../wiki/chatroom_def.chatroom_def.NIMChatRoomLocation)

___

### ChatRoomIndependentEnterInfo

Re-exports [ChatRoomIndependentEnterInfo](../wiki/chatroom_def.chatroom_def.ChatRoomIndependentEnterInfo)

___

### ChatRoomAnoymityEnterInfo

Re-exports [ChatRoomAnoymityEnterInfo](../wiki/chatroom_def.chatroom_def.ChatRoomAnoymityEnterInfo)

___

### ChatRoomConfig

Re-exports [ChatRoomConfig](../wiki/chatroom_def.chatroom_def.ChatRoomConfig)

___

### ChatRoomEnterInfoValue

Re-exports [ChatRoomEnterInfoValue](../wiki/chatroom_def.chatroom_def.ChatRoomEnterInfoValue)

___

### ChatRoomEnterInfo

Re-exports [ChatRoomEnterInfo](../wiki/chatroom_def.chatroom_def.ChatRoomEnterInfo)

___

### ChatRoomMessageSetting

Re-exports [ChatRoomMessageSetting](../wiki/chatroom_def.chatroom_def.ChatRoomMessageSetting)

___

### ChatRoomMessage

Re-exports [ChatRoomMessage](../wiki/chatroom_def.chatroom_def.ChatRoomMessage)

___

### ChatRoomNotification

Re-exports [ChatRoomNotification](../wiki/chatroom_def.chatroom_def.ChatRoomNotification)

___

### ChatRoomGetMembersParameters

Re-exports [ChatRoomGetMembersParameters](../wiki/chatroom_def.chatroom_def.ChatRoomGetMembersParameters)

___

### ChatRoomGetMembersByTagParameters

Re-exports [ChatRoomGetMembersByTagParameters](../wiki/chatroom_def.chatroom_def.ChatRoomGetMembersByTagParameters)

___

### ChatRoomGetMsgHistoryParameters

Re-exports [ChatRoomGetMsgHistoryParameters](../wiki/chatroom_def.chatroom_def.ChatRoomGetMsgHistoryParameters)

___

### ChatRoomGetMsgHistoryByTagsParameters

Re-exports [ChatRoomGetMsgHistoryByTagsParameters](../wiki/chatroom_def.chatroom_def.ChatRoomGetMsgHistoryByTagsParameters)

___

### ChatRoomSetMemberAttributeParameters

Re-exports [ChatRoomSetMemberAttributeParameters](../wiki/chatroom_def.chatroom_def.ChatRoomSetMemberAttributeParameters)

___

### ChatRoomMemberInfo

Re-exports [ChatRoomMemberInfo](../wiki/chatroom_def.chatroom_def.ChatRoomMemberInfo)

___

### ChatRoomQueueElement

Re-exports [ChatRoomQueueElement](../wiki/chatroom_def.chatroom_def.ChatRoomQueueElement)

___

### ChatRoomBatchMembers

Re-exports [ChatRoomBatchMembers](../wiki/chatroom_def.chatroom_def.ChatRoomBatchMembers)

___

### ChatRoomQueueOfferOption

Re-exports [ChatRoomQueueOfferOption](../wiki/chatroom_def.chatroom_def.ChatRoomQueueOfferOption)

___

### ChatRoomUpdateTagsInfo

Re-exports [ChatRoomUpdateTagsInfo](../wiki/chatroom_def.chatroom_def.ChatRoomUpdateTagsInfo)

___

### ChatRoomInfo

Re-exports [ChatRoomInfo](../wiki/chatroom_def.chatroom_def.ChatRoomInfo)

___

### GetMembersCallback

Re-exports [GetMembersCallback](../wiki/chatroom_def.chatroom_def#getmemberscallback)

___

### GetMembersCountByTagCallback

Re-exports [GetMembersCountByTagCallback](../wiki/chatroom_def.chatroom_def#getmemberscountbytagcallback)

___

### GetMsgHistoryCallback

Re-exports [GetMsgHistoryCallback](../wiki/chatroom_def.chatroom_def#getmsghistorycallback)

___

### SetMemberAttributeCallback

Re-exports [SetMemberAttributeCallback](../wiki/chatroom_def.chatroom_def#setmemberattributecallback)

___

### GetChatRoomInfoCallback

Re-exports [GetChatRoomInfoCallback](../wiki/chatroom_def.chatroom_def#getchatroominfocallback)

___

### KickMemberCallback

Re-exports [KickMemberCallback](../wiki/chatroom_def.chatroom_def#kickmembercallback)

___

### TempMuteMemberCallback

Re-exports [TempMuteMemberCallback](../wiki/chatroom_def.chatroom_def#tempmutemembercallback)

___

### UpdateRoomInfoCallback

Re-exports [UpdateRoomInfoCallback](../wiki/chatroom_def.chatroom_def#updateroominfocallback)

___

### UpdateMyRoomRoleCallback

Re-exports [UpdateMyRoomRoleCallback](../wiki/chatroom_def.chatroom_def#updatemyroomrolecallback)

___

### UpdateLocationCallback

Re-exports [UpdateLocationCallback](../wiki/chatroom_def.chatroom_def#updatelocationcallback)

___

### UpdateTagsCallback

Re-exports [UpdateTagsCallback](../wiki/chatroom_def.chatroom_def#updatetagscallback)

___

### QueueOfferCallback

Re-exports [QueueOfferCallback](../wiki/chatroom_def.chatroom_def#queueoffercallback)

___

### QueuePollCallback

Re-exports [QueuePollCallback](../wiki/chatroom_def.chatroom_def#queuepollcallback)

___

### QueueListCallback

Re-exports [QueueListCallback](../wiki/chatroom_def.chatroom_def#queuelistcallback)

___

### QueueDropCallback

Re-exports [QueueDropCallback](../wiki/chatroom_def.chatroom_def#queuedropcallback)

___

### QueueHeaderCallback

Re-exports [QueueHeaderCallback](../wiki/chatroom_def.chatroom_def#queueheadercallback)

___

### QueueBatchUpdateCallback

Re-exports [QueueBatchUpdateCallback](../wiki/chatroom_def.chatroom_def#queuebatchupdatecallback)

___

### NIMSDKLogLevel

Re-exports [NIMSDKLogLevel](../wiki/nim_def.client_def.NIMSDKLogLevel)

___

### NIMLogoutType

Re-exports [NIMLogoutType](../wiki/nim_def.client_def.NIMLogoutType)

___

### NIMLoginState

Re-exports [NIMLoginState](../wiki/nim_def.client_def.NIMLoginState)

___

### NIMClientType

Re-exports [NIMClientType](../wiki/nim_def.client_def.NIMClientType)

___

### NIMResCode

Re-exports [NIMResCode](../wiki/nim_def.client_def.NIMResCode)

___

### NIMLoginStep

Re-exports [NIMLoginStep](../wiki/nim_def.client_def.NIMLoginStep)

___

### NIMKickReason

Re-exports [NIMKickReason](../wiki/nim_def.client_def.NIMKickReason)

___

### NIMMultiSpotNotifyType

Re-exports [NIMMultiSpotNotifyType](../wiki/nim_def.client_def.NIMMultiSpotNotifyType)

___

### NIMSDKType

Re-exports [NIMSDKType](../wiki/nim_def.client_def.NIMSDKType)

___

### SDKConfig

Re-exports [SDKConfig](../wiki/nim_def.client_def.SDKConfig)

___

### LoginRes

Re-exports [LoginRes](../wiki/nim_def.client_def.LoginRes)

___

### OtherClientPres

Re-exports [OtherClientPres](../wiki/nim_def.client_def.OtherClientPres)

___

### KickoutRes

Re-exports [KickoutRes](../wiki/nim_def.client_def.KickoutRes)

___

### MultiSpotLoginRes

Re-exports [MultiSpotLoginRes](../wiki/nim_def.client_def.MultiSpotLoginRes)

___

### KickOtherRes

Re-exports [KickOtherRes](../wiki/nim_def.client_def.KickOtherRes)

___

### LoginCallback

Re-exports [LoginCallback](../wiki/nim_def.client_def#logincallback)

___

### LogoutCallback

Re-exports [LogoutCallback](../wiki/nim_def.client_def#logoutcallback)

___

### KickoutCallback

Re-exports [KickoutCallback](../wiki/nim_def.client_def#kickoutcallback)

___

### DisconnectCallback

Re-exports [DisconnectCallback](../wiki/nim_def.client_def#disconnectcallback)

___

### MultiSpotLoginCallback

Re-exports [MultiSpotLoginCallback](../wiki/nim_def.client_def#multispotlogincallback)

___

### KickOtherCallback

Re-exports [KickOtherCallback](../wiki/nim_def.client_def#kickothercallback)

___

### MultiportPushConfigCallback

Re-exports [MultiportPushConfigCallback](../wiki/nim_def.client_def#multiportpushconfigcallback)

___

### GetCurrentServerTimeCallback

Re-exports [GetCurrentServerTimeCallback](../wiki/nim_def.client_def#getcurrentservertimecallback)

___

### NIMClientAPI

Re-exports [NIMClientAPI](../wiki/nim_def.client_def.NIMClientAPI)

___

### NIMDataSyncType

Re-exports [NIMDataSyncType](../wiki/nim_def.data_sync_def.NIMDataSyncType)

___

### NIMDataSyncStatus

Re-exports [NIMDataSyncStatus](../wiki/nim_def.data_sync_def.NIMDataSyncStatus)

___

### DataSyncCallback

Re-exports [DataSyncCallback](../wiki/nim_def.data_sync_def#datasynccallback)

___

### NIMDataSyncAPI

Re-exports [NIMDataSyncAPI](../wiki/nim_def.data_sync_def.NIMDataSyncAPI)

___

### NIMFriendFlag

Re-exports [NIMFriendFlag](../wiki/nim_def.friend_def.NIMFriendFlag)

___

### NIMFriendSource

Re-exports [NIMFriendSource](../wiki/nim_def.friend_def.NIMFriendSource)

___

### NIMVerifyType

Re-exports [NIMVerifyType](../wiki/nim_def.friend_def.NIMVerifyType)

___

### NIMFriendQueryType

Re-exports [NIMFriendQueryType](../wiki/nim_def.friend_def.NIMFriendQueryType)

___

### NIMFriendChangeType

Re-exports [NIMFriendChangeType](../wiki/nim_def.friend_def.NIMFriendChangeType)

___

### DeleteFriendOption

Re-exports [DeleteFriendOption](../wiki/nim_def.friend_def.DeleteFriendOption)

___

### FriendProfile

Re-exports [FriendProfile](../wiki/nim_def.friend_def.FriendProfile)

___

### FriendChangeEvent

Re-exports [FriendChangeEvent](../wiki/nim_def.friend_def.FriendChangeEvent)

___

### FriendChangeCallback

Re-exports [FriendChangeCallback](../wiki/nim_def.friend_def#friendchangecallback)

___

### FriendOptCallback

Re-exports [FriendOptCallback](../wiki/nim_def.friend_def#friendoptcallback)

___

### GetFriendsListCallback

Re-exports [GetFriendsListCallback](../wiki/nim_def.friend_def#getfriendslistcallback)

___

### GetFriendProfileCallback

Re-exports [GetFriendProfileCallback](../wiki/nim_def.friend_def#getfriendprofilecallback)

___

### NIMFriendAPI

Re-exports [NIMFriendAPI](../wiki/nim_def.friend_def.NIMFriendAPI)

___

### NIMSDKException

Re-exports [NIMSDKException](../wiki/nim_def.global_def.NIMSDKException)

___

### NIMProxyDetectStep

Re-exports [NIMProxyDetectStep](../wiki/nim_def.global_def.NIMProxyDetectStep)

___

### NIMProxyType

Re-exports [NIMProxyType](../wiki/nim_def.global_def.NIMProxyType)

___

### NIMCachedFileType

Re-exports [NIMCachedFileType](../wiki/nim_def.global_def.NIMCachedFileType)

___

### NIMDBOperation

Re-exports [NIMDBOperation](../wiki/nim_def.global_def.NIMDBOperation)

___

### CachedFileInfo

Re-exports [CachedFileInfo](../wiki/nim_def.global_def.CachedFileInfo)

___

### SDKDBErrorInfo

Re-exports [SDKDBErrorInfo](../wiki/nim_def.global_def.SDKDBErrorInfo)

___

### ExceptionCallback

Re-exports [ExceptionCallback](../wiki/nim_def.global_def#exceptioncallback)

___

### SDKFeedbackCallback

Re-exports [SDKFeedbackCallback](../wiki/nim_def.global_def#sdkfeedbackcallback)

___

### DetectProxyCallback

Re-exports [DetectProxyCallback](../wiki/nim_def.global_def#detectproxycallback)

___

### GetCachedFileInfoCallback

Re-exports [GetCachedFileInfoCallback](../wiki/nim_def.global_def#getcachedfileinfocallback)

___

### DeleteCachedFileCallback

Re-exports [DeleteCachedFileCallback](../wiki/nim_def.global_def#deletecachedfilecallback)

___

### SDKDBErrorCallback

Re-exports [SDKDBErrorCallback](../wiki/nim_def.global_def#sdkdberrorcallback)

___

### UploadSDKLogCallback

Re-exports [UploadSDKLogCallback](../wiki/nim_def.global_def#uploadsdklogcallback)

___

### NIMGlobalAPI

Re-exports [NIMGlobalAPI](../wiki/nim_def.global_def.NIMGlobalAPI)

___

### NIMNotificationId

Re-exports [NIMNotificationId](../wiki/nim_def.msglog_def.NIMNotificationId)

___

### NIMMessageType

Re-exports [NIMMessageType](../wiki/nim_def.msglog_def.NIMMessageType)

___

### NIMMessageFeature

Re-exports [NIMMessageFeature](../wiki/nim_def.msglog_def.NIMMessageFeature)

___

### NIMMsgLogStatus

Re-exports [NIMMsgLogStatus](../wiki/nim_def.msglog_def.NIMMsgLogStatus)

___

### NIMMsgLogSubStatus

Re-exports [NIMMsgLogSubStatus](../wiki/nim_def.msglog_def.NIMMsgLogSubStatus)

___

### NIMMsgLogQueryRange

Re-exports [NIMMsgLogQueryRange](../wiki/nim_def.msglog_def.NIMMsgLogQueryRange)

___

### NIMMsglogSearchDirection

Re-exports [NIMMsglogSearchDirection](../wiki/nim_def.msglog_def.NIMMsglogSearchDirection)

___

### NIMMsglogQuerySource

Re-exports [NIMMsglogQuerySource](../wiki/nim_def.msglog_def.NIMMsglogQuerySource)

___

### BoolStatus

Re-exports [BoolStatus](../wiki/nim_def.msglog_def.BoolStatus)

___

### QueryMsgOnlineAsyncParam

Re-exports [QueryMsgOnlineAsyncParam](../wiki/nim_def.msglog_def.QueryMsgOnlineAsyncParam)

___

### QueryMsgByKeywordOnlineParam

Re-exports [QueryMsgByKeywordOnlineParam](../wiki/nim_def.msglog_def.QueryMsgByKeywordOnlineParam)

___

### MessageSetting

Re-exports [MessageSetting](../wiki/nim_def.msglog_def.MessageSetting)

___

### IMMessageThreadInfo

Re-exports [IMMessageThreadInfo](../wiki/nim_def.msglog_def.IMMessageThreadInfo)

___

### IMMessageRobotInfo

Re-exports [IMMessageRobotInfo](../wiki/nim_def.msglog_def.IMMessageRobotInfo)

___

### IMMessage

Re-exports [IMMessage](../wiki/nim_def.msglog_def.IMMessage)

___

### QueryMsgAsyncParam

Re-exports [QueryMsgAsyncParam](../wiki/nim_def.msglog_def.QueryMsgAsyncParam)

___

### QueryThreadHistoryMsgAsyncParam

Re-exports [QueryThreadHistoryMsgAsyncParam](../wiki/nim_def.msglog_def.QueryThreadHistoryMsgAsyncParam)

___

### NIMFullTextSearchRule

Re-exports [NIMFullTextSearchRule](../wiki/nim_def.msglog_def.NIMFullTextSearchRule)

___

### FullTextSearchOnlineAsyncParam

Re-exports [FullTextSearchOnlineAsyncParam](../wiki/nim_def.msglog_def.FullTextSearchOnlineAsyncParam)

___

### QueryMsglogResult

Re-exports [QueryMsglogResult](../wiki/nim_def.msglog_def.QueryMsglogResult)

___

### DeleteMsglogSelfNotifyParam

Re-exports [DeleteMsglogSelfNotifyParam](../wiki/nim_def.msglog_def.DeleteMsglogSelfNotifyParam)

___

### MessageStatusChangedResult

Re-exports [MessageStatusChangedResult](../wiki/nim_def.msglog_def.MessageStatusChangedResult)

___

### MessageStatusChanged

Re-exports [MessageStatusChanged](../wiki/nim_def.msglog_def.MessageStatusChanged)

___

### LogsBackupExportInfo

Re-exports [LogsBackupExportInfo](../wiki/nim_def.msglog_def.LogsBackupExportInfo)

___

### LogsBackupImportInfo

Re-exports [LogsBackupImportInfo](../wiki/nim_def.msglog_def.LogsBackupImportInfo)

___

### DeleteMsglogSelfNotifyItemInfo

Re-exports [DeleteMsglogSelfNotifyItemInfo](../wiki/nim_def.msglog_def.DeleteMsglogSelfNotifyItemInfo)

___

### QueryMsgByOptionsAsyncParam

Re-exports [QueryMsgByOptionsAsyncParam](../wiki/nim_def.msglog_def.QueryMsgByOptionsAsyncParam)

___

### GetMessagesResult

Re-exports [GetMessagesResult](../wiki/nim_def.msglog_def.GetMessagesResult)

___

### QueryMsgCallback

Re-exports [QueryMsgCallback](../wiki/nim_def.msglog_def#querymsgcallback)

___

### GetMessagesDynamicallyCallback

Re-exports [GetMessagesDynamicallyCallback](../wiki/nim_def.msglog_def#getmessagesdynamicallycallback)

___

### QuerySingleMsgCallback

Re-exports [QuerySingleMsgCallback](../wiki/nim_def.msglog_def#querysinglemsgcallback)

___

### ModifyMultipleMsglogCallback

Re-exports [ModifyMultipleMsglogCallback](../wiki/nim_def.msglog_def#modifymultiplemsglogcallback)

___

### ModifySingleMsglogCallback

Re-exports [ModifySingleMsglogCallback](../wiki/nim_def.msglog_def#modifysinglemsglogcallback)

___

### DBFunctionCallback

Re-exports [DBFunctionCallback](../wiki/nim_def.msglog_def#dbfunctioncallback)

___

### DeleteMsglogSelfNotifyCallback

Re-exports [DeleteMsglogSelfNotifyCallback](../wiki/nim_def.msglog_def#deletemsglogselfnotifycallback)

___

### DeleteHistoryMessagesNotifyCallback

Re-exports [DeleteHistoryMessagesNotifyCallback](../wiki/nim_def.msglog_def#deletehistorymessagesnotifycallback)

___

### DeleteMessageSelfAsyncCallback

Re-exports [DeleteMessageSelfAsyncCallback](../wiki/nim_def.msglog_def#deletemessageselfasynccallback)

___

### MessageStatusChangedCallback

Re-exports [MessageStatusChangedCallback](../wiki/nim_def.msglog_def#messagestatuschangedcallback)

___

### ImportDbPrgCallback

Re-exports [ImportDbPrgCallback](../wiki/nim_def.msglog_def#importdbprgcallback)

___

### DeleteHistoryOnLineAsyncCallback

Re-exports [DeleteHistoryOnLineAsyncCallback](../wiki/nim_def.msglog_def#deletehistoryonlineasynccallback)

___

### DeleteHistoryOnLineAsyncExCallback

Re-exports [DeleteHistoryOnLineAsyncExCallback](../wiki/nim_def.msglog_def#deletehistoryonlineasyncexcallback)

___

### QueryMessageIsThreadRootCallback

Re-exports [QueryMessageIsThreadRootCallback](../wiki/nim_def.msglog_def#querymessageisthreadrootcallback)

___

### QueryMessageOnlineCallback

Re-exports [QueryMessageOnlineCallback](../wiki/nim_def.msglog_def#querymessageonlinecallback)

___

### QueryThreadHistoryMsgCallback

Re-exports [QueryThreadHistoryMsgCallback](../wiki/nim_def.msglog_def#querythreadhistorymsgcallback)

___

### FullTextSearchOnlineAsyncCallback

Re-exports [FullTextSearchOnlineAsyncCallback](../wiki/nim_def.msglog_def#fulltextsearchonlineasynccallback)

___

### NIMMsgLogAPI

Re-exports [NIMMsgLogAPI](../wiki/nim_def.msglog_def.NIMMsgLogAPI)

___

### NIMNosInitConfigResultType

Re-exports [NIMNosInitConfigResultType](../wiki/nim_def.nos_def.NIMNosInitConfigResultType)

___

### NIMNosUploadType

Re-exports [NIMNosUploadType](../wiki/nim_def.nos_def.NIMNosUploadType)

___

### NOSParams

Re-exports [NOSParams](../wiki/nim_def.nos_def.NOSParams)

___

### InitNosConfigParam

Re-exports [InitNosConfigParam](../wiki/nim_def.nos_def.InitNosConfigParam)

___

### InitNosResult

Re-exports [InitNosResult](../wiki/nim_def.nos_def.InitNosResult)

___

### DownloadMediaResult

Re-exports [DownloadMediaResult](../wiki/nim_def.nos_def.DownloadMediaResult)

___

### UploadMediaResult

Re-exports [UploadMediaResult](../wiki/nim_def.nos_def.UploadMediaResult)

___

### ProgressData

Re-exports [ProgressData](../wiki/nim_def.nos_def.ProgressData)

___

### InitNosResultCallback

Re-exports [InitNosResultCallback](../wiki/nim_def.nos_def#initnosresultcallback)

___

### DownloadMediaCallback

Re-exports [DownloadMediaCallback](../wiki/nim_def.nos_def#downloadmediacallback)

___

### UploadMediaExCallback

Re-exports [UploadMediaExCallback](../wiki/nim_def.nos_def#uploadmediaexcallback)

___

### ProgressCallback

Re-exports [ProgressCallback](../wiki/nim_def.nos_def#progresscallback)

___

### TransferInfoCallback

Re-exports [TransferInfoCallback](../wiki/nim_def.nos_def#transferinfocallback)

___

### ProgressExCallback

Re-exports [ProgressExCallback](../wiki/nim_def.nos_def#progressexcallback)

___

### DownloadMediaExCallback

Re-exports [DownloadMediaExCallback](../wiki/nim_def.nos_def#downloadmediaexcallback)

___

### SafeURLToOriginURLCallback

Re-exports [SafeURLToOriginURLCallback](../wiki/nim_def.nos_def#safeurltooriginurlcallback)

___

### SpeedCallback

Re-exports [SpeedCallback](../wiki/nim_def.nos_def#speedcallback)

___

### NIMNOSAPI

Re-exports [NIMNOSAPI](../wiki/nim_def.nos_def.NIMNOSAPI)

___

### SessionInfo

Re-exports [SessionInfo](../wiki/nim_def.online_session_def.SessionInfo)

___

### QuerySessionListResult

Re-exports [QuerySessionListResult](../wiki/nim_def.online_session_def.QuerySessionListResult)

___

### DeleteSessionItem

Re-exports [DeleteSessionItem](../wiki/nim_def.online_session_def.DeleteSessionItem)

___

### DeleteSessionParam

Re-exports [DeleteSessionParam](../wiki/nim_def.online_session_def.DeleteSessionParam)

___

### QueryOnlineSessionInfoCallback

Re-exports [QueryOnlineSessionInfoCallback](../wiki/nim_def.online_session_def#queryonlinesessioninfocallback)

___

### QueryOnlineSessionListCallback

Re-exports [QueryOnlineSessionListCallback](../wiki/nim_def.online_session_def#queryonlinesessionlistcallback)

___

### UpdateOnlineSessionInfoCallback

Re-exports [UpdateOnlineSessionInfoCallback](../wiki/nim_def.online_session_def#updateonlinesessioninfocallback)

___

### DeleteOnlineSessionInfoCallback

Re-exports [DeleteOnlineSessionInfoCallback](../wiki/nim_def.online_session_def#deleteonlinesessioninfocallback)

___

### OnlineSessionChangedCallback

Re-exports [OnlineSessionChangedCallback](../wiki/nim_def.online_session_def#onlinesessionchangedcallback)

___

### NIMOnlineSessionAPI

Re-exports [NIMOnlineSessionAPI](../wiki/nim_def.online_session_def.NIMOnlineSessionAPI)

___

### NIMSendHttpRequestMethods

Re-exports [NIMSendHttpRequestMethods](../wiki/nim_def.pass_through_proxy_def.NIMSendHttpRequestMethods)

___

### ReceivedHttpMsgCallback

Re-exports [ReceivedHttpMsgCallback](../wiki/nim_def.pass_through_proxy_def#receivedhttpmsgcallback)

___

### SendHttpRequestCallback

Re-exports [SendHttpRequestCallback](../wiki/nim_def.pass_through_proxy_def#sendhttprequestcallback)

___

### NIMPassThroughProxyAPI

Re-exports [NIMPassThroughProxyAPI](../wiki/nim_def.pass_through_proxy_def.NIMPassThroughProxyAPI)

___

### ChatRoomRequestEnterCallback

Re-exports [ChatRoomRequestEnterCallback](../wiki/nim_def.plugin_def#chatroomrequestentercallback)

___

### QChatRequestLinkAddressCallback

Re-exports [QChatRequestLinkAddressCallback](../wiki/nim_def.plugin_def#qchatrequestlinkaddresscallback)

___

### NIMPluginAPI

Re-exports [NIMPluginAPI](../wiki/nim_def.plugin_def.NIMPluginAPI)

___

### NIMSessionType

Re-exports [NIMSessionType](../wiki/nim_def.session_def.NIMSessionType)

___

### NIMSessionCommand

Re-exports [NIMSessionCommand](../wiki/nim_def.session_def.NIMSessionCommand)

___

### SessionData

Re-exports [SessionData](../wiki/nim_def.session_def.SessionData)

___

### StickTopSessionInfo

Re-exports [StickTopSessionInfo](../wiki/nim_def.session_def.StickTopSessionInfo)

___

### SessionDataList

Re-exports [SessionDataList](../wiki/nim_def.session_def.SessionDataList)

___

### StickTopSession

Re-exports [StickTopSession](../wiki/nim_def.session_def.StickTopSession)

___

### MultiUnreadCountZeroInfo

Re-exports [MultiUnreadCountZeroInfo](../wiki/nim_def.session_def.MultiUnreadCountZeroInfo)

___

### StickTopSessionList

Re-exports [StickTopSessionList](../wiki/nim_def.session_def.StickTopSessionList)

___

### SessionMainTagInfo

Re-exports [SessionMainTagInfo](../wiki/nim_def.session_def.SessionMainTagInfo)

___

### SessionRoamMsgHasMoreTagInfo

Re-exports [SessionRoamMsgHasMoreTagInfo](../wiki/nim_def.session_def.SessionRoamMsgHasMoreTagInfo)

___

### SessionChangeCallback

Re-exports [SessionChangeCallback](../wiki/nim_def.session_def#sessionchangecallback)

___

### DeleteSessionRoamingMessageCallback

Re-exports [DeleteSessionRoamingMessageCallback](../wiki/nim_def.session_def#deletesessionroamingmessagecallback)

___

### BadgeCountCallback

Re-exports [BadgeCountCallback](../wiki/nim_def.session_def#badgecountcallback)

___

### QuerySessionListCallback

Re-exports [QuerySessionListCallback](../wiki/nim_def.session_def#querysessionlistcallback)

___

### QuerySessionDataCallback

Re-exports [QuerySessionDataCallback](../wiki/nim_def.session_def#querysessiondatacallback)

___

### SetToStickTopSessionNotifyCallback

Re-exports [SetToStickTopSessionNotifyCallback](../wiki/nim_def.session_def#settosticktopsessionnotifycallback)

___

### CancelStickTopSessionNotifyCallback

Re-exports [CancelStickTopSessionNotifyCallback](../wiki/nim_def.session_def#cancelsticktopsessionnotifycallback)

___

### UpdateStickTopSessionNotifyCallback

Re-exports [UpdateStickTopSessionNotifyCallback](../wiki/nim_def.session_def#updatesticktopsessionnotifycallback)

___

### QueryStickTopSessionListCallback

Re-exports [QueryStickTopSessionListCallback](../wiki/nim_def.session_def#querysticktopsessionlistcallback)

___

### SetToStickTopSessionCallback

Re-exports [SetToStickTopSessionCallback](../wiki/nim_def.session_def#settosticktopsessioncallback)

___

### UpdateStickTopSessionCallback

Re-exports [UpdateStickTopSessionCallback](../wiki/nim_def.session_def#updatesticktopsessioncallback)

___

### CancelToStickTopSessionCallback

Re-exports [CancelToStickTopSessionCallback](../wiki/nim_def.session_def#canceltosticktopsessioncallback)

___

### QueryHasmoreRoammsgCallback

Re-exports [QueryHasmoreRoammsgCallback](../wiki/nim_def.session_def#queryhasmoreroammsgcallback)

___

### QueryAllHasmoreRoammsgCallback

Re-exports [QueryAllHasmoreRoammsgCallback](../wiki/nim_def.session_def#queryallhasmoreroammsgcallback)

___

### UpdateHasmoreRoammsgCallback

Re-exports [UpdateHasmoreRoammsgCallback](../wiki/nim_def.session_def#updatehasmoreroammsgcallback)

___

### DeleteHasmoreRoammsgCallback

Re-exports [DeleteHasmoreRoammsgCallback](../wiki/nim_def.session_def#deletehasmoreroammsgcallback)

___

### SetMultiUnreadCountZeroAsyncCallback

Re-exports [SetMultiUnreadCountZeroAsyncCallback](../wiki/nim_def.session_def#setmultiunreadcountzeroasynccallback)

___

### NIMSessionAPI

Re-exports [NIMSessionAPI](../wiki/nim_def.session_def.NIMSessionAPI)

___

### NIMEventBroadcastType

Re-exports [NIMEventBroadcastType](../wiki/nim_def.subscribe_event_def.NIMEventBroadcastType)

___

### NIMEventSyncType

Re-exports [NIMEventSyncType](../wiki/nim_def.subscribe_event_def.NIMEventSyncType)

___

### NIMEventSubscribeSyncEventType

Re-exports [NIMEventSubscribeSyncEventType](../wiki/nim_def.subscribe_event_def.NIMEventSubscribeSyncEventType)

___

### NIMEventType

Re-exports [NIMEventType](../wiki/nim_def.subscribe_event_def.NIMEventType)

___

### NIMEventOnlineStateValue

Re-exports [NIMEventOnlineStateValue](../wiki/nim_def.subscribe_event_def.NIMEventOnlineStateValue)

___

### NIMOnlineState

Re-exports [NIMOnlineState](../wiki/nim_def.subscribe_event_def.NIMOnlineState)

___

### NIMNetState

Re-exports [NIMNetState](../wiki/nim_def.subscribe_event_def.NIMNetState)

___

### EventData

Re-exports [EventData](../wiki/nim_def.subscribe_event_def.EventData)

___

### EventSubscribeData

Re-exports [EventSubscribeData](../wiki/nim_def.subscribe_event_def.EventSubscribeData)

___

### PushEventCallback

Re-exports [PushEventCallback](../wiki/nim_def.subscribe_event_def#pusheventcallback)

___

### BatchPushEventCallback

Re-exports [BatchPushEventCallback](../wiki/nim_def.subscribe_event_def#batchpusheventcallback)

___

### PublishEventCallback

Re-exports [PublishEventCallback](../wiki/nim_def.subscribe_event_def#publisheventcallback)

___

### SubscribeEventCallback

Re-exports [SubscribeEventCallback](../wiki/nim_def.subscribe_event_def#subscribeeventcallback)

___

### UnSubscribeEventCallback

Re-exports [UnSubscribeEventCallback](../wiki/nim_def.subscribe_event_def#unsubscribeeventcallback)

___

### BatchUnSubscribeEventCallback

Re-exports [BatchUnSubscribeEventCallback](../wiki/nim_def.subscribe_event_def#batchunsubscribeeventcallback)

___

### QuerySubscribeEventCallback

Re-exports [QuerySubscribeEventCallback](../wiki/nim_def.subscribe_event_def#querysubscribeeventcallback)

___

### NIMSubscribeEventAPI

Re-exports [NIMSubscribeEventAPI](../wiki/nim_def.subscribe_event_def.NIMSubscribeEventAPI)

___

### NIMSuperTeamBitsConfigMask

Re-exports [NIMSuperTeamBitsConfigMask](../wiki/nim_def.super_team_def.NIMSuperTeamBitsConfigMask)

___

### NIMSuperTeamUserType

Re-exports [NIMSuperTeamUserType](../wiki/nim_def.super_team_def.NIMSuperTeamUserType)

___

### NIMSuperTeamBeInviteMode

Re-exports [NIMSuperTeamBeInviteMode](../wiki/nim_def.super_team_def.NIMSuperTeamBeInviteMode)

___

### NIMSuperTeamInviteMode

Re-exports [NIMSuperTeamInviteMode](../wiki/nim_def.super_team_def.NIMSuperTeamInviteMode)

___

### NIMSuperTeamUpdateInfoMode

Re-exports [NIMSuperTeamUpdateInfoMode](../wiki/nim_def.super_team_def.NIMSuperTeamUpdateInfoMode)

___

### NIMSuperTeamUpdateCustomMode

Re-exports [NIMSuperTeamUpdateCustomMode](../wiki/nim_def.super_team_def.NIMSuperTeamUpdateCustomMode)

___

### NIMSuperTeamJoinMode

Re-exports [NIMSuperTeamJoinMode](../wiki/nim_def.super_team_def.NIMSuperTeamJoinMode)

___

### NIMSuperTeamQueryType

Re-exports [NIMSuperTeamQueryType](../wiki/nim_def.super_team_def.NIMSuperTeamQueryType)

___

### NIMSuperTeamMuteType

Re-exports [NIMSuperTeamMuteType](../wiki/nim_def.super_team_def.NIMSuperTeamMuteType)

___

### SuperTeamEvent

Re-exports [SuperTeamEvent](../wiki/nim_def.super_team_def.SuperTeamEvent)

___

### SuperTeamInfoJsonValue

Re-exports [SuperTeamInfoJsonValue](../wiki/nim_def.super_team_def.SuperTeamInfoJsonValue)

___

### SuperTeamInfo

Re-exports [SuperTeamInfo](../wiki/nim_def.super_team_def.SuperTeamInfo)

___

### SuperTeamMemberPropertyJsonValue

Re-exports [SuperTeamMemberPropertyJsonValue](../wiki/nim_def.super_team_def.SuperTeamMemberPropertyJsonValue)

___

### SuperTeamMemberProperty

Re-exports [SuperTeamMemberProperty](../wiki/nim_def.super_team_def.SuperTeamMemberProperty)

___

### SuperTeamEventCallback

Re-exports [SuperTeamEventCallback](../wiki/nim_def.super_team_def#superteameventcallback)

___

### QueryAllMySuperTeamsCallback

Re-exports [QueryAllMySuperTeamsCallback](../wiki/nim_def.super_team_def#queryallmysuperteamscallback)

___

### QueryAllMySuperTeamsInfoCallback

Re-exports [QueryAllMySuperTeamsInfoCallback](../wiki/nim_def.super_team_def#queryallmysuperteamsinfocallback)

___

### QuerySuperTeamMyAllMemberInfosCallback

Re-exports [QuerySuperTeamMyAllMemberInfosCallback](../wiki/nim_def.super_team_def#querysuperteammyallmemberinfoscallback)

___

### QuerySuperTeamMembersCallback

Re-exports [QuerySuperTeamMembersCallback](../wiki/nim_def.super_team_def#querysuperteammemberscallback)

___

### QuerySuperTeamMemberCallback

Re-exports [QuerySuperTeamMemberCallback](../wiki/nim_def.super_team_def#querysuperteammembercallback)

___

### QuerySuperTeamInfoCallback

Re-exports [QuerySuperTeamInfoCallback](../wiki/nim_def.super_team_def#querysuperteaminfocallback)

___

### QuerySuperTeamMembersOnlineCallback

Re-exports [QuerySuperTeamMembersOnlineCallback](../wiki/nim_def.super_team_def#querysuperteammembersonlinecallback)

___

### NIMSuperTeamAPI

Re-exports [NIMSuperTeamAPI](../wiki/nim_def.super_team_def.NIMSuperTeamAPI)

___

### NIMSysMsgStatus

Re-exports [NIMSysMsgStatus](../wiki/nim_def.sysmsg_def.NIMSysMsgStatus)

___

### NIMSysMsgType

Re-exports [NIMSysMsgType](../wiki/nim_def.sysmsg_def.NIMSysMsgType)

___

### SysMessage

Re-exports [SysMessage](../wiki/nim_def.sysmsg_def.SysMessage)

___

### SysMessageSetting

Re-exports [SysMessageSetting](../wiki/nim_def.sysmsg_def.SysMessageSetting)

___

### SysmsgCallback

Re-exports [SysmsgCallback](../wiki/nim_def.sysmsg_def#sysmsgcallback)

___

### SendCustomSysmsgCallback

Re-exports [SendCustomSysmsgCallback](../wiki/nim_def.sysmsg_def#sendcustomsysmsgcallback)

___

### NotifySingleSysmsgCallback

Re-exports [NotifySingleSysmsgCallback](../wiki/nim_def.sysmsg_def#notifysinglesysmsgcallback)

___

### NotifySysmsgResCallback

Re-exports [NotifySysmsgResCallback](../wiki/nim_def.sysmsg_def#notifysysmsgrescallback)

___

### QuerySysmsgCallback

Re-exports [QuerySysmsgCallback](../wiki/nim_def.sysmsg_def#querysysmsgcallback)

___

### NIMSysMsgAPI

Re-exports [NIMSysMsgAPI](../wiki/nim_def.sysmsg_def.NIMSysMsgAPI)

___

### SendMessageArc

Re-exports [SendMessageArc](../wiki/nim_def.talk_def.SendMessageArc)

___

### BroadcastMessage

Re-exports [BroadcastMessage](../wiki/nim_def.talk_def.BroadcastMessage)

___

### RecallMsgNotify

Re-exports [RecallMsgNotify](../wiki/nim_def.talk_def.RecallMsgNotify)

___

### SendMsgAckCallback

Re-exports [SendMsgAckCallback](../wiki/nim_def.talk_def#sendmsgackcallback)

___

### ReceiveMsgCallback

Re-exports [ReceiveMsgCallback](../wiki/nim_def.talk_def#receivemsgcallback)

___

### ReceiveMsgsCallback

Re-exports [ReceiveMsgsCallback](../wiki/nim_def.talk_def#receivemsgscallback)

___

### RecallMsgsCallback

Re-exports [RecallMsgsCallback](../wiki/nim_def.talk_def#recallmsgscallback)

___

### ReceiveBroadcastMsgCallback

Re-exports [ReceiveBroadcastMsgCallback](../wiki/nim_def.talk_def#receivebroadcastmsgcallback)

___

### ReceiveBroadcastMsgsCallback

Re-exports [ReceiveBroadcastMsgsCallback](../wiki/nim_def.talk_def#receivebroadcastmsgscallback)

___

### TeamNotificationFilterCallback

Re-exports [TeamNotificationFilterCallback](../wiki/nim_def.talk_def#teamnotificationfiltercallback)

___

### MessageFilterCallback

Re-exports [MessageFilterCallback](../wiki/nim_def.talk_def#messagefiltercallback)

___

### NIMTalkAPI

Re-exports [NIMTalkAPI](../wiki/nim_def.talk_def.NIMTalkAPI)

___

### CollectInfo

Re-exports [CollectInfo](../wiki/nim_def.talkex_def.CollectInfo)

___

### CollectInfoList

Re-exports [CollectInfoList](../wiki/nim_def.talkex_def.CollectInfoList)

___

### RemoveCollectsParm

Re-exports [RemoveCollectsParm](../wiki/nim_def.talkex_def.RemoveCollectsParm)

___

### MatchCollectParm

Re-exports [MatchCollectParm](../wiki/nim_def.talkex_def.MatchCollectParm)

___

### QueryCollectsParm

Re-exports [QueryCollectsParm](../wiki/nim_def.talkex_def.QueryCollectsParm)

___

### QuickCommentInfo

Re-exports [QuickCommentInfo](../wiki/nim_def.talkex_def.QuickCommentInfo)

___

### RemoveQuickCommentParam

Re-exports [RemoveQuickCommentParam](../wiki/nim_def.talkex_def.RemoveQuickCommentParam)

___

### QueryQuickCommentsParam

Re-exports [QueryQuickCommentsParam](../wiki/nim_def.talkex_def.QueryQuickCommentsParam)

___

### QueryQuickCommentsResponseItem

Re-exports [QueryQuickCommentsResponseItem](../wiki/nim_def.talkex_def.QueryQuickCommentsResponseItem)

___

### QueryQuickCommentsResponse

Re-exports [QueryQuickCommentsResponse](../wiki/nim_def.talkex_def.QueryQuickCommentsResponse)

___

### PinMessageInfo

Re-exports [PinMessageInfo](../wiki/nim_def.talkex_def.PinMessageInfo)

___

### ModifyPinMessageParam

Re-exports [ModifyPinMessageParam](../wiki/nim_def.talkex_def.ModifyPinMessageParam)

___

### QueryAllPinMessageResponse

Re-exports [QueryAllPinMessageResponse](../wiki/nim_def.talkex_def.QueryAllPinMessageResponse)

___

### AddCollectCallback

Re-exports [AddCollectCallback](../wiki/nim_def.talkex_def#addcollectcallback)

___

### RemoveCollectsCallback

Re-exports [RemoveCollectsCallback](../wiki/nim_def.talkex_def#removecollectscallback)

___

### UpdateCollectCallback

Re-exports [UpdateCollectCallback](../wiki/nim_def.talkex_def#updatecollectcallback)

___

### QueryCollectsCallback

Re-exports [QueryCollectsCallback](../wiki/nim_def.talkex_def#querycollectscallback)

___

### AddQuickCommentCallback

Re-exports [AddQuickCommentCallback](../wiki/nim_def.talkex_def#addquickcommentcallback)

___

### RemoveQuickCommentCallback

Re-exports [RemoveQuickCommentCallback](../wiki/nim_def.talkex_def#removequickcommentcallback)

___

### QueryQuickCommentCallback

Re-exports [QueryQuickCommentCallback](../wiki/nim_def.talkex_def#queryquickcommentcallback)

___

### AddQuickCommentNotifyCallback

Re-exports [AddQuickCommentNotifyCallback](../wiki/nim_def.talkex_def#addquickcommentnotifycallback)

___

### RemoveQuickCommentNotifyCallback

Re-exports [RemoveQuickCommentNotifyCallback](../wiki/nim_def.talkex_def#removequickcommentnotifycallback)

___

### PinMessageCallback

Re-exports [PinMessageCallback](../wiki/nim_def.talkex_def#pinmessagecallback)

___

### UnPinMessageCallback

Re-exports [UnPinMessageCallback](../wiki/nim_def.talkex_def#unpinmessagecallback)

___

### UpdatePinMessageCallback

Re-exports [UpdatePinMessageCallback](../wiki/nim_def.talkex_def#updatepinmessagecallback)

___

### QueryPinMessageCallback

Re-exports [QueryPinMessageCallback](../wiki/nim_def.talkex_def#querypinmessagecallback)

___

### AddPinMessageNotifyCallback

Re-exports [AddPinMessageNotifyCallback](../wiki/nim_def.talkex_def#addpinmessagenotifycallback)

___

### UnPinMessageNotifyCallback

Re-exports [UnPinMessageNotifyCallback](../wiki/nim_def.talkex_def#unpinmessagenotifycallback)

___

### UpdatePinMessageNotifyCallback

Re-exports [UpdatePinMessageNotifyCallback](../wiki/nim_def.talkex_def#updatepinmessagenotifycallback)

___

### NIMTalkExAPI

Re-exports [NIMTalkExAPI](../wiki/nim_def.talkex_def.NIMTalkExAPI)

___

### NIMTeamBeInviteMode

Re-exports [NIMTeamBeInviteMode](../wiki/nim_def.team_def.NIMTeamBeInviteMode)

___

### NIMTeamInviteMode

Re-exports [NIMTeamInviteMode](../wiki/nim_def.team_def.NIMTeamInviteMode)

___

### NIMTeamUpdateInfoMode

Re-exports [NIMTeamUpdateInfoMode](../wiki/nim_def.team_def.NIMTeamUpdateInfoMode)

___

### NIMTeamUpdateCustomMode

Re-exports [NIMTeamUpdateCustomMode](../wiki/nim_def.team_def.NIMTeamUpdateCustomMode)

___

### NIMTeamMuteType

Re-exports [NIMTeamMuteType](../wiki/nim_def.team_def.NIMTeamMuteType)

___

### NIMTeamBitsConfigMask

Re-exports [NIMTeamBitsConfigMask](../wiki/nim_def.team_def.NIMTeamBitsConfigMask)

___

### NIMTeamType

Re-exports [NIMTeamType](../wiki/nim_def.team_def.NIMTeamType)

___

### NIMTeamUserType

Re-exports [NIMTeamUserType](../wiki/nim_def.team_def.NIMTeamUserType)

___

### NIMTeamJoinMode

Re-exports [NIMTeamJoinMode](../wiki/nim_def.team_def.NIMTeamJoinMode)

___

### NIMTeamQueryType

Re-exports [NIMTeamQueryType](../wiki/nim_def.team_def.NIMTeamQueryType)

___

### TeamEvent

Re-exports [TeamEvent](../wiki/nim_def.team_def.TeamEvent)

___

### TeamInfoJsonValue

Re-exports [TeamInfoJsonValue](../wiki/nim_def.team_def.TeamInfoJsonValue)

___

### TeamInfo

Re-exports [TeamInfo](../wiki/nim_def.team_def.TeamInfo)

___

### TeamMemberPropertyJsonValue

Re-exports [TeamMemberPropertyJsonValue](../wiki/nim_def.team_def.TeamMemberPropertyJsonValue)

___

### TeamMemberProperty

Re-exports [TeamMemberProperty](../wiki/nim_def.team_def.TeamMemberProperty)

___

### TeamEventCallback

Re-exports [TeamEventCallback](../wiki/nim_def.team_def#teameventcallback)

___

### QueryAllMyTeamsCallback

Re-exports [QueryAllMyTeamsCallback](../wiki/nim_def.team_def#queryallmyteamscallback)

___

### QueryAllMyTeamsInfoCallback

Re-exports [QueryAllMyTeamsInfoCallback](../wiki/nim_def.team_def#queryallmyteamsinfocallback)

___

### QueryTeamMyAllMemberInfosCallback

Re-exports [QueryTeamMyAllMemberInfosCallback](../wiki/nim_def.team_def#queryteammyallmemberinfoscallback)

___

### QueryTeamMembersCallback

Re-exports [QueryTeamMembersCallback](../wiki/nim_def.team_def#queryteammemberscallback)

___

### QueryTeamMemberCallback

Re-exports [QueryTeamMemberCallback](../wiki/nim_def.team_def#queryteammembercallback)

___

### QueryTeamInfoCallback

Re-exports [QueryTeamInfoCallback](../wiki/nim_def.team_def#queryteaminfocallback)

___

### QueryTeamMembersOnlineCallback

Re-exports [QueryTeamMembersOnlineCallback](../wiki/nim_def.team_def#queryteammembersonlinecallback)

___

### QueryTeamMembersInvitorCallback

Re-exports [QueryTeamMembersInvitorCallback](../wiki/nim_def.team_def#queryteammembersinvitorcallback)

___

### QueryTeamsInfoCallback

Re-exports [QueryTeamsInfoCallback](../wiki/nim_def.team_def#queryteamsinfocallback)

___

### TeamMsgAckReadCallback

Re-exports [TeamMsgAckReadCallback](../wiki/nim_def.team_def#teammsgackreadcallback)

___

### UpdateTInfoLocalCallback

Re-exports [UpdateTInfoLocalCallback](../wiki/nim_def.team_def#updatetinfolocalcallback)

___

### GetTeamInfoBatchSFTransCallback

Re-exports [GetTeamInfoBatchSFTransCallback](../wiki/nim_def.team_def#getteaminfobatchsftranscallback)

___

### GetTeamInfoListCallback

Re-exports [GetTeamInfoListCallback](../wiki/nim_def.team_def#getteaminfolistcallback)

___

### NIMTeamAPI

Re-exports [NIMTeamAPI](../wiki/nim_def.team_def.NIMTeamAPI)

___

### NIMAppDataType

Re-exports [NIMAppDataType](../wiki/nim_def.tool_def.NIMAppDataType)

___

### AudioInfo

Re-exports [AudioInfo](../wiki/nim_def.tool_def.AudioInfo)

___

### GetAudioTextCallback

Re-exports [GetAudioTextCallback](../wiki/nim_def.tool_def#getaudiotextcallback)

___

### FilterClientAntispamCallback

Re-exports [FilterClientAntispamCallback](../wiki/nim_def.tool_def#filterclientantispamcallback)

___

### NIMToolAPI

Re-exports [NIMToolAPI](../wiki/nim_def.tool_def.NIMToolAPI)

___

### NIMUserSpecialRelationshipChangeType

Re-exports [NIMUserSpecialRelationshipChangeType](../wiki/nim_def.user_def.NIMUserSpecialRelationshipChangeType)

___

### NIMUserQueryType

Re-exports [NIMUserQueryType](../wiki/nim_def.user_def.NIMUserQueryType)

___

### NINPushType

Re-exports [NINPushType](../wiki/nim_def.user_def.NINPushType)

___

### BlackMuteListInfo

Re-exports [BlackMuteListInfo](../wiki/nim_def.user_def.BlackMuteListInfo)

___

### UserNameCard

Re-exports [UserNameCard](../wiki/nim_def.user_def.UserNameCard)

___

### SpecialRelationshipChangeEvent

Re-exports [SpecialRelationshipChangeEvent](../wiki/nim_def.user_def.SpecialRelationshipChangeEvent)

___

### SpecialRelationshipChangedCallback

Re-exports [SpecialRelationshipChangedCallback](../wiki/nim_def.user_def#specialrelationshipchangedcallback)

___

### UserNameCardChangedCallback

Re-exports [UserNameCardChangedCallback](../wiki/nim_def.user_def#usernamecardchangedcallback)

___

### SetRelationCallback

Re-exports [SetRelationCallback](../wiki/nim_def.user_def#setrelationcallback)

___

### GetSpecialListCallback

Re-exports [GetSpecialListCallback](../wiki/nim_def.user_def#getspeciallistcallback)

___

### GetUserNameCardCallback

Re-exports [GetUserNameCardCallback](../wiki/nim_def.user_def#getusernamecardcallback)

___

### UpdateMyUserNameCardCallback

Re-exports [UpdateMyUserNameCardCallback](../wiki/nim_def.user_def#updatemyusernamecardcallback)

___

### NIMUserAPI

Re-exports [NIMUserAPI](../wiki/nim_def.user_def.NIMUserAPI)

___

### NIMClient

Re-exports [NIMClient](../wiki/nim.client.NIMClient)

___

### NIMDataSync

Re-exports [NIMDataSync](../wiki/nim.data_sync.NIMDataSync)

___

### NIMFriend

Re-exports [NIMFriend](../wiki/nim.friend.NIMFriend)

___

### NIMGlobal

Re-exports [NIMGlobal](../wiki/nim.global.NIMGlobal)

___

### NIMMsgLog

Re-exports [NIMMsgLog](../wiki/nim.msglog.NIMMsgLog)

___

### NIMNOS

Re-exports [NIMNOS](../wiki/nim.nos.NIMNOS)

___

### NIMOnlineSession

Re-exports [NIMOnlineSession](../wiki/nim.online_session.NIMOnlineSession)

___

### NIMPassThroughProxy

Re-exports [NIMPassThroughProxy](../wiki/nim.pass_through_proxy.NIMPassThroughProxy)

___

### NIMSession

Re-exports [NIMSession](../wiki/nim.session.NIMSession)

___

### NIMSubscribeEvent

Re-exports [NIMSubscribeEvent](../wiki/nim.subscribe_event.NIMSubscribeEvent)

___

### NIMSuperTeam

Re-exports [NIMSuperTeam](../wiki/nim.super_team.NIMSuperTeam)

___

### NIMSysMsg

Re-exports [NIMSysMsg](../wiki/nim.sysmsg.NIMSysMsg)

___

### NIMTalk

Re-exports [NIMTalk](../wiki/nim.talk.NIMTalk)

___

### NIMTeam

Re-exports [NIMTeam](../wiki/nim.team.NIMTeam)

___

### NIMTool

Re-exports [NIMTool](../wiki/nim.tool.NIMTool)

___

### NIMUser

Re-exports [NIMUser](../wiki/nim.user.NIMUser)

___

### NIMPlugin

Re-exports [NIMPlugin](../wiki/nim.plugin.NIMPlugin)

___

### NIMTalkEx

Re-exports [NIMTalkEx](../wiki/nim.talkex.NIMTalkEx)

___

### ChatRoomModule

Re-exports [ChatRoomModule](../wiki/chatroom.chatroom.ChatRoomModule)

___

### QChatInstanceModule

Re-exports [QChatInstanceModule](../wiki/qchat.instance.QChatInstanceModule)

___

### QChatServerModule

Re-exports [QChatServerModule](../wiki/qchat.server.QChatServerModule)

___

### QChatChannelModule

Re-exports [QChatChannelModule](../wiki/qchat.channel.QChatChannelModule)

___

### QChatChannelCategoryModule

Re-exports [QChatChannelCategoryModule](../wiki/qchat.channel_category.QChatChannelCategoryModule)

___

### QChatMessageModule

Re-exports [QChatMessageModule](../wiki/qchat.message.QChatMessageModule)

___

### QChatSystemNotificationModule

Re-exports [QChatSystemNotificationModule](../wiki/qchat.system_notification.QChatSystemNotificationModule)

___

### QChatAttachmentModule

Re-exports [QChatAttachmentModule](../wiki/qchat.attachment.QChatAttachmentModule)

___

### QChatRoleModule

Re-exports [QChatRoleModule](../wiki/qchat.role.QChatRoleModule)

___

### QChatAttachmentCustomTokenResp

Re-exports [QChatAttachmentCustomTokenResp](../wiki/qchat_def.attachment_def.QChatAttachmentCustomTokenResp)

___

### QChatAttachmentUploadResp

Re-exports [QChatAttachmentUploadResp](../wiki/qchat_def.attachment_def.QChatAttachmentUploadResp)

___

### QChatAttachmentDownloadResp

Re-exports [QChatAttachmentDownloadResp](../wiki/qchat_def.attachment_def.QChatAttachmentDownloadResp)

___

### QChatAttachmentProgressResp

Re-exports [QChatAttachmentProgressResp](../wiki/qchat_def.attachment_def.QChatAttachmentProgressResp)

___

### AttachmentCustomTokenCallback

Re-exports [AttachmentCustomTokenCallback](../wiki/qchat_def.attachment_def#attachmentcustomtokencallback)

___

### AttachmentUploadCallback

Re-exports [AttachmentUploadCallback](../wiki/qchat_def.attachment_def#attachmentuploadcallback)

___

### AttachmentDownloadCallback

Re-exports [AttachmentDownloadCallback](../wiki/qchat_def.attachment_def#attachmentdownloadcallback)

___

### AttachmentProgressCallback

Re-exports [AttachmentProgressCallback](../wiki/qchat_def.attachment_def#attachmentprogresscallback)

___

### QChatAttachmentUploadParam

Re-exports [QChatAttachmentUploadParam](../wiki/qchat_def.attachment_def.QChatAttachmentUploadParam)

___

### QChatAttachmentStopUploadParam

Re-exports [QChatAttachmentStopUploadParam](../wiki/qchat_def.attachment_def.QChatAttachmentStopUploadParam)

___

### QChatAttachmentDownloadParam

Re-exports [QChatAttachmentDownloadParam](../wiki/qchat_def.attachment_def.QChatAttachmentDownloadParam)

___

### QChatAttachmentStopDownloadParam

Re-exports [QChatAttachmentStopDownloadParam](../wiki/qchat_def.attachment_def.QChatAttachmentStopDownloadParam)

___

### QChatChannelInfo

Re-exports [QChatChannelInfo](../wiki/qchat_def.channel_def.QChatChannelInfo)

___

### QChatChannelRTCAudioInfo

Re-exports [QChatChannelRTCAudioInfo](../wiki/qchat_def.channel_def.QChatChannelRTCAudioInfo)

___

### QChatChannelRTCVideoInfo

Re-exports [QChatChannelRTCVideoInfo](../wiki/qchat_def.channel_def.QChatChannelRTCVideoInfo)

___

### QChatChannelRTCInfo

Re-exports [QChatChannelRTCInfo](../wiki/qchat_def.channel_def.QChatChannelRTCInfo)

___

### QChatChannelCategoryInfo

Re-exports [QChatChannelCategoryInfo](../wiki/qchat_def.channel_def.QChatChannelCategoryInfo)

___

### QChatChannelSubscribeResp

Re-exports [QChatChannelSubscribeResp](../wiki/qchat_def.channel_def.QChatChannelSubscribeResp)

___

### QChatChannelSubscribeAsVisitorResp

Re-exports [QChatChannelSubscribeAsVisitorResp](../wiki/qchat_def.channel_def.QChatChannelSubscribeAsVisitorResp)

___

### QChatChannelQueryUnreadInfoResp

Re-exports [QChatChannelQueryUnreadInfoResp](../wiki/qchat_def.channel_def.QChatChannelQueryUnreadInfoResp)

___

### QChatChannelCreateResp

Re-exports [QChatChannelCreateResp](../wiki/qchat_def.channel_def.QChatChannelCreateResp)

___

### QChatChannelDeleteResp

Re-exports [QChatChannelDeleteResp](../wiki/qchat_def.channel_def#qchatchanneldeleteresp)

___

### QChatChannelUpdateResp

Re-exports [QChatChannelUpdateResp](../wiki/qchat_def.channel_def#qchatchannelupdateresp)

___

### QChatChannelUpdateCategoryInfoResp

Re-exports [QChatChannelUpdateCategoryInfoResp](../wiki/qchat_def.channel_def#qchatchannelupdatecategoryinforesp)

___

### QChatChannelGetChannelsResp

Re-exports [QChatChannelGetChannelsResp](../wiki/qchat_def.channel_def.QChatChannelGetChannelsResp)

___

### QChatChannelGetChannelsPageResp

Re-exports [QChatChannelGetChannelsPageResp](../wiki/qchat_def.channel_def.QChatChannelGetChannelsPageResp)

___

### QChatChannelUnreadResp

Re-exports [QChatChannelUnreadResp](../wiki/qchat_def.channel_def.QChatChannelUnreadResp)

___

### QChatChannelUpdateWhiteBlackRoleResp

Re-exports [QChatChannelUpdateWhiteBlackRoleResp](../wiki/qchat_def.channel_def#qchatchannelupdatewhiteblackroleresp)

___

### QChatChannelUpdateWhiteBlackMembersResp

Re-exports [QChatChannelUpdateWhiteBlackMembersResp](../wiki/qchat_def.channel_def#qchatchannelupdatewhiteblackmembersresp)

___

### QChatChannelGetWhiteBlackRolesPageResp

Re-exports [QChatChannelGetWhiteBlackRolesPageResp](../wiki/qchat_def.channel_def.QChatChannelGetWhiteBlackRolesPageResp)

___

### QChatChannelGetWhiteBlackMembersPageResp

Re-exports [QChatChannelGetWhiteBlackMembersPageResp](../wiki/qchat_def.channel_def.QChatChannelGetWhiteBlackMembersPageResp)

___

### QChatChannelGetExistingWhiteBlackRolesResp

Re-exports [QChatChannelGetExistingWhiteBlackRolesResp](../wiki/qchat_def.channel_def.QChatChannelGetExistingWhiteBlackRolesResp)

___

### QChatChannelGetExistingWhiteBlackMembersResp

Re-exports [QChatChannelGetExistingWhiteBlackMembersResp](../wiki/qchat_def.channel_def.QChatChannelGetExistingWhiteBlackMembersResp)

___

### QChatChannelGetMembersPageResp

Re-exports [QChatChannelGetMembersPageResp](../wiki/qchat_def.channel_def#qchatchannelgetmemberspageresp)

___

### QChatChannelSearchPageResp

Re-exports [QChatChannelSearchPageResp](../wiki/qchat_def.channel_def#qchatchannelsearchpageresp)

___

### QChatChannelMemberSearchResp

Re-exports [QChatChannelMemberSearchResp](../wiki/qchat_def.channel_def#qchatchannelmembersearchresp)

___

### QChatChannelCategoryCreateResp

Re-exports [QChatChannelCategoryCreateResp](../wiki/qchat_def.channel_def.QChatChannelCategoryCreateResp)

___

### QChatChannelCategoryRemoveResp

Re-exports [QChatChannelCategoryRemoveResp](../wiki/qchat_def.channel_def#qchatchannelcategoryremoveresp)

___

### QChatChannelCategoryUpdateResp

Re-exports [QChatChannelCategoryUpdateResp](../wiki/qchat_def.channel_def#qchatchannelcategoryupdateresp)

___

### QChatChannelGetCategoriesByIDResp

Re-exports [QChatChannelGetCategoriesByIDResp](../wiki/qchat_def.channel_def.QChatChannelGetCategoriesByIDResp)

___

### QChatChannelGetCategoriesPageResp

Re-exports [QChatChannelGetCategoriesPageResp](../wiki/qchat_def.channel_def.QChatChannelGetCategoriesPageResp)

___

### QChatChannelGetCategoryChannelsPageResp

Re-exports [QChatChannelGetCategoryChannelsPageResp](../wiki/qchat_def.channel_def#qchatchannelgetcategorychannelspageresp)

___

### QChatChannelCategoryUpdateWhiteBlackRoleResp

Re-exports [QChatChannelCategoryUpdateWhiteBlackRoleResp](../wiki/qchat_def.channel_def#qchatchannelcategoryupdatewhiteblackroleresp)

___

### QChatChannelCategoryGetWhiteBlackRolesPageResp

Re-exports [QChatChannelCategoryGetWhiteBlackRolesPageResp](../wiki/qchat_def.channel_def.QChatChannelCategoryGetWhiteBlackRolesPageResp)

___

### QChatChannelCategoryGetExistingWhiteBlackRolesResp

Re-exports [QChatChannelCategoryGetExistingWhiteBlackRolesResp](../wiki/qchat_def.channel_def.QChatChannelCategoryGetExistingWhiteBlackRolesResp)

___

### QChatChannelCategoryUpdateWhiteBlackMembersResp

Re-exports [QChatChannelCategoryUpdateWhiteBlackMembersResp](../wiki/qchat_def.channel_def#qchatchannelcategoryupdatewhiteblackmembersresp)

___

### QChatChannelCategoryGetWhiteBlackMembersPageResp

Re-exports [QChatChannelCategoryGetWhiteBlackMembersPageResp](../wiki/qchat_def.channel_def.QChatChannelCategoryGetWhiteBlackMembersPageResp)

___

### QChatChannelCategoryGetExistingWhiteBlackMembersResp

Re-exports [QChatChannelCategoryGetExistingWhiteBlackMembersResp](../wiki/qchat_def.channel_def.QChatChannelCategoryGetExistingWhiteBlackMembersResp)

___

### QChatChannelUpdateRTCInfoResp

Re-exports [QChatChannelUpdateRTCInfoResp](../wiki/qchat_def.channel_def#qchatchannelupdatertcinforesp)

___

### QChatChannelGetRTCInfoResp

Re-exports [QChatChannelGetRTCInfoResp](../wiki/qchat_def.channel_def.QChatChannelGetRTCInfoResp)

___

### QChatChannelGetRTCOnlineMembersResp

Re-exports [QChatChannelGetRTCOnlineMembersResp](../wiki/qchat_def.channel_def.QChatChannelGetRTCOnlineMembersResp)

___

### ChannelUnreadCallback

Re-exports [ChannelUnreadCallback](../wiki/qchat_def.channel_def#channelunreadcallback)

___

### ChannelCreateCallback

Re-exports [ChannelCreateCallback](../wiki/qchat_def.channel_def#channelcreatecallback)

___

### ChannelDeleteCallback

Re-exports [ChannelDeleteCallback](../wiki/qchat_def.channel_def#channeldeletecallback)

___

### ChannelUpdateCallback

Re-exports [ChannelUpdateCallback](../wiki/qchat_def.channel_def#channelupdatecallback)

___

### ChannelUpdateCategoryInfoCallback

Re-exports [ChannelUpdateCategoryInfoCallback](../wiki/qchat_def.channel_def#channelupdatecategoryinfocallback)

___

### GetChannelsCallback

Re-exports [GetChannelsCallback](../wiki/qchat_def.channel_def#getchannelscallback)

___

### GetChannelsPageCallback

Re-exports [GetChannelsPageCallback](../wiki/qchat_def.channel_def#getchannelspagecallback)

___

### ChannelGetMembersPageCallback

Re-exports [ChannelGetMembersPageCallback](../wiki/qchat_def.channel_def#channelgetmemberspagecallback)

___

### ChannelQueryUnreadInfoCallback

Re-exports [ChannelQueryUnreadInfoCallback](../wiki/qchat_def.channel_def#channelqueryunreadinfocallback)

___

### ChannelSubscribeCallback

Re-exports [ChannelSubscribeCallback](../wiki/qchat_def.channel_def#channelsubscribecallback)

___

### ChannelSubscribeAsVisitorCallback

Re-exports [ChannelSubscribeAsVisitorCallback](../wiki/qchat_def.channel_def#channelsubscribeasvisitorcallback)

___

### UpdateWhiteBlackRoleCallback

Re-exports [UpdateWhiteBlackRoleCallback](../wiki/qchat_def.channel_def#updatewhiteblackrolecallback)

___

### UpdateWhiteBlackMembersCallback

Re-exports [UpdateWhiteBlackMembersCallback](../wiki/qchat_def.channel_def#updatewhiteblackmemberscallback)

___

### GetWhiteBlackRolesPageCallback

Re-exports [GetWhiteBlackRolesPageCallback](../wiki/qchat_def.channel_def#getwhiteblackrolespagecallback)

___

### GetWhiteBlackMembersPageCallback

Re-exports [GetWhiteBlackMembersPageCallback](../wiki/qchat_def.channel_def#getwhiteblackmemberspagecallback)

___

### GetExistingWhiteBlackRolesCallback

Re-exports [GetExistingWhiteBlackRolesCallback](../wiki/qchat_def.channel_def#getexistingwhiteblackrolescallback)

___

### GetExistingWhiteBlackMembersCallback

Re-exports [GetExistingWhiteBlackMembersCallback](../wiki/qchat_def.channel_def#getexistingwhiteblackmemberscallback)

___

### ChannelSearchPageCallback

Re-exports [ChannelSearchPageCallback](../wiki/qchat_def.channel_def#channelsearchpagecallback)

___

### ChannelMemberSearchCallback

Re-exports [ChannelMemberSearchCallback](../wiki/qchat_def.channel_def#channelmembersearchcallback)

___

### ChannelCategoryCreateCallback

Re-exports [ChannelCategoryCreateCallback](../wiki/qchat_def.channel_def#channelcategorycreatecallback)

___

### ChannelCategoryRemoveCallback

Re-exports [ChannelCategoryRemoveCallback](../wiki/qchat_def.channel_def#channelcategoryremovecallback)

___

### ChannelCategoryUpdateCallback

Re-exports [ChannelCategoryUpdateCallback](../wiki/qchat_def.channel_def#channelcategoryupdatecallback)

___

### ChannelGetCategoriesByIDCallback

Re-exports [ChannelGetCategoriesByIDCallback](../wiki/qchat_def.channel_def#channelgetcategoriesbyidcallback)

___

### ChannelGetCategoriesPageCallback

Re-exports [ChannelGetCategoriesPageCallback](../wiki/qchat_def.channel_def#channelgetcategoriespagecallback)

___

### ChannelGetCategoryChannelsPageCallback

Re-exports [ChannelGetCategoryChannelsPageCallback](../wiki/qchat_def.channel_def#channelgetcategorychannelspagecallback)

___

### ChannelCategoryUpdateWhiteBlackRoleCallback

Re-exports [ChannelCategoryUpdateWhiteBlackRoleCallback](../wiki/qchat_def.channel_def#channelcategoryupdatewhiteblackrolecallback)

___

### ChannelCategoryGetWhiteBlackRolesPageCallback

Re-exports [ChannelCategoryGetWhiteBlackRolesPageCallback](../wiki/qchat_def.channel_def#channelcategorygetwhiteblackrolespagecallback)

___

### ChannelCategoryGetExistingWhiteBlackRolesCallback

Re-exports [ChannelCategoryGetExistingWhiteBlackRolesCallback](../wiki/qchat_def.channel_def#channelcategorygetexistingwhiteblackrolescallback)

___

### ChannelCategoryUpdateWhiteBlackMembersCallback

Re-exports [ChannelCategoryUpdateWhiteBlackMembersCallback](../wiki/qchat_def.channel_def#channelcategoryupdatewhiteblackmemberscallback)

___

### ChannelCategoryGetWhiteBlackMembersPageCallback

Re-exports [ChannelCategoryGetWhiteBlackMembersPageCallback](../wiki/qchat_def.channel_def#channelcategorygetwhiteblackmemberspagecallback)

___

### ChannelCategoryGetExistingWhiteBlackMembersCallback

Re-exports [ChannelCategoryGetExistingWhiteBlackMembersCallback](../wiki/qchat_def.channel_def#channelcategorygetexistingwhiteblackmemberscallback)

___

### ChannelUpdateRTCInfoCallback

Re-exports [ChannelUpdateRTCInfoCallback](../wiki/qchat_def.channel_def#channelupdatertcinfocallback)

___

### ChannelGetRTCInfoCallback

Re-exports [ChannelGetRTCInfoCallback](../wiki/qchat_def.channel_def#channelgetrtcinfocallback)

___

### ChannelGetRTCOnlineMembersCallback

Re-exports [ChannelGetRTCOnlineMembersCallback](../wiki/qchat_def.channel_def#channelgetrtconlinememberscallback)

___

### QChatChannelSubscribeParam

Re-exports [QChatChannelSubscribeParam](../wiki/qchat_def.channel_def.QChatChannelSubscribeParam)

___

### QChatChannelSubscribeAsVisitorParam

Re-exports [QChatChannelSubscribeAsVisitorParam](../wiki/qchat_def.channel_def.QChatChannelSubscribeAsVisitorParam)

___

### QChatChannelQueryUnreadInfoParam

Re-exports [QChatChannelQueryUnreadInfoParam](../wiki/qchat_def.channel_def.QChatChannelQueryUnreadInfoParam)

___

### QChatChannelCreateParam

Re-exports [QChatChannelCreateParam](../wiki/qchat_def.channel_def.QChatChannelCreateParam)

___

### QChatChannelDeleteParam

Re-exports [QChatChannelDeleteParam](../wiki/qchat_def.channel_def.QChatChannelDeleteParam)

___

### QChatChannelUpdateParam

Re-exports [QChatChannelUpdateParam](../wiki/qchat_def.channel_def.QChatChannelUpdateParam)

___

### QChatChannelUpdateCategoryInfoParam

Re-exports [QChatChannelUpdateCategoryInfoParam](../wiki/qchat_def.channel_def.QChatChannelUpdateCategoryInfoParam)

___

### QChatChannelGetChannelsParam

Re-exports [QChatChannelGetChannelsParam](../wiki/qchat_def.channel_def.QChatChannelGetChannelsParam)

___

### QChatChannelGetChannelsPageParam

Re-exports [QChatChannelGetChannelsPageParam](../wiki/qchat_def.channel_def.QChatChannelGetChannelsPageParam)

___

### QChatChannelGetMembersPageParam

Re-exports [QChatChannelGetMembersPageParam](../wiki/qchat_def.channel_def.QChatChannelGetMembersPageParam)

___

### QChatChannelUpdateWhiteBlackRoleParam

Re-exports [QChatChannelUpdateWhiteBlackRoleParam](../wiki/qchat_def.channel_def.QChatChannelUpdateWhiteBlackRoleParam)

___

### QChatChannelUpdateWhiteBlackMembersParam

Re-exports [QChatChannelUpdateWhiteBlackMembersParam](../wiki/qchat_def.channel_def.QChatChannelUpdateWhiteBlackMembersParam)

___

### QChatChannelGetWhiteBlackRolesPageParam

Re-exports [QChatChannelGetWhiteBlackRolesPageParam](../wiki/qchat_def.channel_def.QChatChannelGetWhiteBlackRolesPageParam)

___

### QChatChannelGetWhiteBlackMembersPageParam

Re-exports [QChatChannelGetWhiteBlackMembersPageParam](../wiki/qchat_def.channel_def.QChatChannelGetWhiteBlackMembersPageParam)

___

### QChatChannelGetExistingWhiteBlackRolesParam

Re-exports [QChatChannelGetExistingWhiteBlackRolesParam](../wiki/qchat_def.channel_def.QChatChannelGetExistingWhiteBlackRolesParam)

___

### QChatChannelGetExistingWhiteBlackMembersParam

Re-exports [QChatChannelGetExistingWhiteBlackMembersParam](../wiki/qchat_def.channel_def.QChatChannelGetExistingWhiteBlackMembersParam)

___

### QChatChannelSearchPageParam

Re-exports [QChatChannelSearchPageParam](../wiki/qchat_def.channel_def.QChatChannelSearchPageParam)

___

### QChatChannelMemberSearchParam

Re-exports [QChatChannelMemberSearchParam](../wiki/qchat_def.channel_def.QChatChannelMemberSearchParam)

___

### QChatChannelCategoryCreateParam

Re-exports [QChatChannelCategoryCreateParam](../wiki/qchat_def.channel_def.QChatChannelCategoryCreateParam)

___

### QChatChannelCategoryRemoveParam

Re-exports [QChatChannelCategoryRemoveParam](../wiki/qchat_def.channel_def.QChatChannelCategoryRemoveParam)

___

### QChatChannelCategoryUpdateParam

Re-exports [QChatChannelCategoryUpdateParam](../wiki/qchat_def.channel_def.QChatChannelCategoryUpdateParam)

___

### QChatChannelGetCategoriesByIDParam

Re-exports [QChatChannelGetCategoriesByIDParam](../wiki/qchat_def.channel_def.QChatChannelGetCategoriesByIDParam)

___

### QChatChannelGetCategoriesPageParam

Re-exports [QChatChannelGetCategoriesPageParam](../wiki/qchat_def.channel_def.QChatChannelGetCategoriesPageParam)

___

### QChatChannelGetCategoryChannelsPageParam

Re-exports [QChatChannelGetCategoryChannelsPageParam](../wiki/qchat_def.channel_def.QChatChannelGetCategoryChannelsPageParam)

___

### QChatChannelCategoryUpdateWhiteBlackRoleParam

Re-exports [QChatChannelCategoryUpdateWhiteBlackRoleParam](../wiki/qchat_def.channel_def.QChatChannelCategoryUpdateWhiteBlackRoleParam)

___

### QChatChannelCategoryGetWhiteBlackRolesPageParam

Re-exports [QChatChannelCategoryGetWhiteBlackRolesPageParam](../wiki/qchat_def.channel_def.QChatChannelCategoryGetWhiteBlackRolesPageParam)

___

### QChatChannelCategoryGetExistingWhiteBlackRolesParam

Re-exports [QChatChannelCategoryGetExistingWhiteBlackRolesParam](../wiki/qchat_def.channel_def.QChatChannelCategoryGetExistingWhiteBlackRolesParam)

___

### QChatChannelCategoryUpdateWhiteBlackMembersParam

Re-exports [QChatChannelCategoryUpdateWhiteBlackMembersParam](../wiki/qchat_def.channel_def.QChatChannelCategoryUpdateWhiteBlackMembersParam)

___

### QChatChannelCategoryGetWhiteBlackMembersPageParam

Re-exports [QChatChannelCategoryGetWhiteBlackMembersPageParam](../wiki/qchat_def.channel_def.QChatChannelCategoryGetWhiteBlackMembersPageParam)

___

### QChatChannelCategoryGetExistingWhiteBlackMembersParam

Re-exports [QChatChannelCategoryGetExistingWhiteBlackMembersParam](../wiki/qchat_def.channel_def.QChatChannelCategoryGetExistingWhiteBlackMembersParam)

___

### QChatChannelUpdateRTCInfoParam

Re-exports [QChatChannelUpdateRTCInfoParam](../wiki/qchat_def.channel_def.QChatChannelUpdateRTCInfoParam)

___

### QChatChannelGetRTCInfoParam

Re-exports [QChatChannelGetRTCInfoParam](../wiki/qchat_def.channel_def.QChatChannelGetRTCInfoParam)

___

### QChatChannelGetRTCOnlineMembersParam

Re-exports [QChatChannelGetRTCOnlineMembersParam](../wiki/qchat_def.channel_def.QChatChannelGetRTCOnlineMembersParam)

___

### QChatCustomTokenResp

Re-exports [QChatCustomTokenResp](../wiki/qchat_def.instance_def.QChatCustomTokenResp)

___

### QChatLoginClientInfo

Re-exports [QChatLoginClientInfo](../wiki/qchat_def.instance_def.QChatLoginClientInfo)

___

### QChatKickedResp

Re-exports [QChatKickedResp](../wiki/qchat_def.instance_def.QChatKickedResp)

___

### QChatLoginStatusResp

Re-exports [QChatLoginStatusResp](../wiki/qchat_def.instance_def.QChatLoginStatusResp)

___

### QChatMultispotLoginResp

Re-exports [QChatMultispotLoginResp](../wiki/qchat_def.instance_def.QChatMultispotLoginResp)

___

### QChatLoginResp

Re-exports [QChatLoginResp](../wiki/qchat_def.instance_def.QChatLoginResp)

___

### QChatLogoutResp

Re-exports [QChatLogoutResp](../wiki/qchat_def.instance_def.QChatLogoutResp)

___

### QChatKickResp

Re-exports [QChatKickResp](../wiki/qchat_def.instance_def.QChatKickResp)

___

### QChatSDKLogResp

Re-exports [QChatSDKLogResp](../wiki/qchat_def.instance_def.QChatSDKLogResp)

___

### QChatGetRTCTokenResp

Re-exports [QChatGetRTCTokenResp](../wiki/qchat_def.instance_def.QChatGetRTCTokenResp)

___

### CustomTokenCallback

Re-exports [CustomTokenCallback](../wiki/qchat_def.instance_def#customtokencallback)

___

### KickedCallback

Re-exports [KickedCallback](../wiki/qchat_def.instance_def#kickedcallback)

___

### LoginStatusCallback

Re-exports [LoginStatusCallback](../wiki/qchat_def.instance_def#loginstatuscallback)

___

### MultispotLoginCallback

Re-exports [MultispotLoginCallback](../wiki/qchat_def.instance_def#multispotlogincallback)

___

### SDKLogCallback

Re-exports [SDKLogCallback](../wiki/qchat_def.instance_def#sdklogcallback)

___

### QChatLoginCallback

Re-exports [QChatLoginCallback](../wiki/qchat_def.instance_def#qchatlogincallback)

___

### QChatLogoutCallback

Re-exports [QChatLogoutCallback](../wiki/qchat_def.instance_def#qchatlogoutcallback)

___

### KickCallback

Re-exports [KickCallback](../wiki/qchat_def.instance_def#kickcallback)

___

### GetRTCTokenCallback

Re-exports [GetRTCTokenCallback](../wiki/qchat_def.instance_def#getrtctokencallback)

___

### QChatEncryptionConfiguration

Re-exports [QChatEncryptionConfiguration](../wiki/qchat_def.instance_def.QChatEncryptionConfiguration)

___

### QChatFCSConfiguration

Re-exports [QChatFCSConfiguration](../wiki/qchat_def.instance_def.QChatFCSConfiguration)

___

### QChatMessageCacheConfiguration

Re-exports [QChatMessageCacheConfiguration](../wiki/qchat_def.instance_def.QChatMessageCacheConfiguration)

___

### QChatInitParam

Re-exports [QChatInitParam](../wiki/qchat_def.instance_def.QChatInitParam)

___

### QChatCleanupParam

Re-exports [QChatCleanupParam](../wiki/qchat_def.instance_def.QChatCleanupParam)

___

### QChatLoginParam

Re-exports [QChatLoginParam](../wiki/qchat_def.instance_def.QChatLoginParam)

___

### QChatLogoutParam

Re-exports [QChatLogoutParam](../wiki/qchat_def.instance_def.QChatLogoutParam)

___

### QChatKickParam

Re-exports [QChatKickParam](../wiki/qchat_def.instance_def.QChatKickParam)

___

### QChatGetRTCTokenParam

Re-exports [QChatGetRTCTokenParam](../wiki/qchat_def.instance_def.QChatGetRTCTokenParam)

___

### QChatMessageUpdateInfo

Re-exports [QChatMessageUpdateInfo](../wiki/qchat_def.message_def.QChatMessageUpdateInfo)

___

### QChatMessageAntiSpamInfo

Re-exports [QChatMessageAntiSpamInfo](../wiki/qchat_def.message_def.QChatMessageAntiSpamInfo)

___

### QChatMessageThreadInfo

Re-exports [QChatMessageThreadInfo](../wiki/qchat_def.message_def.QChatMessageThreadInfo)

___

### QChatMessageSend

Re-exports [QChatMessageSend](../wiki/qchat_def.message_def.QChatMessageSend)

___

### QChatMessageUpdateContent

Re-exports [QChatMessageUpdateContent](../wiki/qchat_def.message_def.QChatMessageUpdateContent)

___

### QChatMessageUpdateOpeInfo

Re-exports [QChatMessageUpdateOpeInfo](../wiki/qchat_def.message_def.QChatMessageUpdateOpeInfo)

___

### QChatMessage

Re-exports [QChatMessage](../wiki/qchat_def.message_def.QChatMessage)

___

### QChatRecvMsgResp

Re-exports [QChatRecvMsgResp](../wiki/qchat_def.message_def.QChatRecvMsgResp)

___

### QChatMsgUpdatedResp

Re-exports [QChatMsgUpdatedResp](../wiki/qchat_def.message_def.QChatMsgUpdatedResp)

___

### QChatSendMessageResp

Re-exports [QChatSendMessageResp](../wiki/qchat_def.message_def.QChatSendMessageResp)

___

### QChatReplyMessageResp

Re-exports [QChatReplyMessageResp](../wiki/qchat_def.message_def.QChatReplyMessageResp)

___

### QChatUpdateMessageResp

Re-exports [QChatUpdateMessageResp](../wiki/qchat_def.message_def.QChatUpdateMessageResp)

___

### QChatGetMessagesResp

Re-exports [QChatGetMessagesResp](../wiki/qchat_def.message_def.QChatGetMessagesResp)

___

### QChatGetLastMessagesResp

Re-exports [QChatGetLastMessagesResp](../wiki/qchat_def.message_def.QChatGetLastMessagesResp)

___

### QChatGetMessagesCacheResp

Re-exports [QChatGetMessagesCacheResp](../wiki/qchat_def.message_def.QChatGetMessagesCacheResp)

___

### QChatGetMessageHistoryByIdsResp

Re-exports [QChatGetMessageHistoryByIdsResp](../wiki/qchat_def.message_def.QChatGetMessageHistoryByIdsResp)

___

### QChatGetReferMessagesResp

Re-exports [QChatGetReferMessagesResp](../wiki/qchat_def.message_def.QChatGetReferMessagesResp)

___

### QChatMarkMessageReadResp

Re-exports [QChatMarkMessageReadResp](../wiki/qchat_def.message_def.QChatMarkMessageReadResp)

___

### NIMQChatThreadMessageMetaInfo

Re-exports [NIMQChatThreadMessageMetaInfo](../wiki/qchat_def.message_def.NIMQChatThreadMessageMetaInfo)

___

### QChatGetThreadMessagesResp

Re-exports [QChatGetThreadMessagesResp](../wiki/qchat_def.message_def.QChatGetThreadMessagesResp)

___

### QChatGetThreadRootMessagesMetaResp

Re-exports [QChatGetThreadRootMessagesMetaResp](../wiki/qchat_def.message_def.QChatGetThreadRootMessagesMetaResp)

___

### QChatAddQuickCommentResp

Re-exports [QChatAddQuickCommentResp](../wiki/qchat_def.message_def.QChatAddQuickCommentResp)

___

### QChatRemoveQuickCommentResp

Re-exports [QChatRemoveQuickCommentResp](../wiki/qchat_def.message_def.QChatRemoveQuickCommentResp)

___

### QChatQuickCommentDetail

Re-exports [QChatQuickCommentDetail](../wiki/qchat_def.message_def.QChatQuickCommentDetail)

___

### QChatQuickCommentInfo

Re-exports [QChatQuickCommentInfo](../wiki/qchat_def.message_def.QChatQuickCommentInfo)

___

### QChatGetQuickCommentsResp

Re-exports [QChatGetQuickCommentsResp](../wiki/qchat_def.message_def.QChatGetQuickCommentsResp)

___

### QChatMessageSearchPageResp

Re-exports [QChatMessageSearchPageResp](../wiki/qchat_def.message_def.QChatMessageSearchPageResp)

___

### QChatGetMentionedMeMessagesResp

Re-exports [QChatGetMentionedMeMessagesResp](../wiki/qchat_def.message_def.QChatGetMentionedMeMessagesResp)

___

### QChatAreMentionedMeMessagesResp

Re-exports [QChatAreMentionedMeMessagesResp](../wiki/qchat_def.message_def.QChatAreMentionedMeMessagesResp)

___

### RecvMsgCallback

Re-exports [RecvMsgCallback](../wiki/qchat_def.message_def#recvmsgcallback)

___

### SendMsgCallback

Re-exports [SendMsgCallback](../wiki/qchat_def.message_def#sendmsgcallback)

___

### UpdateMsgCallback

Re-exports [UpdateMsgCallback](../wiki/qchat_def.message_def#updatemsgcallback)

___

### MsgUpdatedCallback

Re-exports [MsgUpdatedCallback](../wiki/qchat_def.message_def#msgupdatedcallback)

___

### GetMessagesCallback

Re-exports [GetMessagesCallback](../wiki/qchat_def.message_def#getmessagescallback)

___

### GetLastMessagesCallback

Re-exports [GetLastMessagesCallback](../wiki/qchat_def.message_def#getlastmessagescallback)

___

### GetMessagesCacheCallback

Re-exports [GetMessagesCacheCallback](../wiki/qchat_def.message_def#getmessagescachecallback)

___

### MarkMessageReadCallback

Re-exports [MarkMessageReadCallback](../wiki/qchat_def.message_def#markmessagereadcallback)

___

### ReplyMessageCallback

Re-exports [ReplyMessageCallback](../wiki/qchat_def.message_def#replymessagecallback)

___

### GetMessageHistoryByIdsCallback

Re-exports [GetMessageHistoryByIdsCallback](../wiki/qchat_def.message_def#getmessagehistorybyidscallback)

___

### GetReferMessagesCallback

Re-exports [GetReferMessagesCallback](../wiki/qchat_def.message_def#getrefermessagescallback)

___

### GetThreadMessagesCallback

Re-exports [GetThreadMessagesCallback](../wiki/qchat_def.message_def#getthreadmessagescallback)

___

### GetThreadRootMessagesMetaCallback

Re-exports [GetThreadRootMessagesMetaCallback](../wiki/qchat_def.message_def#getthreadrootmessagesmetacallback)

___

### QuickCommentCallback

Re-exports [QuickCommentCallback](../wiki/qchat_def.message_def#quickcommentcallback)

___

### GetQuickCommentsCallback

Re-exports [GetQuickCommentsCallback](../wiki/qchat_def.message_def#getquickcommentscallback)

___

### MessageSearchPageCallback

Re-exports [MessageSearchPageCallback](../wiki/qchat_def.message_def#messagesearchpagecallback)

___

### GetMentionedMeMessagesCallback

Re-exports [GetMentionedMeMessagesCallback](../wiki/qchat_def.message_def#getmentionedmemessagescallback)

___

### AreMentionedMeMessagesCallback

Re-exports [AreMentionedMeMessagesCallback](../wiki/qchat_def.message_def#arementionedmemessagescallback)

___

### QChatSendMessageParam

Re-exports [QChatSendMessageParam](../wiki/qchat_def.message_def.QChatSendMessageParam)

___

### QChatUpdateMessageParam

Re-exports [QChatUpdateMessageParam](../wiki/qchat_def.message_def.QChatUpdateMessageParam)

___

### QChatRevokeMessageParam

Re-exports [QChatRevokeMessageParam](../wiki/qchat_def.message_def.QChatRevokeMessageParam)

___

### QChatDeleteMessageParam

Re-exports [QChatDeleteMessageParam](../wiki/qchat_def.message_def.QChatDeleteMessageParam)

___

### QChatGetMessagesParam

Re-exports [QChatGetMessagesParam](../wiki/qchat_def.message_def.QChatGetMessagesParam)

___

### QChatGetLastMessagesParam

Re-exports [QChatGetLastMessagesParam](../wiki/qchat_def.message_def.QChatGetLastMessagesParam)

___

### QChatGetMessagesCacheParam

Re-exports [QChatGetMessagesCacheParam](../wiki/qchat_def.message_def.QChatGetMessagesCacheParam)

___

### QChatMarkMessageReadParam

Re-exports [QChatMarkMessageReadParam](../wiki/qchat_def.message_def.QChatMarkMessageReadParam)

___

### QChatReplyMessageParam

Re-exports [QChatReplyMessageParam](../wiki/qchat_def.message_def.QChatReplyMessageParam)

___

### NIMQChatGetMessageColumns

Re-exports [NIMQChatGetMessageColumns](../wiki/qchat_def.message_def.NIMQChatGetMessageColumns)

___

### QChatGetMessageHistoryByIdsParam

Re-exports [QChatGetMessageHistoryByIdsParam](../wiki/qchat_def.message_def.QChatGetMessageHistoryByIdsParam)

___

### QChatGetReferMessagesParam

Re-exports [QChatGetReferMessagesParam](../wiki/qchat_def.message_def.QChatGetReferMessagesParam)

___

### QChatGetThreadMessagesParam

Re-exports [QChatGetThreadMessagesParam](../wiki/qchat_def.message_def.QChatGetThreadMessagesParam)

___

### QChatGetMentionedMeMessagesParam

Re-exports [QChatGetMentionedMeMessagesParam](../wiki/qchat_def.message_def.QChatGetMentionedMeMessagesParam)

___

### QChatAreMentionedMeMessagesParam

Re-exports [QChatAreMentionedMeMessagesParam](../wiki/qchat_def.message_def.QChatAreMentionedMeMessagesParam)

___

### QChatAddQuickCommentParam

Re-exports [QChatAddQuickCommentParam](../wiki/qchat_def.message_def.QChatAddQuickCommentParam)

___

### QChatRemoveQuickCommentParam

Re-exports [QChatRemoveQuickCommentParam](../wiki/qchat_def.message_def.QChatRemoveQuickCommentParam)

___

### QChatGetThreadRootMessagesMetaParam

Re-exports [QChatGetThreadRootMessagesMetaParam](../wiki/qchat_def.message_def.QChatGetThreadRootMessagesMetaParam)

___

### QChatGetQuickCommentsParam

Re-exports [QChatGetQuickCommentsParam](../wiki/qchat_def.message_def.QChatGetQuickCommentsParam)

___

### QChatMessageSearchPageParam

Re-exports [QChatMessageSearchPageParam](../wiki/qchat_def.message_def.QChatMessageSearchPageParam)

___

### QChatCreateServerRoleResp

Re-exports [QChatCreateServerRoleResp](../wiki/qchat_def.role_def.QChatCreateServerRoleResp)

___

### QChatUpdateServerRoleResp

Re-exports [QChatUpdateServerRoleResp](../wiki/qchat_def.role_def.QChatUpdateServerRoleResp)

___

### QChatDeleteServerRoleResp

Re-exports [QChatDeleteServerRoleResp](../wiki/qchat_def.role_def.QChatDeleteServerRoleResp)

___

### QChatGetServerRolesResp

Re-exports [QChatGetServerRolesResp](../wiki/qchat_def.role_def.QChatGetServerRolesResp)

___

### QChatUpdateServerRolePrioritiesResp

Re-exports [QChatUpdateServerRolePrioritiesResp](../wiki/qchat_def.role_def.QChatUpdateServerRolePrioritiesResp)

___

### QChatGetMembersFromServerRoleResp

Re-exports [QChatGetMembersFromServerRoleResp](../wiki/qchat_def.role_def.QChatGetMembersFromServerRoleResp)

___

### QChatAddMembersToServerRoleResp

Re-exports [QChatAddMembersToServerRoleResp](../wiki/qchat_def.role_def.QChatAddMembersToServerRoleResp)

___

### QChatRemoveMembersFromServerRoleResp

Re-exports [QChatRemoveMembersFromServerRoleResp](../wiki/qchat_def.role_def.QChatRemoveMembersFromServerRoleResp)

___

### QChatAddChannelRoleResp

Re-exports [QChatAddChannelRoleResp](../wiki/qchat_def.role_def.QChatAddChannelRoleResp)

___

### QChatUpdateChannelRoleResp

Re-exports [QChatUpdateChannelRoleResp](../wiki/qchat_def.role_def.QChatUpdateChannelRoleResp)

___

### QChatRemoveChannelRoleResp

Re-exports [QChatRemoveChannelRoleResp](../wiki/qchat_def.role_def.QChatRemoveChannelRoleResp)

___

### QChatAddChannelCategoryRoleResp

Re-exports [QChatAddChannelCategoryRoleResp](../wiki/qchat_def.role_def.QChatAddChannelCategoryRoleResp)

___

### QChatUpdateChannelCategoryRoleResp

Re-exports [QChatUpdateChannelCategoryRoleResp](../wiki/qchat_def.role_def.QChatUpdateChannelCategoryRoleResp)

___

### QChatRemoveChannelCategoryRoleResp

Re-exports [QChatRemoveChannelCategoryRoleResp](../wiki/qchat_def.role_def.QChatRemoveChannelCategoryRoleResp)

___

### QChatGetChannelRolesResp

Re-exports [QChatGetChannelRolesResp](../wiki/qchat_def.role_def.QChatGetChannelRolesResp)

___

### QChatGetChannelCategoryRolesPageResp

Re-exports [QChatGetChannelCategoryRolesPageResp](../wiki/qchat_def.role_def.QChatGetChannelCategoryRolesPageResp)

___

### QChatAddMemberRoleResp

Re-exports [QChatAddMemberRoleResp](../wiki/qchat_def.role_def.QChatAddMemberRoleResp)

___

### QChatUpdateMemberRoleResp

Re-exports [QChatUpdateMemberRoleResp](../wiki/qchat_def.role_def.QChatUpdateMemberRoleResp)

___

### QChatRemoveMemberRoleResp

Re-exports [QChatRemoveMemberRoleResp](../wiki/qchat_def.role_def.QChatRemoveMemberRoleResp)

___

### QChatAddChannelCategoryMemberRoleResp

Re-exports [QChatAddChannelCategoryMemberRoleResp](../wiki/qchat_def.role_def.QChatAddChannelCategoryMemberRoleResp)

___

### QChatUpdateChannelCategoryMemberRoleResp

Re-exports [QChatUpdateChannelCategoryMemberRoleResp](../wiki/qchat_def.role_def.QChatUpdateChannelCategoryMemberRoleResp)

___

### QChatRemoveChannelCategoryMemberRoleResp

Re-exports [QChatRemoveChannelCategoryMemberRoleResp](../wiki/qchat_def.role_def.QChatRemoveChannelCategoryMemberRoleResp)

___

### QChatGetMemberRolesResp

Re-exports [QChatGetMemberRolesResp](../wiki/qchat_def.role_def.QChatGetMemberRolesResp)

___

### QChatGetChannelCategoryMemberRolesPageResp

Re-exports [QChatGetChannelCategoryMemberRolesPageResp](../wiki/qchat_def.role_def.QChatGetChannelCategoryMemberRolesPageResp)

___

### QChatGetRolesByAccidResp

Re-exports [QChatGetRolesByAccidResp](../wiki/qchat_def.role_def.QChatGetRolesByAccidResp)

___

### QChatGetExistingServerRolesByAccidsResp

Re-exports [QChatGetExistingServerRolesByAccidsResp](../wiki/qchat_def.role_def.QChatGetExistingServerRolesByAccidsResp)

___

### QChatGetExistingChannelRolesByServerRoleIdsResp

Re-exports [QChatGetExistingChannelRolesByServerRoleIdsResp](../wiki/qchat_def.role_def.QChatGetExistingChannelRolesByServerRoleIdsResp)

___

### QChatGetExistingAccidsOfMemberRolesResp

Re-exports [QChatGetExistingAccidsOfMemberRolesResp](../wiki/qchat_def.role_def.QChatGetExistingAccidsOfMemberRolesResp)

___

### QChatGetExistingAccidsInServerRoleResp

Re-exports [QChatGetExistingAccidsInServerRoleResp](../wiki/qchat_def.role_def.QChatGetExistingAccidsInServerRoleResp)

___

### QChatCheckPermissionResp

Re-exports [QChatCheckPermissionResp](../wiki/qchat_def.role_def.QChatCheckPermissionResp)

___

### QChatCheckPermissionsResp

Re-exports [QChatCheckPermissionsResp](../wiki/qchat_def.role_def.QChatCheckPermissionsResp)

___

### QChatCreateServerRoleCallback

Re-exports [QChatCreateServerRoleCallback](../wiki/qchat_def.role_def#qchatcreateserverrolecallback)

___

### QChatUpdateServerRoleCallback

Re-exports [QChatUpdateServerRoleCallback](../wiki/qchat_def.role_def#qchatupdateserverrolecallback)

___

### QChatBatchUpdateServerRolePrioritiesCallback

Re-exports [QChatBatchUpdateServerRolePrioritiesCallback](../wiki/qchat_def.role_def#qchatbatchupdateserverroleprioritiescallback)

___

### QChatDeleteServerRoleCallback

Re-exports [QChatDeleteServerRoleCallback](../wiki/qchat_def.role_def#qchatdeleteserverrolecallback)

___

### QChatGetServerRolesCallback

Re-exports [QChatGetServerRolesCallback](../wiki/qchat_def.role_def#qchatgetserverrolescallback)

___

### QChatAddMembersToServerRoleCallback

Re-exports [QChatAddMembersToServerRoleCallback](../wiki/qchat_def.role_def#qchataddmemberstoserverrolecallback)

___

### QChatRemoveMembersFromServerRoleCallback

Re-exports [QChatRemoveMembersFromServerRoleCallback](../wiki/qchat_def.role_def#qchatremovemembersfromserverrolecallback)

___

### QChatGetMembersFromServerRoleCallback

Re-exports [QChatGetMembersFromServerRoleCallback](../wiki/qchat_def.role_def#qchatgetmembersfromserverrolecallback)

___

### QChatAddChannelRoleCallback

Re-exports [QChatAddChannelRoleCallback](../wiki/qchat_def.role_def#qchataddchannelrolecallback)

___

### QChatUpdateChannelRoleCallback

Re-exports [QChatUpdateChannelRoleCallback](../wiki/qchat_def.role_def#qchatupdatechannelrolecallback)

___

### QChatRemoveChannelRoleCallback

Re-exports [QChatRemoveChannelRoleCallback](../wiki/qchat_def.role_def#qchatremovechannelrolecallback)

___

### QChatGetChannelRolesCallback

Re-exports [QChatGetChannelRolesCallback](../wiki/qchat_def.role_def#qchatgetchannelrolescallback)

___

### QChatAddMemberRoleCallback

Re-exports [QChatAddMemberRoleCallback](../wiki/qchat_def.role_def#qchataddmemberrolecallback)

___

### QChatUpdateMemberRoleCallback

Re-exports [QChatUpdateMemberRoleCallback](../wiki/qchat_def.role_def#qchatupdatememberrolecallback)

___

### QChatRemoveMemberRoleCallback

Re-exports [QChatRemoveMemberRoleCallback](../wiki/qchat_def.role_def#qchatremovememberrolecallback)

___

### QChatGetMemberRoleInChannelCallback

Re-exports [QChatGetMemberRoleInChannelCallback](../wiki/qchat_def.role_def#qchatgetmemberroleinchannelcallback)

___

### QChatGetRolesByMemberIdCallback

Re-exports [QChatGetRolesByMemberIdCallback](../wiki/qchat_def.role_def#qchatgetrolesbymemberidcallback)

___

### QChatGetRolesByMemberIdsCallback

Re-exports [QChatGetRolesByMemberIdsCallback](../wiki/qchat_def.role_def#qchatgetrolesbymemberidscallback)

___

### QChatGetExistingRolesInChannelCallback

Re-exports [QChatGetExistingRolesInChannelCallback](../wiki/qchat_def.role_def#qchatgetexistingrolesinchannelcallback)

___

### QChatGetExistingAccidsOfMemberRolesCallback

Re-exports [QChatGetExistingAccidsOfMemberRolesCallback](../wiki/qchat_def.role_def#qchatgetexistingaccidsofmemberrolescallback)

___

### QChatGetExistingAccidsInServerRoleCallback

Re-exports [QChatGetExistingAccidsInServerRoleCallback](../wiki/qchat_def.role_def#qchatgetexistingaccidsinserverrolecallback)

___

### QChatCheckPermissionCallback

Re-exports [QChatCheckPermissionCallback](../wiki/qchat_def.role_def#qchatcheckpermissioncallback)

___

### QChatCheckPermissionsCallback

Re-exports [QChatCheckPermissionsCallback](../wiki/qchat_def.role_def#qchatcheckpermissionscallback)

___

### QChatAddChannelCategoryRoleCallback

Re-exports [QChatAddChannelCategoryRoleCallback](../wiki/qchat_def.role_def#qchataddchannelcategoryrolecallback)

___

### QChatUpdateChannelCategoryRoleCallback

Re-exports [QChatUpdateChannelCategoryRoleCallback](../wiki/qchat_def.role_def#qchatupdatechannelcategoryrolecallback)

___

### QChatRemoveChannelCategoryRoleCallback

Re-exports [QChatRemoveChannelCategoryRoleCallback](../wiki/qchat_def.role_def#qchatremovechannelcategoryrolecallback)

___

### QChatGetChannelCategoryRolesPageCallback

Re-exports [QChatGetChannelCategoryRolesPageCallback](../wiki/qchat_def.role_def#qchatgetchannelcategoryrolespagecallback)

___

### QChatAddChannelCategoryMemberRoleCallback

Re-exports [QChatAddChannelCategoryMemberRoleCallback](../wiki/qchat_def.role_def#qchataddchannelcategorymemberrolecallback)

___

### QChatUpdateChannelCategoryMemberRoleCallback

Re-exports [QChatUpdateChannelCategoryMemberRoleCallback](../wiki/qchat_def.role_def#qchatupdatechannelcategorymemberrolecallback)

___

### QChatRemoveChannelCategoryMemberRoleCallback

Re-exports [QChatRemoveChannelCategoryMemberRoleCallback](../wiki/qchat_def.role_def#qchatremovechannelcategorymemberrolecallback)

___

### QChatGetChannelCategoryMemberRolesPageCallback

Re-exports [QChatGetChannelCategoryMemberRolesPageCallback](../wiki/qchat_def.role_def#qchatgetchannelcategorymemberrolespagecallback)

___

### QChatCreateServerRoleParam

Re-exports [QChatCreateServerRoleParam](../wiki/qchat_def.role_def.QChatCreateServerRoleParam)

___

### QChatUpdateServerRoleParam

Re-exports [QChatUpdateServerRoleParam](../wiki/qchat_def.role_def.QChatUpdateServerRoleParam)

___

### QChatUpdateServerRolePrioritiesParam

Re-exports [QChatUpdateServerRolePrioritiesParam](../wiki/qchat_def.role_def.QChatUpdateServerRolePrioritiesParam)

___

### QChatDeleteServerRoleParam

Re-exports [QChatDeleteServerRoleParam](../wiki/qchat_def.role_def.QChatDeleteServerRoleParam)

___

### QChatGetServerRolesParam

Re-exports [QChatGetServerRolesParam](../wiki/qchat_def.role_def.QChatGetServerRolesParam)

___

### QChatAddMembersToServerRoleParam

Re-exports [QChatAddMembersToServerRoleParam](../wiki/qchat_def.role_def.QChatAddMembersToServerRoleParam)

___

### QChatRemoveMembersFromServerRoleParam

Re-exports [QChatRemoveMembersFromServerRoleParam](../wiki/qchat_def.role_def.QChatRemoveMembersFromServerRoleParam)

___

### QChatGetMembersFromServerRoleParam

Re-exports [QChatGetMembersFromServerRoleParam](../wiki/qchat_def.role_def.QChatGetMembersFromServerRoleParam)

___

### QChatAddChannelRoleParam

Re-exports [QChatAddChannelRoleParam](../wiki/qchat_def.role_def.QChatAddChannelRoleParam)

___

### QChatUpdateChannelRoleParam

Re-exports [QChatUpdateChannelRoleParam](../wiki/qchat_def.role_def.QChatUpdateChannelRoleParam)

___

### QChatRemoveChannelRoleParam

Re-exports [QChatRemoveChannelRoleParam](../wiki/qchat_def.role_def.QChatRemoveChannelRoleParam)

___

### QChatGetChannelRolesParam

Re-exports [QChatGetChannelRolesParam](../wiki/qchat_def.role_def.QChatGetChannelRolesParam)

___

### QChatAddMemberRoleParam

Re-exports [QChatAddMemberRoleParam](../wiki/qchat_def.role_def.QChatAddMemberRoleParam)

___

### QChatUpdateMemberRoleParam

Re-exports [QChatUpdateMemberRoleParam](../wiki/qchat_def.role_def.QChatUpdateMemberRoleParam)

___

### QChatRemoveMemberRoleParam

Re-exports [QChatRemoveMemberRoleParam](../wiki/qchat_def.role_def.QChatRemoveMemberRoleParam)

___

### QChatGetMemberRolesParam

Re-exports [QChatGetMemberRolesParam](../wiki/qchat_def.role_def.QChatGetMemberRolesParam)

___

### QChatGetRolesByAccidParam

Re-exports [QChatGetRolesByAccidParam](../wiki/qchat_def.role_def.QChatGetRolesByAccidParam)

___

### QChatGetExistingServerRolesByAccidsParam

Re-exports [QChatGetExistingServerRolesByAccidsParam](../wiki/qchat_def.role_def.QChatGetExistingServerRolesByAccidsParam)

___

### QChatGetExistingChannelRolesByServerRoleIdsParam

Re-exports [QChatGetExistingChannelRolesByServerRoleIdsParam](../wiki/qchat_def.role_def.QChatGetExistingChannelRolesByServerRoleIdsParam)

___

### QChatGetExistingAccidsOfMemberRolesParam

Re-exports [QChatGetExistingAccidsOfMemberRolesParam](../wiki/qchat_def.role_def.QChatGetExistingAccidsOfMemberRolesParam)

___

### QChatGetExistingAccidsInServerRoleParam

Re-exports [QChatGetExistingAccidsInServerRoleParam](../wiki/qchat_def.role_def.QChatGetExistingAccidsInServerRoleParam)

___

### QChatCheckPermissionParam

Re-exports [QChatCheckPermissionParam](../wiki/qchat_def.role_def.QChatCheckPermissionParam)

___

### QChatCheckPermissionsParam

Re-exports [QChatCheckPermissionsParam](../wiki/qchat_def.role_def.QChatCheckPermissionsParam)

___

### QChatAddChannelCategoryRoleParam

Re-exports [QChatAddChannelCategoryRoleParam](../wiki/qchat_def.role_def.QChatAddChannelCategoryRoleParam)

___

### QChatUpdateChannelCategoryRoleParam

Re-exports [QChatUpdateChannelCategoryRoleParam](../wiki/qchat_def.role_def.QChatUpdateChannelCategoryRoleParam)

___

### QChatRemoveChannelCategoryRoleParam

Re-exports [QChatRemoveChannelCategoryRoleParam](../wiki/qchat_def.role_def.QChatRemoveChannelCategoryRoleParam)

___

### QChatGetChannelCategoryRolesPageParam

Re-exports [QChatGetChannelCategoryRolesPageParam](../wiki/qchat_def.role_def.QChatGetChannelCategoryRolesPageParam)

___

### QChatAddChannelCategoryMemberRoleParam

Re-exports [QChatAddChannelCategoryMemberRoleParam](../wiki/qchat_def.role_def.QChatAddChannelCategoryMemberRoleParam)

___

### QChatUpdateChannelCategoryMemberRoleParam

Re-exports [QChatUpdateChannelCategoryMemberRoleParam](../wiki/qchat_def.role_def.QChatUpdateChannelCategoryMemberRoleParam)

___

### QChatRemoveChannelCategoryMemberRoleParam

Re-exports [QChatRemoveChannelCategoryMemberRoleParam](../wiki/qchat_def.role_def.QChatRemoveChannelCategoryMemberRoleParam)

___

### QChatGetChannelCategoryMemberRolesPageParam

Re-exports [QChatGetChannelCategoryMemberRolesPageParam](../wiki/qchat_def.role_def.QChatGetChannelCategoryMemberRolesPageParam)

___

### QChatServerCreateResp

Re-exports [QChatServerCreateResp](../wiki/qchat_def.server_def.QChatServerCreateResp)

___

### QChatServerDeleteResp

Re-exports [QChatServerDeleteResp](../wiki/qchat_def.server_def.QChatServerDeleteResp)

___

### QChatServerUpdateResp

Re-exports [QChatServerUpdateResp](../wiki/qchat_def.server_def.QChatServerUpdateResp)

___

### QChatServerGetServersResp

Re-exports [QChatServerGetServersResp](../wiki/qchat_def.server_def.QChatServerGetServersResp)

___

### QChatServerGetServersPageResp

Re-exports [QChatServerGetServersPageResp](../wiki/qchat_def.server_def.QChatServerGetServersPageResp)

___

### QChatServerEnterAsVisitorResp

Re-exports [QChatServerEnterAsVisitorResp](../wiki/qchat_def.server_def.QChatServerEnterAsVisitorResp)

___

### QChatServerLeaveAsVisitorResp

Re-exports [QChatServerLeaveAsVisitorResp](../wiki/qchat_def.server_def.QChatServerLeaveAsVisitorResp)

___

### QChatServerInviteResp

Re-exports [QChatServerInviteResp](../wiki/qchat_def.server_def.QChatServerInviteResp)

___

### QChatServerAcceptInviteResp

Re-exports [QChatServerAcceptInviteResp](../wiki/qchat_def.server_def.QChatServerAcceptInviteResp)

___

### QChatServerRejectInviteResp

Re-exports [QChatServerRejectInviteResp](../wiki/qchat_def.server_def.QChatServerRejectInviteResp)

___

### QChatServerApplyResp

Re-exports [QChatServerApplyResp](../wiki/qchat_def.server_def.QChatServerApplyResp)

___

### QChatServerAcceptApplyResp

Re-exports [QChatServerAcceptApplyResp](../wiki/qchat_def.server_def.QChatServerAcceptApplyResp)

___

### QChatServerRejectApplyResp

Re-exports [QChatServerRejectApplyResp](../wiki/qchat_def.server_def.QChatServerRejectApplyResp)

___

### QChatServerKickResp

Re-exports [QChatServerKickResp](../wiki/qchat_def.server_def.QChatServerKickResp)

___

### QChatServerLeaveResp

Re-exports [QChatServerLeaveResp](../wiki/qchat_def.server_def.QChatServerLeaveResp)

___

### QChatServerUpdateMemberInfoResp

Re-exports [QChatServerUpdateMemberInfoResp](../wiki/qchat_def.server_def.QChatServerUpdateMemberInfoResp)

___

### QChatServerGetMembersResp

Re-exports [QChatServerGetMembersResp](../wiki/qchat_def.server_def.QChatServerGetMembersResp)

___

### QChatServerGetMembersPageResp

Re-exports [QChatServerGetMembersPageResp](../wiki/qchat_def.server_def.QChatServerGetMembersPageResp)

___

### QChatServerSubscribeResp

Re-exports [QChatServerSubscribeResp](../wiki/qchat_def.server_def.QChatServerSubscribeResp)

___

### QChatServerSubscribeAsVisitorResp

Re-exports [QChatServerSubscribeAsVisitorResp](../wiki/qchat_def.server_def.QChatServerSubscribeAsVisitorResp)

___

### QChatServerSubscribeAllChannelResp

Re-exports [QChatServerSubscribeAllChannelResp](../wiki/qchat_def.server_def.QChatServerSubscribeAllChannelResp)

___

### QChatServerMarkReadResp

Re-exports [QChatServerMarkReadResp](../wiki/qchat_def.server_def.QChatServerMarkReadResp)

___

### QChatServerBanMemberResp

Re-exports [QChatServerBanMemberResp](../wiki/qchat_def.server_def.QChatServerBanMemberResp)

___

### QChatServerUnbanMemberResp

Re-exports [QChatServerUnbanMemberResp](../wiki/qchat_def.server_def.QChatServerUnbanMemberResp)

___

### QChatMemberBanInfo

Re-exports [QChatMemberBanInfo](../wiki/qchat_def.server_def.QChatMemberBanInfo)

___

### QChatServerGetBannedMembersPageResp

Re-exports [QChatServerGetBannedMembersPageResp](../wiki/qchat_def.server_def.QChatServerGetBannedMembersPageResp)

___

### QChatServerSearchPageResp

Re-exports [QChatServerSearchPageResp](../wiki/qchat_def.server_def.QChatServerSearchPageResp)

___

### QChatServerMemberSearchResp

Re-exports [QChatServerMemberSearchResp](../wiki/qchat_def.server_def.QChatServerMemberSearchResp)

___

### NIMQChatServerUnreadInfo

Re-exports [NIMQChatServerUnreadInfo](../wiki/qchat_def.server_def.NIMQChatServerUnreadInfo)

___

### QChatServerUnreadResp

Re-exports [QChatServerUnreadResp](../wiki/qchat_def.server_def.QChatServerUnreadResp)

___

### QChatServerGenerateInviteCodeResp

Re-exports [QChatServerGenerateInviteCodeResp](../wiki/qchat_def.server_def.QChatServerGenerateInviteCodeResp)

___

### QChatServerJoinByInviteCodeResp

Re-exports [QChatServerJoinByInviteCodeResp](../wiki/qchat_def.server_def.QChatServerJoinByInviteCodeResp)

___

### QChatServerGetInviteApplyRecordOfServerResp

Re-exports [QChatServerGetInviteApplyRecordOfServerResp](../wiki/qchat_def.server_def.QChatServerGetInviteApplyRecordOfServerResp)

___

### QChatServerGetInviteApplyRecordOfSelfResp

Re-exports [QChatServerGetInviteApplyRecordOfSelfResp](../wiki/qchat_def.server_def.QChatServerGetInviteApplyRecordOfSelfResp)

___

### ServerUnreadCallback

Re-exports [ServerUnreadCallback](../wiki/qchat_def.server_def#serverunreadcallback)

___

### ServerCreateCallback

Re-exports [ServerCreateCallback](../wiki/qchat_def.server_def#servercreatecallback)

___

### ServerRemoveCallback

Re-exports [ServerRemoveCallback](../wiki/qchat_def.server_def#serverremovecallback)

___

### ServerUpdateCallback

Re-exports [ServerUpdateCallback](../wiki/qchat_def.server_def#serverupdatecallback)

___

### EnterAsVisitorCallback

Re-exports [EnterAsVisitorCallback](../wiki/qchat_def.server_def#enterasvisitorcallback)

___

### LeaveAsVisitorCallback

Re-exports [LeaveAsVisitorCallback](../wiki/qchat_def.server_def#leaveasvisitorcallback)

___

### GetServersCallback

Re-exports [GetServersCallback](../wiki/qchat_def.server_def#getserverscallback)

___

### GetServersPageCallback

Re-exports [GetServersPageCallback](../wiki/qchat_def.server_def#getserverspagecallback)

___

### ServerInviteCallback

Re-exports [ServerInviteCallback](../wiki/qchat_def.server_def#serverinvitecallback)

___

### ServerAcceptInviteCallback

Re-exports [ServerAcceptInviteCallback](../wiki/qchat_def.server_def#serveracceptinvitecallback)

___

### ServerRejectInviteCallback

Re-exports [ServerRejectInviteCallback](../wiki/qchat_def.server_def#serverrejectinvitecallback)

___

### ServerApplyCallback

Re-exports [ServerApplyCallback](../wiki/qchat_def.server_def#serverapplycallback)

___

### ServerAcceptApplyCallback

Re-exports [ServerAcceptApplyCallback](../wiki/qchat_def.server_def#serveracceptapplycallback)

___

### ServerRejectApplyCallback

Re-exports [ServerRejectApplyCallback](../wiki/qchat_def.server_def#serverrejectapplycallback)

___

### ServerKickCallback

Re-exports [ServerKickCallback](../wiki/qchat_def.server_def#serverkickcallback)

___

### ServerLeaveCallback

Re-exports [ServerLeaveCallback](../wiki/qchat_def.server_def#serverleavecallback)

___

### ServerUpdateMemberInfoCallback

Re-exports [ServerUpdateMemberInfoCallback](../wiki/qchat_def.server_def#serverupdatememberinfocallback)

___

### ServerGetMembersCallback

Re-exports [ServerGetMembersCallback](../wiki/qchat_def.server_def#servergetmemberscallback)

___

### ServerGetMembersPageCallback

Re-exports [ServerGetMembersPageCallback](../wiki/qchat_def.server_def#servergetmemberspagecallback)

___

### ServerSubscribeCallback

Re-exports [ServerSubscribeCallback](../wiki/qchat_def.server_def#serversubscribecallback)

___

### ServerSubscribeAsVisitorCallback

Re-exports [ServerSubscribeAsVisitorCallback](../wiki/qchat_def.server_def#serversubscribeasvisitorcallback)

___

### ServerBanMemberCallback

Re-exports [ServerBanMemberCallback](../wiki/qchat_def.server_def#serverbanmembercallback)

___

### ServerUnbanMemberCallback

Re-exports [ServerUnbanMemberCallback](../wiki/qchat_def.server_def#serverunbanmembercallback)

___

### ServerGetBannedMembersPageCallback

Re-exports [ServerGetBannedMembersPageCallback](../wiki/qchat_def.server_def#servergetbannedmemberspagecallback)

___

### ServerSearchPageCallback

Re-exports [ServerSearchPageCallback](../wiki/qchat_def.server_def#serversearchpagecallback)

___

### ServerMemberSearchCallback

Re-exports [ServerMemberSearchCallback](../wiki/qchat_def.server_def#servermembersearchcallback)

___

### ServerGenerateInviteCodeCallback

Re-exports [ServerGenerateInviteCodeCallback](../wiki/qchat_def.server_def#servergenerateinvitecodecallback)

___

### ServerJoinByInviteCodeCallback

Re-exports [ServerJoinByInviteCodeCallback](../wiki/qchat_def.server_def#serverjoinbyinvitecodecallback)

___

### ServerGetInviteApplyRecordOfServerCallback

Re-exports [ServerGetInviteApplyRecordOfServerCallback](../wiki/qchat_def.server_def#servergetinviteapplyrecordofservercallback)

___

### ServerGetInviteApplyRecordOfSelfCallback

Re-exports [ServerGetInviteApplyRecordOfSelfCallback](../wiki/qchat_def.server_def#servergetinviteapplyrecordofselfcallback)

___

### ServerMarkReadCallback

Re-exports [ServerMarkReadCallback](../wiki/qchat_def.server_def#servermarkreadcallback)

___

### ServerSubscribeAllChannelCallback

Re-exports [ServerSubscribeAllChannelCallback](../wiki/qchat_def.server_def#serversubscribeallchannelcallback)

___

### QChatServerCreateParam

Re-exports [QChatServerCreateParam](../wiki/qchat_def.server_def.QChatServerCreateParam)

___

### QChatServerDeleteParam

Re-exports [QChatServerDeleteParam](../wiki/qchat_def.server_def.QChatServerDeleteParam)

___

### QChatServerEnterAsVisitorParam

Re-exports [QChatServerEnterAsVisitorParam](../wiki/qchat_def.server_def.QChatServerEnterAsVisitorParam)

___

### QChatServerLeaveAsVisitorParam

Re-exports [QChatServerLeaveAsVisitorParam](../wiki/qchat_def.server_def.QChatServerLeaveAsVisitorParam)

___

### QChatServerUpdateParam

Re-exports [QChatServerUpdateParam](../wiki/qchat_def.server_def.QChatServerUpdateParam)

___

### QChatServerGetServersParam

Re-exports [QChatServerGetServersParam](../wiki/qchat_def.server_def.QChatServerGetServersParam)

___

### QChatServerGetServersPageParam

Re-exports [QChatServerGetServersPageParam](../wiki/qchat_def.server_def.QChatServerGetServersPageParam)

___

### QChatServerInviteParam

Re-exports [QChatServerInviteParam](../wiki/qchat_def.server_def.QChatServerInviteParam)

___

### QChatServerAcceptInviteParam

Re-exports [QChatServerAcceptInviteParam](../wiki/qchat_def.server_def.QChatServerAcceptInviteParam)

___

### QChatServerRejectInviteParam

Re-exports [QChatServerRejectInviteParam](../wiki/qchat_def.server_def.QChatServerRejectInviteParam)

___

### QChatServerApplyParam

Re-exports [QChatServerApplyParam](../wiki/qchat_def.server_def.QChatServerApplyParam)

___

### QChatServerAcceptApplyParam

Re-exports [QChatServerAcceptApplyParam](../wiki/qchat_def.server_def.QChatServerAcceptApplyParam)

___

### QChatServerRejectApplyParam

Re-exports [QChatServerRejectApplyParam](../wiki/qchat_def.server_def.QChatServerRejectApplyParam)

___

### QChatServerKickParam

Re-exports [QChatServerKickParam](../wiki/qchat_def.server_def.QChatServerKickParam)

___

### QChatServerLeaveParam

Re-exports [QChatServerLeaveParam](../wiki/qchat_def.server_def.QChatServerLeaveParam)

___

### QChatServerUpdateMemberInfoParam

Re-exports [QChatServerUpdateMemberInfoParam](../wiki/qchat_def.server_def.QChatServerUpdateMemberInfoParam)

___

### QChatServerAccidPair

Re-exports [QChatServerAccidPair](../wiki/qchat_def.server_def.QChatServerAccidPair)

___

### QChatServerGetMembersParam

Re-exports [QChatServerGetMembersParam](../wiki/qchat_def.server_def.QChatServerGetMembersParam)

___

### QChatServerGetMembersPageParam

Re-exports [QChatServerGetMembersPageParam](../wiki/qchat_def.server_def.QChatServerGetMembersPageParam)

___

### QChatServerSubscribeParam

Re-exports [QChatServerSubscribeParam](../wiki/qchat_def.server_def.QChatServerSubscribeParam)

___

### QChatServerSubscribeAsVisitorParam

Re-exports [QChatServerSubscribeAsVisitorParam](../wiki/qchat_def.server_def.QChatServerSubscribeAsVisitorParam)

___

### QChatServerBanMemberParam

Re-exports [QChatServerBanMemberParam](../wiki/qchat_def.server_def.QChatServerBanMemberParam)

___

### QChatServerUnbanMemberParam

Re-exports [QChatServerUnbanMemberParam](../wiki/qchat_def.server_def.QChatServerUnbanMemberParam)

___

### QChatServerGetBannedMembersPageParam

Re-exports [QChatServerGetBannedMembersPageParam](../wiki/qchat_def.server_def.QChatServerGetBannedMembersPageParam)

___

### QChatServerSearchPageParam

Re-exports [QChatServerSearchPageParam](../wiki/qchat_def.server_def.QChatServerSearchPageParam)

___

### QChatServerMemberSearchParam

Re-exports [QChatServerMemberSearchParam](../wiki/qchat_def.server_def.QChatServerMemberSearchParam)

___

### QChatServerGenerateInviteCodeParam

Re-exports [QChatServerGenerateInviteCodeParam](../wiki/qchat_def.server_def.QChatServerGenerateInviteCodeParam)

___

### QChatServerJoinByInviteCodeParam

Re-exports [QChatServerJoinByInviteCodeParam](../wiki/qchat_def.server_def.QChatServerJoinByInviteCodeParam)

___

### QChatServerGetInviteApplyRecordOfServerParam

Re-exports [QChatServerGetInviteApplyRecordOfServerParam](../wiki/qchat_def.server_def.QChatServerGetInviteApplyRecordOfServerParam)

___

### QChatServerGetInviteApplyRecordOfSelfParam

Re-exports [QChatServerGetInviteApplyRecordOfSelfParam](../wiki/qchat_def.server_def.QChatServerGetInviteApplyRecordOfSelfParam)

___

### QChatServerMarkReadParam

Re-exports [QChatServerMarkReadParam](../wiki/qchat_def.server_def.QChatServerMarkReadParam)

___

### QChatServerSubscribeAllChannelParam

Re-exports [QChatServerSubscribeAllChannelParam](../wiki/qchat_def.server_def.QChatServerSubscribeAllChannelParam)

___

### QChatSystemNotification

Re-exports [QChatSystemNotification](../wiki/qchat_def.system_notification_def.QChatSystemNotification)

___

### QChatTypingEvent

Re-exports [QChatTypingEvent](../wiki/qchat_def.system_notification_def.QChatTypingEvent)

___

### QChatRecvSystemNotificationResp

Re-exports [QChatRecvSystemNotificationResp](../wiki/qchat_def.system_notification_def.QChatRecvSystemNotificationResp)

___

### QChatSystemNotificationUpdatedResp

Re-exports [QChatSystemNotificationUpdatedResp](../wiki/qchat_def.system_notification_def.QChatSystemNotificationUpdatedResp)

___

### QChatSendSystemNotificationResp

Re-exports [QChatSendSystemNotificationResp](../wiki/qchat_def.system_notification_def.QChatSendSystemNotificationResp)

___

### QChatUpdateSystemNotificationResp

Re-exports [QChatUpdateSystemNotificationResp](../wiki/qchat_def.system_notification_def.QChatUpdateSystemNotificationResp)

___

### QChatMarkReadSystemNotificationResp

Re-exports [QChatMarkReadSystemNotificationResp](../wiki/qchat_def.system_notification_def.QChatMarkReadSystemNotificationResp)

___

### QChatMarkSystemNotificationsReadResp

Re-exports [QChatMarkSystemNotificationsReadResp](../wiki/qchat_def.system_notification_def.QChatMarkSystemNotificationsReadResp)

___

### QChatRecvTypingEventResp

Re-exports [QChatRecvTypingEventResp](../wiki/qchat_def.system_notification_def.QChatRecvTypingEventResp)

___

### QChatSendTypingEventResp

Re-exports [QChatSendTypingEventResp](../wiki/qchat_def.system_notification_def.QChatSendTypingEventResp)

___

### RecvSystemNotificationCallback

Re-exports [RecvSystemNotificationCallback](../wiki/qchat_def.system_notification_def#recvsystemnotificationcallback)

___

### SendSystemNotificationCallback

Re-exports [SendSystemNotificationCallback](../wiki/qchat_def.system_notification_def#sendsystemnotificationcallback)

___

### SystemNotificationUpdatedCallback

Re-exports [SystemNotificationUpdatedCallback](../wiki/qchat_def.system_notification_def#systemnotificationupdatedcallback)

___

### UpdateSystemNotificationCallback

Re-exports [UpdateSystemNotificationCallback](../wiki/qchat_def.system_notification_def#updatesystemnotificationcallback)

___

### MarkReadSystemNotificationCallback

Re-exports [MarkReadSystemNotificationCallback](../wiki/qchat_def.system_notification_def#markreadsystemnotificationcallback)

___

### RecvTypingEventCallback

Re-exports [RecvTypingEventCallback](../wiki/qchat_def.system_notification_def#recvtypingeventcallback)

___

### SendTypingEventCallback

Re-exports [SendTypingEventCallback](../wiki/qchat_def.system_notification_def#sendtypingeventcallback)

___

### QChatSendSystemNotificationParam

Re-exports [QChatSendSystemNotificationParam](../wiki/qchat_def.system_notification_def.QChatSendSystemNotificationParam)

___

### QChatUpdateSystemNotificationParam

Re-exports [QChatUpdateSystemNotificationParam](../wiki/qchat_def.system_notification_def.QChatUpdateSystemNotificationParam)

___

### NIMQChatSystemNotificationMarkReadInfo

Re-exports [NIMQChatSystemNotificationMarkReadInfo](../wiki/qchat_def.system_notification_def.NIMQChatSystemNotificationMarkReadInfo)

___

### QChatMarkSystemNotificationsReadParam

Re-exports [QChatMarkSystemNotificationsReadParam](../wiki/qchat_def.system_notification_def.QChatMarkSystemNotificationsReadParam)

___

### QChatRegRecvTypingEventCbParam

Re-exports [QChatRegRecvTypingEventCbParam](../wiki/qchat_def.system_notification_def.QChatRegRecvTypingEventCbParam)

___

### QChatSendTypingEventParam

Re-exports [QChatSendTypingEventParam](../wiki/qchat_def.system_notification_def.QChatSendTypingEventParam)

## Variables

### nim

• `Const` **nim**: [`NIM`](../wiki/node-nim.NIM)

#### Defined in

ts/node-nim.ts:143

___

### chatroom

• `Const` **chatroom**: [`ChatRoom`](../wiki/node-nim.ChatRoom)

#### Defined in

ts/node-nim.ts:144

___

### qchat

• `Const` **qchat**: [`QChat`](../wiki/node-nim.QChat)

#### Defined in

ts/node-nim.ts:145
