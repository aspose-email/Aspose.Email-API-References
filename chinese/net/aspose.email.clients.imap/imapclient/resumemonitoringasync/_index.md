---
title: "ImapClient.ResumeMonitoringAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "ImapClient 方法。恢复对指定文件夹的邮件更改的监视。不同于 StartMonitoring 方法，它会查找所有缺失的邮箱更改并为它们调用回调。"
type: docs
weight: 1090
url: /zh/net/aspose.email.clients.imap/imapclient/resumemonitoringasync/
---
## ImapClient.ResumeMonitoringAsync method

恢复对指定文件夹的消息更改监控。与 StartMonitoring 方法不同，它将发现所有缺失的邮箱更改并为其调用回调函数。

```csharp
public Task ResumeMonitoringAsync(ImapMonitoringEventHandler callback, 
    ImapMonitoringErrorEventHandler errorCallback, IImapMonitoringState monitoringState, 
    CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 回调 | ImapMonitoringEventHandler | 监控操作的回调函数。 |
| errorCallback | ImapMonitoringErrorEventHandler | 用于监视错误处理的回调函数。当调用此回调时，指定文件夹的监视将停止。该回调还提供一个状态持有者，以便可以使用 `ResumeMonitoringAsync` 方法恢复文件夹监视。 |
| monitoringState | IImapMonitoringState | 用于恢复文件夹监视的监视状态。可以从 [`MonitoringState`](../../imapmonitoringerroreventargs/monitoringstate/) 获取。 |
| 令牌 | CancellationToken | 取消令牌 |

### 另请参见

* delegate [ImapMonitoringEventHandler](../../imapmonitoringeventhandler/)
* delegate [ImapMonitoringErrorEventHandler](../../imapmonitoringerroreventhandler/)
* interface [IImapMonitoringState](../../iimapmonitoringstate/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)


