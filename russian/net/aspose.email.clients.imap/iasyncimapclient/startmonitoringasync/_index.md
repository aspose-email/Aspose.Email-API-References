---
title: "IAsyncImapClient.StartMonitoringAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "IAsyncImapClient метод. Начинает мониторинг изменений сообщений для указанной папки"
type: docs
weight: 370
url: /ru/net/aspose.email.clients.imap/iasyncimapclient/startmonitoringasync/
---
## IAsyncImapClient.StartMonitoringAsync method

Запускает мониторинг изменений сообщений для указанной папки.

```csharp
public Task StartMonitoringAsync(ImapMonitoringEventHandler callback, 
    ImapMonitoringErrorEventHandler errorCallback, string folderName = "Inbox")
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| обратный вызов | ImapMonitoringEventHandler | Функция обратного вызова для операции мониторинга. |
| errorCallback | ImapMonitoringErrorEventHandler | Функция обратного вызова для обработки ошибок мониторинга. Мониторинг указанной папки останавливается, когда вызывается этот обратный вызов. Обратный вызов также предоставляет держатель состояния, чтобы мониторинг папки мог быть возобновлен с помощью метода [`ResumeMonitoringAsync`](../../imapclient/resumemonitoringasync/). |
| folderName | String | Папка для операции мониторинга. |

### См. также

* delegate [ImapMonitoringEventHandler](../../imapmonitoringeventhandler/)
* delegate [ImapMonitoringErrorEventHandler](../../imapmonitoringerroreventhandler/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)


