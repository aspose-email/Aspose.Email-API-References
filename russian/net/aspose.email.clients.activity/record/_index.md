---
title: "Class Record"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.Clients.Activity.Record class. Запись аудита журнала"
type: docs
weight: 1310
url: /ru/net/aspose.email.clients.activity/record/
---
## Record class

Запись журнала аудита

```csharp
public class Record
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [Record](record/)() | Конструктор по умолчанию. |

## Свойства

| Имя | Описание |
| --- | --- |
| [AzureActiveDirectoryEventType](../../aspose.email.clients.activity/record/azureactivedirectoryeventtype/) { get; set; } | Получает или задает тип события Azure AD. Обязательно: Да |
| [Client](../../aspose.email.clients.activity/record/client/) { get; set; } | Получает или задает детали о клиентском устройстве, ОС устройства и браузере устройства, использованных для события входа в аккаунт. Обязательно: Нет |
| [ClientIP](../../aspose.email.clients.activity/record/clientip/) { get; set; } | Получает или задает IP‑адрес устройства, использованного при регистрации активности. IP‑адрес отображается в формате IPv4 или IPv6. Обязательно: Да |
| [CreationTime](../../aspose.email.clients.activity/record/creationtime/) { get; set; } | Получает или задает дату и время в координированном всемирном времени (UTC), когда пользователь выполнил действие. Обязательно: Да |
| [ExtendedProperties](../../aspose.email.clients.activity/record/extendedproperties/) { get; set; } | Получает или задает список расширенных свойств для изменяемой настройки. Каждое свойство будет иметь имя и значение. Обязательно: Нет |
| [Id](../../aspose.email.clients.activity/record/id/) { get; set; } | Получает или задает уникальный идентификатор записи аудита. Обязательно: Да |
| [LoginStatus](../../aspose.email.clients.activity/record/loginstatus/) { get; set; } | Получает или задает статус входа. Обязательно: Да |
| [ObjectId](../../aspose.email.clients.activity/record/objectid/) { get; set; } | Получает или задает идентификатор объекта. Для активности SharePoint и OneDrive for Business — полное имя пути к файлу или папке, к которым обратился пользователь. Для аудита администрирования Exchange — имя объекта, изменённого cmdlet. Обязательно: Нет |
| [Operation](../../aspose.email.clients.activity/record/operation/) { get; set; } | Получает или задает имя действия пользователя или администратора. Для описания наиболее распространённых операций/деятельностей см. Поиск в журнале аудита в Центре защиты Office 365. Для действий администратора Exchange это свойство указывает имя выполненной команды cmdlet. Для событий Dlp это может быть "DlpRuleMatch", "DlpRuleUndo" или "DlpInfo", которые описаны в разделе "DLP schema" ниже. Обязательно: Да |
| [OrganizationId](../../aspose.email.clients.activity/record/organizationid/) { get; set; } | Получает или задает GUID вашего арендатора Office 365 организации. Это значение всегда будет одинаковым для вашей организации, независимо от сервиса Office 365, в котором оно используется. Обязательно: Да |
| [RecordType](../../aspose.email.clients.activity/record/recordtype/) { get; set; } | Получает или задает тип операции, указанный в записи. Обязательно: Да |
| [ResultStatus](../../aspose.email.clients.activity/record/resultstatus/) { get; set; } | Получает или задает значение, указывающее, было ли действие (указанное в свойстве Operation) успешным или нет. Обязательно: Нет |
| [UserDomain](../../aspose.email.clients.activity/record/userdomain/) { get; set; } | Получает или задает информацию об идентичности арендатора (Tenant Identity Information, TII). Обязательно: Да |
| [UserId](../../aspose.email.clients.activity/record/userid/) { get; set; } | Получает или задает UPN (User Principal Name) пользователя, выполнившего действие (указанное в свойстве Operation), которое привело к записи в журнале; например, my_name@my_domain_name. Обратите внимание, что записи о действиях, выполненных системными учётными записями (например, SHAREPOINT\\system или NT AUTHORITY\\SYSTEM), также включаются. Обязательно: Да |
| [UserKey](../../aspose.email.clients.activity/record/userkey/) { get; set; } | Получает или задает альтернативный идентификатор для пользователя, указанного в свойстве UserId. Например, это свойство заполняется уникальным идентификатором паспорта (PUID) для событий, выполненных пользователями в SharePoint, OneDrive for Business и Exchange. Это свойство также может указывать то же значение, что и свойство UserID, для событий в других сервисах и событий, выполненных системными учётными записями. Обязательно: Да |
| [UserType](../../aspose.email.clients.activity/record/usertype/) { get; set; } | Получает или задает тип пользователя, выполнившего операцию. Обязательно: Да |
| [Workload](../../aspose.email.clients.activity/record/workload/) { get; set; } | Получает или задает сервис Office 365, в котором произошло действие. Обязательно: Нет |

### См. также

* namespace [Aspose.Email.Clients.Activity](../../aspose.email.clients.activity/)
* assembly [Aspose.Email](../../)


