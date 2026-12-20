---
title: "ExchangeMailboxAuditGroupActivity"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 100
url: /zh/python-net/aspose.email.clients.activity/exchangemailboxauditgroupactivity/
---

## ExchangeMailboxAuditGroupActivity class



ExchangeMailboxAuditGroupActivity 类型公开以下成员：
## 构造函数
| 名称 | 描述 |
| :- | :- |
| ExchangeMailboxAuditGroupActivity() | 初始化 ExchangeMailboxAuditGroupActivity 类的新实例 |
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
| folder | 存放一组项目的文件夹。 |
| cross_mailbox_operations | 指示该操作是否涉及多个邮箱。 |
| dest_mailbox_id | 仅当 CrossMailboxOperations 参数为 True 时设置。指定目标邮箱的 GUID。 |
| dest_mailbox_owner_upn | 仅当 CrossMailboxOperations 参数为 True 时设置。指定目标邮箱所有者的 UPN。 |
| dest_mailbox_owner_sid | 仅当 CrossMailboxOperations 参数为 True 时设置。指定目标邮箱的 SID。 |
| dest_mailbox_owner_master_account_sid | 仅当 CrossMailboxOperations 参数为 True 时设置。指定目标邮箱所有者的主账户 SID 的 SID。 |
| dest_folder | 目标文件夹，例如移动操作的目标文件夹。 |
| folders | 有关操作中涉及的源文件夹的信息；例如，选择文件夹后进行删除。 |
| affected_items | 有关组中每个项目的信息。 |

### 另请参阅

* namespace [aspose.email.clients.activity](/email/python-net/aspose.email.clients.activity/)
* assembly [Aspose.Email](/email/python-net/)

