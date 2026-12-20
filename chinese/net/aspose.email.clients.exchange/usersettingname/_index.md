---
title: "枚举 UserSettingName"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Exchange.UserSettingName 枚举。可以使用 GetUserSettings 请求的用户设置"
type: docs
weight: 2200
url: /zh/net/aspose.email.clients.exchange/usersettingname/
---
## UserSettingName enumeration

可以使用 GetUserSettings 请求的用户设置。

```csharp
public enum UserSettingName
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| UserDisplayName | `0` | 用户的显示名称。 |
| UserDN | `1` | 用户的传统专有名称。 |
| UserDeploymentId | `2` | 用户的部署 Id。 |
| InternalMailboxServer | `3` | 邮箱服务器的完全限定域名。 |
| InternalRpcClientServer | `4` | RPC 客户端服务器的完全限定域名。 |
| InternalMailboxServerDN | `5` | 邮箱服务器的传统专有名称。 |
| InternalEcpUrl | `6` | Exchange 控制面板的内部 URL。 |
| InternalEcpVoicemailUrl | `7` | 用于语音邮件自定义的 Exchange 控制面板内部 URL。 |
| InternalEcpEmailSubscriptionsUrl | `8` | 用于电子邮件订阅的 Exchange 控制面板内部 URL。 |
| InternalEcpTextMessagingUrl | `9` | 用于短信的 Exchange 控制面板内部 URL。 |
| InternalEcpDeliveryReportUrl | `10` | 用于投递报告的 Exchange 控制面板内部 URL。 |
| InternalEcpRetentionPolicyTagsUrl | `11` | 用于保留策略标签的 Exchange 控制面板内部 URL。 |
| InternalEcpPublishingUrl | `12` | 用于发布的 Exchange 控制面板内部 URL。 |
| InternalEcpPhotoUrl | `13` | 用于照片的 Exchange 控制面板内部 URL。 |
| InternalEcpConnectUrl | `14` | 用于 People Connect 订阅的 Exchange 控制面板内部 URL。 |
| InternalEcpTeamMailboxUrl | `15` | 用于团队邮箱的 Exchange 控制面板内部 URL。 |
| InternalEcpTeamMailboxCreatingUrl | `16` | 用于创建团队邮箱的 Exchange 控制面板内部 URL。 |
| InternalEcpTeamMailboxEditingUrl | `17` | 用于编辑团队邮箱的 Exchange 控制面板内部 URL。 |
| InternalEcpTeamMailboxHidingUrl | `18` | 用于隐藏团队邮箱的 Exchange 控制面板内部 URL。 |
| InternalEcpExtensionInstallationUrl | `19` | 用于扩展安装的 Exchange 控制面板内部 URL。 |
| InternalEwsUrl | `20` | Exchange Web Services 的内部 URL。 |
| InternalEmwsUrl | `21` | Exchange Management Web Services 的内部 URL。 |
| InternalOABUrl | `22` | 离线地址簿的内部 URL。 |
| InternalPhotosUrl | `23` | Photos 服务的内部 URL。 |
| InternalUMUrl | `24` | 统一消息服务的内部 URL。 |
| InternalWebClientUrls | `25` | Exchange Web 客户端的内部 URL。 |
| MailboxDN | `26` | 用户邮箱的邮箱数据库的可分辨名称。 |
| PublicFolderServer | `27` | 公共文件夹服务器的名称。 |
| ActiveDirectoryServer | `28` | Active Directory 服务器的名称。 |
| ExternalMailboxServer | `29` | RPC over HTTP 服务器的名称。 |
| ExternalMailboxServerRequiresSSL | `30` | 指示 RPC over HTTP 服务器是否需要 SSL。 |
| ExternalMailboxServerAuthenticationMethods | `31` | RPC over HTTP 服务器支持的身份验证方法。 |
| EcpVoicemailUrlFragment | `32` | 用于语音邮件自定义的 Exchange 控制面板的 URL 片段。 |
| EcpEmailSubscriptionsUrlFragment | `33` | 用于电子邮件订阅的 Exchange 控制面板的 URL 片段。 |
| EcpTextMessagingUrlFragment | `34` | 用于短信的 Exchange 控制面板的 URL 片段。 |
| EcpDeliveryReportUrlFragment | `35` | 用于投递报告的 Exchange 控制面板的 URL 片段。 |
| EcpRetentionPolicyTagsUrlFragment | `36` | 用于保留策略标签的 Exchange 控制面板的 URL 片段。 |
| EcpPublishingUrlFragment | `37` | 用于发布的 Exchange 控制面板的 URL 片段。 |
| EcpPhotoUrlFragment | `38` | 用于照片的 Exchange 控制面板的 URL 片段。 |
| EcpConnectUrlFragment | `39` | 用于 People Connect 的 Exchange 控制面板的 URL 片段。 |
| EcpTeamMailboxUrlFragment | `40` | 用于团队邮箱的 Exchange 控制面板的 URL 片段。 |
| EcpTeamMailboxCreatingUrlFragment | `41` | 用于创建团队邮箱的 Exchange 控制面板的 URL 片段。 |
| EcpTeamMailboxEditingUrlFragment | `42` | 用于编辑团队邮箱的 Exchange 控制面板的 URL 片段。 |
| EcpExtensionInstallationUrlFragment | `43` | 用于安装扩展的 Exchange 控制面板的 URL 片段。 |
| ExternalEcpUrl | `44` | Exchange 控制面板的外部 URL。 |
| ExternalEcpVoicemailUrl | `45` | 用于语音邮件自定义的 Exchange 控制面板的外部 URL。 |
| ExternalEcpEmailSubscriptionsUrl | `46` | Exchange 控制面板用于电子邮件订阅的外部 URL。 |
| ExternalEcpTextMessagingUrl | `47` | Exchange 控制面板用于短信的外部 URL。 |
| ExternalEcpDeliveryReportUrl | `48` | Exchange 控制面板用于投递报告的外部 URL。 |
| ExternalEcpRetentionPolicyTagsUrl | `49` | Exchange 控制面板用于保留策略标签的外部 URL。 |
| ExternalEcpPublishingUrl | `50` | Exchange 控制面板用于发布的外部 URL。 |
| ExternalEcpPhotoUrl | `51` | Exchange 控制面板用于照片的外部 URL。 |
| ExternalEcpConnectUrl | `52` | Exchange 控制面板用于 People Connect 订阅的外部 URL。 |
| ExternalEcpTeamMailboxUrl | `53` | Exchange 控制面板用于团队邮箱的外部 URL。 |
| ExternalEcpTeamMailboxCreatingUrl | `54` | Exchange 控制面板用于创建团队邮箱的外部 URL。 |
| ExternalEcpTeamMailboxEditingUrl | `55` | Exchange 控制面板用于编辑团队邮箱的外部 URL。 |
| ExternalEcpTeamMailboxHidingUrl | `56` | Exchange 控制面板用于隐藏团队邮箱的外部 URL。 |
| ExternalEcpExtensionInstallationUrl | `57` | Exchange 控制面板用于扩展安装的外部 URL。 |
| ExternalEwsUrl | `58` | Exchange Web Services 的外部 URL。 |
| ExternalEmwsUrl | `59` | Exchange Management Web Services 的外部 URL。 |
| ExternalOABUrl | `60` | 离线地址簿的外部 URL。 |
| ExternalPhotosUrl | `61` | Photos 服务的外部 URL。 |
| ExternalUMUrl | `62` | 统一消息服务的外部 URL。 |
| ExternalWebClientUrls | `63` | Exchange Web 客户端的外部 URL。 |
| CrossOrganizationSharingEnabled | `64` | 指示已启用跨组织共享。 |
| AlternateMailboxes | `65` | 备用邮箱的集合。 |
| CasVersion | `66` | 提供请求的客户端访问服务器的版本（例如 14.XX.YYY.ZZZ）。 |
| EwsSupportedSchemas | `67` | Exchange Web Services 支持的模式版本的逗号分隔列表。模式版本值将与 ExchangeServerVersion 枚举的值相同。 |
| InternalPop3Connections | `68` | POP 协议的内部连接设置列表。 |
| ExternalPop3Connections | `69` | POP 协议的外部连接设置列表。 |
| InternalImap4Connections | `70` | IMAP4 协议的内部连接设置列表。 |
| ExternalImap4Connections | `71` | imap4 协议的外部连接设置列表 |
| InternalSmtpConnections | `72` | smtp 协议的内部连接设置列表 |
| ExternalSmtpConnections | `73` | smtp 协议的外部连接设置列表 |
| InternalServerExclusiveConnect | `74` | 如果设置为 "Off"，则客户端不应通过此协议连接。协议内容仅供参考。 |
| ExternalEwsVersion | `75` | Exchange Web Services 服务器 ExternalEwsUrl 所指向的版本。 |
| MobileMailboxPolicy | `76` | 移动邮箱策略设置。 |
| DocumentSharingLocations | `77` | 文档共享位置及其设置。 |
| UserMSOnline | `78` | 用户账户是否为 MSOnline 账户。 |
| InternalMailboxServerAuthenticationMethods | `79` | RPC 客户端服务器支持的身份验证方法。 |
| MailboxVersion | `80` | 托管用户邮箱的服务器版本。 |
| SPMySiteHostURL | `81` | Sharepoint MySite 主机 URL。 |
| SiteMailboxCreationURL | `82` | SharePoint 中站点邮箱创建 URL。Outlook 使用它直接从 SharePoint 创建站点邮箱。 |
| InternalRpcHttpServer | `83` | 用于内部 RPC/HTTP 连接的服务器 FQDN。 |
| InternalRpcHttpConnectivityRequiresSsl | `84` | 指示内部 RPC/HTTP 连接是否需要 SSL。 |
| InternalRpcHttpAuthenticationMethod | `85` | 用于内部 RPC/HTTP 连接的身份验证方法。 |
| ExternalServerExclusiveConnect | `86` | 如果设置为 "On"，则客户端只能通过此协议连接。 |
| ExchangeRpcUrl | `87` | 如果已设置，客户端可以通过 XTC 调用服务器。 |
| ShowGalAsDefaultView | `88` | 如果设置为 false，客户端默认不应显示 GAL，而是显示联系人列表。 |
| AutoDiscoverSMTPAddress | `89` | 用户的 AutoDiscover 主 SMTP 地址。 |
| InteropExternalEwsUrl | `90` | Exchange Web Services 的 “interop” 外部 URL。所谓 interop 是指指向 E14（或更高）服务器的 URL，该服务器可以为托管在低版本服务器（E2K3 及更早）上的邮箱提供服务。 |
| InteropExternalEwsVersion | `91` | 服务器 InteropExternalEwsUrl 所指向的版本。 |
| PublicFolderInformation | `92` | 公共文件夹（层次结构）信息 |
| RedirectUrl | `93` | 适用于该版本的 AutoDiscover 服务 URL，应该响应此查询。 |
| EwsPartnerUrl | `94` | Office365 合作伙伴的 Exchange Web Services URL。 |
| CertPrincipalName | `95` | SSL 证书名称 |
| GroupingInformation | `96` | 特定客户端的分组提示。 |
| InternalOutlookServiceUrl | `98` | 内部 OutlookService URL |
| ExternalOutlookServiceUrl | `99` | 外部 OutlookService URL |

## 备注

在末尾添加新值，并与 Microsoft.Exchange.Autodiscover.ConfigurationSettings.UserConfigurationSettingName 保持同步。

### 另请参见

* namespace [Aspose.Email.Clients.Exchange](../../aspose.email.clients.exchange/)
* assembly [Aspose.Email](../../)


