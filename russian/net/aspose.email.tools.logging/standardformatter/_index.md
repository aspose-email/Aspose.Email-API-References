---
title: "Класс StandardFormatter"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Tools.Logging.StandardFormatter. Представляет класс для форматирования сообщений записей журнала"
type: docs
weight: 19750
url: /ru/net/aspose.email.tools.logging/standardformatter/
---
## StandardFormatter class

Представляет класс для форматирования сообщений журналов.

```csharp
public class StandardFormatter : Formatter
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [StandardFormatter](standardformatter/#constructor)() | Инициализирует новый экземпляр класса `StandardFormatter`. |
| [StandardFormatter](standardformatter/#constructor_1)(string) | Инициализирует новый экземпляр класса `StandardFormatter`. |
| [StandardFormatter](standardformatter/#constructor_2)(StringBuilder) | Инициализирует новый экземпляр класса `StandardFormatter`. |

## Свойства

| Имя | Описание |
| --- | --- |
| override [Footer](../../aspose.email.tools.logging/standardformatter/footer/) { get; } | Получает строку нижнего колонтитула. |
| override [Header](../../aspose.email.tools.logging/standardformatter/header/) { get; } | Получает заголовок журнала. |
| virtual [LogHeader](../../aspose.email.tools.logging/formatter/logheader/) { get; } | Получает или задает заголовок журнала |

## Методы

| Имя | Описание |
| --- | --- |
| virtual [Format](../../aspose.email.tools.logging/formatter/format/)(DateTime) | Форматирует дату и время и возвращает строку для вывода. |
| override [Format](../../aspose.email.tools.logging/standardformatter/format/#format)(LogEntry) | Форматирует запись журнала и возвращает строку для вывода. |

### См. также

* class [Formatter](../formatter/)
* namespace [Aspose.Email.Tools.Logging](../../aspose.email.tools.logging/)
* assembly [Aspose.Email](../../)


