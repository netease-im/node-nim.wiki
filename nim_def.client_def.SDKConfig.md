# Interface: SDKConfig

[nim_def/client_def](../wiki/nim_def.client_def).SDKConfig

**`Brief`**

SDK设置项

## Table of contents

### Properties

- [push\_cer\_name\_](../wiki/nim_def.client_def.SDKConfig#push_cer_name_)
- [push\_token\_](../wiki/nim_def.client_def.SDKConfig#push_token_)
- [database\_encrypt\_key\_](../wiki/nim_def.client_def.SDKConfig#database_encrypt_key_)
- [preload\_attach\_](../wiki/nim_def.client_def.SDKConfig#preload_attach_)
- [preload\_image\_quality\_](../wiki/nim_def.client_def.SDKConfig#preload_image_quality_)
- [preload\_image\_resize\_](../wiki/nim_def.client_def.SDKConfig#preload_image_resize_)
- [preload\_image\_name\_template\_](../wiki/nim_def.client_def.SDKConfig#preload_image_name_template_)
- [sdk\_log\_level\_](../wiki/nim_def.client_def.SDKConfig#sdk_log_level_)
- [sync\_session\_ack\_](../wiki/nim_def.client_def.SDKConfig#sync_session_ack_)
- [login\_max\_retry\_times\_](../wiki/nim_def.client_def.SDKConfig#login_max_retry_times_)
- [custom\_timeout\_](../wiki/nim_def.client_def.SDKConfig#custom_timeout_)
- [use\_https\_](../wiki/nim_def.client_def.SDKConfig#use_https_)
- [team\_notification\_unread\_count\_](../wiki/nim_def.client_def.SDKConfig#team_notification_unread_count_)
- [vchat\_miss\_unread\_count\_](../wiki/nim_def.client_def.SDKConfig#vchat_miss_unread_count_)
- [reset\_unread\_count\_when\_recall\_](../wiki/nim_def.client_def.SDKConfig#reset_unread_count_when_recall_)
- [upload\_sdk\_events\_after\_login\_](../wiki/nim_def.client_def.SDKConfig#upload_sdk_events_after_login_)
- [animated\_image\_thumbnail\_enabled\_](../wiki/nim_def.client_def.SDKConfig#animated_image_thumbnail_enabled_)
- [client\_antispam\_](../wiki/nim_def.client_def.SDKConfig#client_antispam_)
- [team\_msg\_ack\_](../wiki/nim_def.client_def.SDKConfig#team_msg_ack_)
- [need\_update\_lbs\_befor\_relogin\_](../wiki/nim_def.client_def.SDKConfig#need_update_lbs_befor_relogin_)
- [custom\_client\_type\_](../wiki/nim_def.client_def.SDKConfig#custom_client_type_)
- [caching\_markread\_](../wiki/nim_def.client_def.SDKConfig#caching_markread_)
- [caching\_markread\_time\_](../wiki/nim_def.client_def.SDKConfig#caching_markread_time_)
- [caching\_markread\_count\_](../wiki/nim_def.client_def.SDKConfig#caching_markread_count_)
- [enable\_user\_datafile\_backup\_](../wiki/nim_def.client_def.SDKConfig#enable_user_datafile_backup_)
- [enable\_user\_datafile\_restore\_](../wiki/nim_def.client_def.SDKConfig#enable_user_datafile_restore_)
- [enable\_user\_datafile\_defrestoreproc\_](../wiki/nim_def.client_def.SDKConfig#enable_user_datafile_defrestoreproc_)
- [user\_datafile\_localbackup\_folder\_](../wiki/nim_def.client_def.SDKConfig#user_datafile_localbackup_folder_)
- [ip\_protocol\_version\_](../wiki/nim_def.client_def.SDKConfig#ip_protocol_version_)
- [dedicated\_cluste\_flag\_](../wiki/nim_def.client_def.SDKConfig#dedicated_cluste_flag_)
- [hand\_shake\_type\_](../wiki/nim_def.client_def.SDKConfig#hand_shake_type_)
- [nego\_key\_neca\_](../wiki/nim_def.client_def.SDKConfig#nego_key_neca_)
- [comm\_neca\_](../wiki/nim_def.client_def.SDKConfig#comm_neca_)
- [server\_conf\_file\_path\_](../wiki/nim_def.client_def.SDKConfig#server_conf_file_path_)
- [use\_private\_server\_](../wiki/nim_def.client_def.SDKConfig#use_private_server_)
- [lbs\_address\_](../wiki/nim_def.client_def.SDKConfig#lbs_address_)
- [lbs\_backup\_address\_](../wiki/nim_def.client_def.SDKConfig#lbs_backup_address_)
- [nos\_lbs\_address\_](../wiki/nim_def.client_def.SDKConfig#nos_lbs_address_)
- [default\_link\_address\_](../wiki/nim_def.client_def.SDKConfig#default_link_address_)
- [default\_link\_address\_ipv6\_](../wiki/nim_def.client_def.SDKConfig#default_link_address_ipv6_)
- [default\_nos\_upload\_address\_](../wiki/nim_def.client_def.SDKConfig#default_nos_upload_address_)
- [default\_nos\_upload\_host\_](../wiki/nim_def.client_def.SDKConfig#default_nos_upload_host_)
- [rsa\_public\_key\_module\_](../wiki/nim_def.client_def.SDKConfig#rsa_public_key_module_)
- [rsa\_version\_](../wiki/nim_def.client_def.SDKConfig#rsa_version_)
- [nego\_key\_neca\_key\_parta\_](../wiki/nim_def.client_def.SDKConfig#nego_key_neca_key_parta_)
- [nego\_key\_neca\_key\_partb\_](../wiki/nim_def.client_def.SDKConfig#nego_key_neca_key_partb_)
- [nego\_key\_neca\_key\_version\_](../wiki/nim_def.client_def.SDKConfig#nego_key_neca_key_version_)
- [nos\_download\_address\_](../wiki/nim_def.client_def.SDKConfig#nos_download_address_)
- [nos\_accelerate\_host\_](../wiki/nim_def.client_def.SDKConfig#nos_accelerate_host_)
- [nos\_accelerate\_host\_list\_](../wiki/nim_def.client_def.SDKConfig#nos_accelerate_host_list_)
- [nos\_accelerate\_address\_](../wiki/nim_def.client_def.SDKConfig#nos_accelerate_address_)
- [probe\_ipv4\_url\_](../wiki/nim_def.client_def.SDKConfig#probe_ipv4_url_)
- [probe\_ipv6\_url\_](../wiki/nim_def.client_def.SDKConfig#probe_ipv6_url_)
- [sync\_data\_type\_list\_](../wiki/nim_def.client_def.SDKConfig#sync_data_type_list_)
- [http\_dns\_server\_interface\_](../wiki/nim_def.client_def.SDKConfig#http_dns_server_interface_)
- [priority\_use\_cdn\_host\_](../wiki/nim_def.client_def.SDKConfig#priority_use_cdn_host_)
- [disable\_app\_nap\_](../wiki/nim_def.client_def.SDKConfig#disable_app_nap_)
- [cache\_session\_data\_when\_delete\_](../wiki/nim_def.client_def.SDKConfig#cache_session_data_when_delete_)
- [sdk\_type](../wiki/nim_def.client_def.SDKConfig#sdk_type)
- [sdk\_human\_version](../wiki/nim_def.client_def.SDKConfig#sdk_human_version)
- [mock\_refer\_](../wiki/nim_def.client_def.SDKConfig#mock_refer_)
- [mock\_ua\_](../wiki/nim_def.client_def.SDKConfig#mock_ua_)
- [fcs\_auth\_type\_](../wiki/nim_def.client_def.SDKConfig#fcs_auth_type_)
- [custom\_enable\_fcs\_](../wiki/nim_def.client_def.SDKConfig#custom_enable_fcs_)

## Properties

### push\_cer\_name\_

• `Optional` **push\_cer\_name\_**: `string`

#### Defined in

ts/nim_def/client_def.ts:247

___

### push\_token\_

• `Optional` **push\_token\_**: `string`

#### Defined in

ts/nim_def/client_def.ts:248

___

### database\_encrypt\_key\_

• `Optional` **database\_encrypt\_key\_**: `string`

#### Defined in

ts/nim_def/client_def.ts:249

___

### preload\_attach\_

• `Optional` **preload\_attach\_**: `boolean`

#### Defined in

ts/nim_def/client_def.ts:250

___

### preload\_image\_quality\_

• `Optional` **preload\_image\_quality\_**: `number`

#### Defined in

ts/nim_def/client_def.ts:253

___

### preload\_image\_resize\_

• `Optional` **preload\_image\_resize\_**: `string`

#### Defined in

ts/nim_def/client_def.ts:254

___

### preload\_image\_name\_template\_

• `Optional` **preload\_image\_name\_template\_**: `string`

#### Defined in

ts/nim_def/client_def.ts:255

___

### sdk\_log\_level\_

• `Optional` **sdk\_log\_level\_**: [`NIMSDKLogLevel`](../wiki/nim_def.client_def.NIMSDKLogLevel)

#### Defined in

ts/nim_def/client_def.ts:256

___

### sync\_session\_ack\_

• `Optional` **sync\_session\_ack\_**: `boolean`

#### Defined in

ts/nim_def/client_def.ts:257

___

### login\_max\_retry\_times\_

• `Optional` **login\_max\_retry\_times\_**: `number`

#### Defined in

ts/nim_def/client_def.ts:258

___

### custom\_timeout\_

• `Optional` **custom\_timeout\_**: `number`

#### Defined in

ts/nim_def/client_def.ts:259

___

### use\_https\_

• `Optional` **use\_https\_**: `boolean`

#### Defined in

ts/nim_def/client_def.ts:260

___

### team\_notification\_unread\_count\_

• `Optional` **team\_notification\_unread\_count\_**: `boolean`

#### Defined in

ts/nim_def/client_def.ts:261

___

### vchat\_miss\_unread\_count\_

• `Optional` **vchat\_miss\_unread\_count\_**: `boolean`

#### Defined in

ts/nim_def/client_def.ts:262

___

### reset\_unread\_count\_when\_recall\_

• `Optional` **reset\_unread\_count\_when\_recall\_**: `boolean`

#### Defined in

ts/nim_def/client_def.ts:263

___

### upload\_sdk\_events\_after\_login\_

• `Optional` **upload\_sdk\_events\_after\_login\_**: `boolean`

#### Defined in

ts/nim_def/client_def.ts:264

___

### animated\_image\_thumbnail\_enabled\_

• `Optional` **animated\_image\_thumbnail\_enabled\_**: `boolean`

#### Defined in

ts/nim_def/client_def.ts:265

___

### client\_antispam\_

• `Optional` **client\_antispam\_**: `boolean`

#### Defined in

ts/nim_def/client_def.ts:267

___

### team\_msg\_ack\_

• `Optional` **team\_msg\_ack\_**: `boolean`

#### Defined in

ts/nim_def/client_def.ts:268

___

### need\_update\_lbs\_befor\_relogin\_

• `Optional` **need\_update\_lbs\_befor\_relogin\_**: `boolean`

#### Defined in

ts/nim_def/client_def.ts:269

___

### custom\_client\_type\_

• `Optional` **custom\_client\_type\_**: `number`

#### Defined in

ts/nim_def/client_def.ts:270

___

### caching\_markread\_

• `Optional` **caching\_markread\_**: `boolean`

*********消息“已接收回执”发送配置 begin***********

#### Defined in

ts/nim_def/client_def.ts:273

___

### caching\_markread\_time\_

• `Optional` **caching\_markread\_time\_**: `number`

#### Defined in

ts/nim_def/client_def.ts:274

___

### caching\_markread\_count\_

• `Optional` **caching\_markread\_count\_**: `number`

#### Defined in

ts/nim_def/client_def.ts:275

___

### enable\_user\_datafile\_backup\_

• `Optional` **enable\_user\_datafile\_backup\_**: `boolean`

*********用户数据本地备份与恢复 begin***********

#### Defined in

ts/nim_def/client_def.ts:279

___

### enable\_user\_datafile\_restore\_

• `Optional` **enable\_user\_datafile\_restore\_**: `boolean`

#### Defined in

ts/nim_def/client_def.ts:280

___

### enable\_user\_datafile\_defrestoreproc\_

• `Optional` **enable\_user\_datafile\_defrestoreproc\_**: `boolean`

#### Defined in

ts/nim_def/client_def.ts:281

___

### user\_datafile\_localbackup\_folder\_

• `Optional` **user\_datafile\_localbackup\_folder\_**: `string`

#### Defined in

ts/nim_def/client_def.ts:282

___

### ip\_protocol\_version\_

• `Optional` **ip\_protocol\_version\_**: `number`

*********IP地址族相关设置 begin***********

#### Defined in

ts/nim_def/client_def.ts:286

___

### dedicated\_cluste\_flag\_

• `Optional` **dedicated\_cluste\_flag\_**: `boolean`

*********地址族相关设置 end***********

#### Defined in

ts/nim_def/client_def.ts:289

___

### hand\_shake\_type\_

• `Optional` **hand\_shake\_type\_**: `number`

#### Defined in

ts/nim_def/client_def.ts:290

___

### nego\_key\_neca\_

• `Optional` **nego\_key\_neca\_**: `number`

#### Defined in

ts/nim_def/client_def.ts:291

___

### comm\_neca\_

• `Optional` **comm\_neca\_**: `number`

#### Defined in

ts/nim_def/client_def.ts:292

___

### server\_conf\_file\_path\_

• `Optional` **server\_conf\_file\_path\_**: `string`

#### Defined in

ts/nim_def/client_def.ts:293

___

### use\_private\_server\_

• `Optional` **use\_private\_server\_**: `boolean`

#### Defined in

ts/nim_def/client_def.ts:295

___

### lbs\_address\_

• `Optional` **lbs\_address\_**: `string`

#### Defined in

ts/nim_def/client_def.ts:296

___

### lbs\_backup\_address\_

• `Optional` **lbs\_backup\_address\_**: `string`[]

#### Defined in

ts/nim_def/client_def.ts:297

___

### nos\_lbs\_address\_

• `Optional` **nos\_lbs\_address\_**: `string`

#### Defined in

ts/nim_def/client_def.ts:298

___

### default\_link\_address\_

• `Optional` **default\_link\_address\_**: `string`

#### Defined in

ts/nim_def/client_def.ts:299

___

### default\_link\_address\_ipv6\_

• `Optional` **default\_link\_address\_ipv6\_**: `string`

#### Defined in

ts/nim_def/client_def.ts:300

___

### default\_nos\_upload\_address\_

• `Optional` **default\_nos\_upload\_address\_**: `string`

#### Defined in

ts/nim_def/client_def.ts:301

___

### default\_nos\_upload\_host\_

• `Optional` **default\_nos\_upload\_host\_**: `string`

#### Defined in

ts/nim_def/client_def.ts:302

___

### rsa\_public\_key\_module\_

• `Optional` **rsa\_public\_key\_module\_**: `string`

#### Defined in

ts/nim_def/client_def.ts:304

___

### rsa\_version\_

• `Optional` **rsa\_version\_**: `number`

#### Defined in

ts/nim_def/client_def.ts:305

___

### nego\_key\_neca\_key\_parta\_

• `Optional` **nego\_key\_neca\_key\_parta\_**: `string`

#### Defined in

ts/nim_def/client_def.ts:307

___

### nego\_key\_neca\_key\_partb\_

• `Optional` **nego\_key\_neca\_key\_partb\_**: `string`

#### Defined in

ts/nim_def/client_def.ts:308

___

### nego\_key\_neca\_key\_version\_

• `Optional` **nego\_key\_neca\_key\_version\_**: `number`

#### Defined in

ts/nim_def/client_def.ts:309

___

### nos\_download\_address\_

• `Optional` **nos\_download\_address\_**: `string`

#### Defined in

ts/nim_def/client_def.ts:311

___

### nos\_accelerate\_host\_

• `Optional` **nos\_accelerate\_host\_**: `string`

#### Defined in

ts/nim_def/client_def.ts:312

___

### nos\_accelerate\_host\_list\_

• `Optional` **nos\_accelerate\_host\_list\_**: `string`[]

#### Defined in

ts/nim_def/client_def.ts:313

___

### nos\_accelerate\_address\_

• `Optional` **nos\_accelerate\_address\_**: `string`

#### Defined in

ts/nim_def/client_def.ts:314

___

### probe\_ipv4\_url\_

• `Optional` **probe\_ipv4\_url\_**: `string`

*********IP地址族相关设置 begin***********

#### Defined in

ts/nim_def/client_def.ts:317

___

### probe\_ipv6\_url\_

• `Optional` **probe\_ipv6\_url\_**: `string`

#### Defined in

ts/nim_def/client_def.ts:318

___

### sync\_data\_type\_list\_

• `Optional` **sync\_data\_type\_list\_**: `Map`<`number`, `number`\>

*********地址族相关设置 end***********

#### Defined in

ts/nim_def/client_def.ts:321

___

### http\_dns\_server\_interface\_

• `Optional` **http\_dns\_server\_interface\_**: `string`[]

#### Defined in

ts/nim_def/client_def.ts:322

___

### priority\_use\_cdn\_host\_

• `Optional` **priority\_use\_cdn\_host\_**: `boolean`

#### Defined in

ts/nim_def/client_def.ts:323

___

### disable\_app\_nap\_

• `Optional` **disable\_app\_nap\_**: `boolean`

#### Defined in

ts/nim_def/client_def.ts:324

___

### cache\_session\_data\_when\_delete\_

• `Optional` **cache\_session\_data\_when\_delete\_**: `boolean`

#### Defined in

ts/nim_def/client_def.ts:325

___

### sdk\_type

• `Optional` **sdk\_type**: [`NIMSDKType`](../wiki/nim_def.client_def.NIMSDKType)

#### Defined in

ts/nim_def/client_def.ts:326

___

### sdk\_human\_version

• `Optional` **sdk\_human\_version**: `string`

#### Defined in

ts/nim_def/client_def.ts:327

___

### mock\_refer\_

• `Optional` **mock\_refer\_**: `string`

*********融合存储相关***********

#### Defined in

ts/nim_def/client_def.ts:330

___

### mock\_ua\_

• `Optional` **mock\_ua\_**: `string`

#### Defined in

ts/nim_def/client_def.ts:331

___

### fcs\_auth\_type\_

• `Optional` **fcs\_auth\_type\_**: `number`

#### Defined in

ts/nim_def/client_def.ts:332

___

### custom\_enable\_fcs\_

• `Optional` **custom\_enable\_fcs\_**: `boolean`

#### Defined in

ts/nim_def/client_def.ts:333
