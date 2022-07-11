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

• **push\_cer\_name\_**: `string`

#### Defined in

[ts/nim_def/client_def.ts:162](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L162)

___

### push\_token\_

• **push\_token\_**: `string`

#### Defined in

[ts/nim_def/client_def.ts:163](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L163)

___

### database\_encrypt\_key\_

• **database\_encrypt\_key\_**: `string`

#### Defined in

[ts/nim_def/client_def.ts:164](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L164)

___

### preload\_attach\_

• **preload\_attach\_**: `boolean`

#### Defined in

[ts/nim_def/client_def.ts:165](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L165)

___

### preload\_image\_quality\_

• **preload\_image\_quality\_**: `number`

#### Defined in

[ts/nim_def/client_def.ts:168](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L168)

___

### preload\_image\_resize\_

• **preload\_image\_resize\_**: `string`

#### Defined in

[ts/nim_def/client_def.ts:169](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L169)

___

### preload\_image\_name\_template\_

• **preload\_image\_name\_template\_**: `string`

#### Defined in

[ts/nim_def/client_def.ts:170](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L170)

___

### sdk\_log\_level\_

• **sdk\_log\_level\_**: [`NIMSDKLogLevel`](../wiki/nim_def.client_def.NIMSDKLogLevel)

#### Defined in

[ts/nim_def/client_def.ts:171](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L171)

___

### sync\_session\_ack\_

• **sync\_session\_ack\_**: `boolean`

#### Defined in

[ts/nim_def/client_def.ts:172](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L172)

___

### login\_max\_retry\_times\_

• **login\_max\_retry\_times\_**: `number`

#### Defined in

[ts/nim_def/client_def.ts:173](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L173)

___

### custom\_timeout\_

• **custom\_timeout\_**: `number`

#### Defined in

[ts/nim_def/client_def.ts:174](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L174)

___

### use\_https\_

• **use\_https\_**: `boolean`

#### Defined in

[ts/nim_def/client_def.ts:175](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L175)

___

### team\_notification\_unread\_count\_

• **team\_notification\_unread\_count\_**: `boolean`

#### Defined in

[ts/nim_def/client_def.ts:176](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L176)

___

### vchat\_miss\_unread\_count\_

• **vchat\_miss\_unread\_count\_**: `boolean`

#### Defined in

[ts/nim_def/client_def.ts:177](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L177)

___

### reset\_unread\_count\_when\_recall\_

• **reset\_unread\_count\_when\_recall\_**: `boolean`

#### Defined in

[ts/nim_def/client_def.ts:178](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L178)

___

### upload\_sdk\_events\_after\_login\_

• **upload\_sdk\_events\_after\_login\_**: `boolean`

#### Defined in

[ts/nim_def/client_def.ts:179](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L179)

___

### animated\_image\_thumbnail\_enabled\_

• **animated\_image\_thumbnail\_enabled\_**: `boolean`

#### Defined in

[ts/nim_def/client_def.ts:180](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L180)

___

### client\_antispam\_

• **client\_antispam\_**: `boolean`

#### Defined in

[ts/nim_def/client_def.ts:182](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L182)

___

### team\_msg\_ack\_

• **team\_msg\_ack\_**: `boolean`

#### Defined in

[ts/nim_def/client_def.ts:183](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L183)

___

### need\_update\_lbs\_befor\_relogin\_

• **need\_update\_lbs\_befor\_relogin\_**: `boolean`

#### Defined in

[ts/nim_def/client_def.ts:184](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L184)

___

### caching\_markread\_

• **caching\_markread\_**: `boolean`

*********消息“已接收回执”发送配置 begin***********

#### Defined in

[ts/nim_def/client_def.ts:187](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L187)

___

### caching\_markread\_time\_

• **caching\_markread\_time\_**: `number`

#### Defined in

[ts/nim_def/client_def.ts:188](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L188)

___

### caching\_markread\_count\_

• **caching\_markread\_count\_**: `number`

#### Defined in

[ts/nim_def/client_def.ts:189](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L189)

___

### enable\_user\_datafile\_backup\_

• **enable\_user\_datafile\_backup\_**: `boolean`

*********用户数据本地备份与恢复 begin***********

#### Defined in

[ts/nim_def/client_def.ts:193](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L193)

___

### enable\_user\_datafile\_restore\_

• **enable\_user\_datafile\_restore\_**: `boolean`

#### Defined in

[ts/nim_def/client_def.ts:194](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L194)

___

### enable\_user\_datafile\_defrestoreproc\_

• **enable\_user\_datafile\_defrestoreproc\_**: `boolean`

#### Defined in

[ts/nim_def/client_def.ts:195](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L195)

___

### user\_datafile\_localbackup\_folder\_

• **user\_datafile\_localbackup\_folder\_**: `string`

#### Defined in

[ts/nim_def/client_def.ts:196](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L196)

___

### ip\_protocol\_version\_

• **ip\_protocol\_version\_**: `number`

*********IP地址族相关设置 begin***********

#### Defined in

[ts/nim_def/client_def.ts:200](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L200)

___

### dedicated\_cluste\_flag\_

• **dedicated\_cluste\_flag\_**: `boolean`

*********地址族相关设置 end***********

#### Defined in

[ts/nim_def/client_def.ts:203](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L203)

___

### hand\_shake\_type\_

• **hand\_shake\_type\_**: `number`

#### Defined in

[ts/nim_def/client_def.ts:204](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L204)

___

### nego\_key\_neca\_

• **nego\_key\_neca\_**: `number`

#### Defined in

[ts/nim_def/client_def.ts:205](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L205)

___

