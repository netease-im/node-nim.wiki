# Interface: NIMMessage

[def/talk_def](../wiki/def.talk_def).NIMMessage

## Table of contents

### Properties

- [anti\_spam\_business\_id](../wiki/def.talk_def.NIMMessage#anti_spam_business_id)
- [anti\_spam\_content](../wiki/def.talk_def.NIMMessage#anti_spam_content)
- [anti\_spam\_enable](../wiki/def.talk_def.NIMMessage#anti_spam_enable)
- [anti\_spam\_using\_yidun](../wiki/def.talk_def.NIMMessage#anti_spam_using_yidun)
- [client\_anti\_spam\_hitting](../wiki/def.talk_def.NIMMessage#client_anti_spam_hitting)
- [client\_msg\_id](../wiki/def.talk_def.NIMMessage#client_msg_id)
- [cloud\_history](../wiki/def.talk_def.NIMMessage#cloud_history)
- [force\_push\_content](../wiki/def.talk_def.NIMMessage#force_push_content)
- [force\_push\_list](../wiki/def.talk_def.NIMMessage#force_push_list)
- [from\_client\_type](../wiki/def.talk_def.NIMMessage#from_client_type)
- [from\_device\_id](../wiki/def.talk_def.NIMMessage#from_device_id)
- [from\_id](../wiki/def.talk_def.NIMMessage#from_id)
- [from\_nick](../wiki/def.talk_def.NIMMessage#from_nick)
- [is\_force\_push](../wiki/def.talk_def.NIMMessage#is_force_push)
- [is\_update\_session](../wiki/def.talk_def.NIMMessage#is_update_session)
- [local\_ext](../wiki/def.talk_def.NIMMessage#local_ext)
- [local\_res\_path](../wiki/def.talk_def.NIMMessage#local_res_path)
- [log\_status](../wiki/def.talk_def.NIMMessage#log_status)
- [log\_sub\_status](../wiki/def.talk_def.NIMMessage#log_sub_status)
- [msg\_attach](../wiki/def.talk_def.NIMMessage#msg_attach)
- [msg\_body](../wiki/def.talk_def.NIMMessage#msg_body)
- [msg\_type](../wiki/def.talk_def.NIMMessage#msg_type)
- [offline\_msg](../wiki/def.talk_def.NIMMessage#offline_msg)
- [push\_content](../wiki/def.talk_def.NIMMessage#push_content)
- [push\_enable](../wiki/def.talk_def.NIMMessage#push_enable)
- [push\_need\_badge](../wiki/def.talk_def.NIMMessage#push_need_badge)
- [push\_payload](../wiki/def.talk_def.NIMMessage#push_payload)
- [push\_prefix](../wiki/def.talk_def.NIMMessage#push_prefix)
- [res\_id](../wiki/def.talk_def.NIMMessage#res_id)
- [resend\_flag](../wiki/def.talk_def.NIMMessage#resend_flag)
- [roam\_msg](../wiki/def.talk_def.NIMMessage#roam_msg)
- [routable\_msg](../wiki/def.talk_def.NIMMessage#routable_msg)
- [server\_ext](../wiki/def.talk_def.NIMMessage#server_ext)
- [server\_msg\_id](../wiki/def.talk_def.NIMMessage#server_msg_id)
- [sync\_msg](../wiki/def.talk_def.NIMMessage#sync_msg)
- [talk\_id](../wiki/def.talk_def.NIMMessage#talk_id)
- [team\_msg\_ack](../wiki/def.talk_def.NIMMessage#team_msg_ack)
- [team\_msg\_ack\_sent](../wiki/def.talk_def.NIMMessage#team_msg_ack_sent)
- [team\_msg\_unread\_count](../wiki/def.talk_def.NIMMessage#team_msg_unread_count)
- [time](../wiki/def.talk_def.NIMMessage#time)
- [to\_accid](../wiki/def.talk_def.NIMMessage#to_accid)
- [to\_type](../wiki/def.talk_def.NIMMessage#to_type)

## Properties

### anti\_spam\_business\_id

• **anti\_spam\_business\_id**: `string`

#### Defined in

ts/def/talk_def.ts:42

___

### anti\_spam\_content

• **anti\_spam\_content**: `string`

#### Defined in

ts/def/talk_def.ts:40

___

### anti\_spam\_enable

• **anti\_spam\_enable**: `number`

#### Defined in

ts/def/talk_def.ts:39

___

### anti\_spam\_using\_yidun

• **anti\_spam\_using\_yidun**: `number`

#### Defined in

ts/def/talk_def.ts:43

___

### client\_anti\_spam\_hitting

• **client\_anti\_spam\_hitting**: `number`

#### Defined in

ts/def/talk_def.ts:41

___

### client\_msg\_id

• **client\_msg\_id**: `string`

#### Defined in

ts/def/talk_def.ts:22

___

### cloud\_history

• **cloud\_history**: `number`

#### Defined in

ts/def/talk_def.ts:25

___

### force\_push\_content

• **force\_push\_content**: `string`

#### Defined in

ts/def/talk_def.ts:37

___

### force\_push\_list

• **force\_push\_list**: `string`

#### Defined in

ts/def/talk_def.ts:36

___

### from\_client\_type

• `Readonly` **from\_client\_type**: [`NIMClientType`](../wiki/def.client_def.NIMClientType)

#### Defined in

ts/def/talk_def.ts:15

___

### from\_device\_id

• `Readonly` **from\_device\_id**: `string`

#### Defined in

ts/def/talk_def.ts:16

___

### from\_id

• `Readonly` **from\_id**: `string`

#### Defined in

ts/def/talk_def.ts:14

___

### from\_nick

• `Readonly` **from\_nick**: `string`

#### Defined in

ts/def/talk_def.ts:17

___

### is\_force\_push

• **is\_force\_push**: `number`

#### Defined in

ts/def/talk_def.ts:38

___

### is\_update\_session

• **is\_update\_session**: `boolean`

#### Defined in

ts/def/talk_def.ts:45

___

### local\_ext

• **local\_ext**: `string`

#### Defined in

ts/def/talk_def.ts:55

___

### local\_res\_path

• **local\_res\_path**: `string`

#### Defined in

ts/def/talk_def.ts:50

___

### log\_status

• `Readonly` **log\_status**: [`NIMMsgLogStatus`](../wiki/def.msglog_def.NIMMsgLogStatus)

#### Defined in

ts/def/talk_def.ts:53

___

### log\_sub\_status

• `Readonly` **log\_sub\_status**: [`NIMMsgLogSubStatus`](../wiki/def.msglog_def.NIMMsgLogSubStatus)

#### Defined in

ts/def/talk_def.ts:54

___

### msg\_attach

• **msg\_attach**: `string`

#### Defined in

ts/def/talk_def.ts:21

___

### msg\_body

• **msg\_body**: `string`

#### Defined in

ts/def/talk_def.ts:20

___

### msg\_type

• **msg\_type**: [`NIMMessageType`](../wiki/def.msglog_def.NIMMessageType)

#### Defined in

ts/def/talk_def.ts:19

___

### offline\_msg

• **offline\_msg**: `number`

#### Defined in

ts/def/talk_def.ts:35

___

### push\_content

• **push\_content**: `string`

#### Defined in

ts/def/talk_def.ts:31

___

### push\_enable

• **push\_enable**: `number`

#### Defined in

ts/def/talk_def.ts:32

___

### push\_need\_badge

• **push\_need\_badge**: `number`

#### Defined in

ts/def/talk_def.ts:28

___

### push\_payload

• **push\_payload**: `string`

#### Defined in

ts/def/talk_def.ts:30

___

### push\_prefix

• **push\_prefix**: `number`

#### Defined in

ts/def/talk_def.ts:33

___

### res\_id

• **res\_id**: `string`

#### Defined in

ts/def/talk_def.ts:52

___

### resend\_flag

• **resend\_flag**: `number`

#### Defined in

ts/def/talk_def.ts:24

___

### roam\_msg

• **roam\_msg**: `number`

#### Defined in

ts/def/talk_def.ts:26

___

### routable\_msg

• **routable\_msg**: `number`

#### Defined in

ts/def/talk_def.ts:34

___

### server\_ext

• **server\_ext**: `string`

#### Defined in

ts/def/talk_def.ts:29

___

### server\_msg\_id

• `Readonly` **server\_msg\_id**: `number`

#### Defined in

ts/def/talk_def.ts:23

___

### sync\_msg

• **sync\_msg**: `number`

#### Defined in

ts/def/talk_def.ts:27

___

### talk\_id

• **talk\_id**: `string`

#### Defined in

ts/def/talk_def.ts:51

___

### team\_msg\_ack

• **team\_msg\_ack**: `number`

#### Defined in

ts/def/talk_def.ts:44

___

### team\_msg\_ack\_sent

• `Readonly` **team\_msg\_ack\_sent**: `boolean`

#### Defined in

ts/def/talk_def.ts:48

___

### team\_msg\_unread\_count

• `Readonly` **team\_msg\_unread\_count**: `number`

#### Defined in

ts/def/talk_def.ts:49

___

### time

• `Readonly` **time**: `number`

#### Defined in

ts/def/talk_def.ts:18

___

### to\_accid

• **to\_accid**: `string`

#### Defined in

ts/def/talk_def.ts:13

___

### to\_type

• **to\_type**: [`NIMSessionType`](../wiki/def.session_def.NIMSessionType)

#### Defined in

ts/def/talk_def.ts:12
