---
title: "PersonalStorage.TryToSaveMessage"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод PersonalStorage. Сохраняет сообщение в поток в формате Outlook MSG, сохраняя насколько возможно повреждённое сообщение, которое можно прочитать, вместо того чтобы завершить с ошибкой"
type: docs
weight: 410
url: /ru/net/aspose.email.storage.pst/personalstorage/trytosavemessage/
---
## PersonalStorage.TryToSaveMessage method

Сохраняет сообщение в поток в формате Outlook MSG, сохраняя насколько возможно повреждённое сообщение, которое можно прочитать, вместо того чтобы завершить с ошибкой.

```csharp
public SaveResult TryToSaveMessage(string entryId, Stream stream)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| entryId | String | entry ID сообщения. |
| поток | Stream | Поток для записи. |

### Возвращаемое значение

Объект [`SaveResult`](../../saveresult/), который сообщает, было ли сообщение сохранено полностью или частично, и какие свойства не удалось прочитать.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *entryId* равно `null` или пустой. |
| ArgumentNullException | *stream* равно `null`. |

## Примеры

В этом примере восстанавливаются сообщения повреждённого входящего ящика и сообщаются те, которые были сохранены только частично.

[C#]

```csharp
using (var pst = PersonalStorage.FromFile("damaged.pst", false))
{
    var inbox = pst.GetPredefinedFolder(StandardIpmFolder.Inbox);
    int count = 0;

    // FindMessages работает даже если список сообщений в папке повреждён.
    foreach (string entryId in pst.FindMessages(inbox.EntryIdString))
    {
        using (var stream = File.Create($"message_{++count}.msg"))
        {
            SaveResult result = pst.TryToSaveMessage(entryId, stream);
            if (result.Status != SaveStatus.Success)
            {
                Console.WriteLine($"message_{count}.msg: {result.Status}, " +
                                  $"{result.MissedProperties.Count} properties lost");
            }
        }
    }
}
```

[Visual Basic]

```csharp
Using pst As PersonalStorage = PersonalStorage.FromFile("damaged.pst", False)
    Dim inbox As FolderInfo = pst.GetPredefinedFolder(StandardIpmFolder.Inbox)
    Dim count As Integer = 0

    ' FindMessages works even when the message list of the folder is damaged
    For Each entryId As String In pst.FindMessages(inbox.EntryIdString)
        count += 1
        Using stream As FileStream = File.Create($"message_{count}.msg")
            Dim result As SaveResult = pst.TryToSaveMessage(entryId, stream)
            If result.Status <> SaveStatus.Success Then
                Console.WriteLine($"message_{count}.msg: {result.Status}, " &
                                  $"{result.MissedProperties.Count} properties lost")
            End If
        End Using
    Next
End Using
```

### См. также

* class [SaveResult](../../saveresult/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


