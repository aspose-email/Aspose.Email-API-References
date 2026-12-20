---
title: "Класс RestoreSettings"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Clients.Imap.RestoreSettings. Настройки для метода ImapClient.Restore"
type: docs
weight: 15470
url: /ru/net/aspose.email.clients.imap/restoresettings/
---
## RestoreSettings class

Настройки для метода ImapClient.Restore

```csharp
public class RestoreSettings
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [RestoreSettings](restoresettings/)() | Конструктор по умолчанию. |

## Свойства

| Имя | Описание |
| --- | --- |
| [BeforeItemCallback](../../aspose.email.clients.imap/restoresettings/beforeitemcallback/) { get; set; } | Обратный вызов, вызываемый при обработке следующего элемента (сообщения или папки). |
| [Connection](../../aspose.email.clients.imap/restoresettings/connection/) { get; set; } | Подключение к серверу. |
| [Folders](../../aspose.email.clients.imap/restoresettings/folders/) { get; set; } | Папки для восстановления. |
| [NumberOfAttemptsToRrepeat](../../aspose.email.clients.imap/restoresettings/numberofattemptstorrepeat/) { get; set; } | Получает или задает значение, определяющее количество попыток повторить неудавшуюся операцию. В случае, если какая‑то команда IMAP в процессе резервного копирования возвращает ошибочный результат, клиент IMAP пытается повторить эту операцию указанное количество раз. Например, если операция FETCH возвращает ошибку AE_1_1_0243 FETCH 219 (BODY) AE_1_1_0243 NO[UNAVAILABLE] FETCH Сервис временно недоступен, клиент пытается выполнить её снова. |
| [Options](../../aspose.email.clients.imap/restoresettings/options/) { get; set; } | Параметры восстановления. |
| [Recursive](../../aspose.email.clients.imap/restoresettings/recursive/) { get; set; } | Указывает, что вложенные папки также должны быть восстановлены |
| [RemoveNonexistentFolders](../../aspose.email.clients.imap/restoresettings/removenonexistentfolders/) { get; set; } | Указывает, что почтовые папки, которые не имеют соответствующих папок в личном хранилище, должны быть удалены |
| [RemoveNonexistentItems](../../aspose.email.clients.imap/restoresettings/removenonexistentitems/) { get; set; } | Указывает, что почтовые элементы, которые не имеют соответствующих элементов в личном хранилище, должны быть удалены |
| [RestoreConnection](../../aspose.email.clients.imap/restoresettings/restoreconnection/) { get; set; } | Получает или задает значение, определяющее, должно ли соединение быть восстановлено в случае принудительного закрытия соединения сервером. Этот параметр должен использоваться вместе с параметром NumberOfAttemptsToRrepeat. |
| [TimeoutBetweenAttempts](../../aspose.email.clients.imap/restoresettings/timeoutbetweenattempts/) { get; set; } | Получает или задает значение, определяющее тайм‑аут (в миллисекундах) между попытками повторного выполнения операции. Этот параметр должен использоваться вместе с параметром NumberOfAttemptsToRrepeat. |

## Методы

| Имя | Описание |
| --- | --- |
| [implicit operator](../../aspose.email.clients.imap/restoresettings/op_implicit/) | Преобразует перечислимые параметры в класс |

### См. также

* namespace [Aspose.Email.Clients.Imap](../../aspose.email.clients.imap/)
* assembly [Aspose.Email](../../)


