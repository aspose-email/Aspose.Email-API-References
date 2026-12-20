---
title: "Converter.ConvertToMht"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод Converter. Преобразует сообщение электронной почты в формат MHT"
type: docs
weight: 60
url: /ru/net/aspose.email.lowcode/converter/converttomht/
---
## Converter.ConvertToMht method

Конвертирует сообщение электронной почты в формат MHT.

```csharp
public static Task ConvertToMht(Stream input, string nameWithExtension, IOutputHandler handler)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| input | Stream | Поток входных данных электронной почты. |
| nameWithExtension | String | Исходное имя файла. |
| handler | IOutputHandler | Обработчик вывода, который получит файл .mht. |

### Возвращаемое значение

Завершённая задача.

## Примеры

```csharp
using var input = File.OpenRead("mail.eml");
var handler = new FolderOutputHandler("C:\\Out");
await Converter.ConvertToMht(input, "mail.eml", handler);
```

### См. также

* interface [IOutputHandler](../../ioutputhandler/)
* class [Converter](../)
* namespace [Aspose.Email.LowCode](../../converter/)
* assembly [Aspose.Email](../../../)


