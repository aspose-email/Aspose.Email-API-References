---
title: "Aspose::Email::Clients::Imap::ImapClient::ResumeMonitoring метод"
linktitle: "ResumeMonitoring"
articleTitle: "ResumeMonitoring"
second_title: "Aspose.Email for C++"
description: "Возобновляет мониторинг изменений сообщений для указанной папки."
type: docs
weight: 1720
url: /ru/cpp/aspose.email.clients.imap/imapclient/resumemonitoring/
---

## ResumeMonitoring {#resumemonitoring}

Возобновляет мониторинг изменений сообщений для указанной папки. В отличие от метода StartMonitoring, он найдет все пропущенные изменения почтового ящика и вызовет обратный вызов для них.

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ResumeMonitoring(ImapMonitoringEventHandler callback, ImapMonitoringErrorEventHandler errorCallback, System::SharedPtr < IImapMonitoringState > monitoringState)
```

| Параметр | Описание |
| --- | --- |
| обратный вызов | Функция обратного вызова для операции мониторинга. |
| errorCallback | Функция обратного вызова для обработки ошибок мониторинга. Мониторинг указанной папки останавливается, когда вызывается эта функция обратного вызова. |
| monitoringState | Состояние мониторинга, с которого возобновляется мониторинг папки. Может быть получено из ImapMonitoringErrorEventArgs::MonitoringState. |

