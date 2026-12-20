---
title: "IAsyncImapClient.StartMonitoringAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncImapClient 方法。开始监视指定文件夹的消息更改"
type: docs
weight: 370
url: /zh/net/aspose.email.clients.imap/iasyncimapclient/startmonitoringasync/
---
## IAsyncImapClient.StartMonitoringAsync method

开始对指定文件夹的消息更改进行监控。

```csharp
public Task StartMonitoringAsync(ImapMonitoringEventHandler callback, 
    ImapMonitoringErrorEventHandler errorCallback, string folderName = "Inbox")
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 回调 | ImapMonitoringEventHandler | 监控操作的回调函数。 |
| errorCallback | ImapMonitoringErrorEventHandler | 用于监控错误处理的回调函数。当调用此回调时，指定文件夹的监控将停止。该回调还提供了一个状态持有者，以便可以使用 [`ResumeMonitoringAsync`](../../imapclient/resumemonitoringasync/) 方法恢复文件夹监控。 |
| folderName | 字符串 | 用于监控操作的文件夹。 |

### 另请参见

* delegate [ImapMonitoringEventHandler](../../imapmonitoringeventhandler/)
* delegate [ImapMonitoringErrorEventHandler](../../imapmonitoringerroreventhandler/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)


