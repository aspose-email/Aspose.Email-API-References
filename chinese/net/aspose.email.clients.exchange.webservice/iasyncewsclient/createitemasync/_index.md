---
title: "IAsyncEwsClient.CreateItemAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncEwsClient 方法。在指定文件夹中创建给定项"
type: docs
weight: 110
url: /zh/net/aspose.email.clients.exchange.webservice/iasyncewsclient/createitemasync/
---
## IAsyncEwsClient.CreateItemAsync method

在指定文件夹中创建给定的项目。

```csharp
public Task<string> CreateItemAsync(MapiMessageItemBase item, string folderUri = null, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 项目 | MapiMessageItemBase | 要创建的项目。 |
| folderUri | 字符串 | 应创建项目的文件夹 Uri。 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

项目 Uri

### 另请参见

* class [MapiMessageItemBase](../../../aspose.email.mapi/mapimessageitembase/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


