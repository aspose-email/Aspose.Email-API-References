---
title: "IAsyncImapClient.RestoreAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncImapClient 方法。开始从给定的个人存储恢复 IMAP 文件夹"
type: docs
weight: 320
url: /zh/net/aspose.email.clients.imap/iasyncimapclient/restoreasync/
---
## IAsyncImapClient.RestoreAsync method

开始从给定的个人存储恢复 IMAP 文件夹。

```csharp
public Task RestoreAsync(PersonalStorage pst, RestoreSettings settings, 
    CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| pst | PersonalStorage | 包含已备份 imap 文件夹的个人存储。 |
| settings | RestoreSettings | 恢复设置 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* class [RestoreSettings](../../restoresettings/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)


