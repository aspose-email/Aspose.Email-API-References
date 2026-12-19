---
title: "UserSettingName"
second_title: "Aspose.Email for Java API 参考"
description: "可以使用 GetUserSettings 请求的用户设置。"
type: docs
weight: 730
url: /zh/java/com.aspose.email/usersettingname/
---

**Inheritance:**
java.lang.Object, com.aspose.ms.System.ValueType, com.aspose.ms.System.Enum
```
public final class UserSettingName extends System.Enum
```

可以使用 GetUserSettings 请求的用户设置。

--------------------

在末尾添加新值，并保持与 Microsoft.Exchange.Autodiscover.ConfigurationSettings.UserConfigurationSettingName 同步。
## 字段

| 字段 | 描述 |
| --- | --- |
| [ActiveDirectoryServer](#ActiveDirectoryServer) | Active Directory 服务器的名称。 |
| [AlternateMailboxes](#AlternateMailboxes) | 备用邮箱的集合。 |
| [AutoDiscoverSMTPAddress](#AutoDiscoverSMTPAddress) | 用户的 AutoDiscover 主 SMTP 地址。 |
| [CasVersion](#CasVersion) | 提供请求的客户端访问服务器的版本（例如 |
| [CertPrincipalName](#CertPrincipalName) | SSL 证书名称 |
| [CrossOrganizationSharingEnabled](#CrossOrganizationSharingEnabled) | 指示已启用跨组织共享。 |
| [DocumentSharingLocations](#DocumentSharingLocations) | 文档共享位置及其设置。 |
| [EcpConnectUrlFragment](#EcpConnectUrlFragment) | People Connect 的 Exchange 控制面板 URL 片段。 |
| [EcpDeliveryReportUrlFragment](#EcpDeliveryReportUrlFragment) | Delivery Reports 的 Exchange 控制面板 URL 片段。 |
| [EcpEmailSubscriptionsUrlFragment](#EcpEmailSubscriptionsUrlFragment) | Email Subscriptions 的 Exchange 控制面板 URL 片段。 |
| [EcpExtensionInstallationUrlFragment](#EcpExtensionInstallationUrlFragment) | 安装扩展的 Exchange 控制面板 URL 片段。 |
| [EcpPhotoUrlFragment](#EcpPhotoUrlFragment) | 照片的 Exchange 控制面板 URL 片段。 |
| [EcpPublishingUrlFragment](#EcpPublishingUrlFragment) | Publishing 的 Exchange 控制面板 URL 片段。 |
| [EcpRetentionPolicyTagsUrlFragment](#EcpRetentionPolicyTagsUrlFragment) | RetentionPolicy Tags 的 Exchange 控制面板 URL 片段。 |
| [EcpTeamMailboxCreatingUrlFragment](#EcpTeamMailboxCreatingUrlFragment) | 创建 Team Mailbox 的 Exchange 控制面板 URL 片段。 |
| [EcpTeamMailboxEditingUrlFragment](#EcpTeamMailboxEditingUrlFragment) | 编辑 Team Mailbox 的 Exchange 控制面板 URL 片段。 |
| [EcpTeamMailboxUrlFragment](#EcpTeamMailboxUrlFragment) | Team Mailbox 的 Exchange 控制面板 URL 片段。 |
| [EcpTextMessagingUrlFragment](#EcpTextMessagingUrlFragment) | Text Messaging 的 Exchange 控制面板 URL 片段。 |
| [EcpVoicemailUrlFragment](#EcpVoicemailUrlFragment) | VoiceMail Customization 的 Exchange 控制面板 URL 片段。 |
| [EnumSeparatorCharArray](#EnumSeparatorCharArray) |  |
| [EwsPartnerUrl](#EwsPartnerUrl) | Office365 合作伙伴的 Exchange Web Services URL。 |
| [EwsSupportedSchemas](#EwsSupportedSchemas) | Exchange Web Services 支持的模式版本的逗号分隔列表。 |
| [ExchangeRpcUrl](#ExchangeRpcUrl) | 如果设置，客户端可以通过 XTC 调用服务器。 |
| [ExternalEcpConnectUrl](#ExternalEcpConnectUrl) | People Connect 订阅的 Exchange 控制面板外部 URL。 |
| [ExternalEcpDeliveryReportUrl](#ExternalEcpDeliveryReportUrl) | 投递报告的 Exchange 控制面板外部 URL。 |
| [ExternalEcpEmailSubscriptionsUrl](#ExternalEcpEmailSubscriptionsUrl) | 电子邮件订阅的 Exchange 控制面板外部 URL。 |
| [ExternalEcpExtensionInstallationUrl](#ExternalEcpExtensionInstallationUrl) | 扩展安装的 Exchange 控制面板外部 URL。 |
| [ExternalEcpPhotoUrl](#ExternalEcpPhotoUrl) | 照片的 Exchange 控制面板外部 URL。 |
| [ExternalEcpPublishingUrl](#ExternalEcpPublishingUrl) | 发布的 Exchange 控制面板外部 URL。 |
| [ExternalEcpRetentionPolicyTagsUrl](#ExternalEcpRetentionPolicyTagsUrl) | RetentionPolicy 标签的 Exchange 控制面板外部 URL。 |
| [ExternalEcpTeamMailboxCreatingUrl](#ExternalEcpTeamMailboxCreatingUrl) | 创建团队邮箱的 Exchange 控制面板外部 URL。 |
| [ExternalEcpTeamMailboxEditingUrl](#ExternalEcpTeamMailboxEditingUrl) | 编辑团队邮箱的 Exchange 控制面板外部 URL。 |
| [ExternalEcpTeamMailboxHidingUrl](#ExternalEcpTeamMailboxHidingUrl) | 隐藏团队邮箱的 Exchange 控制面板外部 URL。 |
| [ExternalEcpTeamMailboxUrl](#ExternalEcpTeamMailboxUrl) | 团队邮箱的 Exchange 控制面板外部 URL。 |
| [ExternalEcpTextMessagingUrl](#ExternalEcpTextMessagingUrl) | 短信的 Exchange 控制面板外部 URL。 |
| [ExternalEcpUrl](#ExternalEcpUrl) | Exchange 控制面板的外部 URL。 |
| [ExternalEcpVoicemailUrl](#ExternalEcpVoicemailUrl) | 语音邮件自定义的 Exchange 控制面板外部 URL。 |
| [ExternalEmwsUrl](#ExternalEmwsUrl) | Exchange Management Web Services 的外部 URL。 |
| [ExternalEwsUrl](#ExternalEwsUrl) | Exchange Web Services 的外部 URL。 |
| [ExternalEwsVersion](#ExternalEwsVersion) | ExternalEwsUrl 所指向的 Exchange Web Services 服务器的版本。 |
| [ExternalImap4Connections](#ExternalImap4Connections) | imap4 协议的外部连接设置列表。 |
| [ExternalMailboxServer](#ExternalMailboxServer) | RPC over HTTP 服务器的名称。 |
| [ExternalMailboxServerAuthenticationMethods](#ExternalMailboxServerAuthenticationMethods) | RPC over HTTP 服务器支持的身份验证方法。 |
| [ExternalMailboxServerRequiresSSL](#ExternalMailboxServerRequiresSSL) | 指示 RPC over HTTP 服务器是否需要 SSL。 |
| [ExternalOABUrl](#ExternalOABUrl) | 离线地址簿的外部 URL。 |
| [ExternalOutlookServiceUrl](#ExternalOutlookServiceUrl) | 外部 OutlookService URL |
| [ExternalPhotosUrl](#ExternalPhotosUrl) | Photos 服务的外部 URL。 |
| [ExternalPop3Connections](#ExternalPop3Connections) | pop 协议的外部连接设置列表 |
| [ExternalServerExclusiveConnect](#ExternalServerExclusiveConnect) | 如果设置为 "On"，则客户端应仅通过此协议连接。 |
| [ExternalSmtpConnections](#ExternalSmtpConnections) | smtp 协议的外部连接设置列表 |
| [ExternalUMUrl](#ExternalUMUrl) | 统一消息服务的外部 URL。 |
| [ExternalWebClientUrls](#ExternalWebClientUrls) | Exchange Web 客户端的外部 URL。 |
| [GroupingInformation](#GroupingInformation) | 某些客户端的分组提示。 |
| [InternalEcpConnectUrl](#InternalEcpConnectUrl) | People Connect 订阅的 Exchange 控制面板内部 URL。 |
| [InternalEcpDeliveryReportUrl](#InternalEcpDeliveryReportUrl) | 投递报告的 Exchange 控制面板内部 URL。 |
| [InternalEcpEmailSubscriptionsUrl](#InternalEcpEmailSubscriptionsUrl) | 电子邮件订阅的 Exchange 控制面板内部 URL。 |
| [InternalEcpExtensionInstallationUrl](#InternalEcpExtensionInstallationUrl) | 扩展安装的 Exchange 控制面板内部 URL。 |
| [InternalEcpPhotoUrl](#InternalEcpPhotoUrl) | 照片的 Exchange 控制面板内部 URL。 |
| [InternalEcpPublishingUrl](#InternalEcpPublishingUrl) | 发布的 Exchange 控制面板内部 URL。 |
| [InternalEcpRetentionPolicyTagsUrl](#InternalEcpRetentionPolicyTagsUrl) | RetentionPolicy 标签的 Exchange 控制面板内部 URL。 |
| [InternalEcpTeamMailboxCreatingUrl](#InternalEcpTeamMailboxCreatingUrl) | 创建团队邮箱的 Exchange 控制面板内部 URL。 |
| [InternalEcpTeamMailboxEditingUrl](#InternalEcpTeamMailboxEditingUrl) | 编辑团队邮箱的 Exchange 控制面板内部 URL。 |
| [InternalEcpTeamMailboxHidingUrl](#InternalEcpTeamMailboxHidingUrl) | 隐藏团队邮箱的 Exchange 控制面板内部 URL。 |
| [InternalEcpTeamMailboxUrl](#InternalEcpTeamMailboxUrl) | 团队邮箱的 Exchange 控制面板内部 URL。 |
| [InternalEcpTextMessagingUrl](#InternalEcpTextMessagingUrl) | 短信的 Exchange 控制面板内部 URL。 |
| [InternalEcpUrl](#InternalEcpUrl) | Exchange 控制面板的内部 URL。 |
| [InternalEcpVoicemailUrl](#InternalEcpVoicemailUrl) | 语音邮件自定义的 Exchange 控制面板内部 URL。 |
| [InternalEmwsUrl](#InternalEmwsUrl) | Exchange 管理 Web 服务的内部 URL。 |
| [InternalEwsUrl](#InternalEwsUrl) | Exchange Web 服务的内部 URL。 |
| [InternalImap4Connections](#InternalImap4Connections) | imap4 协议的内部连接设置列表 |
| [InternalMailboxServer](#InternalMailboxServer) | 邮箱服务器的完全限定域名。 |
| [InternalMailboxServerAuthenticationMethods](#InternalMailboxServerAuthenticationMethods) | RPC 客户端服务器支持的身份验证方法。 |
| [InternalMailboxServerDN](#InternalMailboxServerDN) | 邮箱服务器的传统可分辨名称。 |
| [InternalOABUrl](#InternalOABUrl) | 离线地址簿的内部 URL。 |
| [InternalOutlookServiceUrl](#InternalOutlookServiceUrl) | 内部 OutlookService URL |
| [InternalPhotosUrl](#InternalPhotosUrl) | Photos 服务的内部 URL。 |
| [InternalPop3Connections](#InternalPop3Connections) | POP 协议的内部连接设置列表 |
| [InternalRpcClientServer](#InternalRpcClientServer) | RPC 客户端服务器的完全限定域名。 |
| [InternalRpcHttpAuthenticationMethod](#InternalRpcHttpAuthenticationMethod) | 用于内部 RPC/HTTP 连接的身份验证方法。 |
| [InternalRpcHttpConnectivityRequiresSsl](#InternalRpcHttpConnectivityRequiresSsl) | 指示内部 RPC/HTTP 连接是否需要 SSL。 |
| [InternalRpcHttpServer](#InternalRpcHttpServer) | 用于内部 RPC/HTTP 连接的服务器的 FQDN。 |
| [InternalServerExclusiveConnect](#InternalServerExclusiveConnect) | 如果设置为 "Off"，则客户端不应通过此协议连接。 |
| [InternalSmtpConnections](#InternalSmtpConnections) | SMTP 协议的内部连接设置列表 |
| [InternalUMUrl](#InternalUMUrl) | 统一消息服务的内部 URL。 |
| [InternalWebClientUrls](#InternalWebClientUrls) | Exchange Web 客户端的内部 URL。 |
| [InteropExternalEwsUrl](#InteropExternalEwsUrl) | Exchange Web Services 的 “interop” 外部 URL。 |
| [InteropExternalEwsVersion](#InteropExternalEwsVersion) | InteropExternalEwsUrl 所指向的服务器版本。 |
| [MailboxDN](#MailboxDN) | 用户邮箱的邮箱数据库的可分辨名称。 |
| [MailboxVersion](#MailboxVersion) | 托管用户邮箱的服务器版本。 |
| [MobileMailboxPolicy](#MobileMailboxPolicy) | 移动邮箱策略设置。 |
| [PublicFolderInformation](#PublicFolderInformation) | 公共文件夹（层次结构）信息 |
| [PublicFolderServer](#PublicFolderServer) | 公共文件夹服务器的名称。 |
| [RedirectUrl](#RedirectUrl) | 应答此查询的 AutoDiscover 服务的相应版本 URL。 |
| [SPMySiteHostURL](#SPMySiteHostURL) | Sharepoint MySite 主机 URL。 |
| [ShowGalAsDefaultView](#ShowGalAsDefaultView) | 如果设置为 false，则客户端默认不应显示 GAL，而是显示联系人列表。 |
| [SiteMailboxCreationURL](#SiteMailboxCreationURL) | SharePoint 中站点邮箱创建 URL。 |
| [UserDN](#UserDN) | 用户的传统专有名称。 |
| [UserDeploymentId](#UserDeploymentId) | 用户的部署 Id。 |
| [UserDisplayName](#UserDisplayName) | 用户的显示名称。 |
| [UserMSOnline](#UserMSOnline) | 用户账户是否为 MSOnline 账户。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [Clone()](#Clone--) |  |
| [CloneTo(T arg0)](#CloneTo-T-) |  |
| [CloneTo(System.Enum arg0)](#CloneTo-com.aspose.ms.System.Enum-) |  |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [format(System.Type arg0, Object arg1, String arg2)](#format-com.aspose.ms.System.Type-java.lang.Object-java.lang.String-) |  |
| [format(Class<?> arg0, long arg1, String arg2)](#format-java.lang.Class----long-java.lang.String-) |  |
| [getClass()](#getClass--) |  |
| [getName(System.Type arg0, Object arg1)](#getName-com.aspose.ms.System.Type-java.lang.Object-) |  |
| [getName(Class<?> arg0, long arg1)](#getName-java.lang.Class----long-) |  |
| [getNames(System.Type arg0)](#getNames-com.aspose.ms.System.Type-) |  |
| [getNames(Class<?> arg0)](#getNames-java.lang.Class----) |  |
| [getUnderlyingType(System.Type arg0)](#getUnderlyingType-com.aspose.ms.System.Type-) |  |
| [getUnderlyingType(Class<?> arg0)](#getUnderlyingType-java.lang.Class----) |  |
| [getValue(Class<?> arg0, String arg1)](#getValue-java.lang.Class----java.lang.String-) |  |
| [getValues(System.Type arg0)](#getValues-com.aspose.ms.System.Type-) |  |
| [get_Caption()](#get-Caption--) |  |
| [get_Value()](#get-Value--) |  |
| [hashCode()](#hashCode--) |  |
| [isDefined(System.Type arg0, Object arg1)](#isDefined-com.aspose.ms.System.Type-java.lang.Object-) |  |
| [isDefined(System.Type arg0, String arg1)](#isDefined-com.aspose.ms.System.Type-java.lang.String-) |  |
| [isDefined(System.Type arg0, long arg1)](#isDefined-com.aspose.ms.System.Type-long-) |  |
| [isDefined(Class<?> arg0, long arg1)](#isDefined-java.lang.Class----long-) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [parse(System.Type arg0, String arg1)](#parse-com.aspose.ms.System.Type-java.lang.String-) |  |
| [parse(System.Type arg0, String arg1, Boolean arg2)](#parse-com.aspose.ms.System.Type-java.lang.String-java.lang.Boolean-) |  |
| [parse(Class<?> arg0, String arg1)](#parse-java.lang.Class----java.lang.String-) |  |
| [parse(Class<?> arg0, String arg1, Boolean arg2)](#parse-java.lang.Class----java.lang.String-java.lang.Boolean-) |  |
| [register(System.Enum.AbstractEnum arg0)](#register-com.aspose.ms.System.Enum.AbstractEnum-) |  |
| [toObject(System.Type arg0, Object arg1)](#toObject-com.aspose.ms.System.Type-java.lang.Object-) |  |
| [toString()](#toString--) |  |
| [toString(Class<?> arg0, long arg1)](#toString-java.lang.Class----long-) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### ActiveDirectoryServer {#ActiveDirectoryServer}
```
public static final int ActiveDirectoryServer
```


Active Directory 服务器的名称。

### AlternateMailboxes {#AlternateMailboxes}
```
public static final int AlternateMailboxes
```


备用邮箱的集合。

### AutoDiscoverSMTPAddress {#AutoDiscoverSMTPAddress}
```
public static final int AutoDiscoverSMTPAddress
```


用户的 AutoDiscover 主 SMTP 地址。

### CasVersion {#CasVersion}
```
public static final int CasVersion
```


提供请求的客户端访问服务器的版本（例如 14.XX.YYY.ZZZ）。

### CertPrincipalName {#CertPrincipalName}
```
public static final int CertPrincipalName
```


SSL 证书名称

### CrossOrganizationSharingEnabled {#CrossOrganizationSharingEnabled}
```
public static final int CrossOrganizationSharingEnabled
```


指示已启用跨组织共享。

### DocumentSharingLocations {#DocumentSharingLocations}
```
public static final int DocumentSharingLocations
```


文档共享位置及其设置。

### EcpConnectUrlFragment {#EcpConnectUrlFragment}
```
public static final int EcpConnectUrlFragment
```


People Connect 的 Exchange 控制面板 URL 片段。

### EcpDeliveryReportUrlFragment {#EcpDeliveryReportUrlFragment}
```
public static final int EcpDeliveryReportUrlFragment
```


Delivery Reports 的 Exchange 控制面板 URL 片段。

### EcpEmailSubscriptionsUrlFragment {#EcpEmailSubscriptionsUrlFragment}
```
public static final int EcpEmailSubscriptionsUrlFragment
```


Email Subscriptions 的 Exchange 控制面板 URL 片段。

### EcpExtensionInstallationUrlFragment {#EcpExtensionInstallationUrlFragment}
```
public static final int EcpExtensionInstallationUrlFragment
```


安装扩展的 Exchange 控制面板 URL 片段。

### EcpPhotoUrlFragment {#EcpPhotoUrlFragment}
```
public static final int EcpPhotoUrlFragment
```


照片的 Exchange 控制面板 URL 片段。

### EcpPublishingUrlFragment {#EcpPublishingUrlFragment}
```
public static final int EcpPublishingUrlFragment
```


Publishing 的 Exchange 控制面板 URL 片段。

### EcpRetentionPolicyTagsUrlFragment {#EcpRetentionPolicyTagsUrlFragment}
```
public static final int EcpRetentionPolicyTagsUrlFragment
```


RetentionPolicy Tags 的 Exchange 控制面板 URL 片段。

### EcpTeamMailboxCreatingUrlFragment {#EcpTeamMailboxCreatingUrlFragment}
```
public static final int EcpTeamMailboxCreatingUrlFragment
```


创建 Team Mailbox 的 Exchange 控制面板 URL 片段。

### EcpTeamMailboxEditingUrlFragment {#EcpTeamMailboxEditingUrlFragment}
```
public static final int EcpTeamMailboxEditingUrlFragment
```


编辑 Team Mailbox 的 Exchange 控制面板 URL 片段。

### EcpTeamMailboxUrlFragment {#EcpTeamMailboxUrlFragment}
```
public static final int EcpTeamMailboxUrlFragment
```


Team Mailbox 的 Exchange 控制面板 URL 片段。

### EcpTextMessagingUrlFragment {#EcpTextMessagingUrlFragment}
```
public static final int EcpTextMessagingUrlFragment
```


Text Messaging 的 Exchange 控制面板 URL 片段。

### EcpVoicemailUrlFragment {#EcpVoicemailUrlFragment}
```
public static final int EcpVoicemailUrlFragment
```


VoiceMail Customization 的 Exchange 控制面板 URL 片段。

### EnumSeparatorCharArray {#EnumSeparatorCharArray}
```
public static final char[] EnumSeparatorCharArray
```


### EwsPartnerUrl {#EwsPartnerUrl}
```
public static final int EwsPartnerUrl
```


Office365 合作伙伴的 Exchange Web Services URL。

### EwsSupportedSchemas {#EwsSupportedSchemas}
```
public static final int EwsSupportedSchemas
```


Exchange Web Services 支持的模式版本的逗号分隔列表。模式版本值将与 ExchangeServerVersion 枚举的值相同。

### ExchangeRpcUrl {#ExchangeRpcUrl}
```
public static final int ExchangeRpcUrl
```


如果设置，客户端可以通过 XTC 调用服务器。

### ExternalEcpConnectUrl {#ExternalEcpConnectUrl}
```
public static final int ExternalEcpConnectUrl
```


People Connect 订阅的 Exchange 控制面板外部 URL。

### ExternalEcpDeliveryReportUrl {#ExternalEcpDeliveryReportUrl}
```
public static final int ExternalEcpDeliveryReportUrl
```


投递报告的 Exchange 控制面板外部 URL。

### ExternalEcpEmailSubscriptionsUrl {#ExternalEcpEmailSubscriptionsUrl}
```
public static final int ExternalEcpEmailSubscriptionsUrl
```


电子邮件订阅的 Exchange 控制面板外部 URL。

### ExternalEcpExtensionInstallationUrl {#ExternalEcpExtensionInstallationUrl}
```
public static final int ExternalEcpExtensionInstallationUrl
```


扩展安装的 Exchange 控制面板外部 URL。

### ExternalEcpPhotoUrl {#ExternalEcpPhotoUrl}
```
public static final int ExternalEcpPhotoUrl
```


照片的 Exchange 控制面板外部 URL。

### ExternalEcpPublishingUrl {#ExternalEcpPublishingUrl}
```
public static final int ExternalEcpPublishingUrl
```


发布的 Exchange 控制面板外部 URL。

### ExternalEcpRetentionPolicyTagsUrl {#ExternalEcpRetentionPolicyTagsUrl}
```
public static final int ExternalEcpRetentionPolicyTagsUrl
```


RetentionPolicy 标签的 Exchange 控制面板外部 URL。

### ExternalEcpTeamMailboxCreatingUrl {#ExternalEcpTeamMailboxCreatingUrl}
```
public static final int ExternalEcpTeamMailboxCreatingUrl
```


创建团队邮箱的 Exchange 控制面板外部 URL。

### ExternalEcpTeamMailboxEditingUrl {#ExternalEcpTeamMailboxEditingUrl}
```
public static final int ExternalEcpTeamMailboxEditingUrl
```


编辑团队邮箱的 Exchange 控制面板外部 URL。

### ExternalEcpTeamMailboxHidingUrl {#ExternalEcpTeamMailboxHidingUrl}
```
public static final int ExternalEcpTeamMailboxHidingUrl
```


隐藏团队邮箱的 Exchange 控制面板外部 URL。

### ExternalEcpTeamMailboxUrl {#ExternalEcpTeamMailboxUrl}
```
public static final int ExternalEcpTeamMailboxUrl
```


团队邮箱的 Exchange 控制面板外部 URL。

### ExternalEcpTextMessagingUrl {#ExternalEcpTextMessagingUrl}
```
public static final int ExternalEcpTextMessagingUrl
```


短信的 Exchange 控制面板外部 URL。

### ExternalEcpUrl {#ExternalEcpUrl}
```
public static final int ExternalEcpUrl
```


Exchange 控制面板的外部 URL。

### ExternalEcpVoicemailUrl {#ExternalEcpVoicemailUrl}
```
public static final int ExternalEcpVoicemailUrl
```


语音邮件自定义的 Exchange 控制面板外部 URL。

### ExternalEmwsUrl {#ExternalEmwsUrl}
```
public static final int ExternalEmwsUrl
```


Exchange Management Web Services 的外部 URL。

### ExternalEwsUrl {#ExternalEwsUrl}
```
public static final int ExternalEwsUrl
```


Exchange Web Services 的外部 URL。

### ExternalEwsVersion {#ExternalEwsVersion}
```
public static final int ExternalEwsVersion
```


ExternalEwsUrl 所指向的 Exchange Web Services 服务器的版本。

### ExternalImap4Connections {#ExternalImap4Connections}
```
public static final int ExternalImap4Connections
```


imap4 协议的外部连接设置列表。

### ExternalMailboxServer {#ExternalMailboxServer}
```
public static final int ExternalMailboxServer
```


RPC over HTTP 服务器的名称。

### ExternalMailboxServerAuthenticationMethods {#ExternalMailboxServerAuthenticationMethods}
```
public static final int ExternalMailboxServerAuthenticationMethods
```


RPC over HTTP 服务器支持的身份验证方法。

### ExternalMailboxServerRequiresSSL {#ExternalMailboxServerRequiresSSL}
```
public static final int ExternalMailboxServerRequiresSSL
```


指示 RPC over HTTP 服务器是否需要 SSL。

### ExternalOABUrl {#ExternalOABUrl}
```
public static final int ExternalOABUrl
```


离线地址簿的外部 URL。

### ExternalOutlookServiceUrl {#ExternalOutlookServiceUrl}
```
public static final int ExternalOutlookServiceUrl
```


外部 OutlookService URL

### ExternalPhotosUrl {#ExternalPhotosUrl}
```
public static final int ExternalPhotosUrl
```


Photos 服务的外部 URL。

### ExternalPop3Connections {#ExternalPop3Connections}
```
public static final int ExternalPop3Connections
```


pop 协议的外部连接设置列表

### ExternalServerExclusiveConnect {#ExternalServerExclusiveConnect}
```
public static final int ExternalServerExclusiveConnect
```


如果设置为 "On"，则客户端应仅通过此协议连接。

### ExternalSmtpConnections {#ExternalSmtpConnections}
```
public static final int ExternalSmtpConnections
```


smtp 协议的外部连接设置列表

### ExternalUMUrl {#ExternalUMUrl}
```
public static final int ExternalUMUrl
```


统一消息服务的外部 URL。

### ExternalWebClientUrls {#ExternalWebClientUrls}
```
public static final int ExternalWebClientUrls
```


Exchange Web 客户端的外部 URL。

### GroupingInformation {#GroupingInformation}
```
public static final int GroupingInformation
```


某些客户端的分组提示。

### InternalEcpConnectUrl {#InternalEcpConnectUrl}
```
public static final int InternalEcpConnectUrl
```


People Connect 订阅的 Exchange 控制面板内部 URL。

### InternalEcpDeliveryReportUrl {#InternalEcpDeliveryReportUrl}
```
public static final int InternalEcpDeliveryReportUrl
```


投递报告的 Exchange 控制面板内部 URL。

### InternalEcpEmailSubscriptionsUrl {#InternalEcpEmailSubscriptionsUrl}
```
public static final int InternalEcpEmailSubscriptionsUrl
```


电子邮件订阅的 Exchange 控制面板内部 URL。

### InternalEcpExtensionInstallationUrl {#InternalEcpExtensionInstallationUrl}
```
public static final int InternalEcpExtensionInstallationUrl
```


扩展安装的 Exchange 控制面板内部 URL。

### InternalEcpPhotoUrl {#InternalEcpPhotoUrl}
```
public static final int InternalEcpPhotoUrl
```


照片的 Exchange 控制面板内部 URL。

### InternalEcpPublishingUrl {#InternalEcpPublishingUrl}
```
public static final int InternalEcpPublishingUrl
```


发布的 Exchange 控制面板内部 URL。

### InternalEcpRetentionPolicyTagsUrl {#InternalEcpRetentionPolicyTagsUrl}
```
public static final int InternalEcpRetentionPolicyTagsUrl
```


RetentionPolicy 标签的 Exchange 控制面板内部 URL。

### InternalEcpTeamMailboxCreatingUrl {#InternalEcpTeamMailboxCreatingUrl}
```
public static final int InternalEcpTeamMailboxCreatingUrl
```


创建团队邮箱的 Exchange 控制面板内部 URL。

### InternalEcpTeamMailboxEditingUrl {#InternalEcpTeamMailboxEditingUrl}
```
public static final int InternalEcpTeamMailboxEditingUrl
```


编辑团队邮箱的 Exchange 控制面板内部 URL。

### InternalEcpTeamMailboxHidingUrl {#InternalEcpTeamMailboxHidingUrl}
```
public static final int InternalEcpTeamMailboxHidingUrl
```


隐藏团队邮箱的 Exchange 控制面板内部 URL。

### InternalEcpTeamMailboxUrl {#InternalEcpTeamMailboxUrl}
```
public static final int InternalEcpTeamMailboxUrl
```


团队邮箱的 Exchange 控制面板内部 URL。

### InternalEcpTextMessagingUrl {#InternalEcpTextMessagingUrl}
```
public static final int InternalEcpTextMessagingUrl
```


短信的 Exchange 控制面板内部 URL。

### InternalEcpUrl {#InternalEcpUrl}
```
public static final int InternalEcpUrl
```


Exchange 控制面板的内部 URL。

### InternalEcpVoicemailUrl {#InternalEcpVoicemailUrl}
```
public static final int InternalEcpVoicemailUrl
```


语音邮件自定义的 Exchange 控制面板内部 URL。

### InternalEmwsUrl {#InternalEmwsUrl}
```
public static final int InternalEmwsUrl
```


Exchange 管理 Web 服务的内部 URL。

### InternalEwsUrl {#InternalEwsUrl}
```
public static final int InternalEwsUrl
```


Exchange Web 服务的内部 URL。

### InternalImap4Connections {#InternalImap4Connections}
```
public static final int InternalImap4Connections
```


imap4 协议的内部连接设置列表

### InternalMailboxServer {#InternalMailboxServer}
```
public static final int InternalMailboxServer
```


邮箱服务器的完全限定域名。

### InternalMailboxServerAuthenticationMethods {#InternalMailboxServerAuthenticationMethods}
```
public static final int InternalMailboxServerAuthenticationMethods
```


RPC 客户端服务器支持的身份验证方法。

### InternalMailboxServerDN {#InternalMailboxServerDN}
```
public static final int InternalMailboxServerDN
```


邮箱服务器的传统可分辨名称。

### InternalOABUrl {#InternalOABUrl}
```
public static final int InternalOABUrl
```


离线地址簿的内部 URL。

### InternalOutlookServiceUrl {#InternalOutlookServiceUrl}
```
public static final int InternalOutlookServiceUrl
```


内部 OutlookService URL

### InternalPhotosUrl {#InternalPhotosUrl}
```
public static final int InternalPhotosUrl
```


Photos 服务的内部 URL。

### InternalPop3Connections {#InternalPop3Connections}
```
public static final int InternalPop3Connections
```


POP 协议的内部连接设置列表

### InternalRpcClientServer {#InternalRpcClientServer}
```
public static final int InternalRpcClientServer
```


RPC 客户端服务器的完全限定域名。

### InternalRpcHttpAuthenticationMethod {#InternalRpcHttpAuthenticationMethod}
```
public static final int InternalRpcHttpAuthenticationMethod
```


用于内部 RPC/HTTP 连接的身份验证方法。

### InternalRpcHttpConnectivityRequiresSsl {#InternalRpcHttpConnectivityRequiresSsl}
```
public static final int InternalRpcHttpConnectivityRequiresSsl
```


指示内部 RPC/HTTP 连接是否需要 SSL。

### InternalRpcHttpServer {#InternalRpcHttpServer}
```
public static final int InternalRpcHttpServer
```


用于内部 RPC/HTTP 连接的服务器的 FQDN。

### InternalServerExclusiveConnect {#InternalServerExclusiveConnect}
```
public static final int InternalServerExclusiveConnect
```


如果设置为 "Off"，则客户端不应通过此协议连接。协议内容仅供参考。

### InternalSmtpConnections {#InternalSmtpConnections}
```
public static final int InternalSmtpConnections
```


SMTP 协议的内部连接设置列表

### InternalUMUrl {#InternalUMUrl}
```
public static final int InternalUMUrl
```


统一消息服务的内部 URL。

### InternalWebClientUrls {#InternalWebClientUrls}
```
public static final int InternalWebClientUrls
```


Exchange Web 客户端的内部 URL。

### InteropExternalEwsUrl {#InteropExternalEwsUrl}
```
public static final int InteropExternalEwsUrl
```


Exchange Web Services 的 'interop' 外部 URL。这里的 interop 指的是指向 E14（或更高）服务器的 URL，该服务器可以为托管在低版本服务器（E2K3 及更早）上的邮箱提供服务。

### InteropExternalEwsVersion {#InteropExternalEwsVersion}
```
public static final int InteropExternalEwsVersion
```


InteropExternalEwsUrl 所指向的服务器版本。

### MailboxDN {#MailboxDN}
```
public static final int MailboxDN
```


用户邮箱的邮箱数据库的可分辨名称。

### MailboxVersion {#MailboxVersion}
```
public static final int MailboxVersion
```


托管用户邮箱的服务器版本。

### MobileMailboxPolicy {#MobileMailboxPolicy}
```
public static final int MobileMailboxPolicy
```


移动邮箱策略设置。

### PublicFolderInformation {#PublicFolderInformation}
```
public static final int PublicFolderInformation
```


公共文件夹（层次结构）信息

### PublicFolderServer {#PublicFolderServer}
```
public static final int PublicFolderServer
```


公共文件夹服务器的名称。

### RedirectUrl {#RedirectUrl}
```
public static final int RedirectUrl
```


应答此查询的 AutoDiscover 服务的相应版本 URL。

### SPMySiteHostURL {#SPMySiteHostURL}
```
public static final int SPMySiteHostURL
```


Sharepoint MySite 主机 URL。

### ShowGalAsDefaultView {#ShowGalAsDefaultView}
```
public static final int ShowGalAsDefaultView
```


如果设置为 false，则客户端默认不应显示 GAL，而是显示联系人列表。

### SiteMailboxCreationURL {#SiteMailboxCreationURL}
```
public static final int SiteMailboxCreationURL
```


SharePoint 中站点邮箱创建 URL。Outlook 使用它直接从 SharePoint 创建站点邮箱。

### UserDN {#UserDN}
```
public static final int UserDN
```


用户的传统专有名称。

### UserDeploymentId {#UserDeploymentId}
```
public static final int UserDeploymentId
```


用户的部署 Id。

### UserDisplayName {#UserDisplayName}
```
public static final int UserDisplayName
```


用户的显示名称。

### UserMSOnline {#UserMSOnline}
```
public static final int UserMSOnline
```


用户账户是否为 MSOnline 账户。

### Clone() {#Clone--}
```
public System.Enum Clone()
```




**Returns:**
com.aspose.ms.System.Enum
### CloneTo(T arg0) {#CloneTo-T-}
```
public abstract void CloneTo(T arg0)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | T |  |

### CloneTo(System.Enum arg0) {#CloneTo-com.aspose.ms.System.Enum-}
```
public void CloneTo(System.Enum arg0)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Enum |  |

### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### format(System.Type arg0, Object arg1, String arg2) {#format-com.aspose.ms.System.Type-java.lang.Object-java.lang.String-}
```
public static String format(System.Type arg0, Object arg1, String arg2)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |
| arg1 | java.lang.Object |  |
| arg2 | java.lang.String |  |

**Returns:**
java.lang.String
### format(Class<?> arg0, long arg1, String arg2) {#format-java.lang.Class----long-java.lang.String-}
```
public static String format(Class<?> arg0, long arg1, String arg2)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | java.lang.Class<?> |  |
| arg1 | long |  |
| arg2 | java.lang.String |  |

**Returns:**
java.lang.String
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getName(System.Type arg0, Object arg1) {#getName-com.aspose.ms.System.Type-java.lang.Object-}
```
public static String getName(System.Type arg0, Object arg1)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |
| arg1 | java.lang.Object |  |

**Returns:**
java.lang.String
### getName(Class<?> arg0, long arg1) {#getName-java.lang.Class----long-}
```
public static String getName(Class<?> arg0, long arg1)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | java.lang.Class<?> |  |
| arg1 | long |  |

**Returns:**
java.lang.String
### getNames(System.Type arg0) {#getNames-com.aspose.ms.System.Type-}
```
public static String[] getNames(System.Type arg0)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |

**Returns:**
java.lang.String[]
### getNames(Class<?> arg0) {#getNames-java.lang.Class----}
```
public static Collection<String> getNames(Class<?> arg0)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | java.lang.Class<?> |  |

**Returns:**
java.util.Collection<java.lang.String>
### getUnderlyingType(System.Type arg0) {#getUnderlyingType-com.aspose.ms.System.Type-}
```
public static System.Type getUnderlyingType(System.Type arg0)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |

**Returns:**
com.aspose.ms.System.Type
### getUnderlyingType(Class<?> arg0) {#getUnderlyingType-java.lang.Class----}
```
public static Class<? extends Number> getUnderlyingType(Class<?> arg0)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | java.lang.Class<?> |  |

**Returns:**
java.lang.Class<? extends java.lang.Number>
### getValue(Class<?> arg0, String arg1) {#getValue-java.lang.Class----java.lang.String-}
```
public static long getValue(Class<?> arg0, String arg1)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | java.lang.Class<?> |  |
| arg1 | java.lang.String |  |

**Returns:**
long
### getValues(System.Type arg0) {#getValues-com.aspose.ms.System.Type-}
```
public static System.Array getValues(System.Type arg0)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |

**Returns:**
com.aspose.ms.System.Array
### get_Caption() {#get-Caption--}
```
public String get_Caption()
```




**Returns:**
java.lang.String
### get_Value() {#get-Value--}
```
public long get_Value()
```




**Returns:**
long
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isDefined(System.Type arg0, Object arg1) {#isDefined-com.aspose.ms.System.Type-java.lang.Object-}
```
public static boolean isDefined(System.Type arg0, Object arg1)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |
| arg1 | java.lang.Object |  |

**Returns:**
boolean
### isDefined(System.Type arg0, String arg1) {#isDefined-com.aspose.ms.System.Type-java.lang.String-}
```
public static boolean isDefined(System.Type arg0, String arg1)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |
| arg1 | java.lang.String |  |

**Returns:**
boolean
### isDefined(System.Type arg0, long arg1) {#isDefined-com.aspose.ms.System.Type-long-}
```
public static boolean isDefined(System.Type arg0, long arg1)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |
| arg1 | long |  |

**Returns:**
boolean
### isDefined(Class<?> arg0, long arg1) {#isDefined-java.lang.Class----long-}
```
public static boolean isDefined(Class<?> arg0, long arg1)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | java.lang.Class<?> |  |
| arg1 | long |  |

**Returns:**
boolean
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### parse(System.Type arg0, String arg1) {#parse-com.aspose.ms.System.Type-java.lang.String-}
```
public static long parse(System.Type arg0, String arg1)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |
| arg1 | java.lang.String |  |

**Returns:**
long
### parse(System.Type arg0, String arg1, Boolean arg2) {#parse-com.aspose.ms.System.Type-java.lang.String-java.lang.Boolean-}
```
public static long parse(System.Type arg0, String arg1, Boolean arg2)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |
| arg1 | java.lang.String |  |
| arg2 | java.lang.Boolean |  |

**Returns:**
long
### parse(Class<?> arg0, String arg1) {#parse-java.lang.Class----java.lang.String-}
```
public static long parse(Class<?> arg0, String arg1)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | java.lang.Class<?> |  |
| arg1 | java.lang.String |  |

**Returns:**
long
### parse(Class<?> arg0, String arg1, Boolean arg2) {#parse-java.lang.Class----java.lang.String-java.lang.Boolean-}
```
public static long parse(Class<?> arg0, String arg1, Boolean arg2)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | java.lang.Class<?> |  |
| arg1 | java.lang.String |  |
| arg2 | java.lang.Boolean |  |

**Returns:**
long
### register(System.Enum.AbstractEnum arg0) {#register-com.aspose.ms.System.Enum.AbstractEnum-}
```
public static void register(System.Enum.AbstractEnum arg0)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Enum.AbstractEnum |  |

### toObject(System.Type arg0, Object arg1) {#toObject-com.aspose.ms.System.Type-java.lang.Object-}
```
public static Object toObject(System.Type arg0, Object arg1)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |
| arg1 | java.lang.Object |  |

**Returns:**
java.lang.Object
### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### toString(Class<?> arg0, long arg1) {#toString-java.lang.Class----long-}
```
public static String toString(Class<?> arg0, long arg1)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | java.lang.Class<?> |  |
| arg1 | long |  |

**Returns:**
java.lang.String
### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

