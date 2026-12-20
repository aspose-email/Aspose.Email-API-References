---
title: "类 ExchangeAdminActivity"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Activity.ExchangeAdminActivity 类。扩展通用模式，添加所有 Exchange 管理审计数据特有的属性"
type: docs
weight: 1070
url: /zh/net/aspose.email.clients.activity/exchangeadminactivity/
---
## ExchangeAdminActivity class

在通用模式中扩展了所有 Exchange 管理员审计数据特有的属性。

```csharp
public class ExchangeAdminActivity : Content
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [ExchangeAdminActivity](exchangeadminactivity/)() | 默认构造函数。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [ClientIP](../../aspose.email.clients.activity/content/clientip/) { get; set; } | 记录活动时使用的设备的 IP 地址。IP 地址以 IPv4 或 IPv6 格式显示。必填：是 |
| [CreationTime](../../aspose.email.clients.activity/content/creationtime/) { get; set; } | 用户执行活动时的协调世界时（UTC）日期和时间。必填：是 |
| [ExternalAccess](../../aspose.email.clients.activity/exchangeadminactivity/externalaccess/) { get; set; } | 指定 cmdlet 是由您组织中的用户、Microsoft 数据中心人员或数据中心服务账户，还是由委派管理员运行。值为 False 表示 cmdlet 由您组织中的人员运行。值为 True 表示 cmdlet 由数据中心人员、数据中心服务账户或委派管理员运行。 |
| [Id](../../aspose.email.clients.activity/content/id/) { get; set; } | 审计记录的唯一标识符。必填：是 |
| [ModifiedObjectResolvedName](../../aspose.email.clients.activity/exchangeadminactivity/modifiedobjectresolvedname/) { get; set; } | 这是被 cmdlet 修改的对象的友好名称。仅在 cmdlet 修改对象时才记录此信息。 |
| [ModifiedProperties](../../aspose.email.clients.activity/exchangeadminactivity/modifiedproperties/) { get; set; } | 此属性包含在管理员事件中。该属性包括被修改属性的名称、修改后属性的新值以及被修改对象的先前值。 |
| [ObjectId](../../aspose.email.clients.activity/content/objectid/) { get; set; } | 对于 SharePoint 和 OneDrive for Business 活动，用户访问的文件或文件夹的完整路径名。对于 Exchange 管理员审计日志，cmdlet 修改的对象名称。必填：否 |
| [Operation](../../aspose.email.clients.activity/content/operation/) { get; set; } | 用户或管理员活动的名称。有关最常见操作/活动的说明，请参阅 Office 365 保护中心中的搜索审计日志。对于 Exchange 管理员活动，此属性标识运行的 cmdlet 名称。对于 Dlp 事件，可以是 "DlpRuleMatch"、 "DlpRuleUndo" 或 "DlpInfo"，这些在下面的 "DLP schema" 中有描述。必填：是 |
| [OrganizationId](../../aspose.email.clients.activity/content/organizationid/) { get; set; } | 组织的 Office 365 租户 GUID。无论在何种 Office 365 服务中，此值始终相同。必填：是 |
| [OrganizationName](../../aspose.email.clients.activity/exchangeadminactivity/organizationname/) { get; set; } | 租户名称。 |
| [OriginatingServer](../../aspose.email.clients.activity/exchangeadminactivity/originatingserver/) { get; set; } | 执行 cmdlet 的服务器名称。 |
| [Parameters](../../aspose.email.clients.activity/exchangeadminactivity/parameters/) { get; set; } | 在 Operations 属性中标识的 cmdlet 使用的所有参数的名称和值。 |
| [RecordType](../../aspose.email.clients.activity/content/recordtype/) { get; set; } | 记录指示的操作类型。必填：是 |
| [ResultStatus](../../aspose.email.clients.activity/content/resultstatus/) { get; set; } | 指示操作属性中指定的操作是否成功。可能的值为 Succeeded、PartiallySucceded 或 Failed。对于 Exchange 管理员活动，值为 True 或 False。必填：否 |
| [Scope](../../aspose.email.clients.activity/content/scope/) { get; set; } | 此事件是由托管的 O365 服务还是本地服务器创建的？可能的值为 online 和 onprem。请注意，SharePoint 是唯一当前将事件从本地发送到 O365 的工作负载。必填：否 |
| [UserId](../../aspose.email.clients.activity/content/userid/) { get; set; } | 执行此操作的用户的 UPN（用户主体名称）（在 Operation 属性中指定），导致记录被记录；例如，my_name@my_domain_name。请注意，由系统帐户（例如 SHAREPOINT\\system 或 NT AUTHORITY\\SYSTEM）执行的活动记录也会包含在内。必填：是 |
| [UserKey](../../aspose.email.clients.activity/content/userkey/) { get; set; } | UserId 属性中标识的用户的备用 ID。例如，对于在 SharePoint、OneDrive for Business 和 Exchange 中的用户执行的事件，此属性会填充护照唯一 ID（PUID）。对于其他服务中的事件以及系统帐户执行的事件，此属性也可能与 UserID 属性具有相同的值。必填：是 |
| [UserType](../../aspose.email.clients.activity/content/usertype/) { get; set; } | 执行操作的用户类型。必填：是 |
| [Workload](../../aspose.email.clients.activity/content/workload/) { get; set; } | 活动发生的 Office 365 服务，在 Workload 字符串中。此属性的可能取值包括：Exchange SharePoint OneDrive AzureActiveDirectory SecurityComplianceCenter Sway ThreatIntelligence。必填：否 |

### 另请参见

* class [Content](../content/)
* namespace [Aspose.Email.Clients.Activity](../../aspose.email.clients.activity/)
* assembly [Aspose.Email](../../)


