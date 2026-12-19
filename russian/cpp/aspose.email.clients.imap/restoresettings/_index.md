---
title: "Aspose::Email::Clients::Imap::RestoreSettings class"
linktitle: "RestoreSettings"
articleTitle: "RestoreSettings"
second_title: "Aspose.Email for C++"
description: "Настройки метода ImapClient.Restore"
type: docs
weight: 10
url: /ru/cpp/aspose.email.clients.imap/restoresettings/
---

## RestoreSettings class

Настройки метода ImapClient.Restore

## Конструкторы

| Имя | Описание |
| --- | --- |
| [RestoreSettings](./restoresettings/) |  |

## Методы

| Имя | Описание |
| --- | --- |
| [BeforeItemCallbackExecutor](./beforeitemcallbackexecutor/) |  |
| [get_BeforeItemCallback](./get_beforeitemcallback/) | Обратный вызов, вызываемый при обработке следующего элемента (сообщения или папки). |
| [get_Connection](./get_connection/) | Подключение к серверу. |
| [get_Folders](./get_folders/) | Папки, которые нужно восстановить. |
| [get_NumberOfAttemptsToRrepeat](./get_numberofattemptstorrepeat/) | Получает значение, определяющее количество попыток повторить неудавшуюся операцию. В случае, когда какая‑то команда IMAP в процессе резервного копирования возвращает ошибочный результат, клиент IMAP пытается повторить эту операцию согласно заданному количеству раз. Например, если операция FETCH возвращает ошибку AE_1_1_0243 FETCH 219 (BODY) AE_1_1_0243 NO[UNAVAILABLE] FETCH Service is temporarily not available, клиент пытается выполнить её снова. |
| [get_Options](./get_options/) | Параметры восстановления. |
| [get_Recursive](./get_recursive/) | Указывает, что вложенные папки также должны быть восстановлены |
| [get_RemoveNonexistentFolders](./get_removenonexistentfolders/) | Указывает, что почтовые папки, которых нет в личном хранилище, должны быть удалены |
| [get_RemoveNonexistentItems](./get_removenonexistentitems/) | Указывает, что почтовые сообщения, которых нет в личном хранилище, должны быть удалены |
| [get_RestoreConnection](./get_restoreconnection/) | Получает значение, определяющее, нужно ли восстанавливать соединение в случае принудительного закрытия его сервером. Эта опция должна использоваться вместе с опцией NumberOfAttemptsToRrepeat. |
| [get_TimeoutBetweenAttempts](./get_timeoutbetweenattempts/) | Получает значение, определяющее тайм‑аут (в миллисекундах) между попытками повторного выполнения операции. Эта опция должна использоваться вместе с опцией NumberOfAttemptsToRrepeat. |
| [set_BeforeItemCallback](./set_beforeitemcallback/) | Обратный вызов, вызываемый при обработке следующего элемента (сообщения или папки). |
| [set_Connection](./set_connection/) | Подключение к серверу. |
| [set_Folders](./set_folders/) | Папки, которые нужно восстановить. |
| [set_NumberOfAttemptsToRrepeat](./set_numberofattemptstorrepeat/) | Устанавливает значение, определяющее количество попыток повторить неудавшуюся операцию. В случае, если какая‑то команда IMAP внутри операции резервного копирования возвращает ошибочный результат, клиент IMAP пытается повторить эту операцию снова согласно заданному количеству раз. Например, если операция FETCH возвращает ошибку AE_1_1_0243 FETCH 219 (BODY) AE_1_1_0243 NO[UNAVAILABLE] FETCH Сервис временно недоступен, клиент пытается выполнить её снова. |
| [set_Options](./set_options/) | Параметры восстановления. |
| [set_Recursive](./set_recursive/) | Указывает, что вложенные папки также должны быть восстановлены |
| [set_RemoveNonexistentFolders](./set_removenonexistentfolders/) | Указывает, что почтовые папки, которых нет в личном хранилище, должны быть удалены |
| [set_RemoveNonexistentItems](./set_removenonexistentitems/) | Указывает, что почтовые сообщения, которых нет в личном хранилище, должны быть удалены |
| [set_RestoreConnection](./set_restoreconnection/) | Устанавливает значение, определяющее, нужно ли восстанавливать соединение в случае принудительного закрытия соединения сервером. Эта опция должна использоваться вместе с опцией NumberOfAttemptsToRrepeat. |
| [set_TimeoutBetweenAttempts](./set_timeoutbetweenattempts/) | Устанавливает значение, определяющее тайм‑аут (в миллисекундах) между попытками повторного выполнения операции. Эта опция должна использоваться вместе с опцией NumberOfAttemptsToRrepeat. |
| [to_RestoreSettings](./to_restoresettings/) | Преобразует перечислимые параметры в класс |

