---
title: "Класс Notebook"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.Clients.Graph.Notebook класс. https//docs.microsoft.com/enus/graph/api/resources/notebookviewgraphrest1.0 Блокнот OneNote"
type: docs
weight: 14750
url: /ru/net/aspose.email.clients.graph/notebook/
---
## Notebook class

https://docs.microsoft.com/en-us/graph/api/resources/notebook?view=graph-rest-1.0 OneNote блокнот.

```csharp
public class Notebook
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [Notebook](notebook/)() | Конструктор по умолчанию. |

## Свойства

| Имя | Описание |
| --- | --- |
| [CreatedBy](../../aspose.email.clients.graph/notebook/createdby/) { get; } | Идентификация пользователя, устройства и приложения, создавших элемент. Только для чтения. |
| [CreatedDateTime](../../aspose.email.clients.graph/notebook/createddatetime/) { get; } | Дата и время создания блокнота. Метка времени представляет информацию о дате и времени в формате ISO 8601 и всегда указана во времени UTC. Например, полночь UTC 1 января 2014 г будет выглядеть так: '2014-01-01T00:00:00Z'. Только для чтения. |
| [DisplayName](../../aspose.email.clients.graph/notebook/displayname/) { get; set; } | Имя блокнота. |
| [Id](../../aspose.email.clients.graph/notebook/id/) { get; } | Уникальный идентификатор блокнота. Только для чтения. |
| [IsCreatedDateTimeSpecified](../../aspose.email.clients.graph/notebook/iscreateddatetimespecified/) { get; set; } | Указывает, задано ли свойство CreatedDateTime. |
| [IsDefault](../../aspose.email.clients.graph/notebook/isdefault/) { get; } | Указывает, является ли это блокнотом по умолчанию пользователя. Только для чтения. |
| [IsDefaultSpecified](../../aspose.email.clients.graph/notebook/isdefaultspecified/) { get; set; } | Указывает, задано ли свойство IsDefault. |
| [IsLastModifiedDateTimeSpecified](../../aspose.email.clients.graph/notebook/islastmodifieddatetimespecified/) { get; set; } | Указывает, задано ли свойство LastModifiedDateTime. |
| [IsShared](../../aspose.email.clients.graph/notebook/isshared/) { get; } | Указывает, является ли блокнот общим. Если true, содержимое блокнота может быть видно людям, кроме владельца. Только для чтения. |
| [IsSharedSpecified](../../aspose.email.clients.graph/notebook/issharedspecified/) { get; set; } | Указывает, задано ли свойство IsShared. |
| [LastModifiedBy](../../aspose.email.clients.graph/notebook/lastmodifiedby/) { get; } | Идентификация пользователя, устройства и приложения, создавших элемент. Только для чтения. |
| [LastModifiedDateTime](../../aspose.email.clients.graph/notebook/lastmodifieddatetime/) { get; } | Дата и время последнего изменения блокнота. Метка времени представляет информацию о дате и времени в формате ISO 8601 и всегда указана во времени UTC. Например, полночь UTC 1 января 2014 г будет выглядеть так: '2014-01-01T00:00:00Z'. Только для чтения. |
| [Links](../../aspose.email.clients.graph/notebook/links/) { get; set; } | Ссылки для открытия блокнота. Ссылка oneNoteClientURL открывает блокнот в нативном клиенте OneNote, если он установлен. Ссылка oneNoteWebURL открывает блокнот в OneNote в вебе. |
| [SectionGroupsUrl](../../aspose.email.clients.graph/notebook/sectiongroupsurl/) { get; } | URL свойства навигации sectionGroups, которое возвращает все группы разделов в блокноте. Только для чтения. |
| [SectionsUrl](../../aspose.email.clients.graph/notebook/sectionsurl/) { get; } | URL свойства навигации sections, которое возвращает все разделы в блокноте. Только для чтения. |
| [Self](../../aspose.email.clients.graph/notebook/self/) { get; } | Конечная точка, где можно получить детали о блокноте. Только для чтения. |
| [UserRole](../../aspose.email.clients.graph/notebook/userrole/) { get; } | Возможные значения: Owner, Contributor, Reader, None. Owner представляет доступ уровня владельца к блокноту. Contributor представляет доступ чтения/записи к блокноту. Reader представляет доступ только для чтения к блокноту. Только для чтения. |

### См. также

* namespace [Aspose.Email.Clients.Graph](../../aspose.email.clients.graph/)
* assembly [Aspose.Email](../../)


