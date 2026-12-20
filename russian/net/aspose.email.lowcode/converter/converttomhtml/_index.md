---
title: "Converter.ConvertToMhtml"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод Converter. Преобразует сообщение электронной почты в формат MHTML"
type: docs
weight: 70
url: /ru/net/aspose.email.lowcode/converter/converttomhtml/
---
## Converter.ConvertToMhtml method

Конвертирует сообщение электронной почты в формат MHTML.

```csharp
public static Task ConvertToMhtml(Stream input, string nameWithExtension, IOutputHandler handler)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| input | Stream | Поток входных данных электронной почты. |
| nameWithExtension | String | Исходное имя файла. |
| handler | IOutputHandler | Обработчик вывода, который получит файл .mhtml. |

### Возвращаемое значение

Завершённая задача.

## Примеры

```csharp
using var input = File.OpenRead("mail.msg");
var handler = new FolderOutputHandler("C:\\Out");
await Converter.ConvertToMhtml(input, "mail.msg", handler);
```

### См. также

* interface [IOutputHandler](../../ioutputhandler/)
* class [Converter](../)
* namespace [Aspose.Email.LowCode](../../converter/)
* assembly [Aspose.Email](../../../)


