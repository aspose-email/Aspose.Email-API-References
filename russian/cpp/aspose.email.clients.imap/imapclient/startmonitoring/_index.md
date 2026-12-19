---
title: "Aspose::Email::Clients::Imap::ImapClient::StartMonitoring метод"
linktitle: "StartMonitoring"
articleTitle: "StartMonitoring"
second_title: "Aspose.Email for C++"
description: "Запускает мониторинг изменений сообщений для указанной папки."
type: docs
weight: 2060
url: /ru/cpp/aspose.email.clients.imap/imapclient/startmonitoring/
---

## StartMonitoring {#startmonitoring}

Запускает мониторинг изменений сообщений для указанной папки.

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
StartMonitoring(ImapMonitoringEventHandler callback, ImapMonitoringErrorEventHandler errorCallback, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| обратный вызов | Функция обратного вызова для операции мониторинга. |
| errorCallback | Функция обратного вызова для обработки ошибок мониторинга. Мониторинг указанной папки останавливается, когда вызывается этот обратный вызов. Обратный вызов также предоставляет держатель состояния, чтобы мониторинг папки можно было возобновить с помощью метода ResumeMonitoring. |
| folderName | Папка для операции мониторинга. |

