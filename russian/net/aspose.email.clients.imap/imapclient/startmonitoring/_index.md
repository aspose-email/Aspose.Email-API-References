---
title: "ImapClient.StartMonitoring"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод ImapClient. Начинает мониторинг изменений сообщений для указанной папки"
type: docs
weight: 1180
url: /ru/net/aspose.email.clients.imap/imapclient/startmonitoring/
---
## ImapClient.StartMonitoring method

Запускает мониторинг изменений сообщений для указанной папки.

```csharp
public void StartMonitoring(ImapMonitoringEventHandler callback, 
    ImapMonitoringErrorEventHandler errorCallback, string folderName = "Inbox")
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| обратный вызов | ImapMonitoringEventHandler | Функция обратного вызова для операции мониторинга. |
| errorCallback | ImapMonitoringErrorEventHandler | Функция обратного вызова для обработки ошибок мониторинга. Мониторинг указанной папки останавливается, когда вызывается эта функция обратного вызова. Функция также предоставляет объект состояния, чтобы мониторинг папки можно было возобновить с помощью метода [`ResumeMonitoring`](../resumemonitoring/) method. |
| folderName | String | Папка для операции мониторинга. |

### См. также

* delegate [ImapMonitoringEventHandler](../../imapmonitoringeventhandler/)
* delegate [ImapMonitoringErrorEventHandler](../../imapmonitoringerroreventhandler/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)


