---
title: "Класс FileFormatInfo"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.FileFormatInfo. Информация о формате файла, определённом методом FileFormatUtil.DetectFileFormat"
type: docs
weight: 16330
url: /ru/net/aspose.email/fileformatinfo/
---
## FileFormatInfo class

Информация о формате файла, обнаруженная с помощью `FileFormatUtil.DetectFileFormat`.

```csharp
public class FileFormatInfo
```

## Свойства

| Имя | Описание |
| --- | --- |
| [FileFormatType](../../aspose.email/fileformatinfo/fileformattype/) { get; } | Получает определённый формат файла. |

## Примеры

Следующий пример показывает, как определить форматы файлов электронного сообщения.

[C#]

```csharp
// Определить формат файла и получить определённый формат загрузки
FileFormatInfo info = FileFormatUtil.DetectFileFormat("message.msg");
Console.WriteLine("The message format is: " + info.FileFormatType);
```

[Visual Basic]

```csharp
' Detect file format and Gets the detected load format
Dim info As FileFormatInfo = FileFormatUtil.DetectFileFormat("message.msg")
Console.WriteLine("The message format is: " & info.FileFormatType)
```

### См. также

* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


