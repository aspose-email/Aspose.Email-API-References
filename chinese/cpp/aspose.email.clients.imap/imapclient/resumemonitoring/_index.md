---
title: "Aspose::Email::Clients::Imap::ImapClient::ResumeMonitoring 方法"
linktitle: "ResumeMonitoring"
articleTitle: "ResumeMonitoring"
second_title: "Aspose.Email for C++"
description: "恢复对指定文件夹的消息更改的监视。"
type: docs
weight: 1720
url: /zh/cpp/aspose.email.clients.imap/imapclient/resumemonitoring/
---

## ResumeMonitoring {#resumemonitoring}

恢复对指定文件夹的消息更改监控。与 StartMonitoring 方法不同，它将查找所有缺失的邮箱更改并为它们调用回调。

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
ResumeMonitoring(ImapMonitoringEventHandler callback, ImapMonitoringErrorEventHandler errorCallback, System::SharedPtr < IImapMonitoringState > monitoringState)
```

| 参数 | 描述 |
| --- | --- |
| 回调 | 用于监视操作的回调函数。 |
| errorCallback | 用于监视错误处理的回调函数。当调用此回调时，指定文件夹的监视将停止。 |
| monitoringState | 用于恢复文件夹监视的监视状态。可从 ImapMonitoringErrorEventArgs::MonitoringState 获取。 |

