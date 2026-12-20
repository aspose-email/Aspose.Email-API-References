---
title: "IAsyncEwsClient.RestoreAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncEwsClient 方法。从给定的个人存储中恢复指定的 Exchange 文件夹"
type: docs
weight: 600
url: /zh/net/aspose.email.clients.exchange.webservice/iasyncewsclient/restoreasync/
---
## IAsyncEwsClient.RestoreAsync method

从给定的个人存储中恢复指定的 Exchange 文件夹。

```csharp
public Task RestoreAsync(PersonalStorage pst, RestoreSettings settings, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| pst | PersonalStorage | 包含已备份的 Exchange 文件夹的个人存储。 |
| settings | RestoreSettings | 恢复设置。 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *pst* 为 `null`。 |

### 另请参见

* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* class [RestoreSettings](../../restoresettings/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


