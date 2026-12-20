---
title: "Класс LogEntry"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Tools.Logging.LogEntry. Представляет сообщение журнала. Содержит общие свойства, необходимые для всех сообщений журнала"
type: docs
weight: 19680
url: /ru/net/aspose.email.tools.logging/logentry/
---
## LogEntry class

Представляет сообщение журнала. Содержит общие свойства, необходимые для всех сообщений журнала.

```csharp
public class LogEntry
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [LogEntry](logentry/#constructor)() | Инициализирует новый экземпляр класса `LogEntry`. |
| [LogEntry](logentry/#constructor_1)(byte[]) | Создаёт новый экземпляр `LogEntry` с полным набором параметров конструктора |
| [LogEntry](logentry/#constructor_5)(string) | Инициализирует новый экземпляр класса `LogEntry`. |
| [LogEntry](logentry/#constructor_3)(byte[], Encoding) | Создаёт новый экземпляр `LogEntry` с полным набором параметров конструктора |
| [LogEntry](logentry/#constructor_2)(byte[], IDictionary&lt;string, string&gt;) | Создаёт новый экземпляр `LogEntry` с полным набором параметров конструктора |
| [LogEntry](logentry/#constructor_9)(string, DateTime) | Инициализирует новый экземпляр класса `LogEntry`. |
| [LogEntry](logentry/#constructor_10)(string, Exception) | Инициализирует новый экземпляр класса `LogEntry`. |
| [LogEntry](logentry/#constructor_8)(string, IDictionary&lt;string, string&gt;) | Создаёт новый экземпляр `LogEntry` с полным набором параметров конструктора |
| [LogEntry](logentry/#constructor_6)(string, LogLevel) | Инициализирует новый экземпляр класса `LogEntry`. |
| [LogEntry](logentry/#constructor_4)(byte[], Encoding, IDictionary&lt;string, string&gt;) | Создаёт новый экземпляр `LogEntry` с полным набором параметров конструктора |
| [LogEntry](logentry/#constructor_11)(string, Exception, LogLevel) | Инициализирует новый экземпляр класса `LogEntry`. |
| [LogEntry](logentry/#constructor_7)(string, LogLevel, string, int, string, IDictionary&lt;string, string&gt;) | Создаёт новый экземпляр `LogEntry` с полным набором параметров конструктора |
| [LogEntry](logentry/#constructor_12)(string, Exception, LogLevel, string, int, string, IDictionary&lt;string, string&gt;) | Создаёт новый экземпляр `LogEntry` с полным набором параметров конструктора |

## Свойства

| Имя | Описание |
| --- | --- |
| [AppDomainName](../../aspose.email.tools.logging/logentry/appdomainname/) { get; set; } | AppDomain, в котором мы работаем |
| [BinaryDataMessage](../../aspose.email.tools.logging/logentry/binarydatamessage/) { get; set; } | Бинарное тело сообщения для журналирования. |
| [Category](../../aspose.email.tools.logging/logentry/category/) { get; set; } | Имя категории, используемое для маршрутизации записи журнала к одному или нескольким приемникам. |
| [ContextualProperties](../../aspose.email.tools.logging/logentry/contextualproperties/) { get; set; } | Словарь пар ключ/значение для записи. |
| [ErrorMessages](../../aspose.email.tools.logging/logentry/errormessages/) { get; } | Получает сообщение об ошибке с помощью `LogEntry` |
| [EventId](../../aspose.email.tools.logging/logentry/eventid/) { get; set; } | Номер события или идентификатор. |
| [InnerException](../../aspose.email.tools.logging/logentry/innerexception/) { get; set; } | Получает или задает объект внутреннего исключения. |
| [MachineName](../../aspose.email.tools.logging/logentry/machinename/) { get; set; } | Имя компьютера. |
| [Message](../../aspose.email.tools.logging/logentry/message/) { get; set; } | Тело сообщения для записи в журнал. Значение, полученное из метода ToString() объекта сообщения. |
| [MessageEncoding](../../aspose.email.tools.logging/logentry/messageencoding/) { get; set; } | Кодировка для двоичного тела сообщения. |
| [SequenceId](../../aspose.email.tools.logging/logentry/sequenceid/) { get; } | Уникальный идентификатор события журнала, который генерируется автоматически и монотонно увеличивается. |
| [Severity](../../aspose.email.tools.logging/logentry/severity/) { get; set; } | Уровень важности записи журнала как перечисление [`Severity`](./severity/). (Не указано, Информация, Предупреждение или Ошибка). |
| [ThreadName](../../aspose.email.tools.logging/logentry/threadname/) { get; set; } | Имя потока .NET. |
| [TimeStamp](../../aspose.email.tools.logging/logentry/timestamp/) { get; set; } | Дата и время сообщения записи журнала. |
| [Title](../../aspose.email.tools.logging/logentry/title/) { get; set; } | Дополнительное описание сообщения записи журнала. |

## Методы

| Имя | Описание |
| --- | --- |
| virtual [AddErrorMessage](../../aspose.email.tools.logging/logentry/adderrormessage/)(string) | Добавить сообщение об ошибке или предупреждении в начало строкового построителя сообщений. Используется распределителем для записи проблем. |
| [Clone](../../aspose.email.tools.logging/logentry/clone/)() | Создаёт новый `LogEntry`, являющийся копией текущего экземпляра. |
| override [ToString](../../aspose.email.tools.logging/logentry/tostring/)() |  |

### См. также

* namespace [Aspose.Email.Tools.Logging](../../aspose.email.tools.logging/)
* assembly [Aspose.Email](../../)


