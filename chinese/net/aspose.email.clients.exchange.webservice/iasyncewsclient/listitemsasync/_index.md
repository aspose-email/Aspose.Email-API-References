---
title: "IAsyncEwsClient.ListItemsAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncEwsClient 方法。检索指定文件夹中项目 URI 列表"
type: docs
weight: 430
url: /zh/net/aspose.email.clients.exchange.webservice/iasyncewsclient/listitemsasync/
---
## IAsyncEwsClient.ListItemsAsync method

检索指定文件夹中的项目 URI 列表

```csharp
public Task<string[]> ListItemsAsync(string folder, string mailbox = null, MailQuery query = null, 
    bool recursive = false, CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folder | 字符串 | 用于搜索项目的文件夹 |
| mailbox | 字符串 | 用于初始化文件夹 ID 类的邮箱。 |
| 查询 | MailQuery | 选择项目的附加条件 |
| 递归 | 布尔 | 指定请求是否应递归。 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

返回项目 URI 列表

### 另请参见

* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


