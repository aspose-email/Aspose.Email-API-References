---
title: "IAsyncEwsClient.ListMessagesAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncEwsClient 方法。列出指定文件夹中的消息"
type: docs
weight: 450
url: /zh/net/aspose.email.clients.exchange.webservice/iasyncewsclient/listmessagesasync/
---
## ListMessagesAsync(string, string, int, MailQuery, bool, IEnumerable&lt;PropertyDescriptor&gt;, CancellationToken) {#listmessagesasync_1}

列出指定文件夹中的邮件。

```csharp
public Task<ExchangeMessageInfoCollection> ListMessagesAsync(string folder, string mailbox = null, 
    int maxNumberOfMessages = 0, MailQuery query = null, bool recursive = false, 
    IEnumerable<PropertyDescriptor> extendedProperties = null, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folder | 字符串 | 用于搜索消息的文件夹。 |
| mailbox | 字符串 | 用于初始化文件夹 ID 类的邮箱。 |
| maxNumberOfMessages | Int32 | 最大消息数量。 |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) 表示消息搜索条件。 |
| 递归 | 布尔 | 指示是否进行递归列出。 |
| extendedProperties | IEnumerable`1 | 检索到的消息的扩展属性 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

[`ExchangeMessageInfoCollection`](../../../aspose.email.clients.exchange/exchangemessageinfocollection/) that contains messages from the specified folder.

### 另请参见

* class [ExchangeMessageInfoCollection](../../../aspose.email.clients.exchange/exchangemessageinfocollection/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [PropertyDescriptor](../../../aspose.email.mapi/propertydescriptor/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesAsync(IEnumerable&lt;string&gt;, CancellationToken) {#listmessagesasync}

列出指定文件夹中的邮件。

```csharp
public Task<ExchangeMessageInfoCollection> ListMessagesAsync(IEnumerable<string> ids, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 标识符 | IEnumerable`1 | 消息 ID 的枚举 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

[`ExchangeMessageInfoCollection`](../../../aspose.email.clients.exchange/exchangemessageinfocollection/) that contains messages with.

### 另请参见

* class [ExchangeMessageInfoCollection](../../../aspose.email.clients.exchange/exchangemessageinfocollection/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


