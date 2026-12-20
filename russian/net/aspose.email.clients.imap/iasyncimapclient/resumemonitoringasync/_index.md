---
title: "IAsyncImapClient.ResumeMonitoringAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncImapClient. Возобновляет мониторинг изменений сообщений для указанной папки. В отличие от метода StartMonitoring, он найдет все пропущенные изменения почтового ящика и вызовет обратный вызов для них."
type: docs
weight: 330
url: /ru/net/aspose.email.clients.imap/iasyncimapclient/resumemonitoringasync/
---
## IAsyncImapClient.ResumeMonitoringAsync method

Возобновляет мониторинг изменений сообщений для указанной папки. В отличие от метода StartMonitoring, он найдет все пропущенные изменения почтового ящика и вызовет обратный вызов для них.

```csharp
public Task ResumeMonitoringAsync(ImapMonitoringEventHandler callback, 
    ImapMonitoringErrorEventHandler errorCallback, IImapMonitoringState monitoringState, 
    CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| обратный вызов | ImapMonitoringEventHandler | Функция обратного вызова для операции мониторинга. |
| errorCallback | ImapMonitoringErrorEventHandler | Функция обратного вызова для обработки ошибок мониторинга. Мониторинг указанной папки останавливается, когда вызывается этот обратный вызов. Обратный вызов также предоставляет держатель состояния, чтобы мониторинг папки мог быть возобновлен с помощью метода [`ResumeMonitoringAsync`](../../imapclient/resumemonitoringasync/). |
| monitoringState | IImapMonitoringState | Состояние мониторинга, с которого возобновляется мониторинг папки. Может быть получено из [`MonitoringState`](../../imapmonitoringerroreventargs/monitoringstate/). |
| token | CancellationToken | Токен отмены. |

### См. также

* delegate [ImapMonitoringEventHandler](../../imapmonitoringeventhandler/)
* delegate [ImapMonitoringErrorEventHandler](../../imapmonitoringerroreventhandler/)
* interface [IImapMonitoringState](../../iimapmonitoringstate/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)