### comm\_neca\_

• **comm\_neca\_**: `number`

#### Defined in

[ts/nim_def/client_def.ts:206](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L206)

___

### server\_conf\_file\_path\_

• **server\_conf\_file\_path\_**: `string`

#### Defined in

[ts/nim_def/client_def.ts:207](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L207)

___

### use\_private\_server\_

• **use\_private\_server\_**: `boolean`

#### Defined in

[ts/nim_def/client_def.ts:209](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L209)

___

### lbs\_address\_

• **lbs\_address\_**: `string`

#### Defined in

[ts/nim_def/client_def.ts:210](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L210)

___

### lbs\_backup\_address\_

• **lbs\_backup\_address\_**: `string`[]

#### Defined in

[ts/nim_def/client_def.ts:211](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L211)

___

### nos\_lbs\_address\_

• **nos\_lbs\_address\_**: `string`

#### Defined in

[ts/nim_def/client_def.ts:212](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L212)

___

### default\_link\_address\_

• **default\_link\_address\_**: `string`

#### Defined in

[ts/nim_def/client_def.ts:213](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L213)

___

### default\_link\_address\_ipv6\_

• **default\_link\_address\_ipv6\_**: `string`

#### Defined in

[ts/nim_def/client_def.ts:214](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L214)

___

### default\_nos\_upload\_address\_

• **default\_nos\_upload\_address\_**: `string`

#### Defined in

[ts/nim_def/client_def.ts:215](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L215)

___

### default\_nos\_upload\_host\_

• **default\_nos\_upload\_host\_**: `string`

#### Defined in

[ts/nim_def/client_def.ts:216](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L216)

___

### rsa\_public\_key\_module\_

• **rsa\_public\_key\_module\_**: `string`

#### Defined in

[ts/nim_def/client_def.ts:218](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L218)

___

### rsa\_version\_

• **rsa\_version\_**: `number`

#### Defined in

[ts/nim_def/client_def.ts:219](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L219)

___

### nego\_key\_neca\_key\_parta\_

• **nego\_key\_neca\_key\_parta\_**: `string`

#### Defined in

[ts/nim_def/client_def.ts:221](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L221)

___

### nego\_key\_neca\_key\_partb\_

• **nego\_key\_neca\_key\_partb\_**: `string`

#### Defined in

[ts/nim_def/client_def.ts:222](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L222)

___

### nego\_key\_neca\_key\_version\_

• **nego\_key\_neca\_key\_version\_**: `number`

#### Defined in

[ts/nim_def/client_def.ts:223](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L223)

___

### nos\_download\_address\_

• **nos\_download\_address\_**: `string`

#### Defined in

[ts/nim_def/client_def.ts:225](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L225)

___

### nos\_accelerate\_host\_

• **nos\_accelerate\_host\_**: `string`

#### Defined in

[ts/nim_def/client_def.ts:226](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L226)

___

### nos\_accelerate\_host\_list\_

• **nos\_accelerate\_host\_list\_**: `string`[]

#### Defined in

[ts/nim_def/client_def.ts:227](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L227)

___

### nos\_accelerate\_address\_

• **nos\_accelerate\_address\_**: `string`

#### Defined in

[ts/nim_def/client_def.ts:228](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L228)

___

### probe\_ipv4\_url\_

• **probe\_ipv4\_url\_**: `string`

*********IP地址族相关设置 begin***********

#### Defined in

[ts/nim_def/client_def.ts:231](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L231)

___

### probe\_ipv6\_url\_

• **probe\_ipv6\_url\_**: `string`

#### Defined in

[ts/nim_def/client_def.ts:232](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L232)

___

### sync\_data\_type\_list\_

• **sync\_data\_type\_list\_**: `Map`<`number`, `number`\>

*********地址族相关设置 end***********

#### Defined in

[ts/nim_def/client_def.ts:235](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L235)

___

### http\_dns\_server\_interface\_

• **http\_dns\_server\_interface\_**: `string`[]

#### Defined in

[ts/nim_def/client_def.ts:236](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L236)

___

### priority\_use\_cdn\_host\_

• **priority\_use\_cdn\_host\_**: `boolean`

#### Defined in

[ts/nim_def/client_def.ts:237](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L237)

___

### disable\_app\_nap\_

• **disable\_app\_nap\_**: `boolean`

#### Defined in

[ts/nim_def/client_def.ts:238](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L238)

___

### cache\_session\_data\_when\_delete\_

• **cache\_session\_data\_when\_delete\_**: `boolean`

#### Defined in

[ts/nim_def/client_def.ts:239](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L239)

___

### sdk\_type

• **sdk\_type**: [`NIMSDKType`](../wiki/nim_def.client_def.NIMSDKType)

#### Defined in

[ts/nim_def/client_def.ts:240](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L240)

___

### sdk\_human\_version

• **sdk\_human\_version**: `string`

#### Defined in

[ts/nim_def/client_def.ts:241](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L241)

___

### mock\_refer\_

• **mock\_refer\_**: `string`

*********融合存储相关***********

#### Defined in

[ts/nim_def/client_def.ts:244](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L244)

___

### mock\_ua\_

• **mock\_ua\_**: `string`

#### Defined in

[ts/nim_def/client_def.ts:245](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L245)

___

### fcs\_auth\_type\_

• **fcs\_auth\_type\_**: `number`

#### Defined in

[ts/nim_def/client_def.ts:246](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L246)

___

### custom\_enable\_fcs\_

• **custom\_enable\_fcs\_**: `boolean`

#### Defined in

[ts/nim_def/client_def.ts:247](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/client_def.ts#L247)
