---
title: "类 O365EmailMessageActivity"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Activity.O365EmailMessageActivity 类。扩展公共模式，添加特定于 Office 365 高级威胁防护和威胁情报数据的属性。拥有 ATP 威胁情报或 E5 订阅的 Office 365 客户可使用 Office 365 高级威胁防护（ATP）和威胁情报事件。ATP 和威胁情报源中的每个事件对应组织中用户发送或接收的电子邮件消息，检测在邮件投递时以及零时自动清除时进行。"
type: docs
weight: 1250
url: /zh/net/aspose.email.clients.activity/o365emailmessageactivity/
---
## O365EmailMessageActivity class

在通用模式中扩展了 Office 365 高级威胁防护和威胁情报数据特有的属性。拥有 ATP、威胁情报或 E5 订阅的 Office 365 客户可使用 Office 365 高级威胁防护 (ATP) 和威胁情报事件。ATP 和威胁情报源中的每个事件对应组织中用户发送或接收的电子邮件，检测在邮件投递时以及零时自动清除时进行。

```csharp
public class O365EmailMessageActivity : Content
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [O365EmailMessageActivity](o365emailmessageactivity/)() | 默认构造函数。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [AttachmentData](../../aspose.email.clients.activity/o365emailmessageactivity/attachmentdata/) { get; set; } | 触发事件的电子邮件中附件的数据。必填: 否 |
| [ClientIP](../../aspose.email.clients.activity/content/clientip/) { get; set; } | 记录活动时使用的设备的 IP 地址。IP 地址以 IPv4 或 IPv6 格式显示。必填：是 |
| [CreationTime](../../aspose.email.clients.activity/content/creationtime/) { get; set; } | 用户执行活动时的协调世界时（UTC）日期和时间。必填：是 |
| [DetectionMethod](../../aspose.email.clients.activity/o365emailmessageactivity/detectionmethod/) { get; set; } | Office 365 ATP 用于检测的方法或技术。必填: 是 |
| [DetectionType](../../aspose.email.clients.activity/o365emailmessageactivity/detectiontype/) { get; set; } | 检测类型。必填: 是 |
| [Id](../../aspose.email.clients.activity/content/id/) { get; set; } | 审计记录的唯一标识符。必填：是 |
| [InternetMessageId](../../aspose.email.clients.activity/o365emailmessageactivity/internetmessageid/) { get; set; } | Internet Message Id。必填: 是 |
| [NetworkMessageId](../../aspose.email.clients.activity/o365emailmessageactivity/networkmessageid/) { get; set; } | Exchange Online Network Message Id。必填: 是 |
| [ObjectId](../../aspose.email.clients.activity/content/objectid/) { get; set; } | 对于 SharePoint 和 OneDrive for Business 活动，用户访问的文件或文件夹的完整路径名。对于 Exchange 管理员审计日志，cmdlet 修改的对象名称。必填：否 |
| [Operation](../../aspose.email.clients.activity/content/operation/) { get; set; } | 用户或管理员活动的名称。有关最常见操作/活动的说明，请参阅 Office 365 保护中心中的搜索审计日志。对于 Exchange 管理员活动，此属性标识运行的 cmdlet 名称。对于 Dlp 事件，可以是 "DlpRuleMatch"、 "DlpRuleUndo" 或 "DlpInfo"，这些在下面的 "DLP schema" 中有描述。必填：是 |
| [OrganizationId](../../aspose.email.clients.activity/content/organizationid/) { get; set; } | 组织的 Office 365 租户 GUID。无论在何种 Office 365 服务中，此值始终相同。必填：是 |
| [P1Sender](../../aspose.email.clients.activity/o365emailmessageactivity/p1sender/) { get; set; } | 电子邮件发送者的返回路径。必填: 是 |
| [P2Sender](../../aspose.email.clients.activity/o365emailmessageactivity/p2sender/) { get; set; } | 电子邮件的发件人。必填: 是 |
| [Recipients](../../aspose.email.clients.activity/o365emailmessageactivity/recipients/) { get; set; } | 电子邮件收件人的数组。必填: 是 |
| [RecordType](../../aspose.email.clients.activity/content/recordtype/) { get; set; } | 记录指示的操作类型。必填：是 |
| [ResultStatus](../../aspose.email.clients.activity/content/resultstatus/) { get; set; } | 指示操作属性中指定的操作是否成功。可能的值为 Succeeded、PartiallySucceded 或 Failed。对于 Exchange 管理员活动，值为 True 或 False。必填：否 |
| [Scope](../../aspose.email.clients.activity/content/scope/) { get; set; } | 此事件是由托管的 O365 服务还是本地服务器创建的？可能的值为 online 和 onprem。请注意，SharePoint 是唯一当前将事件从本地发送到 O365 的工作负载。必填：否 |
| [SenderIp](../../aspose.email.clients.activity/o365emailmessageactivity/senderip/) { get; set; } | 提交 Office 365 电子邮件的 IP 地址。IP 地址以 IPv4 或 IPv6 格式显示。必填: 是 |
| [Subject](../../aspose.email.clients.activity/o365emailmessageactivity/subject/) { get; set; } | 邮件的主题行。必填: 是 |
| [UserId](../../aspose.email.clients.activity/content/userid/) { get; set; } | 执行此操作的用户的 UPN（用户主体名称）（在 Operation 属性中指定），导致记录被记录；例如，my_name@my_domain_name。请注意，由系统帐户（例如 SHAREPOINT\\system 或 NT AUTHORITY\\SYSTEM）执行的活动记录也会包含在内。必填：是 |
| [UserKey](../../aspose.email.clients.activity/content/userkey/) { get; set; } | UserId 属性中标识的用户的备用 ID。例如，对于在 SharePoint、OneDrive for Business 和 Exchange 中的用户执行的事件，此属性会填充护照唯一 ID（PUID）。对于其他服务中的事件以及系统帐户执行的事件，此属性也可能与 UserID 属性具有相同的值。必填：是 |
| [UserType](../../aspose.email.clients.activity/content/usertype/) { get; set; } | 执行操作的用户类型。必填：是 |
| [Verdict](../../aspose.email.clients.activity/o365emailmessageactivity/verdict/) { get; set; } | 邮件的判决。必填: 是 |
| [Workload](../../aspose.email.clients.activity/content/workload/) { get; set; } | 活动发生的 Office 365 服务，在 Workload 字符串中。此属性的可能取值包括：Exchange SharePoint OneDrive AzureActiveDirectory SecurityComplianceCenter Sway ThreatIntelligence。必填：否 |

### 另请参见

* class [Content](../content/)
* namespace [Aspose.Email.Clients.Activity](../../aspose.email.clients.activity/)
* assembly [Aspose.Email](../../)


