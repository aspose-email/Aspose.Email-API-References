---
title: "Класс O365EmailMessageActivity"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.Clients.Activity.O365EmailMessageActivity класс. Расширяет общую схему свойствами, специфичными для данных Office 365 Advanced Threat Protection и Threat Intelligence. События Office 365 Advanced Threat Protection (ATP) и Threat Intelligence доступны клиентам Office 365, имеющим подписку ATP Threat Intelligence или E5. Каждое событие в ленте ATP и Threat Intelligence соответствует электронному письму, отправленному или полученному пользователем организации, при этом обнаружения выполняются во время доставки сообщения и при автоматическом удалении в нулевой час."
type: docs
weight: 1250
url: /ru/net/aspose.email.clients.activity/o365emailmessageactivity/
---
## O365EmailMessageActivity class

Расширяет общую схему свойствами, специфичными для данных Office 365 Advanced Threat Protection и Threat Intelligence. События Office 365 Advanced Threat Protection (ATP) и Threat Intelligence доступны клиентам Office 365, имеющим подписку ATP, Threat Intelligence или E5. Каждое событие в ленте ATP и Threat Intelligence соответствует электронному письму, отправленному или полученному пользователем организации, при этом обнаружения выполняются над сообщениями во время доставки и при Zero hour auto purge.

```csharp
public class O365EmailMessageActivity : Content
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [O365EmailMessageActivity](o365emailmessageactivity/)() | Конструктор по умолчанию. |

## Свойства

| Имя | Описание |
| --- | --- |
| [AttachmentData](../../aspose.email.clients.activity/o365emailmessageactivity/attachmentdata/) { get; set; } | Данные о вложениях в электронном письме, которое вызвало событие. Обязательно: Нет |
| [ClientIP](../../aspose.email.clients.activity/content/clientip/) { get; set; } | IP-адрес устройства, использованного при регистрации действия. IP-адрес отображается в формате IPv4 или IPv6. Обязательно: Да |
| [CreationTime](../../aspose.email.clients.activity/content/creationtime/) { get; set; } | Дата и время в координированном всемирном времени (UTC), когда пользователь выполнил действие. Обязательно: Да |
| [DetectionMethod](../../aspose.email.clients.activity/o365emailmessageactivity/detectionmethod/) { get; set; } | Метод или технология, используемые Office 365 ATP для обнаружения. Обязательно: Да |
| [DetectionType](../../aspose.email.clients.activity/o365emailmessageactivity/detectiontype/) { get; set; } | Тип обнаружения. Обязательно: Да |
| [Id](../../aspose.email.clients.activity/content/id/) { get; set; } | Уникальный идентификатор записи аудита. Обязательно: Да |
| [InternetMessageId](../../aspose.email.clients.activity/o365emailmessageactivity/internetmessageid/) { get; set; } | Internet Message Id. Обязательно: Да |
| [NetworkMessageId](../../aspose.email.clients.activity/o365emailmessageactivity/networkmessageid/) { get; set; } | Exchange Online Network Message Id. Обязательно: Да |
| [ObjectId](../../aspose.email.clients.activity/content/objectid/) { get; set; } | Для активности SharePoint и OneDrive for Business — полное имя пути к файлу или папке, к которым обратился пользователь. Для аудита администрирования Exchange — имя объекта, изменённого cmdlet. Обязательно: Нет |
| [Operation](../../aspose.email.clients.activity/content/operation/) { get; set; } | Имя действия пользователя или администратора. Описание наиболее распространённых операций/действий см. в разделе Поиск аудита в Центре защиты Office 365. Для активности администрирования Exchange это свойство указывает имя выполненного cmdlet. Для событий Dlp это может быть "DlpRuleMatch", "DlpRuleUndo" или "DlpInfo", описанные в разделе "DLP schema" ниже. Обязательно: Да |
| [OrganizationId](../../aspose.email.clients.activity/content/organizationid/) { get; set; } | GUID вашего арендатора Office 365 организации. Это значение всегда будет одинаковым для вашей организации, независимо от сервиса Office 365, в котором оно используется. Обязательно: Да |
| [P1Sender](../../aspose.email.clients.activity/o365emailmessageactivity/p1sender/) { get; set; } | Путь возврата отправителя электронного письма. Обязательно: Да |
| [P2Sender](../../aspose.email.clients.activity/o365emailmessageactivity/p2sender/) { get; set; } | Отправитель электронного письма. Обязательно: Да |
| [Recipients](../../aspose.email.clients.activity/o365emailmessageactivity/recipients/) { get; set; } | Массив получателей электронного письма. Обязательно: Да |
| [RecordType](../../aspose.email.clients.activity/content/recordtype/) { get; set; } | Тип операции, указанный в записи. Обязательно: Да |
| [ResultStatus](../../aspose.email.clients.activity/content/resultstatus/) { get; set; } | Указывает, было ли действие (указанное в свойстве Operation) успешным. Возможные значения: Succeeded, PartiallySucceded или Failed. Для активности администрирования Exchange значение либо True, либо False. Обязательно: Нет |
| [Scope](../../aspose.email.clients.activity/content/scope/) { get; set; } | Было ли это событие создано обслуживаемым сервисом O365 или сервером on-premises? Возможные значения: online и onprem. Обратите внимание, что SharePoint — единственная нагрузка, в настоящее время отправляющая события с on-premises в O365. Обязательно: Нет |
| [SenderIp](../../aspose.email.clients.activity/o365emailmessageactivity/senderip/) { get; set; } | IP-адрес, отправивший письмо в Office 365. IP-адрес отображается в формате IPv4 или IPv6. Обязательно: Да |
| [Subject](../../aspose.email.clients.activity/o365emailmessageactivity/subject/) { get; set; } | Тема сообщения. Обязательно: Да |
| [UserId](../../aspose.email.clients.activity/content/userid/) { get; set; } | UPN (User Principal Name) пользователя, выполнившего действие (указанное в свойстве Operation), приведшее к записи в журнале; например, my_name@my_domain_name. Обратите внимание, что записи о действиях, выполненных системными учётными записями (например, SHAREPOINT\\system или NT AUTHORITY\\SYSTEM), также включаются. Обязательно: Да |
| [UserKey](../../aspose.email.clients.activity/content/userkey/) { get; set; } | Альтернативный идентификатор пользователя, указанный в свойстве UserId. Например, это свойство заполняется уникальным ID паспорта (PUID) для событий, выполненных пользователями в SharePoint, OneDrive for Business и Exchange. Это свойство также может содержать то же значение, что и свойство UserID, для событий в других сервисах и событий, выполненных системными учётными записями. Обязательно: Да |
| [UserType](../../aspose.email.clients.activity/content/usertype/) { get; set; } | Тип пользователя, выполнившего операцию. Обязательно: Да |
| [Verdict](../../aspose.email.clients.activity/o365emailmessageactivity/verdict/) { get; set; } | Вердикт сообщения. Обязательно: Да |
| [Workload](../../aspose.email.clients.activity/content/workload/) { get; set; } | Сервис Office 365, где произошло действие, в строке Workload. Возможные значения этого свойства: Exchange SharePoint OneDrive AzureActiveDirectory SecurityComplianceCenter Sway ThreatIntelligence. Обязательно: Нет |

### См. также

* class [Content](../content/)
* namespace [Aspose.Email.Clients.Activity](../../aspose.email.clients.activity/)
* assembly [Aspose.Email](../../)


