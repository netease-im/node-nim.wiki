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

• **keyword\_**: `string`

要搜索的关键字

#### Defined in

[ts/nim_def/msglog_def.ts:264](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/msglog_def.ts#L264)

___

### from\_time\_

• **from\_time\_**: `number`

查询的起始时间，0 为从最开始查询

#### Defined in

[ts/nim_def/msglog_def.ts:266](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/msglog_def.ts#L266)

___

### to\_time\_

• **to\_time\_**: `number`

查询的结束时间

#### Defined in

[ts/nim_def/msglog_def.ts:268](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/msglog_def.ts#L268)

___

### session\_limit\_

• **session\_limit\_**: `number`

限制会话的返回数量

#### Defined in

[ts/nim_def/msglog_def.ts:270](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/msglog_def.ts#L270)

___

### msglog\_limit\_

• **msglog\_limit\_**: `number`

限制每个会话返回的消息数量

#### Defined in

[ts/nim_def/msglog_def.ts:272](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/msglog_def.ts#L272)

___

### search\_rule\_

• **search\_rule\_**: `number`

设置查找规则, 例如升序不分组: kNIMFullTextSearchOrderByAsc | kNIMFullTextSearchNoGroupBySession

#### Defined in

[ts/nim_def/msglog_def.ts:274](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/msglog_def.ts#L274)

___

### p2p\_filter\_list\_

• **p2p\_filter\_list\_**: `string`[]

P2P 会话过滤列表

#### Defined in

[ts/nim_def/msglog_def.ts:276](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/msglog_def.ts#L276)

___

### team\_filter\_list\_

• **team\_filter\_list\_**: `string`[]

Team 群租会话过滤列表

#### Defined in

[ts/nim_def/msglog_def.ts:278](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/msglog_def.ts#L278)

___

### sender\_filter\_list\_

• **sender\_filter\_list\_**: `string`[]

发送者过滤列表

#### Defined in

[ts/nim_def/msglog_def.ts:280](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/msglog_def.ts#L280)

___

### msg\_type\_filter\_list\_

• **msg\_type\_filter\_list\_**: [`NIMMessageType`](../wiki/nim_def.msglog_def.NIMMessageType)[]

消息类型过滤

#### Defined in

[ts/nim_def/msglog_def.ts:282](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/msglog_def.ts#L282)

___

### msg\_sub\_type\_filter\_list\_

• **msg\_sub\_type\_filter\_list\_**: `number`[]

消息子类型过滤

#### Defined in

[ts/nim_def/msglog_def.ts:284](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/msglog_def.ts#L284)
