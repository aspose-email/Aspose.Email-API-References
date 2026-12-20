---
title: "ImapClient.ResumeMonitoringAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод ImapClient. Возобновляет мониторинг изменений сообщений для указанной папки. В отличие от метода StartMonitoring, он найдет все пропущенные изменения почтового ящика и вызовет обратный вызов для них."
type: docs
weight: 1090
url: /ru/net/aspose.email.clients.imap/imapclient/resumemonitoringasync/
---
## ImapClient.ResumeMonitoringAsync method

Возобновляет мониторинг изменений сообщений для указанной папки. В отличие от метода StartMonitoring, он найдет все пропущенные изменения почтового ящика и вызовет обратный вызов для них.

```csharp
public Task ResumeMonitoringAsync(ImapMonitoringEventHandler callback, 
    ImapMonitoringErrorEventHandler errorCallback, IImapMonitoringState monitoringState, 
    CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| обратный вызов | ImapMonitoringEventHandler | Функция обратного вызова для операции мониторинга. |
| errorCallback | ImapMonitoringErrorEventHandler | Функция обратного вызова для обработки ошибок мониторинга. Мониторинг указанной папки останавливается, когда вызывается этот обратный вызов. Обратный вызов также предоставляет объект состояния, чтобы мониторинг папки можно было возобновить с помощью метода `ResumeMonitoringAsync`. |
| monitoringState | IImapMonitoringState | Состояние мониторинга, с которого возобновляется мониторинг папки. Может быть получено из [`MonitoringState`](../../imapmonitoringerroreventargs/monitoringstate/). |
| token | CancellationToken | Токен отмены |

### См. также

* delegate [ImapMonitoringEventHandler](../../imapmonitoringeventhandler/)
* delegate [ImapMonitoringErrorEventHandler](../../imapmonitoringerroreventhandler/)
* interface [IImapMonitoringState](../../iimapmonitoringstate/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)


