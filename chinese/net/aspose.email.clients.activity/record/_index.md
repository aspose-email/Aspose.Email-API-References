---
title: "类 Record"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Activity.Record 类。审计日志记录"
type: docs
weight: 1310
url: /zh/net/aspose.email.clients.activity/record/
---
## Record class

审计日志记录

```csharp
public class Record
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [Record](record/)() | 默认构造函数。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [AzureActiveDirectoryEventType](../../aspose.email.clients.activity/record/azureactivedirectoryeventtype/) { get; set; } | 获取或设置 Azure AD 事件的类型。必填：是 |
| [Client](../../aspose.email.clients.activity/record/client/) { get; set; } | 获取或设置 有关客户端设备、设备操作系统和设备浏览器的详细信息，这些信息用于账户登录事件。必填：否 |
| [ClientIP](../../aspose.email.clients.activity/record/clientip/) { get; set; } | 获取或设置 记录活动时使用的设备的 IP 地址。IP 地址以 IPv4 或 IPv6 格式显示。必填：是 |
| [CreationTime](../../aspose.email.clients.activity/record/creationtime/) { get; set; } | 获取或设置 用户执行活动时的协调世界时 (UTC) 日期和时间。必填：是 |
| [ExtendedProperties](../../aspose.email.clients.activity/record/extendedproperties/) { get; set; } | 获取或设置 被更改设置的扩展属性列表。每个属性将包含名称和值。必填：否 |
| [Id](../../aspose.email.clients.activity/record/id/) { get; set; } | 获取或设置 审计记录的唯一标识符。必填：是 |
| [LoginStatus](../../aspose.email.clients.activity/record/loginstatus/) { get; set; } | 获取或设置 登录状态。必填：是 |
| [ObjectId](../../aspose.email.clients.activity/record/objectid/) { get; set; } | 获取或设置 对象标识符。对于 SharePoint 和 OneDrive for Business 活动，这是用户访问的文件或文件夹的完整路径名。对于 Exchange 管理审计日志，指的是由 cmdlet 修改的对象名称。必填：否 |
| [Operation](../../aspose.email.clients.activity/record/operation/) { get; set; } | 获取或设置 用户或管理员活动的名称。有关最常见的操作/活动的描述，请参阅 Office 365 保护中心中的“搜索审计日志”。对于 Exchange 管理活动，此属性标识运行的 cmdlet 名称。对于 Dlp 事件，可以是 "DlpRuleMatch"、"DlpRuleUndo" 或 "DlpInfo"，这些在下面的 "DLP schema" 中有说明。必填：是 |
| [OrganizationId](../../aspose.email.clients.activity/record/organizationid/) { get; set; } | 获取或设置 组织的 Office 365 租户 GUID。无论在何种 Office 365 服务中，此值始终相同。必填：是 |
| [RecordType](../../aspose.email.clients.activity/record/recordtype/) { get; set; } | 获取或设置 记录指示的操作类型。必填：是 |
| [ResultStatus](../../aspose.email.clients.activity/record/resultstatus/) { get; set; } | 获取或设置 指示操作（在 Operation 属性中指定）是否成功的值。必填：否 |
| [UserDomain](../../aspose.email.clients.activity/record/userdomain/) { get; set; } | 获取或设置 租户身份信息 (TII)。必填：是 |
| [UserId](../../aspose.email.clients.activity/record/userid/) { get; set; } | 获取或设置 执行操作（在 Operation 属性中指定）的用户的 UPN（用户主体名称），例如 my_name@my_domain_name。请注意，系统账户（如 SHAREPOINT\system 或 NT AUTHORITY\SYSTEM）执行的活动记录也会包含在内。必填：是 |
| [UserKey](../../aspose.email.clients.activity/record/userkey/) { get; set; } | 获取或设置 在 UserId 属性中标识的用户的备用 ID。例如，对于在 SharePoint、OneDrive for Business 和 Exchange 中执行的用户事件，此属性会填充护照唯一 ID（PUID）。对于其他服务中的事件以及系统账户执行的事件，此属性也可能与 UserID 属性的值相同。必填：是 |
| [UserType](../../aspose.email.clients.activity/record/usertype/) { get; set; } | 获取或设置 执行操作的用户类型。必填：是 |
| [Workload](../../aspose.email.clients.activity/record/workload/) { get; set; } | 获取或设置 活动发生的 Office 365 服务。必填：否 |

### 另请参见

* namespace [Aspose.Email.Clients.Activity](../../aspose.email.clients.activity/)
* assembly [Aspose.Email](../../)


