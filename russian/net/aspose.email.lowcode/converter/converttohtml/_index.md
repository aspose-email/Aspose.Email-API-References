---
title: "Converter.ConvertToHtml"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод Converter. Преобразует сообщение электронной почты в формат HTML"
type: docs
weight: 50
url: /ru/net/aspose.email.lowcode/converter/converttohtml/
---
## Converter.ConvertToHtml method

Конвертирует сообщение электронной почты в формат HTML.

```csharp
public static Task ConvertToHtml(Stream input, string nameWithExtension, IOutputHandler handler)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| input | Stream | Поток входных данных электронной почты. |
| nameWithExtension | String | Исходное имя файла. |
| handler | IOutputHandler | Обработчик вывода, который получит файл .html. |

### Возвращаемое значение

Завершённая задача.

## Примеры

```csharp
using var input = File.OpenRead("mail.msg");
var handler = new FolderOutputHandler("C:\\Out");
await Converter.ConvertToHtml(input, "mail.msg", handler);
```

### См. также

* interface [IOutputHandler](../../ioutputhandler/)
* class [Converter](../)
* namespace [Aspose.Email.LowCode](../../converter/)
* assembly [Aspose.Email](../../../)


