---
title: "Converter.Convert"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод Converter. Определяет тип файла электронной почты по его расширению и передаёт обработку соответствующему конвертеру"
type: docs
weight: 20
url: /ru/net/aspose.email.lowcode/converter/convert/
---
## Converter.Convert method

Определяет тип файла электронной почты по его расширению и передаёт управление соответствующему конвертеру.

```csharp
public static Task Convert(Stream input, string nameWithExtension, IOutputHandler handler, 
    string outputType)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| input | Stream | Входной поток, представляющий файл электронной почты. |
| nameWithExtension | String | Исходное имя файла с его расширением. |
| handler | IOutputHandler | Обработчик вывода, отвечающий за запись преобразованного файла. |
| outputType | String | Желаемый формат вывода (например, "eml", "msg", "html"). |

### Возвращаемое значение

Задача, представляющая асинхронную операцию конвертации.

## Примеры

```csharp
using var input = File.OpenRead("email.msg");
var outputHandler = new FolderOutputHandler("C:\\Output");
await Converter.Convert(input, "email.msg", outputHandler, "eml");
```

### См. также

* interface [IOutputHandler](../../ioutputhandler/)
* class [Converter](../)
* namespace [Aspose.Email.LowCode](../../converter/)
* assembly [Aspose.Email](../../../)


