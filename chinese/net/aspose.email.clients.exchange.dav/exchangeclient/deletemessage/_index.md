---
title: "ExchangeClient.DeleteMessage"
second_title: "Aspose.Email 的 .NET API 参考"
description: "ExchangeClient 方法。删除邮件消息"
type: docs
weight: 150
url: /zh/net/aspose.email.clients.exchange.dav/exchangeclient/deletemessage/
---
## DeleteMessage(string) {#deletemessage}

删除邮件。

```csharp
public void DeleteMessage(string messageUri)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messageUri | 字符串 | 消息 URI。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *messageUri* 为 `empty`。 |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *messageUri* 为 `null`。 |

### 另请参见

* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessage(string, bool) {#deletemessage_1}

删除邮件。

```csharp
public void DeleteMessage(string messageUri, bool suppressReceipt)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messageUri | 字符串 | 消息 URI。 |
| suppressReceipt | 布尔 | 指示是否应抑制发送未读报告的值。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *messageUri* 为 `empty`。 |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *messageUri* 为 `null`。 |

### 另请参见

* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)


