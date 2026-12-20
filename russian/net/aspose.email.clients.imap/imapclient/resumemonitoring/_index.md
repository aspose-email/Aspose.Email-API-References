---
title: "ImapClient.ResumeMonitoring"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод ImapClient. Возобновляет мониторинг изменений сообщений для указанной папки. В отличие от метода StartMonitoring, он найдет все пропущенные изменения почтового ящика и вызовет обратный вызов для них."
type: docs
weight: 1080
url: /ru/net/aspose.email.clients.imap/imapclient/resumemonitoring/
---
## ImapClient.ResumeMonitoring method

Возобновляет мониторинг изменений сообщений для указанной папки. В отличие от метода StartMonitoring, он найдет все пропущенные изменения почтового ящика и вызовет обратный вызов для них.

```csharp
public void ResumeMonitoring(ImapMonitoringEventHandler callback, 
    ImapMonitoringErrorEventHandler errorCallback, IImapMonitoringState monitoringState)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| обратный вызов | ImapMonitoringEventHandler | Функция обратного вызова для операции мониторинга. |
| errorCallback | ImapMonitoringErrorEventHandler | Функция обратного вызова для обработки ошибок мониторинга. Мониторинг указанной папки прекращается, когда вызывается эта функция обратного вызова. |
| monitoringState | IImapMonitoringState | Состояние мониторинга, с которого возобновляется мониторинг папки. Может быть получено из [`MonitoringState`](../../imapmonitoringerroreventargs/monitoringstate/). |

### См. также

* delegate [ImapMonitoringEventHandler](../../imapmonitoringeventhandler/)
* delegate [ImapMonitoringErrorEventHandler](../../imapmonitoringerroreventhandler/)
* interface [IImapMonitoringState](../../iimapmonitoringstate/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)


