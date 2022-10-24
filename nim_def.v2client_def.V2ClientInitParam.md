# Interface: V2ClientInitParam

[nim_def/v2client_def](../wiki/nim_def.v2client_def).V2ClientInitParam

**`Brief`**

初始化参数

## Table of contents

### Properties

- [app\_key](../wiki/nim_def.v2client_def.V2ClientInitParam#app_key)
- [database\_encrypt\_key](../wiki/nim_def.v2client_def.V2ClientInitParam#database_encrypt_key)
- [app\_data\_path](../wiki/nim_def.v2client_def.V2ClientInitParam#app_data_path)
- [sdk\_log\_level](../wiki/nim_def.v2client_def.V2ClientInitParam#sdk_log_level)
- [disable\_app\_nap](../wiki/nim_def.v2client_def.V2ClientInitParam#disable_app_nap)
- [custom\_client\_type](../wiki/nim_def.v2client_def.V2ClientInitParam#custom_client_type)
- [log\_reserve\_days](../wiki/nim_def.v2client_def.V2ClientInitParam#log_reserve_days)
- [enable\_user\_datafile\_backup](../wiki/nim_def.v2client_def.V2ClientInitParam#enable_user_datafile_backup)
- [enable\_user\_datafile\_restore](../wiki/nim_def.v2client_def.V2ClientInitParam#enable_user_datafile_restore)
- [enable\_user\_datafile\_defrestoreproc](../wiki/nim_def.v2client_def.V2ClientInitParam#enable_user_datafile_defrestoreproc)
- [user\_datafile\_localbackup\_folder](../wiki/nim_def.v2client_def.V2ClientInitParam#user_datafile_localbackup_folder)
- [link\_setting](../wiki/nim_def.v2client_def.V2ClientInitParam#link_setting)
- [attachment\_setting](../wiki/nim_def.v2client_def.V2ClientInitParam#attachment_setting)
- [session\_setting](../wiki/nim_def.v2client_def.V2ClientInitParam#session_setting)
- [fcs\_setting](../wiki/nim_def.v2client_def.V2ClientInitParam#fcs_setting)
- [private\_setting](../wiki/nim_def.v2client_def.V2ClientInitParam#private_setting)
- [qchat\_setting](../wiki/nim_def.v2client_def.V2ClientInitParam#qchat_setting)
- [sdk\_type](../wiki/nim_def.v2client_def.V2ClientInitParam#sdk_type)
- [sdk\_human\_version](../wiki/nim_def.v2client_def.V2ClientInitParam#sdk_human_version)

## Properties

### app\_key

• `Optional` **app\_key**: `string`

基础配置

#### Defined in

ts/nim_def/v2client_def.ts:246

___

### database\_encrypt\_key

• `Optional` **database\_encrypt\_key**: `string`

#### Defined in

ts/nim_def/v2client_def.ts:247

___

### app\_data\_path

• `Optional` **app\_data\_path**: `string`

#### Defined in

ts/nim_def/v2client_def.ts:248

___

### sdk\_log\_level

• `Optional` **sdk\_log\_level**: [`NIMSDKLogLevel`](../wiki/nim_def.client_def.NIMSDKLogLevel)

#### Defined in

ts/nim_def/v2client_def.ts:249

___

### disable\_app\_nap

• `Optional` **disable\_app\_nap**: `boolean`

#### Defined in

ts/nim_def/v2client_def.ts:250

___

### custom\_client\_type

• `Optional` **custom\_client\_type**: `number`

#### Defined in

ts/nim_def/v2client_def.ts:251

___

### log\_reserve\_days

• `Optional` **log\_reserve\_days**: `number`

#### Defined in

ts/nim_def/v2client_def.ts:252

___

### enable\_user\_datafile\_backup

• `Optional` **enable\_user\_datafile\_backup**: `boolean`

#### Defined in

ts/nim_def/v2client_def.ts:253

___

### enable\_user\_datafile\_restore

• `Optional` **enable\_user\_datafile\_restore**: `boolean`

#### Defined in

ts/nim_def/v2client_def.ts:254

___

### enable\_user\_datafile\_defrestoreproc

• `Optional` **enable\_user\_datafile\_defrestoreproc**: `boolean`

#### Defined in

ts/nim_def/v2client_def.ts:255

___

### user\_datafile\_localbackup\_folder

• `Optional` **user\_datafile\_localbackup\_folder**: `string`

#### Defined in

ts/nim_def/v2client_def.ts:256

___

### link\_setting

• `Optional` **link\_setting**: [`V2ClientLinkSetting`](../wiki/nim_def.v2client_def.V2ClientLinkSetting)

扩展配置

#### Defined in

ts/nim_def/v2client_def.ts:259

___

### attachment\_setting

• `Optional` **attachment\_setting**: [`V2ClientAttachmentSetting`](../wiki/nim_def.v2client_def.V2ClientAttachmentSetting)

#### Defined in

ts/nim_def/v2client_def.ts:260

___

### session\_setting

• `Optional` **session\_setting**: [`V2ClientSessionSetting`](../wiki/nim_def.v2client_def.V2ClientSessionSetting)

#### Defined in

ts/nim_def/v2client_def.ts:261

___

### fcs\_setting

• `Optional` **fcs\_setting**: [`V2ClientFCSSetting`](../wiki/nim_def.v2client_def.V2ClientFCSSetting)

#### Defined in

ts/nim_def/v2client_def.ts:262

___

### private\_setting

• `Optional` **private\_setting**: [`V2ClientPrivateSetting`](../wiki/nim_def.v2client_def.V2ClientPrivateSetting)

#### Defined in

ts/nim_def/v2client_def.ts:263

___

### qchat\_setting

• `Optional` **qchat\_setting**: [`V2ClientQChatSetting`](../wiki/nim_def.v2client_def.V2ClientQChatSetting)

#### Defined in

ts/nim_def/v2client_def.ts:264

___

### sdk\_type

• `Optional` **sdk\_type**: [`NIMSDKType`](../wiki/nim_def.client_def.NIMSDKType)

内部使用

#### Defined in

ts/nim_def/v2client_def.ts:267

___

### sdk\_human\_version

• `Optional` **sdk\_human\_version**: `string`

#### Defined in

ts/nim_def/v2client_def.ts:268
