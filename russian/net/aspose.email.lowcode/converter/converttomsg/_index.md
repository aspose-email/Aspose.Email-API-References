---
title: "Converter.ConvertToMsg"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод Converter. Преобразует сообщение электронной почты в формат MSG"
type: docs
weight: 80
url: /ru/net/aspose.email.lowcode/converter/converttomsg/
---
## Converter.ConvertToMsg method

Конвертирует сообщение электронной почты в формат MSG.

```csharp
public static Task ConvertToMsg(Stream input, string nameWithExtension, IOutputHandler handler)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| input | Stream | Поток входных данных электронной почты. |
| nameWithExtension | String | Исходное имя файла. |
| handler | IOutputHandler | Обработчик вывода, который получит файл .msg. |

### Возвращаемое значение

Завершённая задача.

## Примеры

```csharp
using var input = File.OpenRead("message.eml");
var handler = new FolderOutputHandler("C:\\Output");
await Converter.ConvertToMsg(input, "message.eml", handler);
```

### См. также

* interface [IOutputHandler](../../ioutputhandler/)
* class [Converter](../)
* namespace [Aspose.Email.LowCode](../../converter/)
* assembly [Aspose.Email](../../../)


