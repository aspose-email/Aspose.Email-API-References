---
title: "Класс Formatter"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Tools.Logging.Formatter. Представляет интерфейс для форматирования сообщений записи журнала."
type: docs
weight: 19650
url: /ru/net/aspose.email.tools.logging/formatter/
---
## Formatter class

Представляет интерфейс для форматирования сообщений журналов.

```csharp
public abstract class Formatter : IFormatter
```

## Свойства

| Имя | Описание |
| --- | --- |
| virtual [Footer](../../aspose.email.tools.logging/formatter/footer/) { get; } | Получает или задает нижний колонтитул. |
| virtual [Header](../../aspose.email.tools.logging/formatter/header/) { get; } | Получает или задает верхний колонтитул. |
| virtual [LogHeader](../../aspose.email.tools.logging/formatter/logheader/) { get; } | Получает или задает заголовок журнала |
| static [DefaultFormatter](../../aspose.email.tools.logging/formatter/defaultformatter/) { get; set; } | Получает или задает форматировщик по умолчанию |

## Методы

| Имя | Описание |
| --- | --- |
| virtual [Format](../../aspose.email.tools.logging/formatter/format/#format_1)(DateTime) | Форматирует дату и время и возвращает строку для вывода. |
| virtual [Format](../../aspose.email.tools.logging/formatter/format/#format)(LogEntry) | Форматирует запись журнала и возвращает строку для вывода. |

### См. также

* interface [IFormatter](../iformatter/)
* namespace [Aspose.Email.Tools.Logging](../../aspose.email.tools.logging/)
* assembly [Aspose.Email](../../)


