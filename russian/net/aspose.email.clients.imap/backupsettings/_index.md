---
title: "Класс BackupSettings"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Clients.Imap.BackupSettings. Класс содержит параметры для операции резервного копирования."
type: docs
weight: 15010
url: /ru/net/aspose.email.clients.imap/backupsettings/
---
## BackupSettings class

Класс содержит параметры для операции резервного копирования

```csharp
public class BackupSettings
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [BackupSettings](backupsettings/#constructor)() | Инициализирует новый экземпляр класса `BackupSettings` |
| [BackupSettings](backupsettings/#constructor_1)(BackupOptions) | Инициализирует новый экземпляр класса `BackupSettings` |
| [BackupSettings](backupsettings/#constructor_2)(bool, bool, int, int) | Инициализирует новый экземпляр класса `BackupSettings` |

## Свойства

| Имя | Описание |
| --- | --- |
| static [Default](../../aspose.email.clients.imap/backupsettings/default/) { get; } | Получает класс `BackupSettings` с настройками по умолчанию |
| [ExecuteRecursively](../../aspose.email.clients.imap/backupsettings/executerecursively/) { get; set; } | Получает или задает значение, определяющее, следует ли выполнять резервное копирование рекурсивно |
| [NumberOfAttemptsToRrepeat](../../aspose.email.clients.imap/backupsettings/numberofattemptstorrepeat/) { get; set; } | Получает или задает значение, определяющее количество попыток повторить неудавшуюся операцию. В случае, если какая‑то команда IMAP в процессе резервного копирования возвращает ошибочный результат, клиент IMAP пытается повторить эту операцию указанное количество раз. Например, если операция FETCH возвращает ошибку AE_1_1_0243 FETCH 219 (BODY) AE_1_1_0243 NO[UNAVAILABLE] FETCH Сервис временно недоступен, клиент пытается выполнить её снова. |
| [RestoreConnection](../../aspose.email.clients.imap/backupsettings/restoreconnection/) { get; set; } | Получает или задает значение, определяющее, должно ли соединение быть восстановлено в случае принудительного закрытия соединения сервером. Этот параметр должен использоваться вместе с параметром NumberOfAttemptsToRrepeat. |
| [TimeoutBetweenAttempts](../../aspose.email.clients.imap/backupsettings/timeoutbetweenattempts/) { get; set; } | Получает или задает значение, определяющее тайм‑аут (в миллисекундах) между попытками повторного выполнения операции. Этот параметр должен использоваться вместе с параметром NumberOfAttemptsToRrepeat. |

## Методы

| Имя | Описание |
| --- | --- |
| [implicit operator](../../aspose.email.clients.imap/backupsettings/op_implicit/) | Преобразует перечислимые параметры в класс |

### См. также

* namespace [Aspose.Email.Clients.Imap](../../aspose.email.clients.imap/)
* assembly [Aspose.Email](../../)


