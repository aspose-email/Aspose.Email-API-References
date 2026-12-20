---
title: "Класс ExchangeMailboxAuditGroupActivity"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Clients.Activity.ExchangeMailboxAuditGroupActivity."
type: docs
weight: 1120
url: /ru/net/aspose.email.clients.activity/exchangemailboxauditgroupactivity/
---
## ExchangeMailboxAuditGroupActivity class

```csharp
public class ExchangeMailboxAuditGroupActivity : Content
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [ExchangeMailboxAuditGroupActivity](exchangemailboxauditgroupactivity/)() | Конструктор по умолчанию. |

## Свойства

| Имя | Описание |
| --- | --- |
| [AffectedItems](../../aspose.email.clients.activity/exchangemailboxauditgroupactivity/affecteditems/) { get; set; } | Информация о каждом элементе в группе. |
| [ClientIP](../../aspose.email.clients.activity/content/clientip/) { get; set; } | IP-адрес устройства, использованного при регистрации действия. IP-адрес отображается в формате IPv4 или IPv6. Обязательно: Да |
| [CreationTime](../../aspose.email.clients.activity/content/creationtime/) { get; set; } | Дата и время в координированном всемирном времени (UTC), когда пользователь выполнил действие. Обязательно: Да |
| [CrossMailboxOperations](../../aspose.email.clients.activity/exchangemailboxauditgroupactivity/crossmailboxoperations/) { get; set; } | Указывает, включала ли операция более одной почтовой коробки. |
| [DestFolder](../../aspose.email.clients.activity/exchangemailboxauditgroupactivity/destfolder/) { get; set; } | Папка назначения для операций, таких как перемещение. |
| [DestMailboxId](../../aspose.email.clients.activity/exchangemailboxauditgroupactivity/destmailboxid/) { get; set; } | Устанавливается только если параметр CrossMailboxOperations имеет значение True. Указывает GUID целевой почтовой коробки. |
| [DestMailboxOwnerMasterAccountSid](../../aspose.email.clients.activity/exchangemailboxauditgroupactivity/destmailboxownermasteraccountsid/) { get; set; } | Устанавливается только если параметр CrossMailboxOperations имеет значение True. Указывает SID главного аккаунта владельца целевой почтовой коробки. |
| [DestMailboxOwnerSid](../../aspose.email.clients.activity/exchangemailboxauditgroupactivity/destmailboxownersid/) { get; set; } | Устанавливается только если параметр CrossMailboxOperations имеет значение True. Указывает SID целевого почтового ящика. |
| [DestMailboxOwnerUPN](../../aspose.email.clients.activity/exchangemailboxauditgroupactivity/destmailboxownerupn/) { get; set; } | Устанавливается только если параметр CrossMailboxOperations имеет значение True. Указывает UPN владельца целевого почтового ящика. |
| [Folder](../../aspose.email.clients.activity/exchangemailboxauditgroupactivity/folder/) { get; set; } | Папка, в которой находится группа элементов. |
| [Folders](../../aspose.email.clients.activity/exchangemailboxauditgroupactivity/folders/) { get; set; } | Информация об исходных папках, участвующих в операции; например, если папки выбраны и затем удалены. |
| [Id](../../aspose.email.clients.activity/content/id/) { get; set; } | Уникальный идентификатор записи аудита. Обязательно: Да |
| [ObjectId](../../aspose.email.clients.activity/content/objectid/) { get; set; } | Для активности SharePoint и OneDrive for Business — полное имя пути к файлу или папке, к которым обратился пользователь. Для аудита администрирования Exchange — имя объекта, изменённого cmdlet. Обязательно: Нет |
| [Operation](../../aspose.email.clients.activity/content/operation/) { get; set; } | Имя действия пользователя или администратора. Описание наиболее распространённых операций/действий см. в разделе Поиск аудита в Центре защиты Office 365. Для активности администрирования Exchange это свойство указывает имя выполненного cmdlet. Для событий Dlp это может быть "DlpRuleMatch", "DlpRuleUndo" или "DlpInfo", описанные в разделе "DLP schema" ниже. Обязательно: Да |
| [OrganizationId](../../aspose.email.clients.activity/content/organizationid/) { get; set; } | GUID вашего арендатора Office 365 организации. Это значение всегда будет одинаковым для вашей организации, независимо от сервиса Office 365, в котором оно используется. Обязательно: Да |
| [RecordType](../../aspose.email.clients.activity/content/recordtype/) { get; set; } | Тип операции, указанный в записи. Обязательно: Да |
| [ResultStatus](../../aspose.email.clients.activity/content/resultstatus/) { get; set; } | Указывает, было ли действие (указанное в свойстве Operation) успешным. Возможные значения: Succeeded, PartiallySucceded или Failed. Для активности администрирования Exchange значение либо True, либо False. Обязательно: Нет |
| [Scope](../../aspose.email.clients.activity/content/scope/) { get; set; } | Было ли это событие создано обслуживаемым сервисом O365 или сервером on-premises? Возможные значения: online и onprem. Обратите внимание, что SharePoint — единственная нагрузка, в настоящее время отправляющая события с on-premises в O365. Обязательно: Нет |
| [UserId](../../aspose.email.clients.activity/content/userid/) { get; set; } | UPN (User Principal Name) пользователя, выполнившего действие (указанное в свойстве Operation), приведшее к записи в журнале; например, my_name@my_domain_name. Обратите внимание, что записи о действиях, выполненных системными учётными записями (например, SHAREPOINT\\system или NT AUTHORITY\\SYSTEM), также включаются. Обязательно: Да |
| [UserKey](../../aspose.email.clients.activity/content/userkey/) { get; set; } | Альтернативный идентификатор пользователя, указанный в свойстве UserId. Например, это свойство заполняется уникальным ID паспорта (PUID) для событий, выполненных пользователями в SharePoint, OneDrive for Business и Exchange. Это свойство также может содержать то же значение, что и свойство UserID, для событий в других сервисах и событий, выполненных системными учётными записями. Обязательно: Да |
| [UserType](../../aspose.email.clients.activity/content/usertype/) { get; set; } | Тип пользователя, выполнившего операцию. Обязательно: Да |
| [Workload](../../aspose.email.clients.activity/content/workload/) { get; set; } | Сервис Office 365, где произошло действие, в строке Workload. Возможные значения этого свойства: Exchange SharePoint OneDrive AzureActiveDirectory SecurityComplianceCenter Sway ThreatIntelligence. Обязательно: Нет |

### См. также

* class [Content](../content/)
* namespace [Aspose.Email.Clients.Activity](../../aspose.email.clients.activity/)
* assembly [Aspose.Email](../../)


