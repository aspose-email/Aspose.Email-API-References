---
title: "Класс Logger"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Tools.Logging.Logger. Обеспечивает функциональность журналирования"
type: docs
weight: 19700
url: /ru/net/aspose.email.tools.logging/logger/
---
## Logger class

Обеспечивает функциональность журналирования.

```csharp
public sealed class Logger : IDisposable
```

## Свойства

| Имя | Описание |
| --- | --- |
| static [Debug](../../aspose.email.tools.logging/logger/debug/) { get; } | Получает отладочный логгер. |
| [Appenders](../../aspose.email.tools.logging/logger/appenders/) { get; set; } | Получает или задает список аппендеров. |
| [Name](../../aspose.email.tools.logging/logger/name/) { get; } | Получает или задает имя. |
| [Severity](../../aspose.email.tools.logging/logger/severity/) { get; set; } | Получает или задает степень важности. |

## Методы

| Имя | Описание |
| --- | --- |
| [Dispose](../../aspose.email.tools.logging/logger/dispose/)() | Выполняет задачи, определённые приложением, связанные с освобождением, высвобождением или сбросом неуправляемых ресурсов. |
| [IsEnabled](../../aspose.email.tools.logging/logger/isenabled/)(LogLevel) | Определяет, включено ли журналирование для указанного уровня. |
| [Write](../../aspose.email.tools.logging/logger/write/#write)(object) | Записывает указанное сообщение в аппендеры. |
| [Write](../../aspose.email.tools.logging/logger/write/#write_1)(string) | Записывает указанное сообщение в аппендеры. |
| [Write](../../aspose.email.tools.logging/logger/write/#write_2)(string, Exception) | Записывает указанное сообщение и исключение в аппендеры. |
| [Write](../../aspose.email.tools.logging/logger/write/#write_3)(string, Exception, LogLevel) | Записывает указанное сообщение и исключение в аппендеры. |
| [WriteFormat](../../aspose.email.tools.logging/logger/writeformat/)(string, params object[]) | Записывает сообщение с указанным форматом в аппендеры. |
| [WriteIf](../../aspose.email.tools.logging/logger/writeif/#writeif_2)(bool, object) | Записывает указанное сообщение в аппендеры, если условие истинно. |
| [WriteIf](../../aspose.email.tools.logging/logger/writeif/#writeif_4)(bool, string) | Записывает указанное сообщение в аппендеры, если условие истинно. |
| [WriteIf](../../aspose.email.tools.logging/logger/writeif/#writeif)(LogLevel, string) | Записывает указанное сообщение, если уровень журнала включен. |
| [WriteIf](../../aspose.email.tools.logging/logger/writeif/#writeif_3)(bool, object, Exception) | Записывает указанное сообщение и исключение в аппендеры, если условие истинно. |
| [WriteIf](../../aspose.email.tools.logging/logger/writeif/#writeif_1)(LogLevel, string, Exception) | Записывает указанное сообщение и исключение, если уровень журнала включен. |
| [WriteLine](../../aspose.email.tools.logging/logger/writeline/#writeline)() | Записывает пустую строку в аппендеры. |
| [WriteLine](../../aspose.email.tools.logging/logger/writeline/#writeline_1)(object) | Записывает указанное сообщение в аппендеры. |
| [WriteLine](../../aspose.email.tools.logging/logger/writeline/#writeline_2)(string) | Записывает указанное сообщение в аппендеры. |

### См. также

* namespace [Aspose.Email.Tools.Logging](../../aspose.email.tools.logging/)
* assembly [Aspose.Email](../../)


