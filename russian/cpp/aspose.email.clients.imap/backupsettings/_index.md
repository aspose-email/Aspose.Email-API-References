---
title: "класс Aspose::Email::Clients::Imap::BackupSettings"
linktitle: "BackupSettings"
articleTitle: "BackupSettings"
second_title: "Aspose.Email for C++"
description: "Класс содержит параметры для операции резервного копирования."
type: docs
weight: 10
url: /ru/cpp/aspose.email.clients.imap/backupsettings/
---

## BackupSettings class

Класс содержит параметры для операции резервного копирования.

## Конструкторы

| Имя | Описание |
| --- | --- |
| [BackupSettings (3 overloads)](./backupsettings/) | Инициализирует новый экземпляр класса BackupSettings |

## Методы

| Имя | Описание |
| --- | --- |
| [get_Default](./get_default/) | Получает класс BackupSettings с настройками по умолчанию |
| [get_ExecuteRecursively](./get_executerecursively/) | Получает значение, определяющее, следует ли выполнять резервное копирование рекурсивно |
| [get_NumberOfAttemptsToRrepeat](./get_numberofattemptstorrepeat/) | Получает значение, определяющее количество попыток повторить неудавшуюся операцию. В случае, когда какая‑то команда IMAP в процессе резервного копирования возвращает ошибочный результат, клиент IMAP пытается повторить эту операцию согласно заданному количеству раз. Например, если операция FETCH возвращает ошибку AE_1_1_0243 FETCH 219 (BODY) AE_1_1_0243 NO[UNAVAILABLE] FETCH Service is temporarily not available, клиент пытается выполнить её снова. |
| [get_RestoreConnection](./get_restoreconnection/) | Получает значение, определяющее, нужно ли восстанавливать соединение в случае принудительного закрытия его сервером. Эта опция должна использоваться вместе с опцией NumberOfAttemptsToRrepeat. |
| [get_TimeoutBetweenAttempts](./get_timeoutbetweenattempts/) | Получает значение, определяющее тайм‑аут (в миллисекундах) между попытками повторного выполнения операции. Эта опция должна использоваться вместе с опцией NumberOfAttemptsToRrepeat. |
| [set_ExecuteRecursively](./set_executerecursively/) | Устанавливает значение, определяющее, следует ли выполнять резервное копирование рекурсивно |
| [set_NumberOfAttemptsToRrepeat](./set_numberofattemptstorrepeat/) | Устанавливает значение, определяющее количество попыток повторить неудавшуюся операцию. В случае, если какая‑то команда IMAP внутри операции резервного копирования возвращает ошибочный результат, клиент IMAP пытается повторить эту операцию снова согласно заданному количеству раз. Например, если операция FETCH возвращает ошибку AE_1_1_0243 FETCH 219 (BODY) AE_1_1_0243 NO[UNAVAILABLE] FETCH Сервис временно недоступен, клиент пытается выполнить её снова. |
| [set_RestoreConnection](./set_restoreconnection/) | Устанавливает значение, определяющее, нужно ли восстанавливать соединение в случае принудительного закрытия соединения сервером. Эта опция должна использоваться вместе с опцией NumberOfAttemptsToRrepeat. |
| [set_TimeoutBetweenAttempts](./set_timeoutbetweenattempts/) | Устанавливает значение, определяющее тайм‑аут (в миллисекундах) между попытками повторного выполнения операции. Эта опция должна использоваться вместе с опцией NumberOfAttemptsToRrepeat. |
| [to_BackupSettings](./to_backupsettings/) | Преобразует перечислимые параметры в класс |

