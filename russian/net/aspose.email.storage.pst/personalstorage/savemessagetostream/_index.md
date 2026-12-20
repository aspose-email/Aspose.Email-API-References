---
title: "PersonalStorage.SaveMessageToStream"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод PersonalStorage. Сохраняет сообщение в поток в формате Outlook MSG, не загружая его в MapiMessage"
type: docs
weight: 370
url: /ru/net/aspose.email.storage.pst/personalstorage/savemessagetostream/
---
## PersonalStorage.SaveMessageToStream method

Сохраняет сообщение в поток в формате Outlook MSG, не загружая его в `MapiMessage`.

```csharp
public void SaveMessageToStream(string entryId, Stream stream)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| entryId | String | entry ID сообщения. |
| поток | Stream | Поток для записи. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *entryId* равно `null` или пустой. |
| ArgumentNullException | *stream* равно `null`. |

### См. также

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


