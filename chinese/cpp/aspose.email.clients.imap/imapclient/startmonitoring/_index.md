---
title: "Aspose::Email::Clients::Imap::ImapClient::StartMonitoring 方法"
linktitle: "StartMonitoring"
articleTitle: "StartMonitoring"
second_title: "Aspose.Email for C++"
description: "开始监控指定文件夹的消息更改。"
type: docs
weight: 2060
url: /zh/cpp/aspose.email.clients.imap/imapclient/startmonitoring/
---

## StartMonitoring {#startmonitoring}

开始监控指定文件夹的消息更改。

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
StartMonitoring(ImapMonitoringEventHandler callback, ImapMonitoringErrorEventHandler errorCallback, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| 回调 | 用于监视操作的回调函数。 |
| errorCallback | 用于监视错误处理的回调函数。当调用此回调时，指定文件夹的监视将停止。该回调还提供一个状态持有者，以便可以使用 ResumeMonitoring 方法恢复文件夹监视。 |
| folderName | 用于监视操作的文件夹。 |

