---
title: "Класс Converter"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.LowCode.Converter class. Предоставляет возможность конвертировать электронные сообщения между различными форматами, такими как EML, MSG, HTML, MHT и MHTML"
type: docs
weight: 16550
url: /ru/net/aspose.email.lowcode/converter/
---
## Converter class

Предоставляет возможность конвертировать электронные сообщения между различными форматами, такими как EML, MSG, HTML, MHT и MHTML.

```csharp
public class Converter
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [Converter](converter/)() | Конструктор по умолчанию. |

## Методы

| Имя | Описание |
| --- | --- |
| static [Convert](../../aspose.email.lowcode/converter/convert/)(Stream, string, IOutputHandler, string) | Определяет тип файла электронной почты по его расширению и передаёт управление соответствующему конвертеру. |
| static [ConvertEmlOrMsg](../../aspose.email.lowcode/converter/convertemlormsg/)(Stream, string, IOutputHandler, string) | Конвертирует файл электронной почты в указанный формат, если он ещё не находится в этом формате. |
| static [ConvertToEml](../../aspose.email.lowcode/converter/converttoeml/)(Stream, string, IOutputHandler) | Конвертирует сообщение электронной почты в формат EML. |
| static [ConvertToHtml](../../aspose.email.lowcode/converter/converttohtml/)(Stream, string, IOutputHandler) | Конвертирует сообщение электронной почты в формат HTML. |
| static [ConvertToMht](../../aspose.email.lowcode/converter/converttomht/)(Stream, string, IOutputHandler) | Конвертирует сообщение электронной почты в формат MHT. |
| static [ConvertToMhtml](../../aspose.email.lowcode/converter/converttomhtml/)(Stream, string, IOutputHandler) | Конвертирует сообщение электронной почты в формат MHTML. |
| static [ConvertToMsg](../../aspose.email.lowcode/converter/converttomsg/)(Stream, string, IOutputHandler) | Конвертирует сообщение электронной почты в формат MSG. |

## Замечания

Этот класс использует подключаемый интерфейс [`IOutputHandler`](../ioutputhandler/) для поддержки гибких мест назначения вывода, таких как запись файлов на диск, в память или в облачное хранилище. Поддерживаемые форматы ввода: - .eml - .msg Поддерживаемые форматы вывода: - eml - msg - html - mht - mhtml

## Примеры

```csharp
using var input = File.OpenRead("inbox/email.eml");
var outputHandler = new FolderOutputHandler("C:\\ConvertedEmails");
await Converter.Convert(input, "email.eml", outputHandler, "html");
```

### См. также

* namespace [Aspose.Email.LowCode](../../aspose.email.lowcode/)
* assembly [Aspose.Email](../../)


