---
title: "IEWSClient.FindConversations"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IEWSClient 方法。在指定文件夹中查找会话"
type: docs
weight: 840
url: /zh/net/aspose.email.clients.exchange.webservice/iewsclient/findconversations/
---
## IEWSClient.FindConversations method

在指定文件夹中查找会话

```csharp
public ExchangeConversation[] FindConversations(string folderId)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderId | 字符串 | 搜索所在文件夹的 ID |

### 返回值

找到的 [`ExchangeConversation`](../../exchangeconversation/) 的数组

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *folderId* 为 `null` 或 `empty` |

### 另请参见

* class [ExchangeConversation](../../exchangeconversation/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


