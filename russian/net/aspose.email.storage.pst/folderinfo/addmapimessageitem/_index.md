---
title: "FolderInfo.AddMapiMessageItem"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод FolderInfo. Добавляет сообщение, контакт, встречу, задачу, заметку или элемент журнала в папку"
type: docs
weight: 140
url: /ru/net/aspose.email.storage.pst/folderinfo/addmapimessageitem/
---
## FolderInfo.AddMapiMessageItem method

Добавляет сообщение, контакт, встречу, собрание, задачу, заметку или запись журнала в папку.

```csharp
public string AddMapiMessageItem(IMapiMessageItem item)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| элемент | IMapiMessageItem | Элемент для добавления. |

### Возвращаемое значение

Идентификатор записи добавленного элемента.

### Исключения

| исключение | условие |
| --- | --- |
| NotImplementedException | PST находится в формате ANSI, который нельзя редактировать. |
| ArgumentNullException | *item* равно `null`. |
| InvalidOperationException | PST открыт только для чтения. |
| NotSupportedException | Класс сообщения *item* не является IPM.Note, IPM.StickyNote, IPM.Contact, IPM.Activity, IPM.Appointment, IPM.Schedule.Meeting или IPM.Task. |
| InvalidOperationException | Класс сообщения *item* не соответствует классу контейнера папки. |

### См. также

* interface [IMapiMessageItem](../../../aspose.email.mapi/imapimessageitem/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)


