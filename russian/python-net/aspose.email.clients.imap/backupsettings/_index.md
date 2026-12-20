---
title: "BackupSettings"
second_title: "Aspose.Email для Python через .NET справочник API"
description: 
type: docs
weight: 40
url: /ru/python-net/aspose.email.clients.imap/backupsettings/
---

## BackupSettings class

Класс содержит параметры для операции резервного копирования

Тип BackupSettings раскрывает следующие члены:
## Конструкторы
| Имя | Описание |
| :- | :- |
| BackupSettings() | Инициализирует новый экземпляр класса [BackupSettings](/email/python-net/aspose.email.clients.imap/backupsettings/) |
| BackupSettings(options) | Инициализирует новый экземпляр класса BackupSettings |
| BackupSettings(execute_recursively, restore_connection, number_of_attempts, timeout_between_attempts) | Инициализирует новый экземпляр класса BackupSettings |
## Свойства
| Имя | Описание |
| :- | :- |
| default | Получает класс [BackupSettings](/email/python-net/aspose.email.clients.imap/backupsettings/) с настройками по умолчанию |
| execute_recursively | Получает или задаёт значение, определяющее, следует ли выполнять резервное копирование рекурсивно |
| restore_connection | Получает или задает значение, определяющее, должно ли соединение быть восстановлено в случае, если сервер принудительно закрывает соединение<br/>            Эта опция должна использоваться вместе с опцией NumberOfAttemptsToRrepeat. |
| number_of_attempts_to_rrepeat | Получает или задает значение, определяющее количество попыток повторить неудавшуюся операцию<br/>            В случае, если какая‑то команда IMAP в процессе резервного копирования возвращает ошибочный результат, клиент IMAP пытается повторить эту операцию снова согласно заданному количеству раз.<br/>            Например, если операция FETCH возвращает ошибку<br/>            AE_1_1_0243 FETCH 219 (BODY) <br/>            AE_1_1_0243 NO[UNAVAILABLE] FETCH Service is temporarily not available<br/>            Клиент пытается выполнить её снова. |
| timeout_between_attempts | Получает или задает значение, определяющее тайм‑аут (в миллисекундах) между попытками повторного выполнения операции<br/>            Эта опция должна использоваться вместе с опцией NumberOfAttemptsToRrepeat. |

### См. также

* namespace [aspose.email.clients.imap](/email/python-net/aspose.email.clients.imap/)
* assembly [Aspose.Email](/email/python-net/)

