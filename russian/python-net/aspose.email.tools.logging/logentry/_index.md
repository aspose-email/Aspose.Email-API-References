---
title: "LogEntry"
second_title: "Aspose.Email для Python через .NET справочник API"
description: 
type: docs
weight: 100
url: /ru/python-net/aspose.email.tools.logging/logentry/
---

## LogEntry class

Представляет сообщение журнала. Содержит общие свойства, необходимые для всех сообщений журнала.

Тип LogEntry раскрывает следующие члены:
## Конструкторы
| Имя | Описание |
| :- | :- |
| LogEntry() | Инициализирует новый экземпляр класса [LogEntry](/email/python-net/aspose.email.tools.logging/logentry/). |
| LogEntry(message) | Инициализирует новый экземпляр класса LogEntry |
| LogEntry(message, time) | Инициализирует новый экземпляр класса LogEntry |
| LogEntry(message, severity) | Инициализирует новый экземпляр класса LogEntry |
| LogEntry(binary_data_message) | Инициализирует новый экземпляр класса LogEntry |
| LogEntry(binary_data_message, message_encoding) | Инициализирует новый экземпляр класса LogEntry |
## Свойства
| Имя | Описание |
| :- | :- |
| сообщение | Тело сообщения для записи в журнал. Значение, полученное методом ToString() из объекта сообщения. |
| binary_data_message | Бинарное тело сообщения для записи в журнал. |
| message_encoding | Кодировка для бинарного тела сообщения |
| category | Имя категории, используемое для маршрутизации записи журнала к одному или нескольким приемникам. |
| event_id | Номер события или идентификатор. |
| severity | Уровень серьезности записи журнала как перечисление [severity](/email/python-net/aspose.email.tools.logging/logentry/). (Unspecified, Information, Warning или Error). |
| title | Дополнительное описание сообщения записи журнала. |
| time_stamp | Дата и время сообщения записи журнала. |
| machine_name | Имя компьютера. |
| app_domain_name | AppDomain, в котором мы работаем |
| thread_name | Имя .NET потока. |
| error_messages | Получает сообщение об ошибке с |
| sequence_id | Уникальный идентификатор события журнала, который генерируется автоматически<br/>            и монотонно увеличивается. |
## Методы
| Имя | Описание |
| :- | :- |
| clone() |  |
| add_error_message(message) |  |

### См. также

* namespace [aspose.email.tools.logging](/email/python-net/aspose.email.tools.logging/)
* assembly [Aspose.Email](/email/python-net/)

