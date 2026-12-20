---
title: "记录"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 190
url: /zh/python-net/aspose.email.clients.activity/record/
---

## Record class

审计日志记录

Record 类型公开以下成员：
## 构造函数
| 名称 | 描述 |
| :- | :- |
| Record() | 初始化 Record 类的新实例 |
## 属性
| 名称 | 描述 |
| :- | :- |
| creation_time | 获取或设置用户执行活动时的协调世界时 (UTC) 日期和时间。<br/>            必填：是 |
| id | 获取或设置审计记录的唯一标识符。<br/>            必填：是 |
| operation | 获取或设置用户或管理员活动的名称。 <br/>            有关最常见的操作/活动的描述，请参阅 Office 365 保护中心中的“搜索审计日志”。 <br/>            对于 Exchange 管理员活动，此属性标识运行的 cmdlet 名称。 <br/>            对于 Dlp 事件，可以是 \"DlpRuleMatch\"、\"DlpRuleUndo\" 或 \"DlpInfo\"，这些在下面的 “DLP schema” 中有描述。<br/>            必填：是 |
| organization_id | 获取或设置贵组织的 Office 365 租户的 GUID。 <br/>            无论在何种 Office 365 服务中，此值对贵组织始终保持相同。<br/>            必填：是 |
| record_type | 获取或设置记录指示的操作类型。 <br/>            必填：是 |
| result_status | 获取或设置指示操作（在 Operation 属性中指定）是否成功的值。 <br/>            必填：否 |
| user_key | 获取或设置在 UserId 属性中标识的用户的备用 ID。 <br/>            例如，此属性会填入在 SharePoint、OneDrive for Business 和 Exchange 中由用户执行的事件的护照唯一 ID（PUID）。 <br/>            对于其他服务中的事件以及系统账户执行的事件，此属性也可能与 UserID 属性的值相同。<br/>            必填：是 |
| user_type | 获取或设置执行操作的用户类型。 <br/>            必填：是 |
| workload | 获取或设置活动发生的 Office 365 服务。 <br/>            必填：否 |
| client_ip | 获取或设置记录活动时使用的设备的 IP 地址。 <br/>            IP 地址以 IPv4 或 IPv6 格式显示。<br/>            必填：是 |
| object_id | 获取或设置对象标识符。<br/>            对于 SharePoint 和 OneDrive for Business 活动，为用户访问的文件或文件夹的完整路径名。 <br/>            对于 Exchange 管理员审计日志，为 cmdlet 修改的对象名称。<br/>            必填：否 |
| user_id | 获取或设置执行操作（在 Operation 属性中指定）导致记录被记录的用户的 UPN（用户主体名称）； <br/>            例如，my_name@my_domain_name。 <br/>            请注意，系统账户（如 SHAREPOINT\\system 或 NT AUTHORITY\\SYSTEM）执行的活动记录也会包含在内。<br/>            必填：是 |
| azure_active_directory_event_type | 获取或设置 Azure AD 事件的类型。<br/>            必填：是 |
| extended_properties | 获取或设置被更改设置的扩展属性列表。每个属性将包含名称和数值。<br/>            必填：否 |
| client | 获取或设置用于账户登录事件的客户端设备、设备操作系统和设备浏览器的详细信息。<br/>            必填：否 |
| login_status | 获取或设置登录状态<br/>            必填：是 |
| user_domain | 获取或设置租户身份信息 (TII)。<br/>            必填：是 |

### 另请参阅

* namespace [aspose.email.clients.activity](/email/python-net/aspose.email.clients.activity/)
* assembly [Aspose.Email](/email/python-net/)

