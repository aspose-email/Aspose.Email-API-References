---
title: "Aspose.Email.Clients.Activity"
second_title: "Aspose.Email 的 .NET API 参考"
description: "通过管理活动 API 检索 Office 365 邮箱管理员和 URL 点击活动的审计日志"
type: docs
weight: 80
url: /zh/net/aspose.email.clients.activity/
---
通过 Management Activity API 检索 Office 365 邮箱、管理员和 URL 点击活动的审计日志。

## 类

| 类 | 描述 |
| --- | --- |
| [ActivityClient](./activityclient/) | 通过使用 REST API 提供对 MS Exchange Server（Office365）的访问。 |
| [AttachmentData](./attachmentdata/) |  |
| [Content](./content/) | 对象包含从多个数据中心的多个服务器收集的操作和事件的聚合。 |
| [ContentInfo](./contentinfo/) | 对象包含从多个数据中心的多个服务器收集的操作和事件聚合的简要信息。 |
| [ExchangeAdminActivity](./exchangeadminactivity/) | 在通用模式中扩展了所有 Exchange 管理员审计数据特有的属性。 |
| [ExchangeFolder](./exchangefolder/) | Exchange 文件夹 |
| [ExchangeItem](./exchangeitem/) | Exchange 项目 |
| [ExchangeMailboxActivity](./exchangemailboxactivity/) | 在通用模式中扩展了所有 Exchange 邮箱审计数据特有的属性。 |
| [ExchangeMailboxAuditActivity](./exchangemailboxauditactivity/) |  |
| [ExchangeMailboxAuditGroupActivity](./exchangemailboxauditgroupactivity/) |  |
| [ExchangeMetadata](./exchangemetadata/) | DLP 事件中的 Exchange 元数据 |
| [ExtendedProperty](./extendedproperty/) | 被更改设置的扩展属性。每个属性将包含名称和值。 |
| [ModifiedProperty](./modifiedproperty/) | 已修改的属性 |
| [Notification](./notification/) | 对象包含从多个数据中心的多个服务器收集的操作和事件的聚合。 |
| [O365EmailMessageActivity](./o365emailmessageactivity/) | 在通用模式中扩展了 Office 365 高级威胁防护和威胁情报数据特有的属性。拥有 ATP、威胁情报或 E5 订阅的 Office 365 客户可使用 Office 365 高级威胁防护 (ATP) 和威胁情报事件。ATP 和威胁情报源中的每个事件对应组织中用户发送或接收的电子邮件，检测在邮件投递时以及零时自动清除时进行。 |
| [O365URLTimeOfClickActivity](./o365urltimeofclickactivity/) | 在通用模式中扩展了 Office 365 高级威胁防护和威胁情报数据特有的属性。拥有 ATP、威胁情报或 E5 订阅的 Office 365 客户可使用 Office 365 高级威胁防护 (ATP) 和威胁情报事件。ATP 和威胁情报源中的每个事件对应组织中用户点击的 URL，这些 URL 在点击时被基于 Office 365 ATP 安全链接保护检测为恶意。 |
| [ObjectName](./objectname/) | 包含由 GUID 标识的数据源中对象的名称。 |
| [Record](./record/) | 审计日志记录 |
| [SharePointMetadata](./sharepointmetadata/) | 描述包含敏感信息的 SharePoint 或企业 OneDrive 文档的元数据。 |
| [Subscription](./subscription/) | 对象包含有关订阅及其关联 webhook 的信息。 |
| [Webhook](./webhook/) | 对象包含有关 webhook 的信息。 |
## 接口

| 接口 | 描述 |
| --- | --- |
| [IActivityClient](./iactivityclient/) | 表示 Exchange REST 客户端的接口。 |
## 枚举

| 枚举 | 描述 |
| --- | --- |
| [ActivityAzureActiveDirectoryEventType](./activityazureactivedirectoryeventtype/) | Azure AD 事件的类型。 |
| [AddOnType](./addontype/) | 生成事件的加载项类型。 |
| [AuthenticationMethod](./authenticationmethod/) | 身份验证方法 |
| [CredentialType](./credentialtype/) | 凭据类型 |
| [DataCenterSecurityEventType](./datacentersecurityeventtype/) | 锁箱中 dmdlet 事件的类型。 |
| [DetectionType](./detectiontype/) | 检测的类型。 |
| [DeviceType](./devicetype/) | 用于访问 Sway 触发事件的设备类型。 |
| [Endpoint](./endpoint/) | 触发事件的 Sway 客户端端点类型。 |
| [EventSource](./eventsource/) | 审计事件来源 |
| [FileVerdict](./fileverdict/) | 文件恶意软件判定。 |
| [IdentityType](./identitytype/) | 身份类型 |
| [ItemType](./itemtype/) | 审计项类型 |
| [LoginType](./logintype/) | 登录类型 |
| [LogonType](./logontype/) | 审计登录类型 |
| [MemberRoleType](./memberroletype/) | 团队内用户角色的类型。 |
| [NotificationStatus](./notificationstatus/) |  |
| [OperationResult](./operationresult/) | 操作结果的类型 |
| [ProjectAction](./projectaction/) | 项目操作 |
| [ProjectEntity](./projectentity/) | 项目实体 |
| [RecordType](./recordtype/) | 审计记录类型 |
| [ResultStatus](./resultstatus/) | 指示已记录操作的状态。 |
| [Scope](./scope/) | 审计范围 |
| [SharePointAuditOperation](./sharepointauditoperation/) | SharePoint 审计操作 |
| [SubscriptionStatus](./subscriptionstatus/) | 订阅状态 |
| [SwayAuditOperation](./swayauditoperation/) | Sway 审计操作 |
| [UserType](./usertype/) | 用户类型 |
| [WebhookStatus](./webhookstatus/) | Webhook 状态 |
| [Workload](./workload/) | 发生活动的 Office 365 服务。 |


