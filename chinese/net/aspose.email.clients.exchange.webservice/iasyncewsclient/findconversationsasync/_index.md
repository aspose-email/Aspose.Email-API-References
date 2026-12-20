---
title: "IAsyncEwsClient.FindConversationsAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncEwsClient 方法。查找指定文件夹中的会话"
type: docs
weight: 290
url: /zh/net/aspose.email.clients.exchange.webservice/iasyncewsclient/findconversationsasync/
---
## IAsyncEwsClient.FindConversationsAsync method

在指定文件夹中查找会话

```csharp
public Task<ExchangeConversation[]> FindConversationsAsync(string folderId, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderId | 字符串 | 搜索所在文件夹的 ID |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

找到的 [`ExchangeConversation`](../../exchangeconversation/) 的数组

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *folderId* 为 `null` 或 `empty` |

### 另请参见

* class [ExchangeConversation](../../exchangeconversation/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


