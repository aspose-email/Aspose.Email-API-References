---
title: "ExchangeClient.SetReadFlag"
second_title: "Aspose.Email 的 .NET API 参考"
description: "ExchangeClient 方法。将指定的消息标记为已读"
type: docs
weight: 380
url: /zh/net/aspose.email.clients.exchange.dav/exchangeclient/setreadflag/
---
## SetReadFlag(string) {#setreadflag}

将指定的消息标记为已读。

```csharp
public void SetReadFlag(string messageUri)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messageUri | 字符串 | 消息 URI。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *messageUri* 为 `null` 或 `empty`。 |

### 另请参见

* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)

---

## SetReadFlag(string, bool) {#setreadflag_1}

将指定的消息标记为已读。

```csharp
public void SetReadFlag(string messageUri, bool suppressReceipt)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messageUri | 字符串 | 消息 URI。 |
| suppressReceipt | 布尔 | 一个值，指示是否应抑制发送已读回执。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *messageUri* 为 `null` 或 `empty`。 |

### 另请参见

* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)


