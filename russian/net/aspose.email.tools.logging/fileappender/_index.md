---
title: "Класс FileAppender"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.Tools.Logging.FileAppender класс. Представляет файловый аппендер"
type: docs
weight: 19640
url: /ru/net/aspose.email.tools.logging/fileappender/
---
## FileAppender class

Представляет файловый аппендер.

```csharp
public sealed class FileAppender : Appender
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [FileAppender](fileappender/#constructor)() | Инициализирует новый экземпляр класса FileAppender. |
| [FileAppender](fileappender/#constructor_1)(string) | Инициализирует новый экземпляр класса FileAppender. |
| [FileAppender](fileappender/#constructor_3)(string, bool) | Инициализирует новый экземпляр класса FileAppender. |
| [FileAppender](fileappender/#constructor_2)(string, IFormatter) | Инициализирует новый экземпляр класса FileAppender. |
| [FileAppender](fileappender/#constructor_4)(string, bool, IFormatter) | Инициализирует новый экземпляр класса FileAppender. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Encoding](../../aspose.email.tools.logging/fileappender/encoding/) { get; set; } | Получает или задает кодировку. |
| [FileName](../../aspose.email.tools.logging/fileappender/filename/) { get; set; } | Получает или задает имя файла. |
| [Formatter](../../aspose.email.tools.logging/appender/formatter/) { get; set; } | Получает или задает форматировщик. |
| [UseDate](../../aspose.email.tools.logging/fileappender/usedate/) { get; set; } | Получает или задает значение, указывающее, используется ли дата для ведения журнала. |

## Методы

| Имя | Описание |
| --- | --- |
| override [Append](../../aspose.email.tools.logging/fileappender/append/#append)(LogEntry) | Добавляет информацию о записи журнала к аппендеру. |
| [Append](../../aspose.email.tools.logging/fileappender/append/#append_1)(LogEntry[]) | Добавляет набор записей журнала к аппендеру. |
| override [AppendHeader](../../aspose.email.tools.logging/fileappender/appendheader/)() | Начинает файл журнала с определённого заголовка. |
| override [Close](../../aspose.email.tools.logging/fileappender/close/)() | Закрывает appender. |
| [Dispose](../../aspose.email.tools.logging/appender/dispose/)() | Освобождает неуправляемые ресурсы, используемые Appender. |
| virtual [Initialize](../../aspose.email.tools.logging/appender/initialize/)() | Инициализирует экземпляр appender. |

### См. также

* class [Appender](../appender/)
* namespace [Aspose.Email.Tools.Logging](../../aspose.email.tools.logging/)
* assembly [Aspose.Email](../../)


