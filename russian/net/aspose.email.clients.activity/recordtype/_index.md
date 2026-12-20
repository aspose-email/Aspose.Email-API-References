---
title: "Перечисление RecordType"
second_title: "Aspose.Email для .NET справка по API"
description: "Перечисление Aspose.Email.Clients.Activity.RecordType. Типы аудиторских записей"
type: docs
weight: 1320
url: /ru/net/aspose.email.clients.activity/recordtype/
---
## RecordType enumeration

Типы записей аудита

```csharp
public enum RecordType
```

### Значения

| Имя | Значение | Описание |
| --- | --- | --- |
| ExchangeAdmin | `1` | События из журнала аудита администратора Exchange. |
| ExchangeItem | `2` | События из журнала аудита почтового ящика Exchange для действий, выполняемых над отдельным элементом, например создание или получение сообщения электронной почты. |
| ExchangeItemGroup | `3` | События из журнала аудита почтового ящика Exchange для действий, которые могут быть выполнены над несколькими элементами, например перемещение или удаление одного или нескольких сообщений электронной почты. |
| SharePoint | `4` | События SharePoint. |
| SharePointFileOperation | `6` | События операций с файлами SharePoint. |
| AzureActiveDirectory | `8` | События Azure Active Directory. |
| AzureActiveDirectoryAccountLogon | `9` | События входа в Azure Active Directory OrgId (устаревающие). |
| DataCenterSecurityCmdlet | `10` | События командлетов безопасности дата-центра. |
| ComplianceDLPSharePoint | `11` | События защиты от потери данных (DLP) в SharePoint и OneDrive for Business. |
| Sway | `12` | События службы Sway и клиентов. |
| ComplianceDLPExchange | `13` | События защиты от потери данных (DLP) в Exchange, когда они настроены через единый DLP‑политику. События DLP, основанные на правилах транспортировки Exchange, не поддерживаются. |
| SharePointSharingOperation | `14` | События совместного доступа в SharePoint. |
| AzureActiveDirectoryStsLogon | `15` | События входа в Secure Token Service (STS) в Azure Active Directory. |
| SecurityComplianceCenterEOPCmdlet | `18` |  |
| PowerBIAudit | `20` | События Power BI. |
| CRM | `21` | События Microsoft CRM. |
| Yammer | `22` | События Yammer. |
| SkypeForBusinessCmdlets | `23` | События Skype for Business. |
| Discovery | `24` |  |
| MicrosoftTeams | `25` | События из Microsoft Teams. |
| MicrosoftTeamsAddOns | `26` | События из дополнений Microsoft Teams. |
| MicrosoftTeamsSettingsOperation | `27` | Изменения настроек в Microsoft Teams. |
| ThreatIntelligence | `28` | События фишинга и вредоносного ПО из Exchange Online Protection и Office 365 Advanced Threat Protection. |
| MicrosoftFlow | `30` | События Microsoft Flow. |
| MicrosoftStream | `32` | События Microsoft Stream. |
| Project | `35` | События Microsoft Project. |
| SharepointListOperation | `36` | События списка Sharepoint. |
| SecurityComplianceAlerts | `40` | Сигналы оповещений по безопасности и соответствию. |
| ThreatIntelligenceUrl | `41` | События времени блокировки безопасных ссылок и отмены блокировки из Office 365 Advanced Threat Protection. |
| ThreatIntelligenceAtpContent | `47` | События фишинга и вредоносного ПО для файлов в SharePoint, OneDrive for Business и Microsoft Teams из Office 365 Advanced Threat Protection. |

### См. также

* namespace [Aspose.Email.Clients.Activity](../../aspose.email.clients.activity/)
* assembly [Aspose.Email](../../)


