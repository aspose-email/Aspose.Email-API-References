---
title: "MessageStore.ChangeDisplayName"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MessageStore. Изменяет отображаемое имя PST"
type: docs
weight: 40
url: /ru/net/aspose.email.storage.pst/messagestore/changedisplayname/
---
## MessageStore.ChangeDisplayName method

Изменяет отображаемое имя PST.

```csharp
public void ChangeDisplayName(string newName)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| newName | String | Новое отображаемое имя. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *newName* равно `null` или пусто. |
| NotImplementedException | PST находится в формате ANSI, который нельзя редактировать. |
| InvalidOperationException | У хранилища сообщений нет свойства отображаемого имени для изменения. |

### См. также

* class [MessageStore](../)
* namespace [Aspose.Email.Storage.Pst](../../messagestore/)
* assembly [Aspose.Email](../../../)


