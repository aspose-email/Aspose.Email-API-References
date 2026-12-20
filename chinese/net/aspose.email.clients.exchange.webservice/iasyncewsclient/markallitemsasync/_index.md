---
title: "IAsyncEwsClient.MarkAllItemsAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncEwsClient 方法。标记指定文件夹中的所有项目"
type: docs
weight: 540
url: /zh/net/aspose.email.clients.exchange.webservice/iasyncewsclient/markallitemsasync/
---
## IAsyncEwsClient.MarkAllItemsAsync method

标记指定文件夹中的所有项目。

```csharp
public Task MarkAllItemsAsync(IEnumerable<string> folderIds = null, bool read = true, 
    bool suppressReadReceipts = true, CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| read | IEnumerable`1 | 设置指定文件夹中消息的已读/未读状态。True 表示将文件夹中的消息标记为已读。False 表示将消息标记为未读。 |
| suppressReadReceipts | 布尔 | True 表示抑制发送消息的已读回执；否则为 false。 |
| folderIds | 布尔 | 用于处理的文件夹 URI 列表。默认设置为收件箱 URI。 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 另请参见

* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


