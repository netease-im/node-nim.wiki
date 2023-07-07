# Interface: FullTextSearchOnlineAsyncParam

[nim_def/msglog_def](../wiki/nim_def.msglog_def).FullTextSearchOnlineAsyncParam

## Table of contents

### Properties

- [keyword\_](../wiki/nim_def.msglog_def.FullTextSearchOnlineAsyncParam#keyword_)
- [from\_time\_](../wiki/nim_def.msglog_def.FullTextSearchOnlineAsyncParam#from_time_)
- [to\_time\_](../wiki/nim_def.msglog_def.FullTextSearchOnlineAsyncParam#to_time_)
- [session\_limit\_](../wiki/nim_def.msglog_def.FullTextSearchOnlineAsyncParam#session_limit_)
- [msglog\_limit\_](../wiki/nim_def.msglog_def.FullTextSearchOnlineAsyncParam#msglog_limit_)
- [search\_rule\_](../wiki/nim_def.msglog_def.FullTextSearchOnlineAsyncParam#search_rule_)
- [p2p\_filter\_list\_](../wiki/nim_def.msglog_def.FullTextSearchOnlineAsyncParam#p2p_filter_list_)
- [team\_filter\_list\_](../wiki/nim_def.msglog_def.FullTextSearchOnlineAsyncParam#team_filter_list_)
- [sender\_filter\_list\_](../wiki/nim_def.msglog_def.FullTextSearchOnlineAsyncParam#sender_filter_list_)
- [msg\_type\_filter\_list\_](../wiki/nim_def.msglog_def.FullTextSearchOnlineAsyncParam#msg_type_filter_list_)
- [msg\_sub\_type\_filter\_list\_](../wiki/nim_def.msglog_def.FullTextSearchOnlineAsyncParam#msg_sub_type_filter_list_)

## Properties

### keyword\_

• `Optional` **keyword\_**: `string`

要搜索的关键字

#### Defined in

ts/nim_def/msglog_def.ts:278

___

### from\_time\_

• `Optional` **from\_time\_**: `number`

查询的起始时间，0 为从最开始查询

#### Defined in

ts/nim_def/msglog_def.ts:280

___

### to\_time\_

• `Optional` **to\_time\_**: `number`

查询的结束时间

#### Defined in

ts/nim_def/msglog_def.ts:282

___

### session\_limit\_

• `Optional` **session\_limit\_**: `number`

限制会话的返回数量

#### Defined in

ts/nim_def/msglog_def.ts:284

___

### msglog\_limit\_

• `Optional` **msglog\_limit\_**: `number`

限制每个会话返回的消息数量

#### Defined in

ts/nim_def/msglog_def.ts:286

___

### search\_rule\_

• `Optional` **search\_rule\_**: `number`

设置查找规则, 见NIMFullTextSearchRule 例如升序不分组: kNIMFullTextSearchOrderByAsc | kNIMFullTextSearchNoGroupBySession

#### Defined in

ts/nim_def/msglog_def.ts:288

___

### p2p\_filter\_list\_

• `Optional` **p2p\_filter\_list\_**: `string`[]

P2P 会话过滤列表

#### Defined in

ts/nim_def/msglog_def.ts:290

___

### team\_filter\_list\_

• `Optional` **team\_filter\_list\_**: `string`[]

Team 群租会话过滤列表

#### Defined in

ts/nim_def/msglog_def.ts:292

___

### sender\_filter\_list\_

• `Optional` **sender\_filter\_list\_**: `string`[]

发送者过滤列表

#### Defined in

ts/nim_def/msglog_def.ts:294

___

### msg\_type\_filter\_list\_

• `Optional` **msg\_type\_filter\_list\_**: [`NIMMessageType`](../wiki/nim_def.msglog_def.NIMMessageType)[]

消息类型过滤

#### Defined in

ts/nim_def/msglog_def.ts:296

___

### msg\_sub\_type\_filter\_list\_

• `Optional` **msg\_sub\_type\_filter\_list\_**: `number`[]

消息子类型过滤

#### Defined in

ts/nim_def/msglog_def.ts:298
