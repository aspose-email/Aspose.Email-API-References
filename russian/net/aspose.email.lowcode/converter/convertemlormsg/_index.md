---
title: "Converter.ConvertEmlOrMsg"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод Converter. Преобразует файл электронной почты в конкретный формат, если он ещё не находится в этом формате"
type: docs
weight: 30
url: /ru/net/aspose.email.lowcode/converter/convertemlormsg/
---
## Converter.ConvertEmlOrMsg method

Конвертирует файл электронной почты в указанный формат, если он ещё не находится в этом формате.

```csharp
public static Task ConvertEmlOrMsg(Stream input, string nameWithExtension, IOutputHandler handler, 
    string outputType)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| input | Stream | Поток входных данных электронной почты. |
| nameWithExtension | String | Имя файла с расширением. |
| handler | IOutputHandler | Обработчик вывода для записи результата. |
| outputType | String | Целевой формат (например, "eml", "msg", "html", "mht", "mhtml"). |

### Возвращаемое значение

Задача, представляющая асинхронную операцию.

## Примеры

```csharp
using var input = File.OpenRead("email.eml");
var outputHandler = new FolderOutputHandler("C:\\Converted");
await Converter.ConvertEmlOrMsg(input, "email.eml", outputHandler, "html");
```

### См. также

* interface [IOutputHandler](../../ioutputhandler/)
* class [Converter](../)
* namespace [Aspose.Email.LowCode](../../converter/)
* assembly [Aspose.Email](../../../)


