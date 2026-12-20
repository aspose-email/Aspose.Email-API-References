---
title: "RestoreSettingsAsync"
second_title: "Aspose.Email для Python через .NET справочник API"
description: 
type: docs
weight: 350
url: /ru/python-net/aspose.email.clients.imap/restoresettingsasync/
---

## RestoreSettingsAsync class

Настройки для асинхронного метода ImapClient.Restore.

Тип RestoreSettingsAsync раскрывает следующие члены:
## Конструкторы
| Имя | Описание |
| :- | :- |
| RestoreSettingsAsync() | Инициализирует новый экземпляр класса RestoreSettingsAsync. |
## Свойства
| Имя | Описание |
| :- | :- |
| connection | Подключение к серверу. |
| options | Параметры восстановления. |
| folders | Папки для восстановления. |
| restore_connection | Получает или задает значение, определяющее, должно ли соединение быть восстановлено в случае, если сервер принудительно закрывает соединение<br/>            Эта опция должна использоваться вместе с опцией NumberOfAttemptsToRrepeat. |
| number_of_attempts_to_rrepeat | Получает или задает значение, определяющее количество попыток повторить неудавшуюся операцию<br/>            В случае, если какая‑то команда IMAP в процессе резервного копирования возвращает ошибочный результат, клиент IMAP пытается повторить эту операцию снова согласно заданному количеству раз.<br/>            Например, если операция FETCH возвращает ошибку<br/>            AE_1_1_0243 FETCH 219 (BODY) <br/>            AE_1_1_0243 NO[UNAVAILABLE] FETCH Service is temporarily not available<br/>            Клиент пытается выполнить её снова. |
| timeout_between_attempts | Получает или задает значение, определяющее тайм‑аут (в миллисекундах) между попытками повторного выполнения операции<br/>            Эта опция должна использоваться вместе с опцией NumberOfAttemptsToRrepeat. |
| remove_nonexistent_folders | Указывает, что почтовые папки, которых нет в личном хранилище, должны быть удалены |
| remove_nonexistent_items | Указывает, что почтовые элементы, которых нет в личном хранилище, должны быть удалены |
| recursive | Указывает, что вложенные папки также должны быть восстановлены |
| состояние | Состояние. |

### См. также

* namespace [aspose.email.clients.imap](/email/python-net/aspose.email.clients.imap/)
* assembly [Aspose.Email](/email/python-net/)

