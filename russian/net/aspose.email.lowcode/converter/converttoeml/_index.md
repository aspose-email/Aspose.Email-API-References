---
title: "Converter.ConvertToEml"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод Converter. Преобразует сообщение электронной почты в формат EML"
type: docs
weight: 40
url: /ru/net/aspose.email.lowcode/converter/converttoeml/
---
## Converter.ConvertToEml method

Конвертирует сообщение электронной почты в формат EML.

```csharp
public static Task ConvertToEml(Stream input, string nameWithExtension, IOutputHandler handler)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| input | Stream | Поток входных данных электронной почты. |
| nameWithExtension | String | Исходное имя файла. |
| handler | IOutputHandler | Обработчик вывода, который будет получать файл .eml. |

### Возвращаемое значение

Завершённая задача.

## Примеры

```csharp
using var input = File.OpenRead("message.msg");
var handler = new FolderOutputHandler("C:\\Output");
await Converter.ConvertToEml(input, "message.msg", handler);
```

### См. также

* interface [IOutputHandler](../../ioutputhandler/)
* class [Converter](../)
* namespace [Aspose.Email.LowCode](../../converter/)
* assembly [Aspose.Email](../../../)


