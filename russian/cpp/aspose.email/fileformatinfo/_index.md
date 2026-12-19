---
title: "Класс Aspose::Email::FileFormatInfo"
linktitle: "FileFormatInfo"
articleTitle: "FileFormatInfo"
second_title: "Aspose.Email for C++"
description: "Содержит данные, возвращаемые методами обнаружения форматов файлов FileFormatUtil."
type: docs
weight: 10
url: /ru/cpp/aspose.email/fileformatinfo/
---

## FileFormatInfo class

Содержит данные, возвращаемые методами обнаружения форматов файлов FileFormatUtil.

В следующем примере показано, как обнаружить форматы файлов электронного сообщения.

```csharp
// Определить формат файла и получить обнаруженный формат загрузки
FileFormatInfo info = FileFormatUtil.DetectFileFormat("message.msg");
Console.WriteLine("The message format is: " + info.FileFormatType);
```

```vb
' Detect file format and Gets the detected load format
Dim info As FileFormatInfo = FileFormatUtil.DetectFileFormat("message.msg")
Console.WriteLine("The message format is: " & info.FileFormatType)
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [FileFormatInfo](./fileformatinfo/) |  |

## Методы

| Имя | Описание |
| --- | --- |
| [get_FileFormatType](./get_fileformattype/) | Получает тип формата файла. |

