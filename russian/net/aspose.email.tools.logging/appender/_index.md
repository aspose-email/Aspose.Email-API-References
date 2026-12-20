---
title: "Класс Appender"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Tools.Logging.Appender. Представляет базовый класс для Appender"
type: docs
weight: 19590
url: /ru/net/aspose.email.tools.logging/appender/
---
## Appender class

Представляет базовый класс для Appender.

```csharp
public abstract class Appender : IAppender, IDisposable
```

## Свойства

| Имя | Описание |
| --- | --- |
| [Formatter](../../aspose.email.tools.logging/appender/formatter/) { get; set; } | Получает или задает форматировщик. |

## Методы

| Имя | Описание |
| --- | --- |
| abstract [Append](../../aspose.email.tools.logging/appender/append/)(LogEntry) | Добавляет указанную запись журнала в appender. |
| virtual [AppendHeader](../../aspose.email.tools.logging/appender/appendheader/)() | Начинает файл журнала с определённого заголовка. |
| virtual [Close](../../aspose.email.tools.logging/appender/close/)() | Закрывает appender. |
| [Dispose](../../aspose.email.tools.logging/appender/dispose/)() | Освобождает неуправляемые ресурсы, используемые Appender. |
| virtual [Initialize](../../aspose.email.tools.logging/appender/initialize/)() | Инициализирует экземпляр appender. |

### См. также

* interface [IAppender](../iappender/)
* namespace [Aspose.Email.Tools.Logging](../../aspose.email.tools.logging/)
* assembly [Aspose.Email](../../)


