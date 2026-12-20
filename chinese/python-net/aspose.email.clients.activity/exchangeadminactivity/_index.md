---
title: "ExchangeAdminActivity"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 50
url: /zh/python-net/aspose.email.clients.activity/exchangeadminactivity/
---

## ExchangeAdminActivity class

扩展 Common 模式，添加所有 Exchange 管理员审计数据特有的属性。

ExchangeAdminActivity 类型公开以下成员：
## 构造函数
| 名称 | 描述 |
| :- | :- |
| ExchangeAdminActivity() | 初始化 ExchangeAdminActivity 类的新实例 |
## 属性
| 名称 | 描述 |
| :- | :- |
| id | 审计记录的唯一标识符。<br/>            必填：是 |
| record_type | 记录指示的操作类型。 <br/>            必填：是 |
| creation_time | 用户执行活动时的协调世界时（UTC）日期和时间。<br/>            必填：是 |
| operation | 用户或管理员活动的名称。 <br/>            有关最常见操作/活动的说明，请参阅 Office 365 保护中心中的“搜索审计日志”。 <br/>            对于 Exchange 管理员活动，此属性标识运行的 cmdlet 名称。 <br/>            对于 Dlp 事件，此属性可以是 "DlpRuleMatch"、"DlpRuleUndo" 或 "DlpInfo"，这些在下面的 “DLP schema” 中有描述。<br/>            必填：是 |
| organization_id | 贵组织的 Office 365 租户的 GUID。 <br/>            无论在何种 Office 365 服务中，此值对贵组织始终保持相同。<br/>            必填：是 |
| user_type | 执行操作的用户类型。 <br/>            必填：是 |
| user_key | UserId 属性中标识的用户的备用 ID。 <br/>            例如，对于在 SharePoint、OneDrive for Business 和 Exchange 中执行的用户事件，此属性会填入通行证唯一标识 (PUID)。 <br/>            对于其他服务中发生的事件或系统账户执行的事件，此属性也可能与 UserID 属性的值相同。<br/>            必填：是 |
| workload | 活动发生的 Office 365 服务，在 Workload 字符串中表示。此属性的可能取值包括：<br/>                Exchange<br/>                SharePoint<br/>                OneDrive<br/>                AzureActiveDirectory<br/>                SecurityComplianceCenter<br/>                Sway<br/>                ThreatIntelligence<br/>            必填：否 |
| result_status | 指示操作属性中指定的操作是否成功。 <br/>            可能的取值为 Succeeded、PartiallySucceded 或 Failed。 <br/>            对于 Exchange 管理员活动，取值为 True 或 False。<br/>            必填：否 |
| object_id | 对于 SharePoint 和 OneDrive for Business 活动，指用户访问的文件或文件夹的完整路径名称。 <br/>            对于 Exchange 管理员审计日志，指被 cmdlet 修改的对象名称。<br/>            必填：否 |
| user_id | 执行此操作的用户的 UPN（用户主体名称）（在 Operation 属性中指定），导致记录被记录；<br/>例如，my_name@my_domain_name。<br/>请注意，系统账户（如 SHAREPOINT\\system 或 NT AUTHORITY\\SYSTEM）执行的活动记录也会包含在内。<br/>必填：是 |
| client_ip | 记录活动时使用的设备的 IP 地址。<br/>IP 地址以 IPv4 或 IPv6 格式显示。<br/>必填：是 |
| scope | 此事件是由托管的 O365 服务还是本地服务器创建的？<br/>可能的值为 online 和 onprem。请注意，SharePoint 是唯一当前从本地向 O365 发送事件的工作负载。<br/>必填：否 |
| modified_object_resolved_name | 这是由 cmdlet 修改的对象的用户友好名称。仅在 cmdlet 修改对象时记录此信息。 |
| parameters | 在 Operations 属性中标识的 cmdlet 使用的所有参数的名称和值。 |
| modified_properties | 此属性包含在管理员事件中。<br/>            该属性包括被修改属性的名称、修改后属性的新值以及被修改对象的先前值。 |
| external_access | 指定 cmdlet 是由您组织中的用户、Microsoft 数据中心人员或数据中心服务账户，还是由委派管理员运行的。<br/>            值 False 表示 cmdlet 由您组织中的人员运行。<br/>            值 True 表示 cmdlet 由数据中心人员、数据中心服务账户或委派管理员运行。 |
| originating_server | 执行 cmdlet 的服务器名称。 |
| organization_name | 租户的名称。 |

### 另请参阅

* namespace [aspose.email.clients.activity](/email/python-net/aspose.email.clients.activity/)
* assembly [Aspose.Email](/email/python-net/)

