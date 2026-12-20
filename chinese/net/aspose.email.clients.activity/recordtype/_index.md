---
title: "枚举 RecordType"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Activity.RecordType 枚举。审计记录类型"
type: docs
weight: 1320
url: /zh/net/aspose.email.clients.activity/recordtype/
---
## RecordType enumeration

审计记录类型

```csharp
public enum RecordType
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| ExchangeAdmin | `1` | 来自 Exchange 管理审计日志的事件。 |
| ExchangeItem | `2` | 来自 Exchange 邮箱审计日志的事件，针对单个项目执行的操作，例如创建或接收电子邮件。 |
| ExchangeItemGroup | `3` | 来自 Exchange 邮箱审计日志的事件，针对可在多个项目上执行的操作，例如移动或删除一个或多个电子邮件。 |
| SharePoint | `4` | SharePoint 事件。 |
| SharePointFileOperation | `6` | SharePoint 文件操作事件。 |
| AzureActiveDirectory | `8` | Azure Active Directory 事件。 |
| AzureActiveDirectoryAccountLogon | `9` | Azure Active Directory OrgId 登录事件（已弃用）。 |
| DataCenterSecurityCmdlet | `10` | 数据中心安全 cmdlet 事件。 |
| ComplianceDLPSharePoint | `11` | SharePoint 和 OneDrive for Business 中的数据丢失防护 (DLP) 事件。 |
| Sway | `12` | 来自 Sway 服务和客户端的事件。 |
| ComplianceDLPExchange | `13` | 在 Exchange 中的数据丢失防护 (DLP) 事件，当通过统一 DLP 策略配置时。基于 Exchange 传输规则的 DLP 事件不受支持。 |
| SharePointSharingOperation | `14` | SharePoint 共享事件。 |
| AzureActiveDirectoryStsLogon | `15` | Azure Active Directory 中的安全令牌服务 (STS) 登录事件。 |
| SecurityComplianceCenterEOPCmdlet | `18` |  |
| PowerBIAudit | `20` | Power BI 事件。 |
| CRM | `21` | Microsoft CRM 事件。 |
| Yammer | `22` | Yammer 事件。 |
| SkypeForBusinessCmdlets | `23` | Skype for Business 事件。 |
| Discovery | `24` |  |
| MicrosoftTeams | `25` | 来自 Microsoft Teams 的事件。 |
| MicrosoftTeamsAddOns | `26` | 来自 Microsoft Teams 附加组件的事件。 |
| MicrosoftTeamsSettingsOperation | `27` | Microsoft Teams 的设置更改。 |
| ThreatIntelligence | `28` | 来自 Exchange Online Protection 和 Office 365 Advanced Threat Protection 的网络钓鱼和恶意软件事件。 |
| MicrosoftFlow | `30` | Microsoft Flow 事件。 |
| MicrosoftStream | `32` | Microsoft Stream 事件。 |
| Project | `35` | Microsoft Project 事件。 |
| SharepointListOperation | `36` | Sharepoint List 事件。 |
| SecurityComplianceAlerts | `40` | 安全和合规警报信号。 |
| ThreatIntelligenceUrl | `41` | 来自 Office 365 Advanced Threat Protection 的安全链接阻止时间和阻止覆盖事件。 |
| ThreatIntelligenceAtpContent | `47` | 来自 Office 365 Advanced Threat Protection 的针对 SharePoint、OneDrive for Business 和 Microsoft Teams 中文件的网络钓鱼和恶意软件事件。 |

### 另请参见

* namespace [Aspose.Email.Clients.Activity](../../aspose.email.clients.activity/)
* assembly [Aspose.Email](../../)


