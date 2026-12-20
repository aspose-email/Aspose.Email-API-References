---
title: "Класс InlineAttachmentExtractor"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Mapi.InlineAttachmentExtractor. Извлекает файлы, упакованные в пакет MSO, например вложение oledata.mso, которое Outlook добавляет к сообщениям с встроенными изображениями или объектами"
type: docs
weight: 16750
url: /ru/net/aspose.email.mapi/inlineattachmentextractor/
---
## InlineAttachmentExtractor class

Извлекает файлы, упакованные в пакет MSO, например вложение `oledata.mso`, которое Outlook добавляет к сообщениям с встроенными изображениями или объектами.

```csharp
public static class InlineAttachmentExtractor
```

## Методы

| Имя | Описание |
| --- | --- |
| static [EnumerateMsoPackage](../../aspose.email.mapi/inlineattachmentextractor/enumeratemsopackage/)(Stream) | Читает пакет MSO и возвращает содержащиеся в нём файлы. |

## Примеры

В этом примере находится вложение `oledata.mso` сообщения и сохраняются все содержащиеся в нём файлы.

[C#]

```csharp
var msg = MapiMessage.Load("message.msg");

foreach (var attachment in msg.Attachments)
{
    if (attachment.LongFileName != "oledata.mso")
        continue;

    using (Stream package = attachment.OpenRead())
    {
        IDictionary<string, byte[]> files = InlineAttachmentExtractor.EnumerateMsoPackage(package);
        foreach (var file in files)
        {
            // ключ — это идентификатор, который тело сообщения использует для ссылки на файл
            File.WriteAllBytes(Path.Combine("output", file.Key), file.Value);
        }
    }
}
```

[Visual Basic]

```csharp
Dim msg = MapiMessage.Load("message.msg")

For Each attachment In msg.Attachments
    If attachment.LongFileName <> "oledata.mso" Then Continue For

    Using package As Stream = attachment.OpenRead()
        Dim files As IDictionary(Of String, Byte()) = InlineAttachmentExtractor.EnumerateMsoPackage(package)
        For Each file In files
            ' the key is the identifier the message body uses to refer to the file
            System.IO.File.WriteAllBytes(Path.Combine("output", file.Key), file.Value)
        Next
    End Using
Next
```

### См. также

* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


